<script lang="ts">
	import { FolderKanban, NotebookPen } from '@lucide/svelte';
	import { page } from '$app/state';
	import { resolve } from '$app/paths';

	const menu = [
		{ label: 'project', href: resolve('/'), route: '/', icon: FolderKanban },
		{ label: 'notes', href: resolve('/notes'), route: '/notes', icon: NotebookPen }
	];

	const isActive = (route: string) => page.route.id === route;
</script>

<nav class="mb-6 flex gap-2 overflow-x-auto pb-1" aria-label="Sections">
	{#each menu as item (item.href)}
		{@const active = isActive(item.route)}
		{@const Icon = item.icon}
		<a
			href={item.href}
			aria-current={active ? 'page' : undefined}
			class="flex items-center gap-2 border px-4 py-2 text-sm capitalize transition-colors {active
				? 'border-paper bg-paper text-ink'
				: 'border-line text-muted hover:border-paper/30 hover:text-paper'}"
		>
			<Icon size={14} strokeWidth={2} aria-hidden="true" />
			{item.label}
		</a>
	{/each}
</nav>
