# Stage 4: Neural Networks in PyTorch

Stage 4 is where you learn how neural networks work and how to train them in PyTorch. The goal is to understand backpropagation well enough to build a small network yourself, then use PyTorch for real work.

## Core Rules for This Stage

Build before you use. Write a tiny autograd engine and a small network by hand before relying on PyTorch. After that, PyTorch stops being magic.

Code along with every video. Pause, type it yourself, and run it. Then change something (layer size, learning rate, data) and predict what happens before you run it.

Learn to debug training. Before a long run, overfit a tiny batch (10-20 examples) to near-zero loss. If you can't, there's a bug. Watch the loss curves, check tensor shapes, and change one thing at a time.

Keep a training log in each project: what you changed, the loss, and what you learned.

## 3Blue1Brown Neural Networks Series (Start Here)

Link: https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi

It has four short videos and no code.

Watch it once for intuition before touching any code. Rewatch the backpropagation videos after you finish Karpathy's first lecture.

## Michael Nielsen, Neural Networks and Deep Learning (Free Online, check Books folder)

Read chapters 1 and 2 (digit recognition and how backpropagation works) while coding the network yourself in NumPy.

Do the exercises. The chapter on how backpropagation works is dense, so read it slowly with a pen and paper.

Chapters 3 and 4 (improving training, and why deep networks are hard to train) are worth reading after the Karpathy videos.

## Karpathy, Neural Networks: Zero to Hero (The Core of This Stage)

Playlist: https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ

Expect about 19 hours of video, but plan for 5-10 times that, because you'll pause and code. That's normal.

**Order:**
1. micrograd (backprop from scratch)
2. makemore series (bigram, MLP, activations and batch norm, manual backprop, a WaveNet-style model)
3. "Let's build GPT"
4. the tokenizer video

Start from a blank notebook for each lecture and don't copy his notebooks. Use his repo only to check yourself afterwards: https://github.com/karpathy/nn-zero-to-hero

Do the exercises in the video descriptions.

The batch norm and manual backprop videos are the hardest. If you get stuck, move on and return later, since the GPT lecture still works without full mastery of them.

## PyTorch Tutorials (pytorch.org/tutorials)

Do "Learn the Basics" first: tensors, datasets and dataloaders, building a model, autograd, the optimization loop, and saving models.

Then reimplement your makemore or digit classifier in PyTorch using `nn.Module`, so you see what the framework does for you.

Learn tensor shapes thoroughly (.shape, view, reshape, broadcasting). Most bugs come from shape mismatches.

Read the docs for any function you use for the first time.

## fast.ai Practical Deep Learning for Coders

Link: https://course.fast.ai

It's top-down: you train working models in the first lesson and learn the theory after.

Use it for the practical side: image classification, data cleaning, fine-tuning pretrained models, and deploying a model. It complements Karpathy's bottom-up approach well.

Do the exercises, and put at least one model into a small web demo. Part 2 goes deeper, down to Stable Diffusion, so save it for later.

## Dive into Deep Learning (d2l.ai, Free)

Use it as a reference with runnable code. Read the chapters on MLPs, optimization, CNNs, and attention and transformers as they come up.

It has PyTorch code for every chapter, and you can run it in Colab.

## Stanford CS231N and CS224N (Optional, Later in the Stage)

CS231N covers CNNs and computer vision, and CS224N covers NLP with deep learning. Both are free on YouTube.

Watch selected lectures, such as CNNs, optimization, and attention, rather than the full courses, unless you want the depth.

Do the assignments if you have time, since they are excellent.

## Compute: Using Your Laptop

Your GTX 1650 with 4 GB VRAM handles small models (MNIST, makemore, small CNNs) fine. First check PyTorch sees it with `torch.cuda.is_available()`.

For anything larger, such as fine-tuning pretrained models or training GPT from Karpathy's lecture at a bigger size, use free Google Colab or Kaggle notebooks. Don't fight your VRAM limit.

Always move both the model and the data to the same device, and watch for out-of-memory errors. If you hit one, lower the batch size.

## Skills to Master in This Stage

### Backpropagation and the Chain Rule
- Understanding what a computation graph is.

### Loss Functions and Optimizers
- SGD, Adam
- Learning rates and schedules

### Initialization and Regularization
- Initialization
- Normalization (batch norm, layer norm)
- Regularization and dropout

### Architecture
- CNNs
- Sequence models up to attention and transformers

### Training and Diagnostics
- The training loop
- Train and validation curves
- Overfitting
- Checkpointing

### Transfer Learning
- Fine-tuning a pretrained model.

## Suggested Projects

- Micrograd and makemore, rebuilt from scratch in your own repo.
- An MNIST or Fashion-MNIST classifier in PyTorch, with a plot of the training curves.
- An image classifier fine-tuned from a pretrained model on your own dataset, with a small demo app.
- A character-level GPT trained on a text file you pick, after "Let's build GPT."

Write a README for each project covering the problem, the architecture, the results, and what went wrong along the way.

## A Simple Weekly Schedule

- **Mon-Thu:** 1-2 hours on a Karpathy lecture, coding along in small chunks.
- **Friday:** PyTorch tutorial or d2l reading, reimplementing what you built in the lecture.
- **Saturday:** fast.ai lesson or a project session.
- **Sunday:** Review your notes, redo one derivation (for example, backprop through a small layer) on paper, and commit your work.