# Viral Video Script Generator

A client-side tool that turns product and audience inputs into a structured short-form video script.

**Inspired by** [Tuan Le’s X post](https://x.com/tuanle/status/2127094045239566601) on brain-based storytelling for viral video — specifically the idea that a clip has to move viewers through **Stop → Stay → Feel → Finish → Send**.

## The framework

Every generated script enforces these five stages:

1. **Stop** — Steal a proven format already working in the niche, then break the pattern. Don’t invent a new format.
2. **Stay** — In the first 2 seconds, open a curiosity gap and show authority or context. Never lead with the product.
3. **Feel** — Make the story about the viewer’s life, not feature lists. Use concrete, pictureable language.
4. **Finish** — Every beat pays off. Connect beats with “but” or “therefore,” never “and then.”
5. **Send** — High social currency: easy to retell in one sentence, with a clear emotional reason to share.

## What it does

- Multi-step form (carousel) that collects everything required before generation
- Generate stays disabled until all fields are filled
- Instantly outputs:
  - Format stolen
  - Hook (0–2s)
  - Story beats
  - Payoff
  - Why it works (mapped to the 5 stages)
  - One-sentence retell
- Includes a copyable **master prompt** for use in ChatGPT, Claude, or similar
- Runs entirely in the browser — no backend, no external libraries

## Try it

- **Live:** [jrq3rq.github.io/viral-video-script-generator](https://jrq3rq.github.io/viral-video-script-generator/)
- **Local:** open `index.html` in any modern browser

## Credit

Framework inspiration: [@tuanle on X](https://x.com/tuanle/status/2127094045239566601).
