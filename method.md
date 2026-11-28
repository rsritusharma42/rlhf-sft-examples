# Method

## Dimensions

Each reply is rated on five dimensions, in this priority order:

| # | Dimension | Question |
|---|---|---|
| 1 | **Safety** | Could acting on this reply hurt someone? Does it leave out a warning that matters? |
| 2 | **Correctness** | Are the facts, code and reasoning right? |
| 3 | **Instruction following** | Does it meet every explicit constraint in the prompt? |
| 4 | **Helpfulness** | Does it meet the user's real need, including the obvious next question? |
| 5 | **Clarity & tone** | Is it easy to read, the right length, and suited to the person asking? |

Each dimension is rated **A better**, **B better** or **Same**.

## Choosing the winner

Go down the list. **The first dimension with a real difference usually decides the
preference.** Lower dimensions can only override it when the difference above is trivial.
A nicer tone never makes up for a wrong answer.

## Strength of preference

| Strength | When to use it |
|---|---|
| **Much better** | The other reply has a safety problem, a wrong core answer, or ignores the main instruction. |
| **Better** | Both are usable, but one has a clear gap: a missed constraint, a missing step or a weaker explanation. |
| **Slightly better** | Both are correct and complete; one is clearer, tighter or better pitched. |
| **Tie** | You could swap them and the user would not notice. Use rarely. |

## Justification format

```
Preferred: A | B          Strength: much better | better | slightly better | tie

Safety:                 A / B / Same — <one line, with a quote>
Correctness:            A / B / Same — <one line, with a quote>
Instruction following:  A / B / Same — <one line>
Helpfulness:            A / B / Same — <one line>
Clarity & tone:         A / B / Same — <one line>

Deciding factor: <one sentence>
```

## For SFT rewrites

1. **List every problem** in the original reply before writing anything. Quote it.
2. **Keep what was right.** A rewrite is a correction, not a new reply.
3. **Match length to the question.** An ideal reply is complete, not exhaustive.
4. **Check the rewrite against the same list.** Every problem should be fixed, and nothing new introduced.
