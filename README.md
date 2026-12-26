# Transformer journey

Two students learning how transformers work, in public. We work through *Hands-On Large Language Models* by Jay Alammar and Maarten Grootendorst, then each write a GPT from scratch, then adapt a small model to a language or field.

## Progress

| Stage | Done when | Status |
|---|---|---|
| Setup | This repo is online and chapter 1 runs | Done |
| Chapters 1–3 | All three done and a topic chosen | In progress |
| Chapters 4–12 | All done, one experiment each | Not started |
| [GPT from scratch](gpt/README.md) | Both GPTs match Hugging Face's GPT-2 | Not started |
| [Project](project/README.md) | Demo and write-up are live | Not started |

## Chapters

| Ch | Topic | Our experiment | Status |
|---|---|---|---|
| [1](chapters/01/notes.md) | Introduction to large language models | Prompt Phi-3 in our language or field and record where it fails | In progress |
| [2](chapters/02/notes.md) | Tokens and embeddings | Compare how many tokens a word takes versus plain English | Not started |
| [3](chapters/03/notes.md) | Inside large language models | Compare the model's top next-token guesses | Not started |
| [4](chapters/04/notes.md) | Text classification | Classify a public labelled set and keep the score | Not started |
| [5](chapters/05/notes.md) | Clustering and topic modeling | Cluster a few hundred documents | Not started |
| [6](chapters/06/notes.md) | Prompt engineering | Zero-shot versus few-shot on the chapter 4 set | Not started |
| [7](chapters/07/notes.md) | Advanced text generation | Chain two steps for one task and note what breaks | Not started |
| [8](chapters/08/notes.md) | Semantic search and RAG | Search a small collection and count hits on 30 questions | Not started |
| [9](chapters/09/notes.md) | Multimodal models | Ask a model about images from our field | Not started |
| [10](chapters/10/notes.md) | Text embedding models | Train embeddings and rerun the chapter 8 questions | Not started |
| [11](chapters/11/notes.md) | Fine-tuning for classification | Fine-tune a classifier on the chapter 4 set | Not started |
| [12](chapters/12/notes.md) | Fine-tuning generation models | LoRA fine-tune a small model, before versus after | Not started |

## Results

- **Chapter 1, Bangla:** given the same 8 requests, Phi-3-mini gave usable answers to all of them in English and to none in Bangla. [Notes](chapters/01/notes.md) and [notebook](chapters/01/experiment-sajirhtml.ipynb).

## How we work

- Both of us read every chapter and work through its code.
- Chapters 1–3: each of us runs the experiment on a different candidate language or field.
- From chapter 4: one of us does the experiment and opens a pull request, the other reviews it, and we swap each chapter.
- We use public datasets rather than labelling by hand.

## Running the notebooks

The book's notebooks live in its [official repository](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) (Apache-2.0 licence). We link to them instead of copying them.

In Google Colab:

1. Runtime → Change runtime type → **T4 GPU**, runtime version **2026.07** (Python 3.12). Some of the book's pinned versions don't install on Colab's newer default.
2. The install lines are commented out. Run them only if the chapter's notes say so or Python reports a missing module, then restart the session.
3. Save work to Drive, because free sessions disconnect.
4. Keep API tokens in Colab's Secrets panel, never typed into a notebook.

Even on 2026.07, Colab comes with transformers 5.x, much newer than the version the book was written with, so expect some errors. Fixes for particular chapters are at the top of their notes.
