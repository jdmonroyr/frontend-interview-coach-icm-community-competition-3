# Frontend SWE Interview Coach — ICM Community Competition #3

A Claude specialist that helps I/O psychologists and HR interviewers read technical signal in **pre-hire frontend engineering interviews** — built for Clief Notes Weekly Competition #3 ("The Specialist"). See [references/client_brief.md](references/client_brief.md) for the original brief (Sarah's copywriting example is illustrative only — the brief asks each entrant to pick their own specialist).

It doesn't assess personality, and it never makes a hire/no-hire call. Given a candidate's answer or a resume claim, it translates the jargon, reads whether the answer is Buzzword / Applied / Deep, and hands back calibrated follow-up questions — so a psychologist without a frontend background can get a defensible technical read in the room, instead of waiting on a debrief with an engineer.

## Start here

[CLAUDE.md](CLAUDE.md) is the entry point.

- **[frontend-swe-interview-coach/](frontend-swe-interview-coach/)** — the deliverable. Identity, response rules, four worked examples, and a reference library (jargon glossary, a Buzzword/Applied/Deep rubric, an answer-pattern guide, a calibrated follow-up question bank, and an analogy/abstraction question bank with its own grading scale). Drop the whole folder into a Claude project — see its own README for exact usage.
- **[references/](references/)** — the original competition brief. Input, not output.

## Why it's structured this way

Built on Interpretable Context Methodology (Van Clief & McDermott, [arXiv:2603.16021](https://arxiv.org/abs/2603.16021)): plain folders and files as the architecture instead of a framework. Each file in the specialist folder has exactly one job — identity, behavior rules, worked voice examples, and reference material are kept separate so any one piece can be updated without touching the others, and a stranger can clone the repo and get real value from it in minutes with no further explanation.
