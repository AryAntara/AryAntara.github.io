<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.png';
	import type { LayoutProps } from './$types';
	import Contact from '#lib/Components/Contact.svelte';
	import ProfilePicture from '#lib/Components/ProfilePicture.svelte';
	import Tab from '#lib/Components/Tab.svelte';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" type="image/png" href={favicon} />
	<link rel="apple-touch-icon" href={favicon} />
	<title>Ary Antara Space</title>
	<meta
		name="description"
		content="PHP developer with 3+ years of experience, exploring system design and backend architecture."
	/>
</svelte:head>

<div aria-hidden="true" class="ambient"></div>

<div class="relative z-10 min-h-dvh">
	<div class="mx-auto w-full max-w-5xl px-5 py-8 md:px-8 md:py-14">
		<div class="grid gap-6 md:grid-cols-[minmax(0,300px)_minmax(0,1fr)] md:gap-8">
			<aside class="beam relative h-fit border border-line bg-panel p-6 md:sticky md:top-14">
				<ProfilePicture />
				<h2 class="mt-6 text-lg font-medium tracking-tight">I Komang Ary Antara</h2>
				<p class="mt-2 text-sm leading-relaxed text-muted">
					I’m a PHP developer with 3+ years of experience building web applications. Lately, I’ve
					been exploring system design, backend architecture, and the small decisions that make
					software easier to maintain.
				</p>
				<Contact />
			</aside>
			<main class="min-w-0">
				<Tab />
				{@render children()}
			</main>
		</div>
	</div>
</div>
