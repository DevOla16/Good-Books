# Stage 6: Building Products and Deploying LLMs

Stage 6 is where you turn models into working products. You'll build applications around LLMs, test them properly, and deploy them. This stage never really ends, because the tools change quickly, so focus on principles and keep projects small and shippable.

## Core Rules for This Stage

Build something every week. Reading about RAG or agents without building them teaches very little.

Write evals before you tune. Make a small test set of 20-50 real examples with expected outcomes, and re-run it after every change. Without it you're guessing.

Start simple. Try a plain prompt first, then add retrieval, then tools, then agents. Most problems don't need an agent.

Log everything: prompts, responses, latency and cost. You can't debug what you can't see.

Read the provider docs, not just tutorials. Libraries and model names change fast, but the official docs stay current.

## Chip Huyen, AI Engineering (Main Book, check in Books folder)

It covers the whole discipline: foundation models, prompting, RAG, agents, fine-tuning, evaluation, inference optimization and production architecture.

Read it in order once, and then keep it as a reference. After each chapter, apply it to a project.

Her earlier book, *Designing Machine Learning Systems*, is worth reading for data pipelines, monitoring and deployment.

## Official API Docs (Your Main Reference)

- **Anthropic:** https://docs.claude.com
  - Work through the quickstart, then the sections on prompt engineering, tool use, streaming, batch processing and prompt caching.
  - The prompt engineering guide is at https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview

- **OpenAI:** https://platform.openai.com/docs
  - Build the same small app against both providers so you learn what's portable and what isn't.

Learn structured outputs, system prompts, function/tool calling, token limits and pricing. Check current limits and prices in the docs, because they change.

Keep API keys in environment variables, never in your code or your repo.

## Prompt Engineering

Use the Anthropic guide above. The habits that matter are being clear and specific, giving examples, asking for a defined output format, and breaking hard tasks into steps.

Keep your prompts in files under version control, and test changes against your eval set.

## RAG (Retrieval-Augmented Generation)

Learn the pipeline: chunk documents, create embeddings, store them in a vector index, retrieve the top results for a query, and pass them to the model with the question.

Start with a simple setup (for example Chroma, FAISS or Postgres with pgvector) before looking at managed vector databases. pgvector may suit you if you already use Postgres.

Hugging Face's course and *Hands-On Large Language Models* cover embeddings and semantic search well.

Measure retrieval separately from generation. Many "bad answers" are really bad retrieval. Look into hybrid search (keyword plus vector) and reranking once the basics work.

## Agents and Tool Use

Understand the loop first: the model decides on an action, calls a tool, sees the result, and repeats until done. Build one from scratch with plain Python and the API before using a framework.

Study the Model Context Protocol (MCP) docs for connecting models to tools and data.

Frameworks (LangChain, LlamaIndex, and others) can help, but learn what they do underneath. Check their current docs, since they change often.

Add guardrails: limit steps, validate tool inputs, handle errors, and require confirmation for risky actions.

## Evaluation and Observability

Build a test set from real examples, and score outputs with exact checks where possible, and with an LLM-as-judge only for subjective criteria (and spot-check the judge yourself).

Track regressions, and compare prompts, models and settings on the same set.

Use a tracing tool such as Langfuse or LangSmith, or even simple structured logs, to review failures.

## Fine-Tuning (When It Makes Sense)

Try prompting and RAG first. Fine-tune only when you need a consistent style, format or a small cheap model for a narrow task.

Use LoRA/QLoRA with Hugging Face PEFT and TRL on Colab or Kaggle, as in Stage 5. Compare against the base model on your eval set.

## Deployment and Engineering Skills

- **FastAPI** for serving an API (fastapi.tiangolo.com has an excellent tutorial)
- **Docker** to package it
- Learn async code, streaming responses, caching, rate-limit handling, retries and timeouts
- Add a simple frontend with Streamlit or Gradio for demos, or use the HTML and CSS you're learning for a proper page
- Deploy somewhere free or cheap, and learn basic CI with GitHub Actions

Pay attention to cost and latency: choose the smallest model that passes your evals.

Security basics: prompt injection, never trusting model output as code or commands, and keeping user data private.

## Suggested Projects, in Order

1. A command-line chatbot using a provider API, with streaming and conversation history.
2. A document Q&A app with RAG over your own PDFs, with an eval set of 30 questions.
3. A tool-using agent, for example one that queries a database or a spreadsheet and answers questions about it. If you have your own finance data, that makes a good test case.
4. A fine-tuned small model for a narrow task, compared against a prompted larger model on cost and quality.
5. A deployed capstone: a full app with a FastAPI backend, a simple UI, logging, evals and a README with architecture notes and lessons learned.

## A Simple Weekly Schedule

- **Mon-Tue:** Read one chapter of Chip Huyen or the matching docs section.
- **Wed-Fri:** Build the week's project piece.
- **Sat:** Write or expand your evals, and fix the worst failures.
- **Sun:** Write up what you learned, clean the repo and deploy or demo it.

## Keeping Up

- Re-check the official docs and release notes of the providers you use every month.
- Read a few papers a month on the topics you're building with, and always find the code.
- Share your work: a clean GitHub profile with documented projects and a few write-ups matters more than certificates.