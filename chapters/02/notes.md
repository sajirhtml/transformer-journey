# Chapter 2: Tokens and Embeddings

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter02/Chapter%202%20-%20Tokens%20and%20Token%20Embeddings.ipynb)

**Experiment:** Compare how many tokens a word takes versus plain English.

Each of us runs it on a different candidate language or field.

Experiment notebooks: [sajirhtml](experiment-sajirhtml.ipynb)

## Before you run

Use two separate Colab sessions: one for the book's notebook, and a fresh one for our experiment.

**The book's notebook** (T4 GPU). Leave its install cell commented out and run this instead:

```
!pip install gensim
```

We tested the DeBERTa, GloVe and song cells on a laptop with transformers 5.18 and gensim 4.4.0, but not yet on Colab. If something breaks there, fall back to the book's versions and restart the session. The book's own line fails on Python 3.12 or newer, so use this one, which we haven't run:

```
!pip install --upgrade transformers==4.41.2 sentence-transformers==3.0.1 gensim==4.3.3 scikit-learn==1.5.0 accelerate==0.31.0 peft==0.11.1 scipy==1.12.0 numpy==1.26.4
```

About three cells in it:

- Change `microsoft/deberta-base` to `microsoft/deberta-v3-xsmall`, so the tokenizer matches the model. The original runs without an error, but feeds the model the wrong token ids.
- Leave the `songs_df.iloc` lines as they are. [Pull request #110](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/110) changes them to `songs_df.loc`, but that gave us a `KeyError`, because the song ids are stored with a space at the end (`'2172 '`). If `iloc[similar_songs]` ever complains about strings, use `iloc[similar_songs.astype(int)]`.
- The `bigcode/starcoder2-15b` cell says you need to request access. The tokenizer loaded for us without it.

**Our experiment** doesn't need a GPU or any installs. Don't run it after installing the book's old versions, because the newest tokenizers may not load.

## What we did

## What we found

## What surprised us
