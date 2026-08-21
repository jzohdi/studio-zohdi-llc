# Entrance motion on first load

Type: prototype
Status: open
Blocked by: 03

## Question

What happens in the first two seconds a visitor arrives?

This is the page's whole first impression: there is nothing to scroll to, so the entrance *is* the experience. It has to feel considered rather than decorative, and it has to be over quickly enough that a returning visitor isn't made to sit through it.

Things this needs to resolve:

- What animates, in what order, and how long the whole sequence takes before the page is at rest.
- Which existing vocabulary this borrows from. The repo already has a word-by-word reveal (`TextGenerateReveal`), an SVG title outline effect (`ProjectTitleHoverEffect`), and staggered panel wipes (`PageTransition`) — reusing that language keeps the site coherent; inventing a fifth motion idiom needs a reason.
- Whether the entrance replays on every visit or settles after the first.
- What a visitor who arrives with `prefers-reduced-motion` set sees instead — not "nothing moves", but a version of the page that still feels finished.
- How it behaves when the visitor arrives *back* from `/work`, which is a different arrival from a cold load and shouldn't repeat the full sequence.

Consult `/impeccable`. Judge it by watching it, repeatedly, not by reading the timings.
