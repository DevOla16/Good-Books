# Math for Machine Learning

## Why Math Matters

Math is where people stall, so the goal here is to learn just enough, and to learn it by coding. You don't need a math degree to build AI systems. You need to be comfortable with vectors and matrices, derivatives and gradients, and basic probability and statistics.

## Core Rules for the Math

Code every concept in NumPy. If you learn dot products, matrix multiplication, or gradients, compute them in a notebook and check the shapes. This is what makes the math stick.

Don't try to finish math before starting ML. Do about 3-4 hours a week of math alongside Stage 3 and learn the next topic when ML needs it.

Intuition first, then formulas, then exercises. Watch the visual explanation, then read the formal version, then do problems.

Explain it back. After each topic, write a 3-5 sentence explanation in your own words in a notebook. If you can't, you didn't get it yet.

## 3Blue1Brown (Linear Algebra, Calculus, Neural Networks)

Watch each video twice. The first time just watch, and the second time pause and take notes.

Do the linear algebra series first, then calculus. Check the link between the two: a matrix is a transformation, and a gradient is a direction of steepest change.

After each video, reproduce the idea in NumPy. For example, after "matrix multiplication as composition," multiply two matrices and plot how they transform a grid of points.

Save the neural networks series (https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) for the start of Stage 4. It's short, and it makes much more sense once you know the math underneath.

## StatQuest (Josh Starmer)

Use it whenever a statistics or ML term confuses you. Search the term plus "StatQuest" and watch the single video.

Start with the Statistics Fundamentals playlist: mean and variance, distributions, p-values, and the bias/variance tradeoff.

Watch before you read the textbook chapter on the same topic, because his videos make the textbook easier.

## Mathematics for Machine Learning (mml-book.com, free)

Treat it as a reference book you return to, not something to read cover to cover(it is in my Books folder).

Part I covers the math foundations. Read in this order as needed:
- Chapter 2 (linear algebra)
- Chapter 5 (vector calculus)
- Chapter 6 (probability and distributions)
- Chapter 7 (continuous optimization, which is gradient descent)

Chapters 3 and 4 (analytic geometry and matrix decompositions) matter later, for things like PCA and embeddings.

Do the exercises at the end of each chapter you read. Skip proofs on the first pass.

## Introduction to Statistical Learning (statlearning.com, free, It is in my books folder)

It has a Python edition (ISLP). Read it during folder 3, with the Python labs, because it connects the math to real models: regression, classification, and trees.

Work through every lab by typing the code. The chapter on resampling (cross-validation and bootstrap) is especially important for AI engineering.

## What to Focus On, by Topic

### Linear Algebra
- Vectors
- Dot products
- Matrix multiplication
- Shapes
- Transpose
- Embeddings and neural network layers are just matrix math.

### Calculus
- Derivatives
- The chain rule
- Gradients
- Backpropagation is the chain rule applied repeatedly.

### Probability and Statistics
- Distributions
- Expectation
- Variance
- Conditional probability
- Bayes' rule
- Loss functions and LLM outputs are probability distributions.

### Optimization
- Gradient descent
- Learning rate
- This is how every model trains.

**Skip for now:** advanced proofs, measure theory, and anything not connected to code you're writing.

## A Simple Weekly Schedule

Two sessions of 1-1.5 hours: one video topic plus the NumPy version of it.

One session of 1 hour: read the matching book section and do exercises.

**Weekly check:** pick one concept, explain it in writing, and code a small example.