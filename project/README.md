# Project

Adapt a small open model to a language or field, and show with numbers whether it improved.

## Topic

Not chosen yet. We pick it after chapter 3, where:

- one of us can judge the output,
- a public labelled classification set exists that we're allowed to share,
- and the model is visibly worse than usual.

## Who does what

| Owner | Work |
|---|---|
| | Data and evaluation: clean the data, write a dataset card, build a test set the model never trains on and a scoring script, measure the starting score first |
| | Training and demo: LoRA fine-tuning, a model card, a Gradio demo on Hugging Face ZeroGPU |
| Both | The write-up, including what didn't work |

## Before starting

- Check that the model's licence allows sharing a fine-tune.
- Use Colab's current runtime, not the one pinned for the book, and record library versions here.
