# Chapter 12: Fine-Tuning Generation Models

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter12/Chapter%2012%20-%20Fine-tuning%20Generation%20Models.ipynb)

**Experiment:** LoRA fine-tune a small model, before versus after.

**Done by:**  
**Reviewed by:**

Afterwards, each of us can explain what LoRA changes.

## Before you run

_We haven't run any of these fixes yet._

The install line's `bitsandbytes==0.43.1` only has GPU libraries up to CUDA 12.4, and Colab's 2026.07 runtime uses CUDA 12.8, so 4-bit loading should fail. Use this instead:

```
!pip install -q accelerate==0.31.0 peft==0.11.1 bitsandbytes==0.51.0 transformers==4.41.2 trl==0.9.4 sentencepiece==0.2.0 triton==3.1.0
```

A maintainer confirmed a typo on page 370 ([issue #82](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/issues/82)). [Pull request #114](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models/pull/114) changes `lora_alpha` from 32 to 128.

## What we did

## What we found

## What surprised us
