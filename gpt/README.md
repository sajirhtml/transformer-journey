# GPT from scratch

Each of us writes a GPT alone, with its tests, in our own folder here (`gpt/<name>/`).

**Read:** "Attention Is All You Need", [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/), [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/).

**If stuck:** Karpathy's "Let's build GPT" video, or chapter 5 of [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) for loading GPT-2 weights. Consult it, don't copy it: its licence isn't a standard one.

| Step | It passes when | Done |
|---|---|---|
| Attention | it matches `torch.nn.functional.scaled_dot_product_attention` | |
| Multi-head and causal mask | changing a later token leaves earlier outputs unchanged | |
| Full GPT | the parameter count is 124,439,808, as in GPT-2 small | |
| Training loop | it memorises one batch, then generates text | |
| GPT-2 weights | logits match Hugging Face's within 0.001 | |

## Traps when loading GPT-2

- Some weights are stored transposed.
- It uses `nn.GELU(approximate="tanh")`.
- The output layer shares weights with the token embedding. The parameter count assumes this, with biases kept.
- Compare logits in `eval()` mode.

## Afterwards

- Write down how GPT-2 differs from the 2017 paper.
- Review each other's code and explain it back.
- Each of us can explain, without notes: attention and why it divides by √d, the causal mask, positional encodings, residuals and layer norm.
