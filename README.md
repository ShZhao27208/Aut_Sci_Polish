<div align="center">
<img src="https://raw.githubusercontent.com/ShZhao27208/Aut_Sci_Write/main/docs/logo.gif" width="120" height="120" alt="Aut_Sci_Polish" style="border-radius:50%;"/>

# Aut_Sci_Polish

**Academic Paper Polishing & De-AI Skill**

*Two-stage paper polishing: AI detection reduction + 8-dimension quality improvement*

[![Version](https://img.shields.io/badge/version-1.0.0-2563eb.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Part of Aut_Sci_Write](https://img.shields.io/badge/suite-Aut__Sci__Write-0f766e.svg)](https://github.com/ShZhao27208/Aut_Sci_Write)

[English](#english) · [中文](#中文说明)

</div>

---

## English

**Aut_Sci_Polish** is a Claude Code skill that polishes academic papers through a two-stage pipeline:

1. **Phase A — De-AI:** Reduces AI detection scores (targeting GPTZero, Turnitin, Originality.ai) by restructuring sentence rhythm, replacing AI-signature vocabulary, and elevating text perplexity.
2. **Phase B — 8-Dimension Polish:** Systematically improves Grammar, Academic Tone, Coherence, Conciseness, Terminology, Structure, Clarity of Argument, and Journal Compliance.

### Key Features

- **Three-tier word system** — 40+ always-replace words, 14 frequency-limited words, 10 context-dependent words
- **Seven de-AI strategies** — prioritized by empirical impact (burstiness + vocabulary = ~90% of score reduction)
- **Protection zones** — never modifies LaTeX commands, math environments, citations, labels, algorithm blocks
- **Scoring with thresholds** — only actively edits dimensions scoring ≤ 3 out of 5
- **Journal style database** — 10 venues (IEEE, NeurIPS, ICML, ICLR, CVPR, ACL, AAAI, Nature, Elsevier)
- **Voice calibration** — optional author style matching from previously published papers
- **Local AI score estimator** — quick pre-submission sanity check (0-100 heuristic score)
- **Validation script** — automated checks for protected regions, Tier 1 words, burstiness metrics

### Execution Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| `full` (default) | "polish this paper" | Phase A → Phase B (all 8 dimensions) |
| `deai-only` | "just reduce AI rate" / "只降AI率" | Phase A only |
| `polish-only` | "just polish, skip de-AI" / "只润色" | Phase B only |
| `polish-select` | "fix grammar and coherence" | Phase B, selected dimensions |

### Installation

This skill is included in the [Aut_Sci_Write](https://github.com/ShZhao27208/Aut_Sci_Write) suite. Install the full suite:

```bash
npx skills add ShZhao27208/Aut_Sci_Write -g -y
```

Or install standalone:

```bash
npx skills add ShZhao27208/Aut_Sci_Polish -g -y
```

### Usage

```
# Full polish (de-AI + 8 dimensions)
/sci-polish Polish this paper for NeurIPS submission

# De-AI only
/sci-polish 只帮我降AI率

# Selective dimensions
/sci-polish Just fix grammar and terminology consistency

# With voice calibration
/sci-polish Polish matching my writing style from this published paper
```

### Project Structure

```
Aut_Sci_Polish/
├── skills/sci-polish/
│   ├── SKILL.md                    # Main skill definition
│   ├── _meta.json                  # Skill metadata and triggers
│   ├── references/
│   │   ├── ai-detection-patterns.md    # AI pattern library for scanning
│   │   ├── de-ai-strategies.md         # 7 rewriting strategies
│   │   ├── word-choice-anti-ai.md      # Three-tier word table
│   │   ├── polish-dimensions.md        # 8-dimension scoring criteria
│   │   └── journal-style-db.json       # Venue format database
│   ├── scripts/
│   │   ├── tier1_words.py              # Shared Tier 1 word list
│   │   ├── ai_score_estimator.py       # Local AI score heuristic (0-100)
│   │   └── validate_polish_output.py   # Post-polish validation
│   ├── templates/
│   │   └── polish-report.md            # Output report template
│   └── tests/
│       └── golden_cases.json           # 6 test cases for validation
├── package.json
├── LICENSE
└── .gitignore
```

### Scripts

**AI Score Estimator** — quick local check before submitting to actual detectors:

```bash
python skills/sci-polish/scripts/ai_score_estimator.py paper.txt
```

**Validation** — verify polished output meets constraints:

```bash
python skills/sci-polish/scripts/validate_polish_output.py original.txt polished.txt [report.md]
```

---

## 中文说明

**Aut_Sci_Polish** 是一个 Claude Code 技能，通过两阶段流水线润色学术论文：

1. **Phase A — 降AI率：** 通过重构句式节奏、替换AI特征词汇、提升文本困惑度来降低AI检测分数（GPTZero、Turnitin、Originality.ai）
2. **Phase B — 八维润色：** 系统提升语法、学术语调、连贯性、简洁性、术语、结构、论证清晰度、期刊合规

### 核心特性

- **三级词汇系统** — 40+ 必替换词、14 个频率限制词、10 个语境依赖词
- **七大降AI策略** — 按实证效果排序（句式节奏 + 词汇替换 ≈ 90% 降分效果）
- **保护区域** — 绝不修改 LaTeX 命令、数学环境、引用、标签、算法块
- **阈值评分** — 仅主动编辑评分 ≤ 3 的维度
- **期刊风格库** — 10 个主流会议/期刊（IEEE、NeurIPS、ICML、ICLR、CVPR、ACL、AAAI、Nature、Elsevier）
- **声纹校准** — 可选：基于作者已发表论文匹配写作风格
- **本地AI评分器** — 投稿前快速自检（启发式 0-100 分）
- **验证脚本** — 自动检查保护区域、Tier 1 词汇、句式变化度

### 使用示例

```
# 完整润色（降AI + 八维提升）
/sci-polish 帮我润色这篇论文，目标投 NeurIPS

# 仅降AI率
/sci-polish 只帮我降AI率，其他不要改

# 选择性润色
/sci-polish 只检查语法和术语一致性

# 声纹校准
/sci-polish 用我之前发的这篇论文的风格来润色
```

---

## License

MIT License — see [LICENSE](LICENSE)
