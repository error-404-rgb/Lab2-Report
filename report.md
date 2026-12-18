---
title: "Lab2 - BombLab 实验报告"
author: "姓名：范佳艺"
date: "2026年12月16日"
geometry: margin=2.5cm
fontsize: 12pt
linestretch: 1.5
header-includes:
  - \usepackage{xcolor}
  - \usepackage{listings}
  - \usepackage[most]{tcolorbox}
  - \usepackage{sectsty}
  - \allsectionsfont{\color{blue!55!black}}
  - \definecolor{codebg}{HTML}{F5F9FF}
  - \definecolor{codeframe}{HTML}{2B6CB0}
  - \definecolor{codekw}{HTML}{1A4F8B}
  - \definecolor{codecmt}{HTML}{5F6B7A}
  - \definecolor{codestr}{HTML}{B45309}
  - \newtcolorbox{mybluebox}{enhanced, breakable, colback=cyan!4!white, colframe=cyan!50!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{myredbox}{enhanced, breakable, colback=red!4!white, colframe=red!60!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{mygreenbox}{enhanced, breakable, colback=green!4!white, colframe=green!45!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \lstset{
      backgroundcolor=\color{codebg},
      frame=single,
      rulecolor=\color{codeframe},
      framerule=0.9pt,
      framesep=6pt,
      framextopmargin=4pt,
      framexbottommargin=4pt,
      framexleftmargin=5pt,
      framexrightmargin=5pt,
      basicstyle=\ttfamily\small\color{black!90},
      keywordstyle=\color{codekw}\bfseries,
      commentstyle=\color{codecmt}\itshape,
      stringstyle=\color{codestr},
      numbers=none,
      breaklines=true,
      showstringspaces=false,
      columns=fullflexible,
      keepspaces=true,
      tabsize=2,
      extendedchars=true
    }
  - \lstset{
      language=Assembler,
      morekeywords={mov,add,sub,cmp,jne,je,jmp,call,ret,push,pop,lea,imul,shr,sar,and,xor,test,movzbl,movzwl,movslq,notrack}
    }
  - \usepackage{hyperref}
  - \hypersetup{colorlinks=true, linkcolor=blue!70!black, urlcolor=blue, filecolor=magenta}
---

\tableofcontents
\newpage

# 一、 实验环境与调试方法

在虚拟机里建好 `bomblab` 并运行初始化脚本：

![环境初始化](1_init.png)

本地直接运行 `./bomb` 一旦输入错误就会爆炸并扣分，所以前面的分析主要先用 `objdump` 看反汇编，再用 GDB 查内存里的字符串、跳转表、数组和链表节点，确认逻辑正确后再修改 `solution.c` 并跑 `./bomb`。

---

# 二、 各 phase 详细分析

## Phase 1：字符串比较

先看链接后的 `bomb` 中 `phase_1` 的关键汇编：

```asm
call 3f76 <phase_1_sol>
mov %rax,%rbx
lea 0x1b8d(%rip),%rsi   # 43f8
mov %rax,%rdi
call strings_not_equal
test %eax,%eax
jne explode_bomb
```

逐条解释：

1. `call phase_1_sol` 调用我们写的函数，返回值是一个字符串指针，放在 `%rax` 中。
2. `mov %rax,%rbx` 把返回值先存到 `%rbx` 保存起来。
3. `lea 0x1b8d(%rip),%rsi` 把炸弹内部正确字符串的地址放进 `%rsi`。  
   `lea` 指令本身在 `0x2864`，长度 7 字节，所以下一条指令的 RIP 是 `0x286b`，加偏移：
   `0x286b + 0x1b8d = 0x43f8`。  
   因此 `%rsi = 0x43f8`。
4. `mov %rax,%rdi` 把我们返回的字符串地址放进 `%rdi`。
5. `call strings_not_equal` 比较 `%rdi` 和 `%rsi`：
   - 如果两个字符串相等，返回 `0`；
   - 不相等，返回非 0。
6. `test %eax,%eax` 根据返回值设置标志位，`jne explode_bomb`：返回值不为 0 就爆炸。

所以 `phase_1_sol` 必须返回 `0x43f8` 处的字符串。

GDB 查看：

```text
(gdb) x/s 0x43f8
0x43f8: "When a problem comes along, you must zip it!"
```

代码修改为：

```c
char *phase_1_sol(void) {
    return "When a problem comes along, you must zip it!";
}
```

---

## Phase 2：6 个数递推

反汇编关键逻辑：

```asm
call 30f3 <read_number>
mov %eax,%ebx          # seed
lea (%rsp),%rsi        # numbers 数组首地址
mov %eax,%edi          # 第一个参数 seed
call 3f82 <phase_2_sol>
cmp %ebx,(%rsp)
jne explode_bomb       # numbers[0] == seed

mov (%rbx),%eax
add %eax,%eax          # eax = 2 * numbers[i]
cmp %eax,0x4(%rbx)
je  ...                # numbers[i+1] == 2 * numbers[i]
```

具体推导：

- `read_number` 读入一个整数，存入 `%ebx`，作为 `seed`。
- 调用 `phase_2_sol(seed, numbers)`：
  - `%edi` 是 `seed`
  - `%rsi` 是栈上 6 个 `int` 的数组首地址。
- 先检查 `numbers[0]` 是否等于 `seed`：`cmp %ebx,(%rsp); jne explode_bomb`。
- 然后循环检查相邻元素：
  - `mov (%rbx),%eax` 取当前元素；
  - `add %eax,%eax` 乘 2；
  - `cmp %eax,0x4(%rbx)` 与下一个元素比较；
  - 相等继续，不等就跳爆炸。
- 数组共 6 个元素，因此满足：
  `numbers[i] = 2 * numbers[i-1]`，`i = 1..5`。

本地 `seed = 7`，序列为：

```text
7 14 28 56 112 224
```

代码：

```c
void phase_2_sol(int seed, int *numbers) {
    int i;
    numbers[0] = seed;
    for (i = 1; i < 6; ++i) {
        numbers[i] = numbers[i - 1] * 2;
    }
}
```

---

## Phase 3：switch 跳转表

反汇编关键片段：

```asm
and $7,%ebp
lea 0x26de(%rip),%rdx   # 5020
movslq (%rdx,%rbp,4),%rcx
add %rdx,%rcx
jmp *%rcx
```

推导：

1. `phase_3_sol(seed)` 的返回值低 16 位被保存到 `%ebx`：`movzwl %ax,%ebx`。
2. `mov %ebp,%eax; and $7,%ebp`，计算 `index = seed & 7`。
3. `lea 0x26de(%rip),%rdx` 得到跳转表基址 `0x5020`。
4. `movslq (%rdx,%rbp,4),%rcx` 取表中第 `index` 个 32 位有符号偏移，并符号扩展。
5. `add %rdx,%rcx; jmp *%rcx` 跳到 `0x5020 + offset`。

GDB 查看跳转表：

```text
(gdb) x/8wx 0x5020
0x5020: 0xfffffd33 0xfffffd33 0xfffffd33 0xfffffd33
0x5030: 0xfffffd2c 0xfffffd77 0xfffffd7e 0xfffffd85
```

各索引对应的分支与最终 `%eax`：

| `seed & 7` | 跳转地址 | 后续执行 | 最终 `%eax` |
|---|---|---|---|
| 0~3 | 0x2953 | `mov $0xfffffd2e,%eax` 后依次 add/sub | `-0x2d2` |
| 4 | 0x294c | `mov $0,%eax; jmp 2958` | `0` |
| 5 | 0x2997 | `mov $0,%eax; jmp 295d` | `-0x2d2` |
| 6 | 0x299e | `mov $0,%eax; jmp 2962` | `0` |
| 7 | 0x29a5 | `mov $0,%eax; jmp 2967` | `-0x2d2` |

关键指令是：

```asm
2953: mov $0xfffffd2e,%eax   # -0x2d2
2958: add $0x2d2,%eax
295d: sub $0x2d2,%eax
2962: add $0x2d2,%eax
2967: sub $0x2d2,%eax
```

执行完分支后：

```asm
296c: movzwl %ax,%eax
296f: cmp %ebx,%eax
```

`movzwl` 把低 16 位零扩展，所以 `-0x2d2` 变成 `0x0000fd2e`。`%ebx` 来自 `phase_3_sol` 返回值的低 16 位。因此：

- 索引 4、6：返回 `0`
- 其他索引：返回 `0xfd2e`

本地 `seed = 7`，索引 7，所以返回 `0xfd2e`。

代码：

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

反汇编关键片段：

```asm
mov $0x7,%edi
lea 0x1cd36(%rbp,%rbp,1),%esi
call func4
cmp %ebx,%eax
```

推导：

1. `read_number` 读入 `target`，保存到 `%ebp`。
2. 调用 `phase_4_sol(target)`，返回值低 8 位存入 `%ebx`：`movzbl %al,%ebx`。
3. 计算：

```asm
lea 0x1cd36(%rbp,%rbp,1),%esi
```

等价于：

```c
esi = 0x1cd36 + 2 * target;
```

4. 反汇编中用魔数乘法实现除以 3：

```asm
29d1: imul $0x55555556,%rax,%rax
29d8: shr  $0x20,%rax
29dc: mov  %esi,%edx
29de: sar  $0x1f,%edx
29e1: sub  %edx,%eax
29e3: lea  (%rax,%rax,2),%eax
29e6: sub  %eax,%esi
29e8: add  $2,%esi
```

相当于：

```c
b = (esi % 3) + 2;
```

5. 然后：

```asm
mov $0x7,%edi
call func4
```

即调用 `func4(7, b)`。

`func4` 的逻辑：

```asm
test %edi,%edi
jle return0
cmp $1,%edi
je return_a
call func4   ; n-1
...
call func4   ; n-2
add %r14d,%eax
```

所以递推为：

\[
F(0,a)=0,\quad F(1,a)=a,\quad F(n,a)=F(n-1,a)+a+F(n-2,a)
\]

依次算：

| n | F(n,a) |
|---|---|
| 0 | 0 |
| 1 | a |
| 2 | 2a |
| 3 | 4a |
| 4 | 7a |
| 5 | 12a |
| 6 | 20a |
| 7 | 33a |

所以 `func4(7,b) = 33 * b`。

本地 `target = 7`：

```text
esi = 0x1cd36 + 14 = 118084
118084 % 3 = 1
b = 3
func4(7,3) = 99
```

代码：

```c
int phase_4_sol(int target) {
    int b = ((0x1cd36 + 2 * target) % 3) + 2;
    return 33 * b;
}
```

---

## Phase 5：查表求和

反汇编关键逻辑：

```asm
call phase_5_sol
mov %rax,%rbx
call strlen
cmp $0x6,%eax
jne explode_bomb

lea 0x6(%rbx),%rdi
mov $0x0,%ecx
mov 0x25f1(%rip),%rsi   # 5040 <array.0>

loop:
movzbl (%rax),%edx
and $0xf,%edx
add (%rsi,%rdx,4),%ecx
add $1,%rax
cmp %rdi,%rax
jne loop

cmp $0x27,%ecx
jne explode_bomb
```

推导：

- `strlen` 必须等于 `6`，即返回的字符串长度必须为 6。
- `%rsi = 0x5040`，指向 16 个 `int` 的数组。
- 循环遍历字符串每个字符：
  - `movzbl (%rax),%edx` 取字符 ASCII；
  - `and $0xf,%edx` 取低 4 位作为索引 `0..15`；
  - `add (%rsi,%rdx,4),%ecx` 累加 `array[index]`。
- 最后要求和等于 `0x27 = 39`。

GDB 查看数组：

```text
(gdb) x/16wd 0x5040
0x5040 <array.0>:   2 10  6  1
0x5050 <array.0+16>: 12 16  9  3
0x5060 <array.0+32>:  4  7 14  5
0x5070 <array.0+48>: 11  8 15 13
```

整理成表：

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 2 | 10 | 6 | 1 | 12 | 16 | 9 | 3 | 4 | 7 | 14 | 5 | 11 | 8 | 15 | 13 |

构造字符串 `"722mmm"`：

| 字符 | ASCII | 低 4 位 | 查表值 |
|---|---|---|---|
| `'7'` | 0x37 | 7 | 3 |
| `'2'` | 0x32 | 2 | 6 |
| `'2'` | 0x32 | 2 | 6 |
| `'m'` | 0x6d | 13 | 8 |
| `'m'` | 0x6d | 13 | 8 |
| `'m'` | 0x6d | 13 | 8 |

总和：

```text
3 + 6 + 6 + 8 + 8 + 8 = 39 = 0x27
```

长度正好 6，满足要求。

代码：

```c
char *phase_5_sol(void) {
    return "722mmm";
}
```

---

## Phase 6：链表按值排序

反汇编关键点：

```asm
call read_six_numbers
...
cmp $0x5,%eax
ja explode_bomb
```

第一部分检查输入数字：

1. 对每个数 `x`，执行 `sub $1,%eax; cmp $5,%eax; ja explode_bomb`，即要求 `1 <= x <= 6`。
2. 然后用一个 `seen` 数组检查是否有重复数字。
3. 根据输入的 6 个数字，按顺序到 `node1`~`node6` 中取节点，并重新连接 `next` 指针。
4. 最后比较相邻节点值：

```asm
cmp %eax,(%rbx)
jle next
```

即当前节点值 `<=` 下一个节点值，要求按值升序。

GDB 查看节点：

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

节点前 8 字节中，高 32 位是节点编号，低 32 位是节点值；后 8 字节是 `next` 指针。

节点值：

| 节点 | 低 32 位值（十进制） |
|---|---|
| node1 | 0x320 = 800 |
| node2 | 0x94 = 148 |
| node3 | 0x34d = 845 |
| node4 | 0x390 = 912 |
| node5 | 0x10b = 267 |
| node6 | 0x22a = 554 |

按值从小到大排序：

```text
node2(148) → node5(267) → node6(554) → node1(800) → node3(845) → node4(912)
```

所以输入序列为：

```text
2 5 6 1 3 4
```

代码：

```c
char *phase_6_sol(void) {
    return "2 5 6 1 3 4";
}
```

全部通关：

![全部通关](16_bomb_success.png)

---

# 三、 中间遇到的问题

::: {.myredbox}
**问题 1：Phase 3 本地爆炸**

最开始在 Phase 3 直接让 `phase_3_sol` 返回 0：

![Phase 3 失败代码](9b_phase3_fail_code.png)

本地运行 `./bomb` 后发生爆炸：

![本地爆炸](18_bomb_exploded.png)

原因是本地 `input.txt` 的 seed 实际是 7，`seed & 7 = 7`，查跳转表索引 7 的分支最终得到 `-0x2d2`，低 16 位是 `0xfd2e`，不是 0。后来改为按 `seed & 7` 判断，索引 4、6 返回 0，其余返回 `0xfd2e`，才通过 Phase 3。
:::

::: {.mybluebox}
**问题 2：直接反汇编 `_bomb.o` 时地址全是 0**

未链接的目标文件里，`call`、`lea` 的地址还没重定位，所以反汇编出来是 0。后来用 `objdump -dr _bomb.o` 看重定位信息，再反汇编链接后的 `bomb`，才得到 `0x43f8`、`0x5020` 这些真实地址。
:::

---

# 四、 实验结果与总结

OJ 结果：

![OJ 结果](17_oj_result.png)

::: {.mygreenbox}
**结果：6/6 phases 全部 Accepted，总分 59/60。唯一扣分是 Phase 3 本地爆炸 1 次，扣 1 分。**
:::

这次实验主要练习了 x86-64 汇编阅读、GDB 查内存、switch 跳转表、递归函数、查表求和和链表排序。Phase 3 因为没注意本地 seed 不是 777 炸了一次，后来重新算跳转表才修好；其他 phase 都是先静态反汇编推逻辑，再用 GDB 查数据确认，最后改 `solution.c` 验证。
