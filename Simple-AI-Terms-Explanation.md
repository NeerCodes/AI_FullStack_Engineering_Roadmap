# 16 Core AI Terms — Simple Notes

## Level 1: Basics

1. **LLM (Large Language Model)**
   * This is the AI that writes answers by predicting the next word. It works a lot like a phone keyboard suggestion, just at a massive scale.
   * Calculates probabilities for the next token step by step rather than copying pre-written sentences from a database.

2. **Token**
   * Small pieces of words that AI reads. A single token can be a whole word, part of a word, or punctuation.
   * In English, roughly 100 tokens equal about 75 words; other scripts can use more tokens per word.

3. **Prompt**
   * The order or question you give AI. The clearer the prompt, the better the answer.
   * Often includes role, task, constraints, and desired output format.

4. **Context Window**
   * How much AI can remember at one time—combining your prompt, past chat history, and attached files.
   * Once a conversation exceeds this limit, earlier details can be dropped or summarized.

---

## Level 2: Brain

5. **Hallucination**
   * When AI states something wrong with full confidence because it focuses on fluent continuation rather than checking truth.
   * Can invent citations, facts, APIs, or links when unsure.

6. **Temperature**
   * How creative the answer will be. Lower values give direct, predictable replies; higher values encourage newer ideas.
   * Near 0 is best for deterministic or structured outputs; higher values help with brainstorming.

7. **Training**
   * Learning general language and patterns from large amounts of data.
   * Builds broad coding, reasoning, and comprehension abilities, and is the most compute-heavy stage.

8. **Fine-Tuning**
   * Turning an already-trained AI into an expert for one specific job, such as using support or medical notes data.
   * Adapts tone, formatting, or domain behavior without training from scratch.

---

## Level 3: Memory

9. **Embedding**
   * Turning meaning into numbers so similar concepts sit close together.
   * Converts text into numerical vectors that capture semantic similarity.

10. **Vector Database**
    * A database where search happens by meaning rather than exact keywords.
    * Helps match queries like "refund policy" to sections titled "return and cancellation rules."

11. **RAG (Retrieval-Augmented Generation)**
    * Reading your documents before answering so the response stays grounded in them.
    * Pairs retrieval (often vector or hybrid search) with generation and source citations.

12. **Guardrails**
    * Rules that stop AI from giving wrong, unsafe, or leaking answers.
    * Can include input/output filters, schema checks, PII redaction, and prompt-injection defenses.

---

## Level 4: Action

13. **AI Agent**
    * AI that does not just talk—it also gets work done by using tools.
    * Runs a loop of planning, calling APIs/browsers/code, inspecting results, and retrying.

14. **MCP (Model Context Protocol)**
    * A common plug that connects AI to apps and data.
    * Standardizes tool and resource connections so you do not have to write custom glue code for every integration.

15. **LangChain**
    * A ready-made toolkit for building AI apps.
    * Provides building blocks for prompts, models, retrievers, tools, and provider integrations.

16. **LangGraph**
    * A full map of an agent's steps—which step comes first, where approval is needed, and where to retry.
    * Models workflows as stateful graphs with branching, loops, and human-in-the-loop checkpoints.

---

## Summary

Training and fine-tuning are studying, RAG is memory, guardrails are rules, and agents with MCP do the real work.

---

## Quick Interview Q&A

**Q1. What is the difference between RAG and fine-tuning?**
* RAG keeps the base model unchanged and retrieves external documents at query time so answers stay grounded and up to date. Fine-tuning updates model weights on domain-specific examples to change style, formatting, or specialized behavior.

**Q2. Why do LLMs still hallucinate even with a large context window?**
* Next-token prediction optimizes for plausible continuation rather than factual verification. If the relevant evidence is missing, buried, or ambiguous, the model can still guess confidently.

**Q3. When should you lower temperature vs. raise it?**
* Lower temperature (closer to 0) for extraction, SQL/JSON generation, classification, and factual QA. Higher temperature for brainstorming, copy variations, or open-ended ideation.

**Q4. How do embeddings and vector databases work together?**
* Embeddings convert text chunks into numeric vectors capturing meaning, and a vector database indexes those vectors for fast similarity search.

**Q5. What problem does MCP solve in AI agent systems?**
* Instead of writing custom integration code for every tool, database, or app, MCP provides a standard interface for exposing tools, context, and resources to models.

**Q6. Why use LangGraph instead of a simple linear chain for agents?**
* Real agents need cycles, retries, conditional branching, persisted state, and human-in-the-loop approvals—things a directed graph handles much more reliably than a straight pipeline.

**Q7. How does context window differ from RAG?**
* The context window is the model's temporary working memory during a single run, whereas RAG is an external retrieval system that fetches relevant chunks from large document collections before generation.

**Q8. What is the difference between keyword search (BM25) and vector search?**
* Keyword search matches exact words or stems (great for SKUs, error codes, and exact names), while vector search matches semantic meaning. Hybrid search combines both to get higher recall.

**Q9. What is prompt injection, and where do guardrails fit in?**
* Prompt injection happens when untrusted text (like a webpage, email, or PDF) tries to hijack the model's instructions. Guardrails help detect or isolate untrusted inputs, validate outputs, and block policy violations.

**Q10. When should you NOT use fine-tuning?**
* Avoid fine-tuning when the main problem is missing or changing facts (use RAG first), when prompt engineering or few-shot examples already work, or when you lack clean, representative labeled data.

**Q11. What is chunking in RAG, and why does chunk size matter?**
* Chunking splits long documents into smaller pieces before embedding. Too small and you lose context; too large and you dilute retrieval precision and waste context window tokens.

**Q12. How do you evaluate an LLM or RAG system in production?**
* Combine automated metrics (retrieval recall/precision, faithfulness/groundedness, JSON/schema pass rates, latency, token cost) with LLM-as-a-judge checks and human review on real failure cases.

