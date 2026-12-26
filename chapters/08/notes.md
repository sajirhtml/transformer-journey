# Chapter 8: Semantic Search and Retrieval-Augmented Generation

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter08/Chapter%208%20-%20Semantic%20Search.ipynb)

**Experiment:** Search a small collection and count hits on 30 questions.

**Done by:**  
**Reviewed by:**

Write down the 30 questions. Chapter 10 reruns them.

## Before you run

_We haven't run any of these fixes yet._

Parts of the notebook use a Cohere key. Use a local model or skip those cells.

The notebook asks for llama-cpp-python 0.2.78, which has no prebuilt package for Python 3.12, so pip would build it from source. Install the prebuilt package instead:

```
!pip install llama-cpp-python==0.2.77 --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cu124
```

If you do use Cohere, the `co.embed()` calls need a `model` argument, such as `model="embed-v4.0"` ([pull request #122](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/122)).

The first install line pins sentence-transformers but not transformers. If an import fails, add `transformers==4.41.2` and `peft==0.11.1` to it.

## What we did

## What we found

## What surprised us
