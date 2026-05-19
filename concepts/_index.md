# 概念索引

答疑模式入口。**每次答疑前先扫这张索引**，按关键词找到 1–3 张相关卡片，只加载匹配项。

如果用户的问题在表里找不到对应条目，直接告诉用户"这一概念尚未蒸馏"，**不要凭印象答**。

## 卡片清单

| 卡片 | 章节 | 关键词 |
|------|------|--------|
| [ch1_performance.md](ch1_performance.md) | §1 | CPI、MIPS、执行时间、Amdahl 定律、加速比、有效 CPI、多部件加速、为什么 MIPS 不能跨架构比较 |
| [ch2_encoding.md](ch2_encoding.md) | §2 | 原码、反码、补码、移码、机器数、真值、取补、求补、扩位、符号扩展、80H 在四种编码下的含义 |
| [ch2_complement_overflow.md](ch2_complement_overflow.md) | §2 / §3 | 补码溢出、双符号位、变形补码、进位判决、符号判决、模 2^n、为什么补码只有一个零 |
| [ch2_ieee754.md](ch2_ieee754.md) | §2 | IEEE 754、单精度、双精度、偏置值、127、1023、隐藏位、规格化、非规格化、NaN、Inf、阶码全 0、阶码全 1 |
| [ch2_hamming.md](ch2_hamming.md) | §2 | 海明码、Hamming code、纠错码、监督位、校验位、奇偶校验、最小码距、SEC-DED、海明距离 |
| [ch2_crc.md](ch2_crc.md) | §2 | CRC、循环冗余、生成多项式、模 2 除法、检错、突发错误、为什么 CRC 不纠错 |
| [ch3_booth_principle.md](ch3_booth_principle.md) | §3 | Booth 算法、补码一位乘、为什么补码乘法用 Booth、Y_i Y_{i-1}、双符号位、加 [X]补、加 [-X]补、最后一步不移位 |
| [ch3_division.md](ch3_division.md) | §3 | 除法、原码除法、补码除法、加减交替法、恢复余数法、商符号、余数符号、末位置 1 |
| [ch3_float_arith.md](ch3_float_arith.md) | §3 | 浮点加减、对阶、规格化、左规、右规、舍入、0 舍 1 入、末位恒置 1、截尾 |
| [ch4_addressing.md](ch4_addressing.md) | §4 | 寻址方式、立即数、寄存器间接、寄存器相对、基址变址、LEA、MOV、小端、段寄存器 |
| [ch4_opcode.md](ch4_opcode.md) | §4 | 操作码编码、等长编码、霍夫曼编码、扩展操作码、平均码长、前缀码、指令格式 |
| [ch5_microinst.md](ch5_microinst.md) | §5 | 微指令、微程序、微操作、控制存储器、次地址、互斥/相容、水平型、字段编码、取指 |
| [ch7_cache_mapping.md](ch7_cache_mapping.md) | §7 | Cache、直接相联、全相联、组相联、Tag、Index、Block offset、行号、组号、命中、替换、写回 vs 写直达 |

## 卡片格式约定

每张卡片遵循统一结构，方便加载后快速定位信息：

1. **定义**：一句话说清"是什么"
2. **背后的为什么**：教材或常识层面的动机
3. **关键事实**：考试和理解都用得上的几条要点
4. **易混淆点**：常考辨析、和其他概念的差别
5. **出处**：教材章节、PPT 文件名、`instructor_manual.md` 中的对应习题（如有）

## 扩展规则

- 一张卡片只讲一个概念。如果发现卡片在讲两件事，拆成两张
- 卡片之间用 `[[文件名]]` 互相引用（不带 `.md`）
- 索引表按章节排序，新增条目要同时更新这张表
