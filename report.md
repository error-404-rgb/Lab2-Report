---
title: "Lab2 - BombLab 实验报告"
author: "姓名：范佳艺"
date: "2026年12月16日"
geometry: margin=2.5cm
fontsize: 12pt
linestretch: 1.5
header-includes:
  - \usepackage{xcolor}
  - \usepackage{graphicx}
  - \usepackage{grffile}
  - \usepackage{listings}
  - \usepackage[most]{tcolorbox}
  - \usepackage{sectsty}
  - \allsectionsfont{\color{blue!55!black}}
  - \definecolor{codebg}{HTML}{F5F9FF}
  - \definecolor{codeframe}{HTML}{2B6CB0}
  - \newtcolorbox{mybluebox}{enhanced, breakable, colback=cyan!4!white, colframe=cyan!50!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{myredbox}{enhanced, breakable, colback=red!4!white, colframe=red!60!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \newtcolorbox{mygreenbox}{enhanced, breakable, colback=green!4!white, colframe=green!45!black, boxrule=0.8pt, arc=3pt, left=6pt, right=6pt, top=6pt, bottom=6pt}
  - \AtBeginDocument{\lstset{backgroundcolor=\color{codebg},frame=single,rulecolor=\color{codeframe},framerule=0.8pt,framesep=6pt,basicstyle=\ttfamily\small,breaklines=true,showstringspaces=false,columns=fullflexible,keepspaces=true,extendedchars=true}}
  - \usepackage{hyperref}
  - \hypersetup{colorlinks=true, linkcolor=blue!70!black, urlcolor=blue, filecolor=magenta}
---

\tableofcontents
\newpage

# 一、 实验环境

在虚拟机里建立 `bomblab` 目录并运行初始化脚本，生成炸弹。

```{=latex}
\begin{center}
\IfFileExists{\detokenize{1_init.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{1_init.png}}}{}
\end{center}
```

实验过程中先查看反汇编理解每个 phase 的判定逻辑，再用 GDB 查看字符串、跳转表、数组和节点数据，确认后修改 `solution.c` 并验证。

---

# 二、 各 phase 分析

## Phase 1：字符串比较

`phase_1` 反汇编：

```asm
call 3f76 <phase_1_sol>
mov %rax,%rbx
lea 0x1b8d(%rip),%rsi   # 43f8
mov %rax,%rdi
call strings_not_equal
test %eax,%eax
jne explode_bomb
```

理解：

1. `call phase_1_sol` 调用我们写的函数，返回值（字符串指针）在 `%rax`。
2. `mov %rax,%rbx` 先保存返回值。
3. `lea 0x1b8d(%rip),%rsi` 计算正确字符串的地址。  
   这条 `lea` 位于 `0x2864`，长度 7 字节，所以下一条指令地址是 `0x286b`，加上偏移 `0x1b8d`：
   `0x286b + 0x1b8d = 0x43f8`。  
   因此 `%rsi = 0x43f8`。
4. `mov %rax,%rdi` 把 `phase_1_sol` 返回的字符串地址放入 `%rdi`。
5. `call strings_not_equal` 比较两个字符串：相等返回 0，不等返回非 0。
6. `test %eax,%eax` 后 `jne explode_bomb`：返回值非 0 就爆炸。


```{=latex}
\begin{center}
\IfFileExists{\detokenize{3_phase1_asm.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{3_phase1_asm.png}}}{}
\end{center}
```

GDB 查看 `0x43f8`：

```text
(gdb) x/s 0x43f8
0x43f8: "When a problem comes along, you must zip it!"
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{4_phase_str.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{4_phase_str.png}}}{}
\end{center}
```

因此 `phase_1_sol` 返回这个字符串：

```c
char *phase_1_sol(void) {
    return "When a problem comes along, you must zip it!";
}
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{5_phase1_code.png}}{\includegraphics[width=0.7\textwidth]{\detokenize{5_phase1_code.png}}}{}
\end{center}
```

---

## Phase 2：6 个数递推

`phase_2` 反汇编：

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
je  ...
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{6_phase2_asm.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{6_phase2_asm.png}}}{}
\end{center}
```

推导：

- `read_number` 读入整数，存入 `%ebx`，作为 `seed`。
- 调用 `phase_2_sol(seed, numbers)`，`%rsi` 指向栈上 6 个 int 的数组。
- `cmp %ebx,(%rsp); jne explode_bomb` 检查 `numbers[0] == seed`。
- 循环中取当前元素，乘 2，与下一个元素比较：要求 `numbers[i+1] == 2 * numbers[i]`。
- 共 6 个数，因此序列是 seed、2×seed、4×seed……32×seed。

本地 seed = 7，输出：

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{7_phase2_code.png}}{\includegraphics[width=0.8\textwidth]{\detokenize{7_phase2_code.png}}}{}
\end{center}
```

---

## Phase 3：switch 跳转表

反汇编：

```asm
and $7,%ebp
lea 0x26de(%rip),%rdx   # 5020
movslq (%rdx,%rbp,4),%rcx
add %rdx,%rcx
jmp *%rcx
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{8_phase3_asm.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{8_phase3_asm.png}}}{}
\end{center}
```

推导：

1. `phase_3_sol(seed)` 返回值低 16 位存入 `%ebx`：`movzwl %ax,%ebx`。
2. `mov %ebp,%eax; and $7,%ebp`，得到 `index = seed & 7`。
3. `lea 0x26de(%rip),%rdx`，得到跳转表基址 `0x5020`。
4. `movslq (%rdx,%rbp,4),%rcx` 取第 `index` 个 32 位有符号偏移。
5. `add %rdx,%rcx; jmp *%rcx` 跳转到 `0x5020 + offset`。

GDB 查看跳转表：

```text
(gdb) x/8wx 0x5020
0x5020: 0xfffffd33 0xfffffd33 0xfffffd33 0xfffffd33
0x5030: 0xfffffd2c 0xfffffd77 0xfffffd7e 0xfffffd85
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{8b_phase3_table.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{8b_phase3_table.png}}}{}
\end{center}
```

各个分支最终只对 `%eax` 做 `add/sub $0x2d2`：

```asm
2953: mov $0xfffffd2e,%eax   # -0x2d2
2958: add $0x2d2,%eax
295d: sub $0x2d2,%eax
2962: add $0x2d2,%eax
2967: sub $0x2d2,%eax
```

索引：

| `seed & 7` | 跳转地址 | 最终 `%eax` |
|---|---|---|
| 0~3 | 0x2953 | `-0x2d2` |
| 4 | 0x294c | `0` |
| 5 | 0x2997 | `-0x2d2` |
| 6 | 0x299e | `0` |
| 7 | 0x29a5 | `-0x2d2` |

之后：

```asm
296c: movzwl %ax,%eax
296f: cmp %ebx,%eax
```

`movzwl` 把低 16 位零扩展，所以 `-0x2d2` 变成 `0x0000fd2e`。`%ebx` 是 `phase_3_sol` 返回值的低 16 位。

因此：

- 索引 4、6：返回 `0`
- 其他索引：返回 `0xfd2e`

本地 seed = 7，索引 7，所以返回 `0xfd2e`。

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{9_phase3_success_code.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{9_phase3_success_code.png}}}{}
\end{center}
```

---

## Phase 4：func4 递归

反汇编：

```asm
mov $0x7,%edi
lea 0x1cd36(%rbp,%rbp,1),%esi
call func4
cmp %ebx,%eax
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{10_phase4_asm.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{10_phase4_asm.png}}}{}
\end{center}
```

推导：

1. `read_number` 读入 `target`，存入 `%ebp`。
2. `phase_4_sol(target)` 返回值低 8 位存入 `%ebx`。
3. `lea 0x1cd36(%rbp,%rbp,1),%esi` 等价于：

```c
esi = 0x1cd36 + 2 * target;
```

4. 反汇编用魔数乘法实现除以 3：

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

5. 调用 `func4(7, b)`：

```asm
mov $0x7,%edi
call func4
```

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{10b_phase4_func4.png}}{\includegraphics[width=0.8\textwidth]{\detokenize{10b_phase4_func4.png}}}{}
\end{center}
```

递推为：

\[
F(0,a)=0,\quad F(1,a)=a,\quad F(n,a)=F(n-1,a)+a+F(n-2,a)
\]

计算：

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

本地 target = 7：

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{11_phase4_code.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{11_phase4_code.png}}}{}
\end{center}
```

---

## Phase 5：查表求和

反汇编：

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{12_phase5_asm.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{12_phase5_asm.png}}}{}
\end{center}
```

推导：

- `strlen` 必须等于 6，即返回字符串长度必须为 6。
- `%rsi = 0x5040`，指向 16 个 int 的数组。
- 循环遍历字符串每个字符：
  - 取字符 ASCII；
  - `and $0xf` 取低 4 位作为索引；
  - 累加 `array[index]`。
- 最终要求和为 `0x27 = 39`。

GDB 查看数组：

```text
(gdb) x/16wd 0x5040
0x5040 <array.0>:   2 10  6  1
0x5050 <array.0+16>: 12 16  9  3
0x5060 <array.0+32>:  4  7 14  5
0x5070 <array.0+48>: 11  8 15 13
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{12b_phase5_array.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{12b_phase5_array.png}}}{}
\end{center}
```

整理：

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 2 | 10 | 6 | 1 | 12 | 16 | 9 | 3 | 4 | 7 | 14 | 5 | 11 | 8 | 15 | 13 |

构造 `"722mmm"`：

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

长度正好 6。

代码：

```c
char *phase_5_sol(void) {
    return "722mmm";
}
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{13_phase5_code.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{13_phase5_code.png}}}{}
\end{center}
```


---

## Phase 6：链表按值排序

关键流程：

- 调用 `phase_6_sol()` 得到字符串，再用 `read_six_numbers` 解析出 6 个整数。
- 检查每个数是否在 1~6 范围内，并检查是否有重复。
- 根据这 6 个数从 `node1`~`node6` 中取节点，重新连接 `next` 指针。
- 最后检查相邻节点值：


即要求节点值升序。

GDB 查看节点：

```text
(gdb) x/12gx 0x7280
0x7280 <node1>: 0x0000000100000320 0x0000000000007290
0x7290 <node2>: 0x0000000200000094 0x00000000000072a0
0x72a0 <node3>: 0x000000030000034d 0x00000000000072b0
0x72b0 <node4>: 0x0000000400000390 0x00000000000072c0
0x72c0 <node5>: 0x000000050000010b 0x0000000000007120
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{14d_phase6_node1to5.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{14d_phase6_node1to5.png}}}{}
\end{center}
```

```text
(gdb) x/2gx 0x7120
0x7120 <node6>: 0x000000060000022a 0x0000000000000000
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{14e_phase6_node6.png}}{\includegraphics[width=0.7\textwidth]{\detokenize{14e_phase6_node6.png}}}{}
\end{center}
```

节点前 8 字节中，高 32 位是编号，低 32 位是值；后 8 字节是 `next` 指针。

节点值：

| 节点 | 低 32 位（十进制） |
|---|---|
| node1 | 0x320 = 800 |
| node2 | 0x94 = 148 |
| node3 | 0x34d = 845 |
| node4 | 0x390 = 912 |
| node5 | 0x10b = 267 |
| node6 | 0x22a = 554 |

按值从小到大：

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

```{=latex}
\begin{center}
\IfFileExists{\detokenize{15_phase6_code.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{15_phase6_code.png}}}{}
\end{center}
```

---

# 三、 中间遇到的问题

::: {.myredbox}
**Phase 3 爆炸**

一开始我直接让 `phase_3_sol` 返回 0：

```{=latex}
\begin{center}
\IfFileExists{\detokenize{9b_phase3_fail_code.png}}{\includegraphics[width=0.65\textwidth]{\detokenize{9b_phase3_fail_code.png}}}{}
\end{center}
```

本地运行后炸弹爆炸：

```{=latex}
\begin{center}
\IfFileExists{\detokenize{18_bomb_exploded.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{18_bomb_exploded.png}}}{}
\end{center}
```

原因是本地 `input.txt` 的 seed 实际是 7，`seed & 7 = 7`，查跳转表索引 7 分支最终得到 `-0x2d2`，低 16 位是 `0xfd2e`，不是 0。后来改为按 `seed & 7` 判断，索引 4、6 返回 0，其余返回 `0xfd2e`，才通过。
:::

::: {.mybluebox}
**直接反汇编 `_bomb.o` 地址全是 0**

未链接的目标文件中，`call`、`lea` 的地址还没重定位，所以反汇编出来是 0。后来用 `objdump -dr _bomb.o` 看重定位信息，再反汇编链接后的 `bomb`，才得到 `0x43f8`、`0x5020` 这些真实地址。
:::

---

# 四、 结果与总结

```{=latex}
\begin{center}
\IfFileExists{\detokenize{16_bomb_success.png}}{\includegraphics[width=0.85\textwidth]{\detokenize{16_bomb_success.png}}}{}
\end{center}
```

```{=latex}
\begin{center}
\IfFileExists{\detokenize{17_oj_result.png}}{\includegraphics[width=0.75\textwidth]{\detokenize{17_oj_result.png}}}{}
\end{center}
```

::: {.mygreenbox}
本次实验完成了 6 个 phase 的分析与验证 。
:::
