# Chapter 2: Tokens and Embeddings

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter02/Chapter%202%20-%20Tokens%20and%20Token%20Embeddings.ipynb)

**Experiment:** Compare how many tokens a word takes versus plain English.

Each of us runs it on a different candidate language or field.

## Before you run

_We haven't run any of these fixes yet._

The install cell as written fails on Python 3.12 or newer. Use this instead. The versions resolve together in a dry run for Python 3.12.

```
!pip install --upgrade transformers==4.41.2 sentence-transformers==3.0.1 gensim==4.3.3 scikit-learn==1.5.0 accelerate==0.31.0 peft==0.11.1 scipy==1.12.0 numpy==1.26.4
```

Bugs reported in this notebook ([pull request #110](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/110)): `deberta-base` is used where `deberta-v3-xsmall` is meant, and `songs_df.iloc` where `songs_df.loc` is meant.

## What we did

## What we found

## What surprised us
