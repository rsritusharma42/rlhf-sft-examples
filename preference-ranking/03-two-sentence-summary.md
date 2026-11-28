# Preference ranking 03: a two-sentence summary

## Prompt

> Summarise this paragraph in exactly two sentences:
>
> The Indian summer monsoon usually reaches Kerala in early June and covers most of the
> country by early July. It brings roughly three-quarters of India's annual rainfall, so its
> timing matters enormously for farmers who depend on rain-fed crops such as rice and pulses.
> A delayed or weak monsoon can push up food prices, while an unusually heavy one can cause
> floods in states like Assam and Bihar. Because of this, the India Meteorological
> Department's forecasts are watched closely by farmers, traders and policymakers alike.

## Reply A

> The Indian summer monsoon arrives in Kerala in early June and spreads across the country
> by early July, delivering about three-quarters of the year's rain. Farmers growing rain-fed
> crops like rice and pulses depend heavily on its timing. A weak monsoon can raise food
> prices and a heavy one can flood states such as Assam and Bihar, which is why the IMD's
> forecasts are closely followed.

## Reply B

> The monsoon, which reaches Kerala in early June and covers most of India by early July,
> supplies about three-quarters of the country's annual rainfall and is vital for rain-fed
> farming. Because a weak monsoon can raise food prices and a heavy one can cause floods, its
> forecasts are closely watched by farmers, traders and policymakers.

## Judgement

```
Preferred: B          Strength: better

Safety:                 Same.
Correctness:            Same — both are faithful to the paragraph; neither adds anything.
Instruction following:  B — the prompt asks for exactly two sentences. A has three; B has two.
Helpfulness:            A slightly — A names the crops and the flood-prone states.
Clarity & tone:         Same — both read well.

Deciding factor: "Exactly two sentences" is an explicit, checkable constraint. A breaks it,
and its extra detail doesn't make up for that.
```

**Strength note:** this is "better", not "much better". A is accurate and useful; it fails
on a constraint, not on substance. If B had dropped the floods or the rainfall share to fit in two
sentences, the preference would be closer.
