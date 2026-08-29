# Frontend Jargon Glossary

Plain-English translations of terms a frontend candidate is likely to use. Grouped by topic. Not exhaustive — extend this file as you hear new terms in real interviews.

## Rendering & performance

- **Re-render** — the UI redrawing a piece of the screen, often unnecessarily, which is a common cause of a "slow" app.
- **Memoization** — caching a result so it isn't recomputed (or redrawn) unless its inputs actually changed.
- **Virtual DOM** — an in-memory representation of the page the framework uses to figure out the minimal real change needed, instead of redrawing everything.
- **Lazy loading / code splitting** — delaying the download of a chunk of code until it's actually needed, so the initial page loads faster.
- **Bundle size** — how much JavaScript code the browser has to download before the app can run.
- **Time to Interactive (TTI) / Largest Contentful Paint (LCP)** — standard metrics for how fast a page feels to a real user, not just how fast it "loads."

## State management

- **State** — data that changes over time and affects what's shown on screen (e.g., "is the modal open").
- **Stale closure** — a specific JavaScript bug where a function keeps referencing an old value instead of the current one, common in event handlers and effects.
- **Global state / state management library** (Redux, Zustand, etc.) — a shared place for data that many different parts of the app need, instead of passing it manually through every layer.
- **Signals** — a newer pattern for reactive state that updates only the exact parts of the UI that depend on it, without a full re-render pass.
- **Prop drilling** — passing data down through many layers of components that don't need it themselves, just to get it to a component that does.

## Architecture & code quality

- **DX (developer experience)** — how pleasant and efficient it is for engineers to work in a codebase.
- **Component** — a reusable, self-contained piece of UI (a button, a form, a whole page section).
- **Design system** — a shared library of components and rules so a product looks and behaves consistently.
- **Technical debt** — shortcuts taken for speed that will cost more time to fix later.
- **Monorepo** — one code repository containing multiple projects/apps, instead of separate repositories for each.

## Testing

- **Unit test** — a test of one small piece of code in isolation.
- **Integration test** — a test that checks multiple pieces working together.
- **E2E (end-to-end) test** — a test that simulates a real user clicking through the actual app.
- **Snapshot test** — a test that checks the UI output hasn't changed unexpectedly, by comparing it to a saved reference.

## Accessibility

- **a11y** — shorthand for "accessibility" (11 letters between the "a" and the "y").
- **Screen reader** — software that reads the page aloud for visually impaired users; a11y-aware code ensures it can do so meaningfully.
- **Semantic HTML** — using HTML elements for their intended meaning (e.g., a real `<button>` instead of a styled `<div>`) so assistive tech and browsers understand the page correctly.
