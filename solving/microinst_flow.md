# 解题模板：微指令流程拟写

## 题型识别
关键词："试拟出 ___ 指令的微流程"、"写出微操作序列"、"画出微指令流程图"。

参考 [[ch5_microinst]] 卡片。

## 解题骨架

```
【题目复述】给出指令（如 ADD AX, [SI] / OR [1500], AX / SUB BX, 100(DI)），
            必要时给出 CPU 数据通路图。

【知识点】微指令拟写（按取指 + 执行两阶段）。

【解答】
Step 1：取指阶段（所有指令共用）
Step 2：执行阶段——按寻址方式拆解
        - 立即数：在指令字中
        - 直接寻址：取出有效地址
        - 寄存器间接：用寄存器内容作地址
        - 寄存器相对：地址加偏移
        - 基址变址：基址 + 变址（+ 偏移）
Step 3：执行运算 + 回写

【结果】竖排微指令序列，分号表示并发。
```

## 标准技法

### 取指阶段（背诵）

```
PC → AR
AR → AB; RD; PC+1
DB → DR
DR → IR
```

### 执行阶段——常见寻址方式的微指令骨架

#### 立即数（双字指令，操作数在指令字后续字中）
```
PC → AR
AR → AB; RD; PC+1
DB → DR              ; 取得立即数
... → S              ; 进 ALU
DR → IB; OP
ALU → T
T → ...
```

#### 直接寻址 `OP [地址]` 或 `OP DST, [地址]`（双字指令）
```
PC → AR
AR → AB; RD; PC+1
DB → DR              ; DR = 地址
DR → AR              ; 把地址送 AR
AR → AB; RD
DB → DR              ; 取出操作数
... 后续运算 ...
```

#### 寄存器间接 `OP DST, [REG]`
```
REG → AR
AR → AB; RD
DB → DR
... 运算 ...
```

#### 寄存器相对 `OP DST, DISP[REG]`
```
PC → AR
AR → AB; RD; PC+1
DB → DR              ; DR = DISP
DR → S
REG → IB; ADD
ALU → AR             ; AR = DISP + REG
AR → AB; RD
DB → DR              ; 取数
... 运算 ...
```

#### 基址变址 `OP DST, [BX][SI]`
```
BX → S
SI → IB; ADD
ALU → AR             ; AR = BX + SI
AR → AB; RD
DB → DR
... 运算 ...
```

### 写回（如果操作数在内存）

```
... → AR             ; 还原回写地址
DR → AB              ; 数据准备
... → DB; WR         ; 写入主存
```

## 完整示例 1：`ADD AX, [BX]`（习题 5.14 的扩展）

```
取指：
PC → AR
AR → AB; RD; PC+1
DB → DR
DR → IR

执行：
BX → AR              ; 间接寻址：BX 内容作地址
AR → AB; RD
DB → DR              ; DR = (BX) 处的字
AX → S
DR → IB; ADD
ALU → T
T → AX               ; 结果回 AX
```

## 完整示例 2：`OR [1500H], AX`（2020 真题）

双字指令——指令字后跟立即地址 1500H。结果要写回内存。

```
取指：
PC → AR
AR → AB; RD; PC+1
DB → DR
DR → IR

取地址（1500H）：
PC → AR
AR → AB; RD; PC+1
DB → DR              ; DR = 1500H
DR → AR              ; AR = 1500H

读内存操作数：
AR → AB; RD
DB → DR              ; DR = (1500H)

执行 OR：
DR → S
AX → IB; OR
ALU → T

写回内存：
T → DR
AR → AB
DR → DB; WR          ; 写回 (1500H)
```

## 完整示例 3：`SUB BX, 100[DI]`（习题 5.14(3)）

变址寻址，结果回 BX：

```
取指（略）

取偏移 100：
PC → AR
AR → AB; RD; PC+1
DB → DR              ; DR = 100

算地址：
DR → S
DI → IB; ADD
ALU → AR             ; AR = 100 + DI

读操作数：
AR → AB; RD
DB → DR

执行 SUB：
BX → S
DR → IB; SUB
ALU → T
T → BX               ; 结果回 BX
```

## 易错与示警

- **取指阶段所有指令共用**，写答案时也要明确写出来（约 4 行）
- **节拍内并发**用分号 `;` 隔开（如 `AR → AB; RD; PC+1`）
- **节拍间用换行**或空行分隔
- **双字指令**：操作码后跟立即数 / 立即地址，要先把 PC 推进取出来
- **写回内存**：要重新把目的地址送 AR，再 `... → DB; WR`
- **变址寻址**：先把偏移和寄存器加起来得 EA，再访存
- 寄存器读取通常用 `→ S` 或 `→ IB`（看 CPU 框图标注哪个端口对应）

## 呈现风格

按"取指 / 执行（分若干步）/ 写回"分块，每块前用一句话标明阶段名。每个节拍占一行；并发动作用分号。最终框出指令的功能描述（如"实现 (1500H) ← (1500H) OR AX"）。

参见 [[ch5_microinst]] 卡片与手册习题 5.14。
