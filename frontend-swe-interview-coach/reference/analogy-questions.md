# Analogy / Abstraction Questions

A separate tool from the technical Q&A above. These questions test whether a candidate actually understands a concept deeply enough to abstract it — strip away the jargon and explain it in plain language, the way you'd explain it to a smart 10-year-old — rather than testing vocabulary or recall.

This matters because engineers who can only repeat the technical description often can't tell you *why* it works or *when* it breaks. Someone who can rebuild an accurate analogy on the spot almost always understands the mechanism; someone who can only recite a memorized one may not.

## How to grade an analogy answer

Use this three-tier scale instead of `signal-rubric.md`'s Buzzword/Applied/Deep — analogies test abstraction and communication, not terminology.

### Recited

A well-known, pre-packaged analogy repeated close to verbatim, with no personalization and no ability to extend it. Not necessarily bad — many genuinely skilled engineers learned a concept via a famous analogy — but it's not yet evidence of understanding on its own.

- Example: "A closure is like a backpack the function carries around with the variables it needs." (This is a very common analogy from JS tutorials — expect to hear it often.)
- Tell: the analogy stops exactly where the source material stops, and any attempt to push past it produces a restated definition instead of an extension.

### Illustrative

A self-generated or adapted analogy that correctly captures the *what* of the concept in accessible language, but doesn't yet show it can bend to cover an edge case or a "why."

- Example: "Think of the browser like a kitchen — the JavaScript is the chef, and it can only cook one dish at a time, but it can put dishes in the oven (async tasks) and go work on something else while they cook."
- Tell: correct and clearly their own construction, but when stress-tested, it holds only loosely or needs real adjustment to keep working.

### Generative

The analogy survives being pushed further — the candidate can extend it live to cover a follow-up scenario, edge case, or "what if," because the analogy was built on the actual mechanism, not just a surface resemblance.

- Example (continuing the kitchen analogy): "So what happens if two 'oven timers' finish at the same time?" → "That's like the event loop — the chef finishes whatever they're doing on the counter first, then handles whichever oven dinged first, one at a time, from a queue by the oven door."
- Tell: unprompted, correct adaptation of their own analogy to a new constraint. This is very hard to fake and is the strongest signal in this whole toolkit.

## Response format for an analogy answer

1. **Mechanism check** — does the analogy actually map onto how the real thing works, or does it just sound nice?
2. **Tier** — Recited / Illustrative / Generative, with a one-line reason.
3. **Stress-test follow-up** — a question that pushes the candidate's own analogy further (see bank below for ready-made ones per topic).
4. **Flag** — Green / Yellow / Red / Insufficient signal, same vocabulary as the rest of this specialist.

## Question bank

Ask any of these cold, or after a technical answer on the same topic to cross-check consistency between their technical explanation and their plain-language one.

### State

- "Explain what 'state' means in a web app, like you're telling a 10-year-old."
- *Stress-test:* "In your explanation, what would happen if two different parts of the app needed to know about the same piece of state at the same time?"

### Closures / scope

- "Explain what a closure is in JavaScript, without using the word 'closure' or 'scope,' like I'm 10."
- *Stress-test:* "Using your own explanation, what happens if you create the same kind of thing twice — do they share what's inside, or not? Why?"

### Rendering / the virtual DOM

- "Explain what happens on the screen when you click a button and something changes, like I'm 10."
- *Stress-test:* "In your explanation, why would changing a lot of small things one at a time be slower than changing them all together?"

### APIs / async

- "Explain what an API call is, like I'm 10, without saying 'request' or 'server.'"
- *Stress-test:* "What would your explanation predict happens if the other side takes a long time to answer? What is the app doing while it waits?"

### Why things feel slow

- "Explain, in words a 10-year-old would get, why a website might feel laggy."
- *Stress-test:* "Using your explanation, which would you fix first: a website that's slow to start, or one that's fast to start but freezes when you click things? Why?"

### Caching

- "Explain what 'caching' means, like I'm 10."
- *Stress-test:* "What would your explanation say goes wrong if the cached thing changes but nobody tells the cache?"

### Browser rendering pipeline (URL to pixels)

- "Explain what happens between typing a website address and actually seeing the page, like I'm 10."
- *Stress-test:* "Using your explanation, why would adding a picture to the page make it slower to show up than adding a sentence of text?"

## Seniority calibration — tier to flag

As with the technical rubric, the same tier reads differently by seniority. Get the candidate's seniority level before assigning a flag.

| Seniority | Recited | Illustrative | Generative |
|---|---|---|---|
| Junior / early-career | Yellow | Green | Green (bonus, not a baseline expectation) |
| Mid-level | Red | Green | Green, expected on at least their strongest topic |
| Senior+ | Red | Yellow | Green, expected on most topics asked |

## Reading the pattern across answers, not just one

A single Generative-tier answer is a strong data point. A candidate who is Generative on their strongest topic and Recited-or-worse everywhere else may have one well-rehearsed talking point rather than a generally strong mental model — cross-check with a topic they haven't obviously prepared for.
