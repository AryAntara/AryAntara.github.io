<script lang="ts">
	import { ArrowUpRight } from '@lucide/svelte';
	import forstaffLogo from '#lib/assets/project-logos/forstaff.png';
	import neomrLogo from '#lib/assets/project-logos/neomr.png';

	type Project = {
		name: string;
		kind: string;
		description: string;
		logo?: string;
		href?: string;
	};

	const projects: Project[] = [
		{
			name: 'Forstaff',
			kind: 'Staffing platform',
			description:
				'A workforce platform I have worked on for 3+ years — scheduling, staffing, and the backend that keeps it running.',
			logo: forstaffLogo,
			href: 'https://www.forstaff.id'
		},
		{
			name: 'Neomr',
			kind: 'Medical record',
			description:
				'A medical record system for clinics — patient history, visits, and prescriptions in one place.',
			logo: neomrLogo,
			href: 'https://www.neomr.id'
		},
		{
			name: 'Proman',
			kind: 'Project management',
			description:
				'A project management workspace for small teams — projects, tasks, and deadlines without the clutter.'
		},
		{
			name: 'Desa Adat Denkayu',
			kind: 'Village information system',
			description:
				'A village information system for Desa Adat Denkayu — public information, announcements, and administrative services in one place.',
			href: 'https://desaadatdenkayu.id/'
		}
	];
</script>

<div class="mb-4 flex items-center justify-between gap-4">
	<h1 class="text-sm font-medium tracking-tight">Projects</h1>
	<span class="text-xs text-muted">{projects.length}</span>
</div>

<div class="grid grid-cols-1 gap-3 lg:grid-cols-2">
	{#each projects as project, index (project.name)}
		<article
			class="group beam relative flex flex-col border border-line bg-panel p-6 transition-colors"
			style="--beam-delay: {index * -1250}ms"
		>
			<div class="flex items-start justify-between gap-4">
				<div class="flex min-w-0 items-center gap-3">
					{#if project.logo}
						<img src={project.logo} alt="" class="h-8 w-8 shrink-0 object-contain" />
					{/if}
					<h2 class="truncate text-base font-medium tracking-tight">{project.name}</h2>
				</div>
				{#if project.href}
					<a
						href={project.href}
						target="_blank"
						rel="noreferrer"
						aria-label="Open {project.name}"
						class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors group-hover:border-paper group-hover:bg-paper group-hover:text-ink"
					>
						<ArrowUpRight size={15} strokeWidth={2.5} />
					</a>
				{/if}
			</div>
			<p class="mt-2 text-sm leading-relaxed text-muted">{project.description}</p>
			<p class="mt-auto pt-5 text-xs text-muted">{project.kind}</p>
		</article>
	{/each}
</div>
