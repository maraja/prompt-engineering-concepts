# Prompt Engineering and Context Engineering

A comprehensive collection of **79 deep-dive concept files** covering the full landscape of prompt engineering and context engineering. Each concept is a standalone lesson with intuitive analogies, technical depth, common misconceptions, cross-references, and primary source citations.

This collection covers **the craft and science of designing LLM inputs** — from writing effective instructions to architecting what information enters the context window and how. It complements [LLM Concepts](../llm-concepts/) (how LLMs work internally), [AI Agent Concepts](../ai-agent-concepts/) (agent architectures and systems), and [Agentic Design Patterns](../agentic-design-patterns/) (practical agent architecture decisions).

## Structure

The collection is organized into **9 categories** that follow a natural learning progression:

| # | Category | Files | Focus |
|---|----------|-------|-------|
| 01 | [Foundations](01-foundations/) | 9 | What prompts are, how LLMs process them, mental models |
| 02 | [Core Prompting Techniques](02-core-prompting-techniques/) | 10 | The fundamental toolkit: zero-shot, few-shot, chaining |
| 03 | [Reasoning Elicitation](03-reasoning-elicitation/) | 9 | Chain-of-thought, tree of thought, self-consistency |
| 04 | [System Prompts & Instruction Design](04-system-prompts-and-instruction-design/) | 8 | Structuring persistent instructions and behavioral frames |
| 05 | [Structured Output & Format Control](05-structured-output-and-format-control/) | 8 | JSON mode, schemas, extraction, classification output |
| 06 | [Context Engineering Fundamentals](06-context-engineering-fundamentals/) | 10 | Designing the information environment for the LLM |
| 07 | [Retrieval & Knowledge Integration](07-retrieval-and-knowledge-integration/) | 9 | RAG prompt design, grounding, citation, faithfulness |
| 08 | [Domain-Specific Prompting](08-domain-specific-prompting/) | 8 | Code, math, creative writing, analysis, translation |
| 09 | [Safety, Testing & Production](09-safety-testing-and-production/) | 8 | Injection defense, evaluation, optimization, red-teaming |

## Quick Start

**Complete beginner?** Start here:
1. [What Is a Prompt?](01-foundations/what-is-a-prompt.md)
2. [How LLMs Process Prompts](01-foundations/how-llms-process-prompts.md)
3. [Mental Models for Prompting](01-foundations/mental-models-for-prompting.md)
4. [Instruction Prompting](02-core-prompting-techniques/instruction-prompting.md)
5. [Few-Shot Prompting](02-core-prompting-techniques/few-shot-prompting.md)

**Building a RAG application?** Focus on:
1. [Context Window Mechanics](01-foundations/context-window-mechanics.md)
2. [Prompt Engineering vs Context Engineering](01-foundations/prompt-engineering-vs-context-engineering.md)
3. [Context Budget Allocation](06-context-engineering-fundamentals/context-budget-allocation.md)
4. [RAG Prompt Design](07-retrieval-and-knowledge-integration/rag-prompt-design.md)
5. [Grounding and Faithfulness](07-retrieval-and-knowledge-integration/grounding-and-faithfulness.md)

**Writing a system prompt?** Read:
1. [System Prompt Anatomy](04-system-prompts-and-instruction-design/system-prompt-anatomy.md)
2. [Behavioral Constraints and Rules](04-system-prompts-and-instruction-design/behavioral-constraints-and-rules.md)
3. [Instruction Hierarchy Design](04-system-prompts-and-instruction-design/instruction-hierarchy-design.md)
4. [Delimiter and Markup Strategies](02-core-prompting-techniques/delimiter-and-markup-strategies.md)
5. [Prompt Testing and Evaluation](09-safety-testing-and-production/prompt-testing-and-evaluation.md)

**Want better reasoning?** Focus on:
1. [Chain-of-Thought Prompting](03-reasoning-elicitation/chain-of-thought-prompting.md)
2. [Zero-Shot Chain-of-Thought](03-reasoning-elicitation/zero-shot-chain-of-thought.md)
3. [Self-Consistency](03-reasoning-elicitation/self-consistency.md)
4. [Structured Reasoning Formats](03-reasoning-elicitation/structured-reasoning-formats.md)
5. [Extended Thinking and Thinking Budgets](03-reasoning-elicitation/extended-thinking-and-thinking-budgets.md)

**Hardening for production?** Read:
1. [Prompt Injection Defense Techniques](09-safety-testing-and-production/prompt-injection-defense-techniques.md)
2. [Guardrails and Output Filtering](09-safety-testing-and-production/guardrails-and-output-filtering.md)
3. [Prompt Testing and Evaluation](09-safety-testing-and-production/prompt-testing-and-evaluation.md)
4. [Red-Teaming Prompts](09-safety-testing-and-production/red-teaming-prompts.md)
5. [Cost and Latency Optimization](09-safety-testing-and-production/cost-and-latency-optimization.md)

## How to Use This Collection

Each concept file follows a consistent structure:

- **One-Line Summary** — The concept in one sentence
- **Prerequisites** — What you should read first
- **What Is [Concept]?** — Intuitive analogy + accessible explanation
- **How It Works** — Technical deep dive with subsections
- **Why It Matters** — Practical importance and real-world impact
- **Key Technical Details** — Specific numbers, benchmarks, implementation details
- **Common Misconceptions** — Myth-busting for deeper understanding
- **Connections** — Cross-references to related concepts
- **Further Reading** — Primary papers and authoritative sources

## File Format

All files use **kebab-case** naming (e.g., `chain-of-thought-prompting.md`) and target **100-200 lines** of content. Cross-references use backtick-wrapped filenames (e.g., `few-shot-prompting.md`).

## License

MIT License. See [LICENSE](LICENSE) for details.
