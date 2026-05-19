# 解题模板：汇编写程（用 8086 实现简单功能）

## 题型识别
关键词："编程序将……"、"统计……的个数"、"将内存 ……到…… 写入……再读出比较"、"实现 …… 功能"。

属于第 4 章大题之一，往年常见（习题 4.12、4.18 即此类型）。

## 解题骨架

```
【题目复述】明确输入数据、处理逻辑、输出结果。

【知识点】8086 实模式 + DOS 中断、串操作、循环模式。

【解答】
Step 1：写数据段（必要时）
Step 2：写堆栈段
Step 3：写代码段：
        - 段寄存器初始化（DS、ES、SS）
        - 主体逻辑（按"模式"对号入座）
        - 程序结束（mov ax, 4c00h; int 21h）

【结果】完整可运行汇编源码，配关键步骤注释。
```

## 标准模板（必背）

### 多段式骨架

```asm
data segment
    ; 在这里放数据声明
data ends

stack segment
    dw 32 dup(0)
stack ends

code segment
    assume cs:code, ds:data, ss:stack
start:
    mov ax, data
    mov ds, ax
    mov ax, stack
    mov ss, ax
    
    ; ============ 主体逻辑 ============
    
    
    mov ax, 4c00h     ; 程序退出（DOS 4C 号功能）
    int 21h
code ends
end start
```

### 常用模式（按题型对应）

#### 模式 A：写满一段内存为某常量（习题 4.12 类型）

```asm
; 把 40000H ~ 4BFFFH 每个字节写成 55H
mov ax, 4000h
mov es, ax            ; ES:0 → 物理地址 40000H
mov di, 0
mov al, 55h
mov cx, 0C000h        ; 4BFFFH - 40000H + 1 = C000H 字节
cld                   ; 方向 = 正向
rep stosb             ; ES:[DI] = AL；DI += 1；CX -= 1；直到 CX = 0
```

#### 模式 B：内存读出后比较

```asm
; 紧接模式 A，再读出比较
mov ax, 4000h
mov ds, ax
mov si, 0
mov cx, 0C000h
mov al, 55h
mov ah, 7Eh           ; 全对时的标志
check:
    cmp al, [si]
    jne err
    inc si
    loop check
    jmp done
err:
    mov ah, 81h
done:
    ; AH 中即结果（题目可能要求送 AL，按需调整）
```

#### 模式 C：统计某字符出现次数（习题 4.18）

```asm
; 统计 40000H 起 16KB 字节中 'A' 的个数，结果存 DX
mov ax, 4000h
mov es, ax
mov di, 0
mov cx, 4000h         ; 16K = 4000H
xor dx, dx
mov al, 'A'
cld
loop_count:
    scasb             ; CMP AL, ES:[DI]; DI += 1
    jne next
    inc dx
next:
    loop loop_count
```

或不用串指令的等价版：

```asm
mov bx, 0
mov cx, 4000h
xor dx, dx
mov ax, 4000h
mov es, ax
loop_count:
    mov al, es:[bx]
    cmp al, 'A'
    jne next
    inc dx
next:
    inc bx
    loop loop_count
```

#### 模式 D：DOS 输入/输出

```asm
; 输出单字符
mov dl, 'X'
mov ah, 02h
int 21h

; 输出字符串（必须以 '$' 结尾）
lea dx, msg
mov ah, 09h
int 21h

; 输入单字符（结果在 AL）
mov ah, 01h
int 21h

; 退出
mov ax, 4c00h
int 21h
```

## 完整示例（习题 4.12）

> 编程序：将 40000H ~ 4BFFFH 每字节写 55H，再读出比较。全对则 AL = 7EH，否则 AL = 81H。

```asm
data segment
data ends

stack segment
    dw 32 dup(0)
stack ends

code segment
    assume cs:code, ds:data, ss:stack
start:
    mov ax, data
    mov ds, ax
    mov ax, stack
    mov ss, ax
    
    ; ===== 写入 55H =====
    mov ax, 4000h
    mov es, ax
    mov di, 0
    mov al, 55h
    mov cx, 0C000h         ; 4BFFFH - 40000H + 1
    cld
    rep stosb
    
    ; ===== 读出比较 =====
    mov ax, 4000h
    mov ds, ax
    mov si, 0
    mov cx, 0C000h
    mov bl, 7Eh            ; 假设全对
verify:
    cmp byte ptr [si], 55h
    je  ok
    mov bl, 81h
    jmp end_cmp
ok:
    inc si
    loop verify
end_cmp:
    mov al, bl             ; 结果送 AL
    
    mov ax, 4c00h
    int 21h
code ends
end start
```

## 易错与示警

- **段寄存器要初始化**——`mov ax, data; mov ds, ax`，不能直接 `mov ds, data`（段寄存器不能直接接立即数）
- **CLD 方向标志**：串操作前加 `cld` 确保 DI/SI 正向；如果用 `std` 反向，要明确知道为什么
- **`mov cx, 16384` 容易溢出**：16KB = 16384 = 4000H 字节，用十六进制写避免歧义
- **byte ptr / word ptr**：`cmp [si], 55h` 不带类型前缀会歧义，加 `byte ptr` 明确
- **段地址计算**：物理地址 40000H = 段值 4000H × 16 + 偏移 0
- **退出**：用 `mov ax, 4c00h; int 21h`（4C 是带返回码的退出）

## 呈现风格

每段加注释说明段功能；主体逻辑用空行分隔为"初始化/写入/读出/退出"几个块。注释贴近代码（行内或紧上方）。模仿手册习题 4.12 与课件 `MySource/*.asm` 风格。
