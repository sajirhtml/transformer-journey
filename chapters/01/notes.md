# Chapter 1: An Introduction to Large Language Models

[Open the book's notebook in Colab](https://colab.research.google.com/github/HandsOnLLM/Hands-On-Large-Language-Models/blob/main/chapter01/Chapter%201%20-%20Introduction%20to%20Language%20Models.ipynb)

**Experiment:** Prompt Phi-3 in our language or field and record where it fails.

Each of us runs it on a different candidate language or field.

Experiment notebooks: [sajirhtml](experiment-sajirhtml.ipynb)

## Before you run

Nothing to install. The book's notebook runs on Colab's preinstalled libraries, so leave the install cell commented out.

## What we did

**Bangla (sajirhtml).** Asked Phi-3-mini the same 8 requests in plain English and in Bangla, and graded each answer good, partly or wrong. One run, with `do_sample=False`, so the model always took its most likely next token.

## What we found

| | Good | Partly | Wrong |
|---|---|---|---|
| English | 6 | 2 | 0 |
| Bangla | 0 | 0 | 8 |

- **It knows answers that it can't give in Bangla.** In English it worked out that 7 pens cost 105 taka, and it named Pohela Boishakh. In Bangla it gave no number and no festival.
- **Loops.** 7 of the 8 Bangla answers repeated themselves until they hit the 600-token limit. None of the 7 had given an answer before the loop began, so a higher limit probably wouldn't help.
- **The same words, whatever the question.** Words starting with প্রতি, such as প্রতিটি (each) and forms of প্রতিষ্ঠান (institution), appear in 6 of the 8 answers.
- **Copying without answering.** 6 of the 8 reused words from the request. The summary picked up the library closing on Friday, but as a heading in a looping list instead of one sentence.
- **Invented words**, such as আর্কিটিভিশন and প্রতিষ্টি.

Likely reasons:

- Microsoft's [model card](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct) says the Phi models are trained primarily on English text.
- The tokenizer has no single token for 35 of Bangla's 50 letters (all 11 vowels and 24 of the 39 consonants), so it usually spells each one out as 3 bytes. Our Bangla requests took 7.1 tokens per word, against 1.3 in English. This also explains the `��` at the end of 4 answers: the limit hit partway through a letter.

Limits:

- One model, 8 requests and one run, so this says nothing about other small models.
- Always taking the most likely token makes loops more likely.
- We can't tell whether the model misread the Bangla or couldn't write it. Asking in Bangla for an English answer would help separate the two.

## What surprised us

We didn't expect Phi-3-mini to perform this poorly in Bangla.
