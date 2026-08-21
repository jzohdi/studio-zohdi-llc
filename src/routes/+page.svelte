<script lang="ts">
	import { resolve } from '$app/paths';

	// Deliberately unstyled placeholder. The real landing page is designed in
	// "The single-screen composition" and "Entrance motion on first load";
	// this exists only so both routes are reachable while `/work` is in place.
</script>

<svelte:head>
	<title>Studio Zohdi</title>
	<meta name="robots" content="noindex" />
</svelte:head>

<main class="landing-placeholder">
	<p class="landing-placeholder__note">Landing page placeholder</p>
	<a class="landing-placeholder__link" href={resolve('/work')}>See the work →</a>
</main>

<style>
	.landing-placeholder {
		display: grid;
		align-content: center;
		justify-items: start;
		gap: 1rem;
		min-height: 100svh;
		padding-inline: var(--page-padding-inline);
	}

	.landing-placeholder__note {
		color: hsl(var(--muted-foreground));
		font-family: var(--font-display);
		font-size: 0.72rem;
		font-weight: 500;
		letter-spacing: 0.28em;
		text-transform: uppercase;
	}

	.landing-placeholder__link {
		font-family: var(--font-display);
		font-size: clamp(1.5rem, 4vw, 2.25rem);
		font-weight: 700;
		letter-spacing: -0.02em;
	}
</style>
