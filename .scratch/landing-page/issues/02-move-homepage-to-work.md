# Move today's homepage to /work

Type: task
Status: claimed
Blocked by: —

## Question

Relocate the existing homepage to `/work` on a feature branch, so that a real destination exists to route to and the transition can be judged by feeling it rather than imagining it.

This is mechanical, not a design decision — it exists to unblock the transition ticket. It is AFK: no human input needed beyond review.

Scope:

- Move `src/routes/+page.svelte` to `src/routes/work/+page.svelte`. Its imports (`BrandBlock`, `DesktopShowcase`, `MobileShowcase`, `Topbar`, `Seo`) and its theme wiring come along unchanged.
- Leave a placeholder at `/` so the app still builds and both routes are reachable. The real landing page arrives via the composition and motion tickets.
- Update internal links that point at the homepage. Note that `src/lib/utils/page-transition.svelte.ts` branches on `pathname.startsWith('/projects/')` versus everything else to pick the cover colour, and the "everything else" branch currently means the homepage — that logic now has two non-project routes to distinguish, which the transition ticket will decide on.
- Keep it building and passing: `pnpm check`, `pnpm lint`, `pnpm test`.

Explicitly not in this ticket, and not in this map at all: redirects for the old `/` URL, sitemap entries, canonical and OG updates, prerender entry generation. Those are out of scope — see the map.

The answer should record the branch name, where things landed, and anything discovered that later tickets depend on.
