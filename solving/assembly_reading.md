# 解题模板：汇编读程（看懂 8086 程序在做什么）

## 题型识别
关键词："读懂如下汇编程序的功能"、"该段程序实现了什么"、"程序结束后 AX / DX / 内存某地址的值"。

## 解题骨架

```
【题目复述】给出汇编代码（通常 10–30 行）。

【知识点】8086 指令含义 + 寻址方式 + 控制流分析。

【解答】
Step 1：识别数据段（什么数据、多少字节、起始地址）
Step 2：识别代码段的初始化（DS、ES 等）
Step 3：识别循环结构（CX 计数 / 标号跳转 / LOOP）
Step 4：识别分支判断（CMP / TEST / JZ / JNZ / JBE / JAE 等）
Step 5：识别累加 / 计数 / 比较 / 移动等模式
Step 6：综合判断功能

【结果】一句话说出"程序的功能"，再分点解释关键步骤。
```

## 标准技法

### 8086 常用指令速查

| 指令 | 含义 |
|------|------|
| `MOV` / `LEA` | 数据传送 / 取有效地址 |
| `PUSH` / `POP` | 入栈 / 出栈 |
| `ADD` / `SUB` / `INC` / `DEC` | 加减、增减 |
| `MUL` / `DIV` | 无符号乘除（结果在 AX/DX:AX）|
| `IMUL` / `IDIV` | 有符号乘除 |
| `AND` / `OR` / `XOR` / `NOT` | 位运算 |
| `CMP A, B` | 计算 `A - B`，置标志位但**不存结果** |
| `TEST A, B` | 计算 `A AND B`，置标志位但不存结果 |
| `Jcc 标号` | 条件跳转（`JZ/JE`、`JNZ/JNE`、`JC`、`JNC`、`JBE`、`JAE`、`JL`、`JG`...）|
| `JMP 标号` | 无条件跳转 |
| `LOOP 标号` | `CX -= 1; if CX != 0 jump`（**注意先减后判**）|
| `INT 21H` | DOS 调用（功能号在 AH）|
| `MOVSB` / `STOSB` / `LODSB` / `CMPSB` | 串操作（DI/SI 自动 ±1）|
| `REP` 前缀 | 重复 CX 次串操作 |

### 条件跳转判据

| 助记 | 条件 | 用于 |
|------|------|------|
| `JZ` / `JE` | ZF = 1 | 等于 |
| `JNZ` / `JNE` | ZF = 0 | 不等 |
| `JC` / `JB` | CF = 1 | **无符号** 小于 |
| `JNC` / `JAE` | CF = 0 | 无符号 大于等于 |
| `JBE` | CF=1 或 ZF=1 | 无符号 小于等于 |
| `JL` | SF≠OF | **有符号** 小于 |
| `JG` | ZF=0 且 SF=OF | 有符号 大于 |

**口诀**：A/B 是 above/below（无符号），G/L 是 greater/less（有符号）。

### 常见程序模式

| 代码片段 | 功能 |
|----------|------|
| `MOV CX, n; loop:; ...; LOOP loop` | 计数循环 n 次 |
| `MOV CX, n; REP MOVSB` | 复制 n 字节（SI → DI）|
| `MOV CX, n; REP STOSB` | 把 AL 写入 ES:DI 起 n 字节 |
| `LODSB / CMP AL, ...` | 读串到 AL 后比较 |
| `INC DX` | 计数器 +1（典型用作"找到一个目标，DX 加 1"）|
| `ADD AX, BX; ADC DX, 0` | 双字加（高字进位通过 ADC 传递）|
| `TEST AL, 1; JZ even` | 判奇偶（最低位）|

### 数据段约定

```asm
data segment
    arr db 10 dup(?)         ; 10 字节未初始化
    msg db 'Hello$'           ; 字符串以 $ 结尾（DOS 9 号功能要求）
data ends
```

`db` 字节、`dw` 字、`dd` 双字、`dup(?)` 是"未初始化重复"。

## 完整示例（2020 真题改写）

```asm
data segment
    buf db 100 dup(?)
data ends

code segment
start:
    mov ax, data
    mov ds, ax
    
    lea si, buf
    mov cx, 100
    xor dx, dx          ; 计数器清零
    xor bx, bx          ; 求和器清零
    
loop_start:
    mov al, [si]
    test al, 1
    jnz next            ; 最低位为 1（奇数）→ 跳过
    inc dx              ; 偶数计数 +1
    add bx, ax          ; 累加
next:
    inc si
    loop loop_start
    
    ; 求平均
    cmp dx, 0
    jz done
    mov ax, bx
    xor dx, dx          ; 注意：被除数高字
    div dx              ; 这里有 bug，演示用
done:
    mov ax, 4c00h
    int 21h
code ends
```

```
【功能解读】
- buf 缓冲区有 100 字节
- DX 用作"偶数个数"计数器，BX 用作"偶数和"累加器
- 循环 100 次，每次取一字节：
  - test al, 1：检查最低位（判奇偶）
  - 偶数 → DX++、BX += AL
- 循环结束后求 BX / DX 得偶数平均值

【结论】统计 buf 中偶数的个数与平均值。
```

## 易错与示警

- **`CMP` 与 `TEST` 不修改寄存器**，只置标志位
- **LOOP 是先减后判**：CX = 0 时不再跳
- **REP 前缀会反复执行直到 CX = 0**：常用于串操作
- **小端拼字**：`MOV AX, [SI]` 把 (SI) 作为低字节、(SI+1) 作为高字节
- **MUL/DIV 默认使用 AX/DX:AX**：`DIV BX` 是 DX:AX ÷ BX
- **JBE 是无符号 ≤、JLE 是有符号 ≤**——题目混用标志要分清楚
- **"$" 是 DOS 9 号功能字符串结束符**，不是字符串内容

## 呈现风格

按代码段分块解读：先说"段定义和初始化"、再说"主循环逻辑"、再说"判断和累加模式"、最后给"程序功能一句话总结"。参见 2020 真题的标准答题方式。
