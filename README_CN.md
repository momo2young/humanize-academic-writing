# 🎓 Humanize Academic Writing - 学术写作人性化工具

[🇬🇧 English](README.md) | [🇨🇳 中文](README_CN.md)

一个专为社科学者设计的 Cursor AI 技能，帮助将 AI 生成的**英文**学术文本转化为自然、人性化的学术写作。

**特别适合：** 非英语母语的社科研究者（社会学、人类学、政治学、教育学、心理学）

> **📝 说明**：本工具帮助改进AI生成的**英文**学术文本。中文文档用中文讲解原则和策略，但所有改写示例保持英文，因为目标是帮助非英语母语者撰写自然的英文学术论文。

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

## ⚖️ 学术诚信声明

### ✅ 适当使用
- 改进**你自己的研究和想法**的AI草稿
- 非英语母语者提高写作质量
- 学习更好的学术写作模式

### ❌ 不当使用
- 用AI生成你不理解的想法
- 提交不代表你智力贡献的作品
- 掩盖抄袭或虚假研究

**原则：** 目标是真实的学术交流，而非欺骗。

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

MIT License - 自由使用、修改和分发

---

## 📧 联系方式

- **GitHub Issues**: 报告问题或请求功能
- **邮箱**: pgallerymoon@gmail.com

---

## ⭐ 如果有帮助，请给个 Star！

这能帮助更多人发现这个工具。

---

**记住：** 请负责任地使用AI工具。应该是使用AI帮助你更清晰地表达想法，而不是取代你的智力贡献。
