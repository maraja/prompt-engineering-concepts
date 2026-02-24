# Prompt Engineering and Context Engineering -- Complete Outline

**79 concepts across 9 categories.**

---

## 01 -- Foundations (9)

1. [What Is a Prompt](01-foundations/what-is-a-prompt.md) -- The complete anatomy of an LLM prompt: system message, user input, assistant prefill, and how each segment influences generation.
2. [How LLMs Process Prompts](01-foundations/how-llms-process-prompts.md) -- What happens between submitting a prompt and receiving output, as it affects prompt design decisions.
3. [Tokenization for Prompt Engineers](01-foundations/tokenization-for-prompt-engineers.md) -- How tokenization choices affect prompt cost, behavior, and reliability across languages.
4. [Context Window Mechanics](01-foundations/context-window-mechanics.md) -- The fixed-capacity input buffer that constrains everything the model can reason about.
5. [Attention and Position Effects](01-foundations/attention-and-position-effects.md) -- How attention patterns, recency bias, and the "lost in the middle" phenomenon shape information placement.
6. [Temperature and Sampling](01-foundations/temperature-and-sampling.md) -- How sampling parameters interact with prompt design to control creativity and determinism.
7. [In-Context Learning](01-foundations/in-context-learning.md) -- The emergent ability of LLMs to learn tasks from examples in the prompt without weight updates.
8. [Prompt Engineering vs Context Engineering](01-foundations/prompt-engineering-vs-context-engineering.md) -- The distinction between crafting instructions and designing the information environment.
9. [Mental Models for Prompting](01-foundations/mental-models-for-prompting.md) -- Practical mental models for thinking about LLM behavior when designing prompts.

## 02 -- Core Prompting Techniques (10)

1. [Zero-Shot Prompting](02-core-prompting-techniques/zero-shot-prompting.md) -- Task performance from instructions alone, no examples.
2. [Few-Shot Prompting](02-core-prompting-techniques/few-shot-prompting.md) -- Providing input-output examples to teach the model a task format.
3. [Many-Shot Prompting](02-core-prompting-techniques/many-shot-prompting.md) -- Scaling to dozens or hundreds of examples in long-context models.
4. [Instruction Prompting](02-core-prompting-techniques/instruction-prompting.md) -- Writing clear, specific, actionable instructions that models follow reliably.
5. [Role and Persona Prompting](02-core-prompting-techniques/role-and-persona-prompting.md) -- Assigning identities and expertise to steer output toward domain-specific knowledge.
6. [Prompt Chaining](02-core-prompting-techniques/prompt-chaining.md) -- Breaking complex tasks into sequential prompts where each output feeds the next.
7. [Prompt Templates and Variables](02-core-prompting-techniques/prompt-templates-and-variables.md) -- Designing reusable prompt structures with variable slots for runtime injection.
8. [Delimiter and Markup Strategies](02-core-prompting-techniques/delimiter-and-markup-strategies.md) -- Using XML tags, markdown headers, and delimiters to structure prompts.
9. [Negative Prompting and Constraints](02-core-prompting-techniques/negative-prompting-and-constraints.md) -- The challenges of negation and effective constraint framing.
10. [Prefilling and Output Priming](02-core-prompting-techniques/prefilling-and-output-priming.md) -- Starting the assistant's response with specific tokens to constrain output.

## 03 -- Reasoning Elicitation (9)

1. [Chain-of-Thought Prompting](03-reasoning-elicitation/chain-of-thought-prompting.md) -- Eliciting step-by-step reasoning through instructions or worked examples.
2. [Zero-Shot Chain-of-Thought](03-reasoning-elicitation/zero-shot-chain-of-thought.md) -- Triggering reasoning without examples using reasoning instructions.
3. [Self-Consistency](03-reasoning-elicitation/self-consistency.md) -- Sampling multiple reasoning paths and selecting the answer by majority vote.
4. [Tree-of-Thought Prompting](03-reasoning-elicitation/tree-of-thought-prompting.md) -- Exploring branching reasoning paths with evaluation and backtracking.
5. [Step-Back Prompting](03-reasoning-elicitation/step-back-prompting.md) -- Identifying the underlying principle before solving the specific problem.
6. [Self-Ask and Decomposition](03-reasoning-elicitation/self-ask-and-decomposition.md) -- Breaking complex questions into sub-questions within a single prompt.
7. [Metacognitive Prompting](03-reasoning-elicitation/metacognitive-prompting.md) -- Prompting for confidence assessment, knowledge gap identification, and uncertainty.
8. [Structured Reasoning Formats](03-reasoning-elicitation/structured-reasoning-formats.md) -- Enforcing specific reasoning structures through prompt templates.
9. [Extended Thinking and Thinking Budgets](03-reasoning-elicitation/extended-thinking-and-thinking-budgets.md) -- API-level thinking features and allocating compute budgets for reasoning.

## 04 -- System Prompts & Instruction Design (8)

1. [System Prompt Anatomy](04-system-prompts-and-instruction-design/system-prompt-anatomy.md) -- The six components of an effective system prompt with ordering principles.
2. [Behavioral Constraints and Rules](04-system-prompts-and-instruction-design/behavioral-constraints-and-rules.md) -- Writing enforceable rules using positive framing, specificity, and conditional logic.
3. [Instruction Hierarchy Design](04-system-prompts-and-instruction-design/instruction-hierarchy-design.md) -- Designing priority levels that establish whose instructions win when they conflict.
4. [Multi-Turn Instruction Persistence](04-system-prompts-and-instruction-design/multi-turn-instruction-persistence.md) -- Ensuring instructions survive across many conversation turns.
5. [Dynamic System Prompts](04-system-prompts-and-instruction-design/dynamic-system-prompts.md) -- System prompts that adapt at runtime based on user state, context, or task phase.
6. [Meta-Prompting](04-system-prompts-and-instruction-design/meta-prompting.md) -- Using an LLM to generate, refine, or optimize prompts for another LLM call.
7. [Instruction Following and Compliance](04-system-prompts-and-instruction-design/instruction-following-and-compliance.md) -- Why models follow some instructions and ignore others.
8. [Prompt Versioning and Management](04-system-prompts-and-instruction-design/prompt-versioning-and-management.md) -- Treating prompts as code with version control, changelogs, and testing.

## 05 -- Structured Output & Format Control (8)

1. [JSON Mode and Schema Enforcement](05-structured-output-and-format-control/json-mode-and-schema-enforcement.md) -- Constraining LLM output to valid JSON conforming to a schema.
2. [XML and Tag-Based Output](05-structured-output-and-format-control/xml-and-tag-based-output.md) -- Using XML tags and custom delimiters for semi-structured output.
3. [Markdown and Rich Text Output](05-structured-output-and-format-control/markdown-and-rich-text-output.md) -- Controlling document structure in formatted text outputs.
4. [Output Length Control](05-structured-output-and-format-control/output-length-control.md) -- Techniques for controlling response verbosity and the brevity-completeness trade-off.
5. [Classification and Labeling Output](05-structured-output-and-format-control/classification-and-labeling-output.md) -- Designing prompts for reliable categorical outputs.
6. [Extraction and Parsing Prompts](05-structured-output-and-format-control/extraction-and-parsing-prompts.md) -- Extracting specific fields from unstructured text.
7. [Multi-Step Output Pipelines](05-structured-output-and-format-control/multi-step-output-pipelines.md) -- Designing outputs consumed by downstream processing.
8. [Constrained Decoding from Prompt Perspective](05-structured-output-and-format-control/constrained-decoding-from-prompt-perspective.md) -- Grammar filtering, regex constraints, and what you can guarantee.

## 06 -- Context Engineering Fundamentals (10)

1. [What Is Context Engineering](06-context-engineering-fundamentals/what-is-context-engineering.md) -- The discipline of designing what information enters the context window and how.
2. [Context Budget Allocation](06-context-engineering-fundamentals/context-budget-allocation.md) -- Dividing the context window into zones with token budgets.
3. [Information Priority and Ordering](06-context-engineering-fundamentals/information-priority-and-ordering.md) -- Leveraging primacy, recency, and lost-in-the-middle for maximum signal.
4. [Context Assembly Patterns](06-context-engineering-fundamentals/context-assembly-patterns.md) -- Architectural patterns for dynamically building context at runtime.
5. [Conversation History Management](06-context-engineering-fundamentals/conversation-history-management.md) -- Managing multi-turn history within context limits.
6. [Context Compression Techniques](06-context-engineering-fundamentals/context-compression-techniques.md) -- Summarization, truncation, structured extraction, and learned compression.
7. [Context Caching and Prefix Reuse](06-context-engineering-fundamentals/context-caching-and-prefix-reuse.md) -- Prefix caching APIs and stable prefix design for cost/latency reduction.
8. [Long-Context Design Patterns](06-context-engineering-fundamentals/long-context-design-patterns.md) -- Patterns for effectively using 100K-1M+ token context windows.
9. [State and Memory in Context](06-context-engineering-fundamentals/state-and-memory-in-context.md) -- Scratchpads, pinned facts, and working memory patterns.
10. [Multi-Modal Context Design](06-context-engineering-fundamentals/multi-modal-context-design.md) -- Images, audio, video, and documents alongside text.

## 07 -- Retrieval & Knowledge Integration (9)

1. [RAG Prompt Design](07-retrieval-and-knowledge-integration/rag-prompt-design.md) -- Designing the prompt template that wraps retrieved documents and user query.
2. [Chunking for Context Quality](07-retrieval-and-knowledge-integration/chunking-for-context-quality.md) -- How chunk size and strategy affect downstream generation quality.
3. [Retrieval Query Design](07-retrieval-and-knowledge-integration/retrieval-query-design.md) -- Crafting effective retrieval queries from user inputs.
4. [Reranking and Context Selection](07-retrieval-and-knowledge-integration/reranking-and-context-selection.md) -- Selecting which retrieved results to include in context.
5. [Grounding and Faithfulness](07-retrieval-and-knowledge-integration/grounding-and-faithfulness.md) -- Keeping the model faithful to provided context.
6. [Citation and Attribution Prompting](07-retrieval-and-knowledge-integration/citation-and-attribution-prompting.md) -- Producing verifiable citations with inline references.
7. [Hybrid Retrieval Context Patterns](07-retrieval-and-knowledge-integration/hybrid-retrieval-context-patterns.md) -- Combining dense, sparse, and structured search into unified context.
8. [Knowledge Conflicts and Resolution](07-retrieval-and-knowledge-integration/knowledge-conflicts-and-resolution.md) -- Handling contradictions between sources and model knowledge.
9. [Dynamic Context Augmentation](07-retrieval-and-knowledge-integration/dynamic-context-augmentation.md) -- Runtime decisions about fetching additional context.

## 08 -- Domain-Specific Prompting (8)

1. [Code Generation Prompting](08-domain-specific-prompting/code-generation-prompting.md) -- Language specification, environment context, and test-driven prompting.
2. [Code Review and Debugging Prompts](08-domain-specific-prompting/code-review-and-debugging-prompts.md) -- Bug identification, review feedback, and refactoring suggestions.
3. [Mathematical and Logical Prompting](08-domain-specific-prompting/mathematical-and-logical-prompting.md) -- LaTeX formatting, step verification, and symbolic computation limits.
4. [Creative Writing Prompting](08-domain-specific-prompting/creative-writing-prompting.md) -- Style control, voice consistency, and creative constraints.
5. [Data Analysis and Summarization](08-domain-specific-prompting/data-analysis-and-summarization.md) -- Document summary, trend identification, and comparative analysis.
6. [Conversational and Dialogue Design](08-domain-specific-prompting/conversational-and-dialogue-design.md) -- Persona consistency, topic management, and conversation flow.
7. [Translation and Multilingual Prompting](08-domain-specific-prompting/translation-and-multilingual-prompting.md) -- Language specification, cultural adaptation, and tokenization impacts.
8. [Classification and Extraction at Scale](08-domain-specific-prompting/classification-and-extraction-at-scale.md) -- Batch processing, consistency at scale, and drift detection.

## 09 -- Safety, Testing & Production (8)

1. [Prompt Injection Defense Techniques](09-safety-testing-and-production/prompt-injection-defense-techniques.md) -- Input sanitization, delimiter defense, and hierarchy reinforcement.
2. [Guardrails and Output Filtering](09-safety-testing-and-production/guardrails-and-output-filtering.md) -- Content filtering, format validation, and policy compliance.
3. [Prompt Testing and Evaluation](09-safety-testing-and-production/prompt-testing-and-evaluation.md) -- Eval dataset design, automated scoring, and regression testing.
4. [Prompt Optimization Techniques](09-safety-testing-and-production/prompt-optimization-techniques.md) -- Ablation, DSPy-style optimization, and hill-climbing strategies.
5. [A/B Testing and Prompt Experiments](09-safety-testing-and-production/a-b-testing-and-prompt-experiments.md) -- Controlled experiments comparing prompt variants.
6. [Cost and Latency Optimization](09-safety-testing-and-production/cost-and-latency-optimization.md) -- Shorter prompts, caching, model routing, and the Pareto frontier.
7. [Red-Teaming Prompts](09-safety-testing-and-production/red-teaming-prompts.md) -- Adversarial testing and systematic vulnerability discovery.
8. [Prompt Debugging and Failure Analysis](09-safety-testing-and-production/prompt-debugging-and-failure-analysis.md) -- Diagnosing bad output and common failure modes.
