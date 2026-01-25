# 🎓 Humanize Academic Writing - 学术写作人性化工具

[🇬🇧 English](README.md) | [🇨🇳 中文](README_CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)

一个专为社科学者设计的 Cursor AI 技能，帮助将 AI 生成的**英文**学术文本转化为自然、人性化的学术写作。

**特别适合：** 非英语母语的社科研究者（社会学、人类学、政治学、教育学、心理学）

> **📝 说明**：本工具帮助改进AI生成的**英文**学术文本。中文文档用中文讲解原则和策略，但所有改写示例保持英文，因为目标是帮助非英语母语者撰写自然的英文学术论文。

---

## 📋 目录

- [快速开始](#-快速开始)
- [项目结构](#-项目结构)
- [核心功能](#-核心功能)
- [使用示例](#-使用示例)
- [详细使用指南](#-详细使用指南)
- [学术诚信声明](#️-学术诚信声明)
- [安装说明](#-安装说明)
- [文档](#-文档)
- [技术要求](#-技术要求)
- [主要特点](#-主要特点)
- [非英语母语者指南](#-非英语母语者指南)
- [常见问题](#-常见问题)
- [贡献](#-贡献)
- [许可证](#-许可证)
- [引用本项目](#-引用本项目)
- [致谢](#-致谢)
- [联系方式](#-联系方式)

---

## ⚡ 快速开始

### 1. 测试脚本功能

```bash
# 检测 AI 写作模式
python scripts/ai_detector.py tests/sample_ai_text.txt --detailed

# 对比改写前后
python scripts/text_analyzer.py tests/sample_ai_text.txt tests/sample_humanized_text.txt --compare
```

### 2. 安装到 Cursor

**Windows:**
```powershell
xcopy humanize-academic-writing %USERPROFILE%\.cursor\skills\ /E /I
```

**macOS/Linux:**
```bash
cp -r humanize-academic-writing ~/.cursor/skills/
```

重启 Cursor 后，向 AI 说：*"帮我人性化这段学术写作"*

---

## 📁 项目结构

```
humanize-academic-writing/
├── README.md                      # 项目说明
├── QUICKSTART.md                  # 5分钟入门指南
├── SKILL.md                       # Cursor 技能核心文件
├── docs/                          # 详细文档
│   ├── rewriting-principles.md    # 10种改写策略
│   ├── examples.md                # 8+个前后对比示例
│   └── social-science-patterns.md # 学科特定指导
├── scripts/                       # 分析工具
│   ├── ai_detector.py             # AI模式检测器
│   └── text_analyzer.py           # 文本质量分析器
└── tests/                         # 测试样本
    ├── sample_ai_text.txt         # AI生成文本示例
    └── sample_humanized_text.txt  # 人性化版本示例
```

---

## 🎯 核心功能

### 1. AI 模式检测
自动识别6种AI写作特征：
- ❌ 句子长度过于均匀
- ❌ 机械化过渡词（Moreover, Furthermore, Additionally）
- ❌ 抽象占位语言（"various aspects", "multiple factors"）
- ❌ 词汇多样性低
- ❌ 被动语态过度使用
- ❌ 段落开头重复

### 2. 改写指导
提供针对性的修复策略：
- ✅ 变化句子节奏（混合短、中、长句）
- ✅ 用具体概念替换抽象表达
- ✅ 消除机械过渡词
- ✅ 添加学术表达和适当的限定语
- ✅ 整合具体引用和例子

### 3. 学科专属指导
针对不同社科学科的写作规范：
- 社会学
- 人类学
- 政治学
- 教育学
- 心理学

---

## 📖 使用示例

### 原文（AI生成）：
> Social media has become an important aspect of modern communication. Moreover, it has various effects on society. Additionally, researchers have studied this phenomenon extensively...

### 改写后：
> Social media platforms have fundamentally reshaped how individuals communicate, mobilize, and access information. While scholars extensively document these transformations (boyd 2014; van Dijck 2013), debates persist about their democratic implications—particularly regarding echo chambers and polarization (Sunstein 2017).

### 改动说明：
- 删除了机械过渡词（Moreover, Additionally）
- 用具体概念替换抽象语言（"various effects" → echo chambers, polarization）
- 添加了具体引用
- 变化了句子节奏

更多示例见 [docs/examples.md](docs/examples.md)

---

## 📖 详细使用指南

### 步骤 1：识别 AI 模式

对你的文本运行检测器：

```bash
python scripts/ai_detector.py input.txt --detailed
```

你会得到这样的报告：

```
Overall AI Probability: High (0.68)

1. Sentence Uniformity: 🟡 MODERATE CONCERN
   Avg sentence length: 17.2 words, Std dev: 3.1
   → Fix: Mix short (5-10), medium (15-20), and long (25-35) word sentences

2. Mechanical Transitions: 🔴 HIGH CONCERN
   8 sentences (32.0%) start with mechanical transitions
   → Found: moreover (3x), furthermore (2x), additionally (3x)
```

### 步骤 2：应用改写策略

根据检测到的问题，从 `SKILL.md` 应用修复方案：

- **句子过于均匀？** → 变化句子长度
- **机械过渡词？** → 删除 "Moreover/Furthermore"
- **抽象语言？** → 替换为具体概念

### 步骤 3：带理由的改写

对每个段落，提供：

**原文：**
> Moreover, social media has various effects on society. Additionally, multiple factors are involved...

**改写：**
> Social media platforms reshape political discourse through algorithmic content curation and network effects—mechanisms that amplify both democratization and polarization (Benkler et al. 2018).

**改动理由：**
删除机械过渡词（"Moreover," "Additionally"）；用具体机制替换抽象表达（"various effects," "multiple factors"）；添加具体引用；变化句子结构。

### 步骤 4：验证改进

```bash
python scripts/text_analyzer.py revised.txt
```

检查：
- 句子长度方差增加
- 词汇多样性提高
- 过渡词密度降低

---

## ⚖️ 学术诚信声明

### 目的

本技能帮助你提高**自己原创想法**通过 AI 辅助写作工具表达的**质量和自然度**。

### 道德使用

#### ✅ 适当使用
- 改进基于**你自己的研究和想法**的AI草稿
- 非英语母语者提高写作质量
- 学习更好的学术写作模式
- 让你真实的学术声音更清晰

#### ❌ 不当使用
- 用AI生成你不理解的想法
- 提交不代表你智力贡献的作品
- 掩盖抄袭或虚假研究
- 为不诚实目的逃避检测

### 原则

**目标是真实的学术交流，而非欺骗。**

如果你用 AI 来：
- 生成表达*你自己研究中的自己想法*的文本 → 本技能可以帮助改进该文本
- 生成你实际上没有进行的想法、论点或"研究" → 请勿使用本技能，那是学术不端

---

## 🚀 安装说明

### 前提条件

- Python 3.7 或更高版本
- Cursor IDE（用于技能集成）

### 方法 1：作为 Cursor 技能安装（推荐）

1. 克隆此仓库：
```bash
git clone https://github.com/momo2young/humanize-academic-writing.git
```

2. 复制到你的 Cursor 技能目录：

**个人使用（所有项目都可用）：**

Windows:
```powershell
xcopy humanize-academic-writing %USERPROFILE%\.cursor\skills\ /E /I
```

macOS/Linux:
```bash
cp -r humanize-academic-writing ~/.cursor/skills/
```

**项目特定使用（与合作者共享）：**
```bash
cp -r humanize-academic-writing your-project/.cursor/skills/
```

3. 重启 Cursor。技能将自动可用。

### 方法 2：独立脚本

如果你只想使用分析脚本而不用 Cursor：

```bash
cd humanize-academic-writing/scripts
python ai_detector.py your_text.txt
python text_analyzer.py your_text.txt
```

无需外部依赖——仅使用 Python 标准库。

---

## 🌍 非英语母语者指南

本技能专门解决非母语者面临的挑战：

### 我们修复的常见 AI 依赖

1. **过度依赖正式过渡词**（Moreover, Furthermore）
2. **抽象占位短语**（"in terms of," "various aspects"）
3. **机械句子模式**（全是主谓宾结构）
4. **不自然的正式感**（过于生硬的学术语言）

### 我们保留你的优势

- ✅ 清晰的逻辑结构
- ✅ 正式的学术语域
- ✅ 精确使用术语
- ✅ 仔细的语法

### 我们帮你改进的地方

- 句子节奏变化
- 自然的过渡和流畅性
- 具体而非抽象的语言
- 恰当的学术限定语
- 学科特定惯例

详见 [docs/social-science-patterns_CN.md](docs/social-science-patterns_CN.md)

---

## ❓ 常见问题

### Q: 这能帮我逃避 AI 检测器吗？

**A:** 主要目标是提高写作质量和真实性。作为副作用，自然的写作不太可能触发 AI 检测，但这不是主要目的。

### Q: 我可以用于论文/学位论文吗？

**A:** 可以，如果你用 AI 起草表达*你自己原创研究和想法*的文本。现在许多学者使用 AI 作为写作助手。关键是原创idea 必须是你的。

### Q: 如果我不是社科领域怎么办？

**A:** 核心原则（变化句子节奏、删除机械过渡词、增加具体性）适用于所有领域。学科特定指导目前关注社科，但欢迎为其他领域贡献。

### Q: 脚本需要网络连接吗？

**A:** 不需要。所有分析都使用 Python 标准库在本地运行。没有 API 调用，不会发送数据到任何地方。

### Q: 可以用于英语以外的语言吗？

**A:** 目前针对英文学术写作优化。原则可能适用于其他语言，但检测模式和示例是针对英语的。

### Q: 与商业 AI 检测工具（如 GPTZero）相比如何？

**A:** 本工具不是检测器，而是改进工具。它教你*为什么*文本听起来像 AI，以及*如何*修复它。重点是学习和提高，而不仅仅是检测。

---

## 📚 文档

### 中文文档
- **[快速开始指南](QUICKSTART_CN.md)** - 5分钟快速上手
- **[改写原则详解](docs/rewriting-principles_CN.md)** - 10种详细改写策略
- **[完整改写示例](docs/examples_CN.md)** - 8+个前后对比示例
- **[学科特定指导](docs/social-science-patterns_CN.md)** - 5个社科学科的写作规范

### 英文文档
- **[README.md](README.md)** - 完整项目文档（英文）
- **[QUICKSTART.md](QUICKSTART.md)** - Quick start guide
- **[SKILL.md](SKILL.md)** - Cursor skill file
- **[docs/rewriting-principles.md](docs/rewriting-principles.md)** - Detailed principles
- **[docs/examples.md](docs/examples.md)** - Complete examples
- **[docs/social-science-patterns.md](docs/social-science-patterns.md)** - Discipline guidance

---

## 🔧 技术要求

- **Python 3.7+** （运行脚本需要）
- **Cursor IDE** （使用AI技能需要）
- **无外部依赖** - 仅使用Python标准库

---

## 🌟 主要特点

1. **零依赖** - 脚本仅使用Python标准库
2. **完全本地** - 不发送数据到任何服务器
3. **开源免费** - MIT协议
4. **详细文档** - 1370+行指导文档
5. **丰富示例** - 8+个完整转换示例
6. **学科专属** - 5个社科学科的特定指导

---

## 🤝 贡献

欢迎贡献！特别需要：
- 更多学科示例（经济学、地理学、传播学）
- 非英语语言视角
- 改进检测算法
- 可视化工具

详见 [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📄 许可证

本项目采用 MIT License - 详见 [LICENSE](LICENSE) 文件

### 这意味着什么

✅ 可自由使用、修改和分发  
✅ 可商业使用  
✅ 可用于闭源项目  
❗ 必须包含版权声明  
❗ 不提供任何担保  

---

## 📖 引用本项目

如果你在研究中使用了本技能或觉得它有帮助，请考虑引用：

```bibtex
@software{humanize_academic_writing,
  author = {MomoYOUNG},
  title = {Humanize Academic Writing: A Cursor Skill for Social Scientists},
  year = {2025},
  url = {https://github.com/momo2young/humanize-academic-writing}
}
```

---

## 🙏 致谢

- 灵感来自非英语母语者在学术出版中面临的挑战
- 基于写作中心教学法和写作研究的原则
- 借鉴了 *They Say / I Say* 和 *The Craft of Research* 等风格指南

---

## 📧 联系方式

有问题？建议？在 GitHub 上提 issue 或联系：

- **GitHub Issues**: [github.com/momo2young/humanize-academic-writing/issues](https://github.com/momo2young/humanize-academic-writing/issues)
- **邮箱**: pgallerymoon@gmail.com

---

## ⭐ 如果有帮助，请给个 Star！

这能帮助更多人发现这个工具。

---

**记住：** 请负责任地使用AI工具。应该是使用AI帮助你更清晰地表达想法，而不是取代你的智力贡献。
