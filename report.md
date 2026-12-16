---
title: "计算机系统基础 II Lab2 - BombLab 实验报告"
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
  - \AtBeginDocument{\ifdefined\Shaded\tcolorboxenvironment{Shaded}{enhanced, breakable, colback=gray!8!white, colframe=blue!55!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}\fi}
  - \usepackage{hyperref}
  - \hypersetup{colorlinks=true, linkcolor=blue!70!black, urlcolor=blue, filecolor=magenta}
---

\tableofcontents
\newpage

# 一、 实验环境配置与调试方法

在 Linux 虚拟机中创建 `bomblab` 目录并运行初始化脚本，生成个人专属炸弹。

![环境初始化](1_init.png)

---

::: {.mybluebox}
**安全调试原则：**

本地直接运行 `./bomb` 一旦输入错误就会爆炸，并且会扣除 OJ 分数（每次 1 分，最多扣 10 分）。因此调试阶段先用 `objdump` 静态反汇编，再配合 GDB 查看关键内存数据，确认逻辑无误后才修改 `solution.c` 并运行 `./bomb`。
:::

---

# 二、 各阶段详细分析与推导

## Phase 1：字符串比较

### 1. 反汇编与重定位分析

先查看未链接目标文件 `_bomb.o` 的重定位信息：

![Phase 1 重定位](3a_phase1_objdump_dr.png)

可以看到 `phase_1` 中：
- `call phase_1_sol`
- `lea .LC0(%rip), %rsi`，其中 `.LC0` 需要重定位
- `call strings_not_equal`

未链接的目标文件中，地址还未填充：

![Phase 1 未链接反汇编](3b_phase1_objdump_obj.png)

链接后的 `bomb` 中，真实地址已经确定：

![Phase 1 链接后反汇编](3_phase1_asm.png)

关键几行：

```asm
call 3f76 <phase_1_sol>
mov %rax,%rbx
lea 0x1b8d(%rip),%rsi   # 43f8 <array.0+0x3b8>
mov %rax,%rdi
call strings_not_equal
test %eax,%eax
jne explode_bomb
```

### 2. 寄存器逻辑推导

- `phase_1_sol()` 的返回值放在 `%rax`，随后保存到 `%rbx`。
- `%rsi = 0x43f8`，即炸弹内部存放正确答案字符串的地址。
- `%rdi = phase_1_sol()` 返回的字符串地址。
- `strings_not_equal(%rdi, %rsi)` 比较两个字符串：
  - 相等返回 `0`
  - 不相等返回非 0
- `test %eax,%eax; jne explode_bomb`：返回值非 0 就爆炸。

所以 `phase_1_sol` 必须返回与 `0x43f8` 处完全相同的字符串。

### 3. GDB 查看字符串

在 GDB 中执行：

```text
(gdb) x/s 0x43f8
0x43f8: "When a problem comes along, you must zip it!"
```

![Phase 1 字符串](4_phase1_str.png)

### 4. 修改代码

```c
char *phase_1_sol(void) {
    return "When a problem comes along, you must zip it!";
}
```

![Phase 1 代码](5_phase1_code.png)

本地通过：

![Phase 1 通过](phase1_pass.png)

---

## Phase 2：递推数列

### 1. 反汇编逻辑

![Phase 2 反汇编](6_phase2_asm.png)

关键逻辑：
- `read_number` 读入整数存入 `%ebx`，作为 `seed`。
- `lea (%rsp),%rsi`，把数组首地址作为第二个参数。
- `mov %eax,%edi`，把 seed 作为第一个参数。
- 调用 `phase_2_sol(seed, numbers)`。
- 然后检查：
  - `cmp %ebx,(%rsp); jne explode_bomb`，即 `numbers[0] == seed`
  - 循环中 `mov (%rbx),%eax; add %eax,%eax; cmp %eax,0x4(%rbx); je ...`
    说明 `numbers[i+1] == 2 * numbers[i]`

### 2. 推导结果

一共 6 个整数：

```text
numbers[0] = seed
numbers[1] = 2 * seed
numbers[2] = 4 * seed
numbers[3] = 8 * seed
numbers[4] = 16 * seed
numbers[5] = 32 * seed
```

本地 `seed = 7` 时输出：

```text
7 14 28 56 112 224
```

### 3. 修改代码

```c
void phase_2_sol(int seed, int *numbers) {
    int i;
    numbers[0] = seed;
    for (i = 1; i < 6; ++i) {
        numbers[i] = numbers[i - 1] * 2;
    }
}
```

![Phase 2 代码与输出](7_phase2_code.png)

![Phase 2 通过](phase2_pass.png)

---

## Phase 3：switch 跳转表

### 1. 反汇编逻辑

![Phase 3 反汇编](8_phase3_asm.png)

关键流程：
- `read_number` 读入 `seed`，存入 `%ebp`。
- 调用 `phase_3_sol(seed)`，返回值低 16 位存入 `%ebx`。
- `mov %ebp,%eax; and $7,%ebp`，计算 `index = seed & 7`。
- `lea 0x26de(%rip),%rdx # 5020`，跳转表基址 `0x5020`。
- `movslq (%rdx,%rbp,4),%rcx; add %rdx,%rcx; jmp *%rcx`，根据索引跳转。

### 2. GDB 查看跳转表

```text
(gdb) x/8wx 0x5020
0x5020: 0xfffffd93 0xfffffd93 0xfffffd93 0xfffffd93
0x5030: 0xfffffd92 0xfffffd97 0xfffffd9e 0xfffffd85
```

![Phase 3 跳转表](8b_phase3_table.png)

计算每个索引的目标地址（基址 `0x5020`）：

- 索引 0~3：`0x5020 + 0xfffffd93(-0x26d) = 0x2953`
- 索引 4：`0x5020 + 0xfffffd92(-0x26e) = 0x294c`
- 索引 5：`0x5020 + 0xfffffd97(-0x269) = 0x2997`
- 索引 6：`0x5020 + 0xfffffd9e(-0x262) = 0x299e`
- 索引 7：`0x5020 + 0xfffffd85(-0x27b) = 0x29a5`

### 3. 各分支对 `%eax` 的影响

观察关键指令：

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

随后：

```asm
296c: movzwl %ax,%eax
296f: cmp %ebx,%eax
```

这里 `%eax` 是零扩展，所以 `-0x2d2` 会变成 `0x0000fd2e`。  
而 `%ebx` 来自 `phase_3_sol` 返回值低 16 位（`movzwl %ax,%ebx`）。

因此：
- 索引 4 或 6：返回 `0`
- 其他索引：返回 `0xfd2e`（即十进制 64814）

本地 `seed = 7`，索引 7，所以必须返回 `0xfd2e`。  
这就是为什么之前直接返回 0 会爆炸。

### 4. 修改代码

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

本地通过：

![Phase 3 通过](phase3_pass.png)

---

## Phase 4：递归函数 func4

### 1. 反汇编逻辑

![Phase 4 反汇编](10_phase4_asm.png)

![func4 反汇编](10b_phase4_func4.png)

`phase_4` 关键步骤：

- `read_number` 读入 `target`，存入 `%ebp`。
- 调用 `phase_4_sol(target)`，返回值低 8 位存入 `%ebx`。
- 计算：

```asm
lea 0x1cd36(%rbp,%rbp,1),%esi
```

即：

```c
esi = 0x1cd36 + 2 * target;
```

- 用魔数乘法实现除以 3，再取余数：

```c
b = (esi % 3) + 2;
```

- 调用 `func4(7, b)`。
- 比较 `func4` 返回值的低 8 位与 `phase_4_sol` 返回值的低 8 位。

### 2. `func4` 递归公式推导

从反汇编：

```asm
test %edi,%edi
jle return0
cmp $1,%edi
je return_a
call func4(n-1, a)
...
call func4(n-2, a)
```

所以：

\[
F(0,a)=0,\quad F(1,a)=a,\quad F(n,a)=F(n-1,a)+a+F(n-2,a)
\]

依次计算：

- `F(2,a) = 2a`
- `F(3,a) = 4a`
- `F(4,a) = 7a`
- `F(5,a) = 12a`
- `F(6,a) = 20a`
- `F(7,a) = 33a`

所以 `func4(7,b) = 33 * b`。

本地 `target = 7`：

```text
0x1cd36 + 2*7 = 118084
118084 % 3 = 1
b = 3
func4(7,3) = 99
```

### 3. 修改代码

```c
int phase_4_sol(int target) {
    int b = ((0x1cd36 + 2 * target) % 3) + 2;
    return 33 * b;
}
```

![Phase 4 代码](11_phase4_code.png)

本地通过：

![Phase 4 通过](phase4_pass.png)

---

## Phase 5：查表求和

### 1. 反汇编逻辑

![Phase 5 反汇编](12_phase5_asm.png)

关键流程：

- `call phase_5_sol` 得到字符串地址，存入 `%rbx`。
- `call strlen`，`cmp $0x6,%eax; jne explode_bomb`，字符串长度必须为 6。
- `lea 0x6(%rbx),%rdi`，结束指针。
- `mov $0x0,%ecx`，累加和清零。
- `mov 0x25f1(%rip),%rsi # 5040 <array.0>`，查表数组基址。

循环：

```asm
movzbl (%rax),%edx
and $0xf,%edx
add (%rsi,%rdx,4),%ecx
add $1,%rax
cmp %rdi,%rax
jne loop
```

即每个字符取低 4 位作为下标，查 16 个 int 的数组并累加。

最后：

```asm
cmp $0x27,%ecx
jne explode_bomb
```

要求和等于 `0x27 = 39`。

### 2. 查看数组

```text
(gdb) x/16wd 0x5040
0x5040 <array.0>:   2 10  6  1
0x5050 <array.0+16>: 12 16  9  3
0x5060 <array.0+32>:  4  7 14  5
0x5070 <array.0+48>: 11  8 15 13
```

![Phase 5 数组](12b_phase5_array.png)

数组为：

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 2 | 10 | 6 | 1 | 12 | 16 | 9 | 3 | 4 | 7 | 14 | 5 | 11 | 8 | 15 | 13 |

### 3. 构造字符串

选择 `"722mmm"`：

- `'7'` = 0x37，低 4 位 7 → `array[7] = 3`
- `'2'` = 0x32，低 4 位 2 → `array[2] = 6`
- 第二个 `'2'` → 6
- `'m'` = 0x6d，低 4 位 13 → `array[13] = 8`
- 三个 `'m'` → 8 + 8 + 8

总和：

```text
3 + 6 + 6 + 8 + 8 + 8 = 39 = 0x27
```

长度正好 6。

### 4. 修改代码

```c
char *phase_5_sol(void) {
    return "722mmm";
}
```

![Phase 5 代码](13_phase5_code.png)

本地通过：

![Phase 5 通过](phase5_pass.png)

---

## Phase 6：链表排序

### 1. 反汇编逻辑

本阶段反汇编共三张：

![Phase 6 反汇编 1](14a_phase6_asm1.png)

![Phase 6 反汇编 2](14b_phase6_asm2.png)

![Phase 6 反汇编 3](14c_phase6_asm3.png)

关键流程：

- 调用 `phase_6_sol()` 得到字符串，再调用 `read_six_numbers` 解析出 6 个整数。
- 检查每个数是否在 1~6 范围内，并检查是否有重复。
- 根据这 6 个数从 `node1`~`node6` 中取节点。
- 最后检查节点值是否满足特定顺序。

### 2. 查看节点数据

```text
(gdb) x/12gx 0x7280
0x7280 <node1>: 0x0000000100000320 0x0000000000007290
0x7290 <node2>: 0x0000000200000094 0x00000000000072a0
0x72a0 <node3>: 0x000000030000034d 0x00000000000072b0
0x72b0 <node4>: 0x0000000400000390 0x00000000000072c0
0x72c0 <node5>: 0x000000050000010b 0x0000000000007120
```

![Phase 6 节点 1-5](14d_phase6_node1to5.png)

```text
(gdb) x/2gx 0x7120
0x7120 <node6>: 0x000000060000022a 0x0000000000000000
```

![Phase 6 节点 6](14e_phase6_node6.png)

每个节点前 8 字节低 32 位是节点值，高 32 位是节点编号；后 8 字节是 next 指针。

节点值（十进制）：

| 节点 | 值 |
|---|---|
| node1 | 800 |
| node2 | 148 |
| node3 | 845 |
| node4 | 912 |
| node5 | 267 |
| node6 | 554 |

### 3. 排序推导

按节点值从小到大排列：

```text
node2(148) → node5(267) → node6(554) → node1(800) → node3(845) → node4(912)
```

对应的节点编号序列：

```text
2 5 6 1 3 4
```

### 4. 修改代码

```c
char *phase_6_sol(void) {
    return "2 5 6 1 3 4";
}
```

![Phase 6 代码](15_phase6_code.png)

全部通关：

![全部通关](16_bomb_success.png)

---

# 三、 实验中遇到的问题与解决过程

::: {.myredbox}
**问题 1：Phase 3 本地爆炸（扣 1 分）**

最初在 Phase 3 直接让 `phase_3_sol` 返回 0：

![Phase 3 失败版代码](9b_phase3_fail_code.png)

本地运行 `./bomb` 后发生爆炸：

![本地爆炸](18_bomb_exploded.png)

原因：本地 `seed` 实际是 7，`seed & 7 = 7`，索引 7 分支最终产生 `-0x2d2`，低 16 位是 `0xfd2e`，不是 0。之后改为根据 `seed & 7` 分支返回 `0` 或 `0xfd2e`，成功通过。
:::

---

::: {.mybluebox}
**问题 2：未链接目标文件地址为 0**

直接 `objdump -d _bomb.o` 时，`call`、`lea` 后的地址全是 0；通过 `objdump -dr _bomb.o` 查看重定位信息，并反汇编链接后的 `bomb`，才得到真实地址 `0x43f8` 等。
:::

---

# 四、 实验结果与总结

OJ 评测结果：

![OJ 结果](17_oj_result.png)

::: {.mygreenbox}
**最终结果：**

- 6/6 phases 全部 `Accepted`
- 总分 59/60
- 唯一扣分：Phase 3 本地爆炸 1 次，扣 1 分
:::

通过本次 BombLab，我掌握了 x86-64 汇编分析、GDB 调试、跳转表、递归函数、查表运算以及链表排序等技术，也理解了重定位、符号扩展、本地 seed 对炸弹判定逻辑的影响。虽然 Phase 3 因未核对本地 seed 导致一次爆炸，但后续通过检查跳转表修正了问题，最终顺利完成全部拆弹。
