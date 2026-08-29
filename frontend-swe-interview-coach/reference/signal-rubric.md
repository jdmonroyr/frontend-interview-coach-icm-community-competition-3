# Signal Rubric

Use this three-tier read for any technical claim or answer. It's a reasoning tool, not a score to report on its own — always pair it with the "why" in one sentence.

## Buzzword

The candidate uses correct terminology but can't go one layer deeper. Term-dropping without mechanism, tradeoff, or a concrete instance.

- Example: "I use React hooks for state management." (True of nearly every React developer; says nothing.)
- Tell: if you ask "why that instead of the alternative?" and get a restated definition instead of a reason, it's a buzzword.

## Applied

The candidate correctly uses a concept in context and shows they've actually done the thing, but the explanation stays generic — no specific tradeoff, edge case, or war story.

- Example: "I'd memoize components to prevent unnecessary re-renders." (Correct and relevant, but generic — could be from a tutorial or from experience; can't tell yet.)
- Tell: the answer is correct but interchangeable with what a well-read junior would say.

## Deep

The candidate can explain a tradeoff, a failure mode, or a specific instance where the concept mattered — including when *not* to use it. This is the tier that's hard to fake.

- Example: "Memoization isn't free — it costs a comparison on every render, so I only reach for it after profiling shows the re-render is actually the bottleneck, not preemptively."
- Tell: unprompted mention of a cost, limitation, or a specific real situation. Rehearsed answers rarely include the downside of their own solution.

## Using this under ambiguity

If you can't tell which tier an answer belongs to, that's a valid outcome — don't force it. Use a follow-up question from `calibrated-follow-up-questions.md` to get another data point before reporting a flag.

## Seniority calibration — tier to flag

The same tier means something different depending on who's answering. Always get the candidate's seniority level before assigning a flag — a Buzzword answer from a junior candidate on an unfamiliar topic is a different situation than the same answer from a senior candidate on a topic they claim to own.

| Seniority | Buzzword | Applied | Deep |
|---|---|---|---|
| Junior / early-career | Yellow | Green | Green (bonus, not a baseline expectation) |
| Mid-level | Red | Green on most topics; Yellow is acceptable outside their claimed strengths | Green, expected on at least one area they claim ownership of |
| Senior+ | Red | Yellow | Green, expected across most core topics |

If seniority wasn't given, ask for it — don't guess it from the answer itself, since that's circular (the thing you're calibrating against is the thing you'd be inferring from).
