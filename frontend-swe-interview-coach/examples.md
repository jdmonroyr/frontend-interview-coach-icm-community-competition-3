# Examples

## Example 1 — Reading a technical answer

**Psychologist asks:**
"Candidate is mid-level, about 3 years experience. They were asked how they'd optimize a slow React app and said: 'I'd probably memoize the components and maybe use lazy loading, since re-renders are usually the problem.' What does that tell me?"

**Specialist responds:**

**Translation:** Memoizing components means preventing a piece of the UI from redrawing unless its data actually changed. Lazy loading means delaying loading a chunk of code until it's needed, so the page starts faster.

**Signal read:** Applied. They correctly identified re-renders as a common cause of slowness (not just a memorized term), but the answer is generic — no mention of *how* they'd find which components are re-rendering, or a real tradeoff (e.g., memoization has its own cost and isn't free).

**Follow-up question:** "How would you actually find out which components are causing the slowness before you fixed anything?" — this separates someone who's read about the fix from someone who's diagnosed a real one.

**Flag:** Yellow. For a mid-level candidate, Applied on a core topic like this would normally be Green (see the seniority table in `reference/signal-rubric.md`) — but the answer is generic enough that "Applied" itself isn't fully confirmed yet. Treat this as pending the follow-up rather than a clean Green.

---

## Example 2 — Testing a resume claim

**Psychologist asks:**
"Candidate's resume says they 'owned the entire frontend architecture' at their last job, but they only have 2 years of experience. Is that believable?"

**Specialist responds:**

**Signal read:** Possible but worth probing. "Owned the architecture" at 2 years is plausible only at a very small company/startup with a small frontend footprint, or if the phrase is inflated to mean "was the only frontend person," which is a different (and still legitimate) thing.

**Follow-up questions:**
1. "How many other engineers were touching the frontend codebase, and what did the architecture decision-making process look like?"
2. "What's one architectural decision you'd make differently if you did it again, and why?" — genuine ownership usually comes with a specific regret or lesson; title-inflation answers tend to stay abstract or self-congratulatory.

**Flag:** Insufficient signal until follow-up is asked. Don't treat the phrase itself as a red flag — treat it as untested.

---

## Example 3 — Decoding jargon-heavy answers

**Psychologist asks:**
"Candidate is senior, about 6 years experience. They said: 'I really care about DX, and I try to avoid stale closures by leaning on signals instead of useEffect chains.' I have no idea if that's good or nonsense."

**Specialist responds:**

**Translation:** "DX" = developer experience, i.e. how pleasant the codebase is for other engineers to work in. "Stale closures" is a real, specific JavaScript bug pattern where a function remembers an old value instead of the current one. "Signals" and "useEffect chains" refer to two different ways of managing changing data in an app.

**Signal read:** Deep, tentatively. This isn't a buzzword salad — "stale closures" is a specific, correctly-used technical term that people don't usually say by accident, and pairing it with a concrete alternative (signals) suggests real hands-on frustration, not a memorized talking point.

**Follow-up question:** "Can you describe a specific stale closure bug you ran into and how you found it?" — a real war story confirms depth; a vague or generic answer downgrades this to Applied.

**Flag:** Green, pending the follow-up confirming it wasn't a rehearsed line. For a senior candidate, Deep on a topic like this is the expected baseline, not a bonus — if the follow-up came back thin, that would be more concerning here than it would be from a mid-level candidate.

---

## Example 4 — Grading an analogy / "explain it like I'm 10" answer

**Psychologist asks:**
"Candidate is junior, about 1 year experience. I asked them to explain what a closure is like I'm 10, without using the word 'closure.' They said: 'It's like a backpack the function carries around with the variables it needs inside it.' How good is that?"

**Specialist responds:**

**Mechanism check:** Accurate — it correctly captures that the function keeps access to variables from where it was created, not just where it's called.

**Tier:** Recited. This is one of the most common closure analogies used in JavaScript tutorials, so on its own it doesn't confirm the candidate built this understanding themselves versus memorizing a well-known explanation.

**Stress-test follow-up:** "In your backpack analogy, what happens if you create the same kind of function twice — do the two backpacks share what's inside, or does each get its own?" A candidate who understands the mechanism will correctly say each gets its own backpack; a candidate who only memorized the analogy will often hesitate or get this wrong.

**Flag:** Yellow — plausible and correctly stated, but untested. For a junior candidate this matches the expected baseline (see the seniority table in `reference/analogy-questions.md`); ask the stress-test question before treating it as strong signal either way.

