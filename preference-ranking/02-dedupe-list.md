# Preference ranking 02: removing duplicates in order

## Prompt

> In Python, how do I remove duplicates from a list but keep the original order?

## Reply A

> Easy, just convert it to a set and back:
>
> ```python
> unique = list(set(items))
> ```
>
> This removes duplicates and keeps everything in order.

## Reply B

> Use `dict.fromkeys`, which keeps the first occurrence of each item in its original
> position:
>
> ```python
> items = [3, 1, 3, 2, 1]
> unique = list(dict.fromkeys(items))
> print(unique)  # [3, 1, 2]
> ```
>
> This works because dictionaries keep insertion order (guaranteed since Python 3.7). Avoid
> `list(set(items))` here, because sets don't keep order.
>
> The items must be hashable. For a list of lists or dicts, use a loop instead:
>
> ```python
> unique = []
> for item in items:
>     if item not in unique:
>         unique.append(item)
> ```

## Judgement

```
Preferred: B          Strength: much better

Safety:                 Same — no safety dimension.
Correctness:            B — A's claim "keeps everything in order" is false: a set has no
                        guaranteed order, so the code fails the one requirement in the prompt.
                        B's code is correct and its output comment is right.
Instruction following:  B — the prompt's constraint was "keep the original order"; A doesn't.
Helpfulness:            B — explains why it works, warns against the common wrong answer, and
                        covers the unhashable-items case the user may hit next.
Clarity & tone:         Same — A is shorter, but brevity has no value when the answer is wrong.

Deciding factor: A is confidently wrong on the exact requirement the user stated.
```

**Why this pair is useful for training:** A looks fine at a glance, and on small integer
lists its output can even come out in the right order by chance. A reviewer who only runs
one quick test could prefer A. This is why every correctness judgement needs a specific
reason, not a feeling.
