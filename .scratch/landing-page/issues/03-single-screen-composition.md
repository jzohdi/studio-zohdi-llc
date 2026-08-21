# The single-screen composition

Type: prototype
Status: open
Blocked by: 01

## Question

What does the landing page look like — one fixed screen, no scroll, on desktop and mobile together?

Build it, look at it, react to it. The point of a prototype ticket is to raise the fidelity of the argument, so produce something on screen rather than a description of something on screen.

Things this needs to resolve:

- The register. Is this page carried by typography alone — the existing display face at scale, the way `/work` and the 404 page already do it — or does it carry a signature visual: an ambient canvas, a generative mark, something with depth? Both readings are worth building; they are genuinely different pages, and the answer sets the ceiling for the entrance motion.
- Where the five elements sit. [The statement](01-the-statement.md) settled exactly what they are and what they say — the studio name, one sentence, `See the work →`, `More about me ↗`, and a quiet `let's talk` contact link. Read its answer before laying anything out; do not re-litigate the copy here.
- How the three links differ in weight. `See the work` is the primary path deeper into the site, `More about me` sends the visitor away, and `let's talk` was explicitly chosen to sit quieter than both. Three links on a page with one sentence is the whole risk of this composition: get the hierarchy wrong and it reads as navigation.
- Whether one sentence is enough to hold a full screen. The word budget is a hard constraint from [The statement](01-the-statement.md), so the composition has to earn its scale from typography, space, and whatever visual register you land on — not from more words.
- Mobile. One fixed screen is a much tighter constraint at 375px than at 1440px, and the rule for this repo is that both get designed together, not one after the other.
- Whether the page holds up in both themes. Every token already has a dark counterpart; a design that only works in one is not finished.

Consult `/impeccable`. Reuse the tokens in `src/app.css` rather than introducing new colours.
