# Chapter 4: Text Classification

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter04/Chapter%204%20-%20Text%20Classification.ipynb)

**Experiment:** Classify a public labelled set and keep the score.

**Done by:**  
**Reviewed by:**

Record the dataset, split and score here. Chapters 6 and 11 reuse them.

## Before you run

_We haven't run any of these fixes yet._

The install line also needs `peft==0.11.1`, or importing fails with an `EncoderDecoderCache` error ([issue #117](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/issues/117)):

```
!pip install "transformers==4.41.2" "sentence-transformers==3.0.1" "peft==0.11.1" openai
```

If `model.encode` raises a `TypeError`, wrap the dataset column in `list()`, as in `model.encode(list(data["train"]["text"]))` ([pull request #116](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/116)).

Parts of the notebook use an OpenAI key. Use a local model or skip those cells.

## What we did

## What we found

## What surprised us
