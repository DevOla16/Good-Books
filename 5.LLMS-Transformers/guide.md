# Stage 5: Transformers and LLMs

Stage 5 is where Stage 4 pays off. You'll learn how transformers and LLMs work internally, then how to adapt pretrained models. The goal is to understand attention, tokenization, pretraining and fine-tuning well enough to explain them and modify the code.

## Core Rules for This Stage

Build a small GPT yourself first. Then use Hugging Face. Libraries make sense once you know what's inside them.

Read the shapes. For every transformer component, write down the tensor shapes going in and out. Most confusion about attention disappears once you do.

Read papers with code open. For each paper, find an implementation and match the equations to lines of code.

Run small experiments. Change the number of heads, the context length, or the tokenizer, and see what happens to the loss.

## Karpathy: "Let's Build GPT" and the Tokenizer Video (Start Here)

Both are on his YouTube channel, listed at https://karpathy.ai/zero-to-hero.html. You may have done these at the end of Stage 4, so redo them if they felt fuzzy.

Code along from a blank notebook. Then retrain on a different text and compare the output.

Watch "Deep Dive into LLMs like ChatGPT" for the full picture: pretraining, post-training and how models behave. It's aimed at a broader audience, so it's lighter on code.

Look at his nanoGPT repo afterwards and read how a clean training script is organized.

## The Illustrated Transformer (Jay Alammar)

Search for "The Illustrated Transformer" on jalammar.github.io. It's a short, visual walkthrough of attention.

Read it before or alongside the paper. Then read "Attention Is All You Need" (arxiv.org/abs/1706.03762) with your GPT code beside you, and map each part of the paper to a part of your code.

## Hugging Face LLM Course (Main Course)

Link: https://huggingface.co/learn/llm-course/chapter1/1

It's free and runs in Colab. Each chapter is designed to take about a week at 6-8 hours.

The course covers the Transformers, Datasets, Tokenizers and Accelerate libraries, then fine-tuning, curating datasets and building reasoning models.

Do every notebook yourself, and then apply the same steps to a dataset of your own.

Learn the model hub, AutoTokenizer, AutoModelForCausalLM and the Trainer API. Inspect what a tokenizer does to a sentence, including special tokens.

Share one fine-tuned model or demo on the Hub when you finish.

## Sebastian Raschka, Build a Large Language Model (From Scratch, check Books folder for book and tests)

It's a book with a companion GitHub repo. It walks through tokenization, attention, a GPT model, pretraining, and fine-tuning for classification and instruction following.

Use it as your second pass after Karpathy. Type the code yourself, and do the exercises.

## Hands-On Large Language Models (Alammar and Grootendorst)

Use it for applied topics: embeddings, semantic search, text classification, prompt engineering and fine-tuning. Its heavy use of diagrams makes it good for building intuition.

Read the chapters that match what you're building, rather than front to back.

## Stanford Lectures (Optional, Deeper)

CS224N (NLP with Deep Learning) covers transformers and pretraining well. Watch the relevant lectures from the DAIR.AI index: https://github.com/dair-ai/ML-YouTube-Courses

CS336 (Language Modeling from Scratch) is the hardest option here: you build a language model's full stack. Save it for later, once you're comfortable with everything above.

Stanford's CME 295 on LLMs also appeared in my searches as a free YouTube course. I haven't checked the details, so look at it yourself before committing.

## Docs to Keep Open

- Hugging Face docs (huggingface.co/docs): Transformers, PEFT, TRL and Datasets.
- PyTorch docs for nn.MultiheadAttention, scaled_dot_product_attention and torch.compile once you want speed.

## Compute: What Works on Your Laptop

Your 4 GB GPU can run small models such as GPT-2-sized ones and fine-tune tiny models. You can also run quantized models locally for inference, though larger models won't fit.

For fine-tuning bigger models (even 1-3B parameters), use free Colab or Kaggle GPUs with LoRA/QLoRA. The PEFT library makes this practical.

Learn the memory basics: parameters, gradients, optimizer states and activations all use VRAM. That explains why batch size and sequence length matter.

## Skills to Master in This Stage

### Tokenization
- BPE
- Embeddings and positional information

### Architecture
- Self-attention
- Multi-head attention
- Causal masking
- Residual connections and layer norm

### Training and Objective
- The training objective of next-token prediction
- What pretraining data looks like

### Fine-Tuning
- Full fine-tuning
- LoRA/QLoRA
- Instruction tuning

### Decoding
- Greedy, temperature, top-k and top-p sampling

### Evaluation
- Perplexity
- Benchmarks
- Why evals are hard

### Advanced Concepts
- Basics of RLHF/preference tuning
- Reasoning models, at the conceptual level

## Suggested Projects

- A GPT trained from scratch on a small text dataset, with a README explaining your architecture choices.
- A fine-tuned small model (for example with LoRA) on a task you care about, compared against the base model with a simple eval.
- A tokenizer experiment: train a BPE tokenizer on your own text and compare it to GPT-2's.
- A short written explainer of attention in your own words, with a diagram. Teaching it is the best test of understanding.

## A Simple Weekly Schedule

- **Mon-Wed:** 1-2 hours on Karpathy or Raschka, coding along.
- **Thu:** Hugging Face course chapter and notebooks.
- **Fri:** Reading (paper, Alammar or the book) with the code open next to it.
- **Sat:** Project work or experiments in Colab.
- **Sun:** Review, write notes on what you learned, and commit your repo.