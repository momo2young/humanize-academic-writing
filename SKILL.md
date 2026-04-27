---
name: humanize-academic-writing
description: "Transform AI-generated academic text into natural, human-like scholarly writing for social sciences. Detects AI patterns (repetitive structures, abstract language, mechanical flow) and rewrites with authentic academic voice. Use when revising AI-drafted papers, improving writing naturalness, reducing AI detection markers, or when user mentions humanizing text, academic writing quality, or social science writing for non-native English speakers."
user-invocable: true
triggers:
  - humanize
  - humanize text
  - academic writing
  - rewrite academic
  - AI detection
  - social science writing
  - humanize my paper
  - make writing natural
  - reduce AI patterns
---

# Humanize Academic Writing for Social Sciences

> **Purpose**: Help researchers improve the quality and naturalness of their **own original ideas** expressed through AI-assisted writing tools. The goal is authentic scholarly communication, not deception.

## Core Workflow

### Step 1: Analyze the Text

Run the AI detection analyzer to identify problematic patterns:

```bash
python scripts/ai_detector.py input.txt
# Detailed per-paragraph breakdown:
python scripts/ai_detector.py input.txt --detailed
# JSON output for programmatic use:
python scripts/ai_detector.py input.txt --json > analysis.json
```

The analyzer scores and flags: repetitive sentence structures, overused AI transitions (Moreover, Furthermore, Additionally), abstract/vague language, mechanical paragraph flow, low vocabulary diversity, excessive passive voice, and consecutive sentence similarity.

### Step 2: Apply Targeted Rewriting Strategies

Apply fixes based on detected issues. Each strategy targets a specific AI pattern:

| Strategy | AI Pattern | Human Fix |
|----------|-----------|-----------|
| **Vary Sentence Rhythm** | Uniform 15–20 word sentences | Mix short (5–10), medium (15–20), and long (25–35) sentences |
| **Reduce Abstract Scaffolding** | Vague fillers ("various aspects", "in terms of", "multiple factors") | Replace with specific concepts, named theories, concrete examples |
| **Eliminate Mechanical Transitions** | Overusing Moreover/Furthermore/Additionally at sentence starts | Use content-driven connections, implicit logic, diverse bridges |
| **Add Scholarly Voice** | Generic formal tone without critical engagement | Include hedging ("may suggest", "appears to"), show intellectual grappling |
| **Ground in Specificity** | Generic statements without evidence | Name specific theories/scholars, cite actual studies with details |

For detailed examples and before/after demonstrations of each strategy, see [docs/rewriting-principles.md](docs/rewriting-principles.md).

### Step 3: Rewrite with Rationale and Verify

For each paragraph, produce:

1. **Original (AI-generated):** the input text
2. **Revised (Humanized):** the rewritten version
3. **Rationale:** 1–2 sentences explaining which AI patterns were fixed

Example rationale: *"Removed repetitive 'Moreover/Additionally' transitions and varied sentence rhythm (added one short sentence, one long); replaced 'various aspects' with specific concepts (trust, reciprocity, norms)."*

**Verification checklist** — confirm before delivering:
- [ ] Sentence lengths vary (short, medium, long mix)
- [ ] Mechanical transitions removed or reduced
- [ ] Abstract placeholders replaced with specific concepts
- [ ] At least one concrete example or named theory added
- [ ] Scholarly hedging included where appropriate
- [ ] Original meaning, arguments, and citations preserved
- [ ] Disciplinary language sounds natural for the field

Optionally run `python scripts/text_analyzer.py original.txt revised.txt --compare` to confirm metrics improved.

## Reference Files

- **[docs/rewriting-principles.md](docs/rewriting-principles.md)** — 10 detailed rewriting strategies with extended before/after examples
- **[docs/examples.md](docs/examples.md)** — Full paragraph-level rewrites for intro, methods, findings, and discussion sections
- **[docs/social-science-patterns.md](docs/social-science-patterns.md)** — Discipline-specific conventions and terminology for sociology, anthropology, political science, education, and psychology
