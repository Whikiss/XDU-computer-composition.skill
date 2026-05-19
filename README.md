# 西电软工《计组Ⅰ》. SKILL

西安电子科技大学《计算机组成与结构 I》课程的 Claude 技能（Skill），为 Claude Code 与 Claude.ai 提供两类能力：

- **解题**：按教材标准步骤完成 Booth 乘法、加减交替除法、浮点加减、IEEE 754 转换、海明码、CRC、Cache 映射、微指令拟写、8086 汇编读写等题型
- **答疑**：基于蒸馏自教材的概念卡片回答原理性问题

## 安装

把仓库克隆到 Claude 的 skills 目录：

```bash
# Windows (Git Bash / WSL)
git clone https://github.com/Whikiss/XDU-computer-composition.skill.git \
    "$USERPROFILE/.claude/skills/computer-composition"

# macOS / Linux
git clone https://github.com/Whikiss/XDU-computer-composition.skill.git \
    ~/.claude/skills/computer-composition
```

下次启动 Claude Code 即可使用。常见触发关键词：「计组」「Booth 法」「IEEE 754」「补码」「微指令」「Cache 映射」「霍夫曼编码」「寻址方式」「汇编」等。

## 使用示例

**解题**

```
> X = -0.1101，Y = +0.0110，用 Booth 法求 [X·Y]补
```

skill 会按教材的双符号位约定逐步演算，输出步骤化表格。

**答疑**

```
> 补码为什么用双符号位判溢出？
```

skill 会从概念卡片库取对应卡片回答，附章节出处。

## 目录结构

```
computer-composition/
├── SKILL.md                # 入口：题型路由表 + 教材方言约定
├── concepts/  (14 张)      # 概念卡片，答疑用
│   ├── _index.md
│   ├── ch1_performance.md
│   ├── ch2_encoding.md
│   ├── ch2_complement_overflow.md
│   ├── ch2_ieee754.md
│   ├── ch2_hamming.md
│   ├── ch2_crc.md
│   ├── ch3_booth_principle.md
│   ├── ch3_division.md
│   ├── ch3_float_arith.md
│   ├── ch4_addressing.md
│   ├── ch4_opcode.md
│   ├── ch5_microinst.md
│   └── ch7_cache_mapping.md
└── solving/   (22 个)      # 解题模板，按题型分文件
    ├── 第 1 章：performance_calc
    ├── 第 2 章：encoding_conversion / ieee754_conversion / custom_float_range
    │            hamming_code / crc_encoding
    ├── 第 3 章：complement_arithmetic / booth_multiplication
    │            original_multiplication / division / float_arithmetic
    ├── 第 4 章：opcode_encoding / instruction_format / addressing_mode
    │            assembly_reading / assembly_writing
    ├── 第 5 章：microinst_flow / microinst_field_calc / microinst_logic_expr
    ├── 第 7 章：cache_mapping / memory_expansion
    └── 综合：discussion_questions（论述 / 证明）
```

## 设计理念

1. **教材方言锁定** —— SKILL.md 钉死教材的符号约定（双符号位、`[X]补` 写法、移码阶码、补码尾数、8086 实模式 + DOS 等），防止模型混入 CSAPP 或现代 x64 习惯
2. **解题与答疑分诊** —— 解题加载 `solving/` 模板，按教材风格逐步演算；答疑加载 `concepts/` 卡片，回答原理性问题，找不到对应卡片时**明确告知未蒸馏**而不凭印象答
3. **按题型路由** —— SKILL.md 维护一张关键词→模板表，模型见题即查表加载，不必在上下文里囤积所有模板

## 范围与局限

- 内容覆盖往年期末真题（2019/2020/2022）的所有大题题型与多数小题
- **不包含**任何受版权保护的教材原文、PPT 截图或试卷扫描件
- 仅针对**西电版本**的计组课程；其他高校 / 教材的约定可能不同

## 致谢

- 概念卡片与解题模板的整理思路参考了往届同学的笔记（`学长资料` 中的 `summary.md` 与 `instructor_manual.md`）
- 不包含原始资料文件本身

## 许可

本技能内容以 **CC BY 4.0** 协议发布。详见 `LICENSE`。

简单来说：你可以自由使用、修改、分发，但需要署名。商业使用允许，但请保留出处。
