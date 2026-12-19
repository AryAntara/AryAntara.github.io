<script lang="ts">
	import { page } from '$app/state';
	import { resolve } from '$app/paths';

	const menu = [
		{ label: 'project', href: resolve('/') },
		{ label: 'notes', href: resolve('/notes') }
	];

	const isActive = (href: string) =>
		page.url.pathname.replace(/\/+$/, '') === href.replace(/\/+$/, '');
</script>

<nav class="mb-6 flex gap-2 overflow-x-auto pb-1" aria-label="Sections">
	{#each menu as item (item.href)}
		{@const active = isActive(item.href)}
		<a
			href={item.href}
			aria-current={active ? 'page' : undefined}
			class="border px-4 py-2 text-sm capitalize transition-colors {active
				? 'border-paper bg-paper text-ink'
				: 'border-line text-muted hover:border-paper/30 hover:text-paper'}"
		>
			{item.label}
		</a>
	{/each}
</nav>
