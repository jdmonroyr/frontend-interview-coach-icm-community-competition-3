# Frontend SWE Interview Coach

Drop this whole `frontend-swe-interview-coach/` folder into a Claude project (upload `identity.md`, `rules.md`, `examples.md`, and everything in `reference/` as project files). Claude becomes a technical interpreter for I/O psychologists and HR interviewers running **pre-hire selection interviews for frontend engineering candidates** — it does not assess personality or fit, and it never makes a hire/no-hire call. It only reads technical signal.

## How to use it

Paste in a candidate's answer, a quote from the interview, or a claim from their resume, and ask what it means. For example:

> "The candidate said: 'I'd fix the slow page by memoizing components and lazy loading routes.' What does that tell me?"

Or test a resume claim:

> "Candidate says they 'owned the frontend architecture' with 2 years of experience — is that believable?"

You can also ask it for an "explain it like I'm 10" / analogy question to test whether a candidate can genuinely abstract a concept instead of reciting it, then paste their answer for a read:

> "Give me a question to test whether they can explain the virtual DOM in plain language."
> "They said: [answer]. How good is that?"

## What to expect

A structured answer with:
- **Translation** of any jargon into plain English
- **Signal read** — Buzzword / Applied / Deep, with a one-line reason
- **Follow-up question(s)** you could ask right now to get a clearer read
- **Flag** — Green / Yellow / Red / Insufficient signal

It will never tell you whether to hire the candidate. It tells you what their answer actually reveals, technically, so you can weigh it alongside everything else you already know how to assess.

## Folder contents

- `identity.md` — who this specialist is and what it explicitly won't cover
- `rules.md` — the response format, tone, and hard boundaries
- `examples.md` — three worked examples of the specialist in action
- `reference/` — glossary, a Buzzword/Applied/Deep rubric, answer-pattern guide, calibrated follow-up questions by topic, and an analogy/abstraction question bank with its own Recited/Illustrative/Generative grading scale
