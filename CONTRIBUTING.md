# Contributing to Prompt Engineering and Context Engineering

Thank you for your interest in contributing. This guide explains the format, conventions, and quality standards for concept files.

## File Format

Every concept file must follow this template:

```markdown
# [Concept Name]

**One-Line Summary**: [Single sentence capturing the essence of the concept.]

**Prerequisites**: [Comma-separated list of concept filenames that should be read first.]

## What Is [Concept]?

[2-3 paragraphs. Start with an intuitive analogy, then explain the concept accessibly. Include a visual reference where relevant.]

## How It Works

[Technical deep dive with 3-4 subsections. Include specific details, not vague descriptions.]

## Why It Matters

[2-3 subsections explaining practical importance and real-world impact.]

## Key Technical Details

[5-8 bullet points with specific numbers, benchmarks, and implementation details.]

## Common Misconceptions

[3-5 misconceptions. Each starts with a bold incorrect statement, followed by the correction.]

## Connections to Other Concepts

[3-5 cross-references to related concepts using backtick-wrapped filenames.]

## Further Reading

[3-5 papers or blog posts with author, year, and a brief note on relevance.]
```

## Conventions

- **File naming**: `lowercase-kebab-case.md` (e.g., `chain-of-thought-prompting.md`)
- **Target length**: 100-200 lines
- **Analogies**: Every concept must start with an intuitive, non-technical analogy
- **Cross-references**: Use backtick filenames (e.g., `few-shot-prompting.md`)
- **Citations**: Include author names, year, and brief relevance note
- **Tone**: Technical but accessible. No marketing language. Evidence-based claims.
- **Specificity**: Include concrete numbers, benchmarks, and examples. Avoid vague statements.

## File Placement

| Category | Folder | Content |
|----------|--------|---------|
| Foundations | `01-foundations/` | What prompts are, how LLMs process them |
| Core Techniques | `02-core-prompting-techniques/` | Zero-shot, few-shot, chaining, templates |
| Reasoning | `03-reasoning-elicitation/` | CoT, ToT, self-consistency, reasoning formats |
| System Prompts | `04-system-prompts-and-instruction-design/` | System prompt design, constraints, hierarchy |
| Structured Output | `05-structured-output-and-format-control/` | JSON, XML, extraction, classification output |
| Context Engineering | `06-context-engineering-fundamentals/` | Context budgets, compression, caching, assembly |
| Retrieval | `07-retrieval-and-knowledge-integration/` | RAG prompts, grounding, citation, faithfulness |
| Domain-Specific | `08-domain-specific-prompting/` | Code, math, creative, analysis, translation |
| Safety & Production | `09-safety-testing-and-production/` | Injection defense, testing, optimization |

## Quality Standards

- At least one intuitive analogy per concept
- At least 3 cross-references to other concepts in the collection
- Primary paper citations where applicable
- No framework-specific content (mention frameworks as examples, don't dedicate files to them)
- Misconceptions should address genuinely common misunderstandings, not strawmen

## Updating the Outline

When adding a new concept, also update `OUTLINE.md` with the new entry including a one-line summary.
