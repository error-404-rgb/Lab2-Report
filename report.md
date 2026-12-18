---
title: "Lab2 - BombLab 实验报告"
author: "姓名：范佳艺"
date: "2026年12月16日"
geometry: margin=2.5cm
fontsize: 12pt
linestretch: 1.5
header-includes:
  - \usepackage{xcolor}
  - \usepackage[most]{tcolorbox}
  - \usepackage{sectsty}
  - \allsectionsfont{\color{blue!55!black}}
  - \newtcolorbox{mybluebox}{enhanced, breakable, colback=cyan!4!white, colframe=cyan!50!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{myredbox}{enhanced, breakable, colback=red!4!white, colframe=red!60!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{mygreenbox}{enhanced, breakable, colback=green!4!white, colframe=green!45!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \usepackage{hyperref}
  - \hypersetup{colorlinks=true, linkcolor=blue!70!black, urlcolor=blue, filecolor=magenta}
---

\tableofcontents
\newpage

# 一、 环境与调试方式

在虚拟机里建好 `bomblab` 并跑初始化脚本：

![环境初始化](1_init.png)

本地直接运行 `./bomb` 一旦输入错就会爆炸并扣分，所以我前面基本都是先用 `objdump` 看反汇编，再用 GDB 查内存里的字符串、跳转表、数组和节点数据，确认逻辑之后才改 `solution.c` 跑 `./bomb`。

---

# 二、 各 phase 分析

## Phase 1：字符串比较

`phase_1` 的关键指令如下：

```asm
call 3f76 <phase_1_sol>
mov %rax,%rbx
lea 0x1b8d(%rip),%rsi   # 43f8
mov %rax,%rdi
call strings_not_equal
test %eax,%eax
jne explode_bomb
```

`phase_1_sol` 返回值放进 `%rdi`，`0x43f8` 是炸弹里正确字符串的地址，`strings_not_equal` 不相等就跳到 `explode_bomb`。

GDB 里查一下 `0x43f8`：

```text
(gdb) x/s 0x43f8
0x43f8: "When a problem comes along, you must zip it!"
```

所以代码改成：

```c
char *phase_1_sol(void) {
    return "When a problem comes along, you must zip it!";
}
```

![Phase 1 代码](5_phase1_code.png)

---

## Phase 2：6 个数递推

`phase_2` 关键逻辑：

```asm
cmp %ebx,(%rsp)
jne explode_bomb
mov (%rbx),%eax
add %eax,%eax
cmp %eax,0x4(%rbx)
```

也就是 `numbers[0] == seed`，之后每个数是前一个的两倍。一共 6 个。

```c
void phase_2_sol(int seed, int *numbers) {
    int i;
    numbers[0] = seed;
    for (i = 1; i < 6; ++i) {
        numbers[i] = numbers[i - 1] * 2;
    }
}
```

本地 seed 是 7，输出 `7 14 28 56 112 224`：

![Phase 2 代码与输出](7_phase2_code.png)

---

## Phase 3：switch 跳转表

`phase_3` 主要看：

```asm
and $7,%ebp
lea 0x26de(%rip),%rdx   # 5020
movslq (%rdx,%rbp,4),%rcx
add %rdx,%rcx
jmp *%rcx
```

用 `seed & 7` 当索引查 `0x5020` 处的跳转表。GDB 看表：

```text
(gdb) x/8wx 0x5020
0x5020: 0xfffffd93 0xfffffd93 0xfffffd93 0xfffffd93
0x5030: 0xfffffd92 0xfffffd97 0xfffffd9e 0xfffffd85
```

各个分支最后做的事其实只有 `add/sub $0x2d2`：

```asm
2953: mov $0xfffffd2e,%eax   # -0x2d2
2958: add $0x2d2,%eax
295d: sub $0x2d2,%eax
2962: add $0x2d2,%eax
2967: sub $0x2d2,%eax
```

逐个追踪：

- 索引 0~3 → `2953`，最终 `%eax = -0x2d2`
- 索引 4 → `294c`，`%eax = 0`，跳到 `2958`，最终 `%eax = 0`
- 索引 5 → `2997`，`%eax = 0`，跳到 `295d`，最终 `%eax = -0x2d2`
- 索引 6 → `299e`，`%eax = 0`，跳到 `2962`，最终 `%eax = 0`
- 索引 7 → `29a5`，`%eax = 0`，跳到 `2967`，最终 `%eax = -0x2d2`

后面：

```asm
296c: movzwl %ax,%eax
296f: cmp %ebx,%eax
```

`%eax` 是零扩展，所以 `-0x2d2` 会变成 `0x0000fd2e`。而 `%ebx` 来自 `phase_3_sol` 返回值低 16 位。因此索引 4 或 6 返回 `0`，其他索引返回 `0xfd2e`。本地 `seed = 7`，索引 7，所以必须返回 `0xfd2e`。

```c
int phase_3_sol(int seed) {
    int idx = seed & 7;
    if (idx == 4 || idx == 6) {
        return 0;
    }
    return 0xfd2e;
}
```

![Phase 3 成功代码](9_phase3_success_code.png)

---

## Phase 4：func4 递归

`phase_4` 里关键：

```asm
mov $0x7,%edi
lea 0x1cd36(%rbp,%rbp,1),%esi
call func4
cmp %ebx,%eax
```

也就是 `esi = 0x1cd36 + 2 * target`，`b = (esi % 3) + 2`，然后调用 `func4(7, b)`。

`func4` 的递归：

```asm
test %edi,%edi
jle ...
cmp $1,%edi
je ...
call func4   ; n-1
call func4   ; n-2
```

化简得 `F(n,a) = F(n-1,a) + a + F(n-2,a)`，算出来 `F(7,a) = 33a`。

```c
int phase_4_sol(int target) {
    int b = ((0x1cd36 + 2 * target) % 3) + 2;
    return 33 * b;
}
```

本地 target=7 返回 99：

![Phase 4 代码](11_phase4_code.png)

---

## Phase 5：查表求和

`phase_5` 关键指令：

```asm
cmp $0x6,%eax
jne explode_bomb
mov ... # 5040
movzbl (%rax),%edx
and $0xf,%edx
add (%rsi,%rdx,4),%ecx
cmp $0x27,%ecx
jne explode_bomb
```

字符串长度必须 6，每个字符取低 4 位当索引，在 `0x5040` 的 16 个 int 数组里查表并累加，和必须是 `0x27 = 39`。

数组：

```text
(gdb) x/16wd 0x5040
0x5040 <array.0>:   2 10  6  1
0x5050 <array.0+16>: 12 16  9  3
0x5060 <array.0+32>:  4  7 14  5
0x5070 <array.0+48>: 11  8 15 13
```

我选 `"722mmm"`：

- `'7'` 低 4 位 7 → 3
- `'2'` 低 4 位 2 → 6
- 第二个 `'2'` → 6
- `'m'` 低 4 位 13 → 8，共三个

3+6+6+8+8+8 = 39。

```c
char *phase_5_sol(void) {
    return "722mmm";
}
```

![Phase 5 代码](13_phase5_code.png)

---

## Phase 6：链表按值排序

`phase_6` 主要看 `call read_six_numbers` 之后的 1~6 检查和去重，还有最后链表的比较：

```asm
cmp %eax,(%rbx)
jle ...
```

意思是按节点值升序排。

GDB 看节点：

```text
(gdb) x/12gx 0x7280
0x7280 <node1>: 0x0000000100000320 0x0000000000007290
0x7290 <node2>: 0x0000000200000094 0x00000000000072a0
0x72a0 <node3>: 0x000000030000034d 0x00000000000072b0
0x72b0 <node4>: 0x0000000400000390 0x00000000000072c0
0x72c0 <node5>: 0x000000050000010b 0x0000000000007120
```

```text
(gdb) x/2gx 0x7120
0x7120 <node6>: 0x000000060000022a 0x0000000000000000
```

节点值：

| 节点 | 值 |
|---|---|
| node1 | 800 |
| node2 | 148 |
| node3 | 845 |
| node4 | 912 |
| node5 | 267 |
| node6 | 554 |

升序顺序：node2 → node5 → node6 → node1 → node3 → node4，也就是 `2 5 6 1 3 4`。

```c
char *phase_6_sol(void) {
    return "2 5 6 1 3 4";
}
```

![Phase 6 代码](15_phase6_code.png)

全部通关：

![全部通关](16_bomb_success.png)

---

# 三、 中间遇到的问题

::: {.myredbox}
**Phase 3 本地炸了一次**

最开始我直接让 `phase_3_sol` 返回 0：

![Phase 3 失败代码](9b_phase3_fail_code.png)

跑 `./bomb` 就炸了：

![本地爆炸](18_bomb_exploded.png)

原因是本地 seed 是 7，`seed & 7 = 7`，索引 7 的分支结果是 `-0x2d2`，低 16 位是 `0xfd2e`，不是 0。后来改成按 `seed & 7` 判断，才过。
:::

::: {.mybluebox}
**直接 objdump `_bomb.o` 地址全是 0**

因为还没链接，重定位没填。后来用 `objdump -dr _bomb.o` 看重定位，再看链接后的 `bomb`，才拿到 `0x43f8` 这种真实地址。
:::

---

# 四、 结果与总结

OJ 截图：

![OJ 结果](17_oj_result.png)

::: {.mygreenbox}
**结果：6/6 phase 全部 Accepted，59/60 分。唯一扣分是 Phase 3 本地爆炸 1 次。**
:::

这次实验主要练了看汇编、用 GDB 查内存、跳转表、递归、数组查表和链表排序。中间 Phase 3 因为没注意本地 seed 不是 777 直接炸了一次，后来重新算跳转表才对。整体流程走完对汇编和调试更熟悉了。
