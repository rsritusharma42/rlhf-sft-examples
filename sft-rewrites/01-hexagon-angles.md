# SFT rewrite 01: interior angles of a hexagon

## Prompt

> What is the sum of the interior angles of a hexagon?

## Original reply

> A hexagon has 6 sides and each angle is 120°, so the sum is 6 × 120 = 620°.

## Problems

1. **Arithmetic error:** 6 × 120 is 720, not 620. The final answer is wrong.
2. **Method only works for regular hexagons:** "each angle is 120°" is true only when all
   sides and angles are equal. The question asks about any hexagon, and the sum is the same
   for all of them, so the reply should use the general formula.
3. **No reasoning the user can reuse:** the user can't apply this to a pentagon or an octagon.

## Ideal reply

> The interior angles of any hexagon add up to **720°**.
>
> For a polygon with *n* sides, the interior angles sum to (n − 2) × 180°. A hexagon has 6
> sides, so:
>
> (6 − 2) × 180° = 4 × 180° = **720°**
>
> This holds for every hexagon, regular or irregular. In a regular hexagon, where all angles
> are equal, each angle is 720° ÷ 6 = 120°.

## Checked against the problems

- Arithmetic: 720° is correct, and it's shown two ways.
- Method: uses the general formula, and the regular-hexagon case comes out of it.
- Reusable: the formula works for any polygon.
