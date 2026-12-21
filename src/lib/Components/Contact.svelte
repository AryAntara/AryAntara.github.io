<script>
	import Facebook from './Icons/Facebook.svelte';
	import Instagram from './Icons/Instagram.svelte';
	import Linkedin from './Icons/Linkedin.svelte';
	import XTwitter from './Icons/XTwitter.svelte';

	let contacts = [
		{
			label: 'Facebook',
			icon: Facebook,
			href: 'https://www.facebook.com/komang11111'
		},
		{
			label: 'Instagram',
			icon: Instagram,
			href: 'https://www.instagram.com/ary_antara.rs'
		},
		{
			label: 'LinkedIn',
			icon: Linkedin,
			href: 'https://www.linkedin.com/in/komangary'
		},
		{
			label: 'X',
			icon: XTwitter,
			href: 'https://x.com/Arzix6'
		}
	];
</script>

<div class="mt-5 flex flex-wrap gap-2">
	{#each contacts as contact (contact.label)}
		<a
			href={contact.href}
			target="_blank"
			rel="noreferrer"
			class="flex items-center gap-1.5 border border-line bg-panel-2 px-2.5 py-1.5 text-xs text-muted transition-colors hover:border-paper/25 hover:text-paper"
		>
			<contact.icon />
			<p class="text-nowrap">{contact.label}</p>
		</a>
	{/each}
</div>
