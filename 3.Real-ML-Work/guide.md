# Classical Machine Learning

Classical ML is where you learn the whole workflow: data, model, training, evaluation, and fixing what's wrong. Everything in Stages 4-6 builds on it, and none of it needs a GPU. Your laptop's CPU is plenty.

## Core Rules for This Stage

Build every algorithm twice. Once from scratch in NumPy (linear regression, logistic regression, k-means) and once with scikit-learn. The first teaches you how it works, and the second is what you'll use at work.

Always split your data into train, validation and test sets before you look at results. Most beginner mistakes come from skipping this.

Always build a baseline first. Predict the mean, or use a simple model, so you know if your fancy model is actually better.

Write a one-paragraph summary after each project: the problem, what you tried, the metric, and what you'd do next.

## Andrew Ng's Machine Learning Specialization (main course)

Link: https://www.deeplearning.ai/programs/machine-learning-specialization/

It has 3 courses, about 10 weeks at 5 hours a week.

Do the optional labs and the programming assignments. They are the real value. Auditing the videos alone teaches far less.

Course 1 (regression and classification) is the most important. Recreate its gradient descent lab from a blank notebook without looking.

Course 2 introduces neural networks, and Course 3 covers unsupervised learning, recommenders and reinforcement learning. Rush none of them, but don't get stuck on reinforcement learning, which matters less for AI engineering.

Keep a "formulas and intuition" notebook, one page per algorithm.

## Hands-On Machine Learning (Aurélien Géron, check book in Books Folder)

Use it as your second pass. After Ng's course, read the matching chapter and redo the project in the book.

Chapter 2 is an end-to-end project. Do it slowly, because it teaches the full pipeline: loading data, cleaning, feature engineering, pipelines, model selection and tuning.

Chapters 3 to 7 cover classification, training models, SVMs, trees, ensembles and dimensionality reduction. Do the exercises at the end of each chapter.

Skip the TensorFlow/Keras chapters. You'll learn deep learning in PyTorch in Stage 4.

## Introduction to Statistical Learning (Python edition)

Read it alongside the other two for the statistics behind the models. Focus on resampling (cross-validation, bootstrap), regularization, and the bias-variance tradeoff.

Do every Python lab. They use real datasets and show how to interpret results, not just run code.

## Stanford CS229 (optional, more math)

Watch it only if you want the deeper math. Use the DAIR.AI index to find the playlists: https://github.com/dair-ai/ML-YouTube-Courses

If you try it, watch a lecture, then read the lecture notes, then work the problem set. Without the problem sets, it's passive.

Skip it if you're short on time. You can come back after Stage 4.

## scikit-learn docs (scikit-learn.org/stable/user_guide.html)

Read the user guide pages for each model after you've used it. Check which hyperparameters matter and what the defaults are.

Learn Pipeline, ColumnTransformer, train_test_split, cross_val_score and GridSearchCV properly. They keep your code clean and prevent data leakage.

Use the examples gallery. Pick one example per week, run it, and change it.

## Kaggle (practice)

Take Kaggle Learn's free short courses: Intro to Machine Learning, Intermediate Machine Learning, and Pandas.

Start with the Titanic and House Prices competitions. Submit, then read the top public notebooks and note what they did that you didn't.

Don't chase leaderboard scores. Focus on understanding why a change helped or hurt.

## Skills to Master in This Stage

### Supervised learning
- Linear and logistic regression
- Decision trees
- Random forests
- Gradient boosting (XGBoost or LightGBM)

### Unsupervised learning
- K-means
- PCA and clustering

### Evaluation
- Accuracy
- Precision, recall, F1
- ROC-AUC
- RMSE
- Confusion matrices
- Cross-validation

### Model problems
- Overfitting
- Underfitting
- Data leakage
- Class imbalance

### Feature engineering and data cleaning
- Which is most of the real work.

## Suggested Projects

- Predict house prices (regression)
- Classify something from a tabular dataset, such as customer churn or loan default
- Cluster a dataset and explain what the clusters mean
- Tie it to something personal. For example, if you have transaction data from your own finance app, build a model that categorizes spending.

Put each project in its own GitHub repo with a README that states the problem, your approach, the results and what you learned.

## A Simple Weekly Schedule

- Mon-Thu: 1-1.5 hours of Ng's course, plus the lab.
- Friday: read the matching Géron or ISLP section and do the exercises.
- Saturday: Kaggle or project work.
- Sunday: review your notebook, rewrite one algorithm from scratch, and update your repo.