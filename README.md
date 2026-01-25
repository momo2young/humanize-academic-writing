# Humanize Academic Writing

[🇬🇧 English](README.md) | [🇨🇳 中文](README_CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)

A Cursor AI skill for transforming AI-generated academic text into natural, human-like scholarly writing—specifically designed for social science researchers and non-native English speakers.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Academic Integrity Statement](#academic-integrity-statement)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Guide](#usage-guide)
- [Documentation](#documentation)
- [Example Transformations](#example-transformations)
- [For Non-Native English Speakers](#for-non-native-english-speakers)
- [Contributing](#contributing)
- [License](#license)
- [Citation](#citation)

---

## 🎯 Overview

This skill helps researchers improve AI-drafted academic writing by:

- **Detecting** AI patterns (repetitive structures, mechanical transitions, abstract language)
- **Rewriting** text with authentic scholarly voice
- **Explaining** what makes text sound AI-generated vs. human-written

### Target Audience

- Social science researchers (sociology, anthropology, political science, education, psychology)
- Non-native English speakers
- Anyone using AI tools to draft academic papers based on their own research

### What This Skill Does

✅ Transforms AI-generated text into natural academic prose  
✅ Teaches you to recognize and fix AI writing patterns  
✅ Preserves your original ideas and arguments  
✅ Provides field-specific guidance for different disciplines  

### What This Skill Does NOT Do

❌ Generate ideas you don't have  
❌ Create research you didn't conduct  
❌ Encourage academic dishonesty  

---

## ✨ Features

### 1. AI Pattern Detection (`ai_detector.py`)

Automatically identifies:
- Repetitive sentence structures
- Overused transition words (Moreover, Furthermore, Additionally)
- Abstract placeholder language ("various aspects," "multiple factors")
- Low vocabulary diversity
- Mechanical paragraph patterns
- Excessive passive voice

### 2. Comprehensive Rewriting Guidance

- **Strategy-based**: Apply targeted fixes for specific AI patterns
- **Discipline-specific**: Tailored guidance for sociology, anthropology, political science, education, psychology
- **Example-rich**: 8+ complete before/after transformations
- **Principle-driven**: Learn underlying patterns, not just mechanical rules

### 3. Text Quality Analysis (`text_analyzer.py`)

Provides metrics:
- Sentence length distribution
- Vocabulary richness (Type-Token Ratio)
- Academic word usage
- Transition word density
- Passive voice percentage
- Readability scores

---

## ⚖️ Academic Integrity Statement

### Purpose

This skill helps you improve the **quality and naturalness** of your **own original ideas** expressed through AI-assisted writing tools.

### Ethical Use

#### ✅ Appropriate Uses
- Revising AI-drafted text based on **your own research and ideas**
- Improving writing quality for non-native English speakers
- Learning better academic writing patterns
- Making your genuine scholarly voice clearer

#### ❌ Inappropriate Uses
- Using AI to generate ideas you don't understand
- Submitting work that doesn't represent your intellectual contribution
- Disguising plagiarism or fabricated research
- Evading detection for dishonest reasons

### Principle

**The goal is authentic scholarly communication, not deception.**

If you used AI to:
- Generate text expressing *your own ideas from your own research* → This skill can help improve that text
- Generate ideas, arguments, or "research" you didn't actually conduct → Do not use this skill; that's academic misconduct

---

## 🚀 Installation

### Prerequisites

- Python 3.7 or higher
- Cursor IDE (for skill integration)

### Option 1: Install as Cursor Skill (Recommended)

1. Clone this repository:
```bash
git clone https://github.com/yourusername/humanize-academic-writing.git
```

2. Copy to your Cursor skills directory:

**For personal use (all your projects):**
```bash
# macOS/Linux
cp -r humanize-academic-writing ~/.cursor/skills/

# Windows
xcopy humanize-academic-writing %USERPROFILE%\.cursor\skills\ /E /I
```

**For project-specific use (share with collaborators):**
```bash
cp -r humanize-academic-writing your-project/.cursor/skills/
```

3. Restart Cursor. The skill will be automatically available.

### Option 2: Standalone Scripts

If you just want to use the analysis scripts without Cursor:

```bash
cd humanize-academic-writing/scripts
python ai_detector.py your_text.txt
python text_analyzer.py your_text.txt
```

No external dependencies required—uses Python standard library only.

---

## ⚡ Quick Start

### In Cursor IDE

1. Open your AI-generated academic text
2. Select a paragraph or section
3. Ask Cursor: *"Can you help humanize this academic writing?"*
4. The AI will automatically apply this skill

### Using Scripts Directly

**Analyze AI patterns:**
```bash
python scripts/ai_detector.py draft.txt --detailed
```

**Compare original vs. revised:**
```bash
python scripts/text_analyzer.py original.txt revised.txt --compare
```

---

## 📖 Usage Guide

### Step 1: Identify AI Patterns

Run the detector on your text:

```bash
python scripts/ai_detector.py input.txt --detailed
```

You'll get a report like:

```
Overall AI Probability: High (0.68)

1. Sentence Uniformity: 🟡 MODERATE CONCERN
   Avg sentence length: 17.2 words, Std dev: 3.1
   → Fix: Mix short (5-10), medium (15-20), and long (25-35) word sentences

2. Mechanical Transitions: 🔴 HIGH CONCERN
   8 sentences (32.0%) start with mechanical transitions
   → Found: moreover (3x), furthermore (2x), additionally (3x)
```

### Step 2: Apply Rewriting Strategies

Based on detected issues, apply fixes from `SKILL.md`:

- **High sentence uniformity?** → Vary sentence lengths
- **Mechanical transitions?** → Remove "Moreover/Furthermore"
- **Abstract language?** → Replace with specific concepts

### Step 3: Revise with Rationale

For each paragraph, provide:

**Original:**
> Moreover, social media has various effects on society. Additionally, multiple factors are involved...

**Revised:**
> Social media platforms reshape political discourse through algorithmic content curation and network effects—mechanisms that amplify both democratization and polarization (Benkler et al. 2018).

**Rationale:**
Removed mechanical transitions ("Moreover," "Additionally"); replaced abstractions ("various effects," "multiple factors") with specific mechanisms; added concrete citation; varied sentence structure.

### Step 4: Verify Improvements

```bash
python scripts/text_analyzer.py revised.txt
```

Check that:
- Sentence length variance increased
- Vocabulary diversity improved
- Transition word density decreased

---

## 📚 Documentation

Comprehensive guides included:

### Core Files

- **[SKILL.md](SKILL.md)**: Main skill file with workflow and strategies (used by Cursor AI)
- **[docs/rewriting-principles.md](docs/rewriting-principles.md)**: Detailed techniques with examples
- **[docs/examples.md](docs/examples.md)**: 8+ complete before/after transformations
- **[docs/social-science-patterns.md](docs/social-science-patterns.md)**: Discipline-specific conventions

### Scripts

- **[scripts/ai_detector.py](scripts/ai_detector.py)**: Detect AI writing patterns
- **[scripts/text_analyzer.py](scripts/text_analyzer.py)**: Analyze text quality metrics
- **[scripts/requirements.txt](scripts/requirements.txt)**: Dependencies (currently: none!)

---

## 🔄 Example Transformations

### Example 1: Introduction

**Before (AI-generated):**
> Social media has become an important aspect of modern communication. Moreover, it has various effects on society. Additionally, researchers have studied this phenomenon extensively...

**After (Humanized):**
> Social media platforms have fundamentally reshaped how individuals communicate, mobilize, and access information. While scholars extensively document these transformations (boyd 2014; van Dijck 2013), debates persist about their democratic implications—particularly regarding echo chambers and polarization (Sunstein 2017).

**What Changed:**
- ❌ Removed: Mechanical transitions (Moreover, Additionally)
- ❌ Removed: Abstract language ("various effects")
- ✅ Added: Specific concepts (echo chambers, polarization)
- ✅ Added: Concrete citations
- ✅ Added: Varied sentence rhythm

See [docs/examples.md](docs/examples.md) for 7 more complete examples covering:
- Literature reviews
- Methods sections
- Findings
- Discussion
- Abstracts
- Citation-heavy paragraphs

---

## 🌍 For Non-Native English Speakers

This skill specifically addresses challenges non-native speakers face:

### Common AI Crutches We Fix

1. **Over-reliance on formal transitions** (Moreover, Furthermore)
2. **Abstract placeholder phrases** ("in terms of," "various aspects")
3. **Mechanical sentence patterns** (all Subject-Verb-Object)
4. **Unnatural formality** (overly stiff academic language)

### Your Strengths We Preserve

- ✅ Clear logical structure
- ✅ Formal academic register
- ✅ Precise use of technical terms
- ✅ Careful grammar

### What We Help You Improve

- Sentence rhythm variation
- Natural transitions and flow
- Concrete over abstract language
- Appropriate scholarly hedging
- Field-specific conventions

See [docs/social-science-patterns.md](docs/social-science-patterns.md) for detailed guidance.

---

## 🤝 Contributing

Contributions welcome! Areas where help is particularly needed:

- Additional discipline-specific examples (economics, geography, communication studies)
- More non-English language perspectives
- Enhanced detection algorithms
- Visualization tools for text metrics

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-discipline-guide`)
3. Commit your changes (`git commit -m 'Add economics writing patterns'`)
4. Push to the branch (`git push origin feature/new-discipline-guide`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and submission process.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### What This Means

✅ Free to use, modify, and distribute  
✅ Can be used commercially  
✅ Can be used in closed-source projects  
❗ Must include copyright notice  
❗ No warranty provided  

---

## 📖 Citation

If you use this skill in your research or find it helpful, please consider citing:

```bibtex
@software{humanize_academic_writing,
  author = {[Your Name]},
  title = {Humanize Academic Writing: A Cursor Skill for Social Scientists},
  year = {2026},
  url = {https://github.com/yourusername/humanize-academic-writing}
}
```

---

## ❓ FAQ

### Q: Will this help me avoid AI detectors?

**A:** The primary goal is improving writing quality and authenticity. As a side effect, natural writing is less likely to trigger AI detection, but that's not the main purpose.

### Q: Can I use this for my dissertation/thesis?

**A:** Yes, if you're using AI to draft text expressing *your own original research and ideas*. Many scholars now use AI as a writing assistant. The key is that the intellectual contribution must be yours.

### Q: What if I'm not in social sciences?

**A:** The core principles (varying sentence rhythm, removing mechanical transitions, adding specificity) apply across fields. Discipline-specific guidance currently focuses on social sciences, but contributions for other fields are welcome.

### Q: Do the scripts require internet connection?

**A:** No. All analysis runs locally using Python's standard library. No API calls, no data sent anywhere.

### Q: Can I use this for languages other than English?

**A:** Currently optimized for English academic writing. The principles may transfer to other languages, but detection patterns and examples are English-specific.

---

## 🙏 Acknowledgments

- Inspired by the challenges non-native English speakers face in academic publishing
- Informed by writing center pedagogy and composition studies
- Built on principles from style guides like *They Say / I Say* and *The Craft of Research*

---

## 📧 Contact

Questions? Suggestions? Open an issue on GitHub or reach out:

- GitHub Issues: [github.com/yourusername/humanize-academic-writing/issues](https://github.com/yourusername/humanize-academic-writing/issues)
- Email: your.email@example.com

---

## ⭐ Star This Repository

If you find this skill helpful, please star this repository! It helps others discover the tool.

---

**Remember:** Use AI tools responsibly. They should help you communicate your ideas more clearly, not replace your intellectual contribution.
