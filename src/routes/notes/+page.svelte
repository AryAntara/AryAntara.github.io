<script lang="ts">
	import { ArrowUpRight, X } from '@lucide/svelte';
	import type { Component } from 'svelte';
	import IdempotentKeys from '#lib/Components/Notes/IdempotentKeys.svelte';
	import ResourceIdentification from '#lib/Components/Notes/ResourceIdentification.svelte';
	import SseNativePhp from '#lib/Components/Notes/SseNativePhp.svelte';

	type Note = {
		slug: string;
		title: string;
		excerpt: string;
		date: string;
		readTime: string;
		component: Component;
	};

	const notes: Note[] = [
		{
			slug: 'sse-native-php',
			title: 'SSE is broken on native PHP',
			excerpt:
				'One long-lived request per user is not a streaming primitive — it is a worker held hostage. What breaks, and when it is still fine.',
			date: '21 Dec 2026',
			readTime: '6 min read',
			component: SseNativePhp
		},
		{
			slug: 'resource-identification',
			title: 'Resource identification & state representation',
			excerpt:
				'A URI names a thing; a response is only a snapshot of its state. Keeping those two ideas separate settles most API arguments.',
			date: '19 Dec 2026',
			readTime: '5 min read',
			component: ResourceIdentification
		},
		{
			slug: 'idempotent-keys',
			title: 'Idempotent keys, without the ceremony',
			excerpt:
				'Retries are unavoidable. A client-generated key plus an atomic insert is the whole trick to making writes happen once.',
			date: '19 Dec 2026',
			readTime: '4 min read',
			component: IdempotentKeys
		}
	];

	let dialog: HTMLDialogElement;
	let selected = $state<Note | null>(null);

	function openNote(note: Note) {
		selected = note;
		dialog.showModal();
	}

	function closeNote() {
		dialog.close();
	}
</script>

<svelte:head>
	<meta name="description" content="Short notes on backend engineering and system design." />
</svelte:head>

<div class="mb-4 flex items-center justify-between gap-4">
	<h1 class="text-sm font-medium tracking-tight">Notes</h1>
	<span class="text-xs text-muted">{notes.length}</span>
</div>

<div class="grid grid-cols-1 gap-3 lg:grid-cols-2">
	{#each notes as note (note.slug)}
		<button
			type="button"
			onclick={() => openNote(note)}
			class="group flex flex-col border border-line bg-panel p-6 text-left transition-colors hover:border-paper/25"
		>
			<div class="flex items-start justify-between gap-4">
				<h2 class="text-base font-medium tracking-tight">{note.title}</h2>
				<span
					class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors group-hover:border-paper group-hover:bg-paper group-hover:text-ink"
				>
					<ArrowUpRight size={15} strokeWidth={2.5} />
				</span>
			</div>
			<p class="mt-2 text-sm leading-relaxed text-muted">{note.excerpt}</p>
			<p class="mt-auto pt-5 text-xs text-muted">{note.date} · {note.readTime}</p>
		</button>
	{/each}
</div>

<dialog
	bind:this={dialog}
	onclose={() => (selected = null)}
	onclick={(e) => e.target === dialog && closeNote()}
	class="m-auto max-h-[85dvh] w-[min(720px,calc(100%-2rem))] border border-line bg-panel p-0 text-paper backdrop:bg-black/70 backdrop:backdrop-blur-sm"
>
	{#if selected}
		{@const Body = selected.component}
		<article class="p-6 sm:p-8">
			<div class="flex items-start justify-between gap-6">
				<div>
					<p class="text-xs text-muted">Notes · {selected.date}</p>
					<h2 class="mt-3 text-2xl font-medium tracking-tight">{selected.title}</h2>
				</div>
				<button
					type="button"
					onclick={closeNote}
					aria-label="Close note"
					class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors hover:border-paper hover:bg-paper hover:text-ink"
				>
					<X size={15} strokeWidth={2.5} />
				</button>
			</div>

			<Body />
		</article>
	{/if}
</dialog>
