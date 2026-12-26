# Chapter 6: Prompt Engineering

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter06/Chapter%206%20-%20Prompt%20Engineering.ipynb)

**Experiment:** Zero-shot versus few-shot on the chapter 4 set.

**Done by:**  
**Reviewed by:**

Use the same dataset and split as chapter 4.

## Before you run

_We haven't run any of these fixes yet._

The notebook builds llama-cpp-python from source, which [pull request #104](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/104) reports failing on Colab. Use 0.2.77: the 0.2.78 it suggests has no prebuilt package for Python 3.12. Install the prebuilt package instead:

```
!pip install llama-cpp-python==0.2.77 --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cu124
```

This chapter's install line mostly doesn't hold versions fixed, and Colab's 2026.07 runtime comes with transformers 5.x, much newer than the book's 4.41.2. If old code breaks, pin the library named in the error to its version in the book's [requirements.txt](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/requirements.txt).

## What we did

## What we found

## What surprised us
