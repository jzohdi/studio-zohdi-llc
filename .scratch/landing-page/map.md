# Map: Landing page + /work

Label: wayfinder:map

## Destination

An approved, working prototype on a feature branch: a new single-screen landing page at `/`, with today's homepage relocated to `/work`, where the entrance motion and the route transition between the two both feel right to Jake. The map ends at that approval — production hardening ships as a separate follow-on effort.

## Notes

**Domain.** SvelteKit 2 / Svelte 5 runes marketing + portfolio site for Studio Zohdi. Design tokens live in `src/app.css` (HSL custom properties, `[data-theme='dark']` overrides). Brand and motion direction live in `docs/site-spec.md`. `.cursor/rules/studio-zohdi-website.mdc` is an always-on rule for this repo — read it before design work; notably: don't invent brand or portfolio facts, design desktop and mobile together, favour subtle premium motion over flashy, respect `prefers-reduced-motion`.

**Existing machinery worth reusing rather than reinventing.** `src/lib/utils/page-transition.svelte.ts` + `src/lib/components/PageTransition.svelte` already implement a multi-wave panel cover/reveal keyed to the destination route and theme. `src/lib/utils/theme.ts` plus the inline pre-paint script in `src/routes/+layout.svelte` handle theming without a flash. `three` and `three-globe` are already dependencies, and there are hand-rolled canvas graphics in `src/lib/components/projects/` — a signature visual has precedent here.

**Skills each session should consult.** `/impeccable` for any design, motion, or composition work. `/prototype` for prototype tickets. `/grilling` and `/domain-modeling` for decision tickets.

**Execution override.** Wayfinder defaults to planning only. This map overrides that: prototype tickets build real code on a feature branch, because the transition can only be judged by feeling it in the real app. The override stops at the destination — nothing past prototype approval gets built here.

**Settled while charting.** `/work` gets minimal adjustments only, not a redesign. The landing page is one fixed screen with no scroll.

## Decisions so far

- [The statement: what Studio Zohdi is, in as few words as possible](issues/01-the-statement.md) — One line, first person, no sector named: _"I take software products from idea to live — and keep them there."_ Plus `See the work →`, `More about me ↗`, and a quieter `let's talk` contact link. The work is client commissions, and Jake works solo.

## Not yet specified

- **Chrome across the two-page hierarchy.** Where the theme toggle lives now that there are two pages, and whether `/work`'s current topbar still earns its place once a landing page carries the positioning. The contact email's fate is settled — it appears on the landing page as a quiet third link — but its placement is still open. Sharpens once the landing composition exists.
- **Motion degradation.** How the entrance and transition motion degrade under `prefers-reduced-motion`, on low-power devices, and on mobile. Can't be specified until there's motion to degrade.
- **First-paint quality on a type-led page.** League Spartan loads from Google Fonts; a landing page carried by a few large words is far more exposed to a font swap than the current homepage is. May need a loading strategy, may not.
- **On-page identity for the two routes.** Whether the landing page and `/work` want distinct titles and share cards. Brushes against the out-of-scope SEO work, but the part that shows up on screen may belong here.

## Out of scope

- **Production hardening.** Redirects for existing `/` deep links, sitemap entries for `/work`, canonical / OG / JSON-LD updates, prerender entry generation, analytics. Also the stale `SITE.description` in `src/lib/seo/site.ts`, which names categories (commerce, creative, energy) that no project matches — surfaced while resolving [The statement](issues/01-the-statement.md). Follow-on effort once the prototype is approved.
- **Redesigning the work page.** Ruled out while charting: `/work` keeps its current design and changes only where the new hierarchy forces it.
