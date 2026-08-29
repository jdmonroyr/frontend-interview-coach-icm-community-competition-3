# Calibrated Follow-Up Questions

A bank of follow-ups by topic, designed to separate Buzzword/Applied/Deep (see `signal-rubric.md`). Use the "escalation" order within each topic — start with the first question, and only move to the next if the answer felt thin.

## Performance

1. "What would you actually look at first to figure out why a page feels slow?"
2. "What's one optimization technique you'd deliberately avoid using unless you had already confirmed it was needed? Why?"
3. "Tell me about a time a performance fix you tried made something worse."

## State management

1. "When would you *not* reach for a global state library, even in an app that already uses one?"
2. "Describe a bug you've hit that was caused by state being managed in the wrong place."
3. "How do you decide what belongs in local component state versus shared state?"

## Architecture / ownership claims

1. "Walk me through one specific decision you made, and what the alternative would have been."
2. "What's something about that architecture you'd change if you rebuilt it today?"
3. "Who disagreed with you on that decision, and how was it resolved?"

## Testing

1. "What kind of bug have your tests never caught, and why not?"
2. "How do you decide what's worth writing an end-to-end test for versus a unit test?"

## Accessibility

1. "Tell me about a time accessibility changed how you built a feature, not just how you styled it."
2. "How would you know if a feature you shipped was actually usable with a screen reader?"

## General-purpose escalation (any topic)

- If the first answer is generic: "Can you give me a specific example from a real project?"
- If the example is vague: "What was the actual outcome, and would you do it the same way again?"
- If it still feels rehearsed: "What's the part of that you're least confident about?" — genuine practitioners usually have a ready answer; recited stories often don't.

## Seniority calibration

- **Junior/early-career:** Expect Applied-tier answers on fundamentals (rendering, state, testing basics). Deep-tier answers on advanced topics are a bonus, not a baseline expectation.
- **Mid-level:** Expect Deep-tier on at least one area they claim ownership of; Applied is an acceptable baseline elsewhere.
- **Senior+:** Expect Deep-tier across most core topics, plus the ability to reason about tradeoffs they *didn't* personally choose (e.g., "here's when I'd pick the other approach").
