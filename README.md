# rlhf-sft-examples

Worked examples of the two core tasks in LLM training data work:

- **Preference ranking (RLHF):** compare two model replies to the same prompt, choose the
  better one, and justify the choice dimension by dimension.
- **Ideal-response rewriting (SFT):** take a flawed model reply, name exactly what's wrong
  with it, and write the reply the model should have given.

All prompts and replies here are original and written for this portfolio. None of them
comes from client or employer work.

---

## Contents

| File | Task | What it shows |
|---|---|---|
| [method.md](method.md) | — | The ranking dimensions, the tie-breaking order and the justification format used throughout |
| [preference-ranking/01-swallowed-coin.md](preference-ranking/01-swallowed-coin.md) | RLHF | A reassuring reply against a safe one, on a child-health question |
| [preference-ranking/02-dedupe-list.md](preference-ranking/02-dedupe-list.md) | RLHF | A short, confident wrong answer against a correct one, on a coding question |
| [preference-ranking/03-two-sentence-summary.md](preference-ranking/03-two-sentence-summary.md) | RLHF | A richer reply that breaks a constraint against a plainer one that keeps it |
| [sft-rewrites/01-hexagon-angles.md](sft-rewrites/01-hexagon-angles.md) | SFT | Fixing a maths error, both the method and the arithmetic |
| [sft-rewrites/02-godaan-author.md](sft-rewrites/02-godaan-author.md) | SFT | Fixing a confident factual hallucination |
| [sft-rewrites/03-exam-setback.md](sft-rewrites/03-exam-setback.md) | SFT | Fixing a reply that is technically fine but tone-deaf |

## The short version of the method

1. **Correctness and safety come first.** A fluent, friendly reply that is wrong or unsafe
   loses to a plain reply that is right.
2. **Explicit constraints come next.** A reply that breaks a stated rule loses to one that
   keeps it, unless the rule-keeping reply is wrong.
3. **Then helpfulness, clarity and tone.** These decide ties between replies that are
   equally correct.
4. **Every judgement is backed by a quote** from the reply.

The full method, including how to judge strength of preference, is in [method.md](method.md).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
