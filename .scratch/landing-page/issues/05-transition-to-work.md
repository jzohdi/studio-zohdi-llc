# The transition to /work, and the way back

Type: prototype
Status: open
Blocked by: 02, 03

## Question

What does routing from the landing page to `/work` feel like — and how does a visitor get back?

The site already has a strong transition system: `PageTransition` wipes staggered panels up over the viewport in coloured waves, holds navigation until the viewport is fully covered, then lifts them away over the freshly mounted page. Project links lead with that project's two highlight colours before settling on the destination background. The landing → work move is the most important navigation on the site and deserves the same deliberateness.

Things this needs to resolve:

- What the landing → `/work` transition looks like. Does it reuse the existing wave system with its own colours, or does this particular move want something of its own — the landing composition itself carrying through, for instance?
- What colour the cover settles on. `backgroundColorFor()` in `src/lib/utils/page-transition.svelte.ts` currently reads any non-project route as the homepage; with two non-project routes it needs a real answer for each.
- What a visitor sees on arrival at `/work`. The existing page has no arrival treatment because it was the first thing anyone saw; now it is a second step.
- The way back. `/work` needs a route home, and the map settled that `/work` gets minimal adjustments only — so this is a small, precise addition, not a new nav. What is it, where does it sit, and does going back get its own transition or reuse the same one?
- Whether it holds up on a slow connection, when the covered state lasts longer than the animation intends.

Consult `/impeccable`. This can only be judged in the real app, on the branch from [Move today's homepage to /work](02-move-homepage-to-work.md).
