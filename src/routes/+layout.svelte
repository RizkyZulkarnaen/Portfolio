<script lang="ts">
	import './layout.css';
	import '#lib/assets/app.css';
	import '#lib/assets/styles/fonts.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';
	import Button from '#lib/components/ui/button/button.svelte';
	import PaperBackground from '#lib/components/PaperBackground.svelte';
	import Icon from '@iconify/svelte';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<PaperBackground />

<div class="pointer-events-none relative z-10 min-h-dvh">
	<nav class="pointer-events-none flex justify-between px-4 py-2">
		<div class="pointer-events-auto">
			<Button href="" variant="default">
				<Icon icon="akar-icons:github-fill" /> Github
			</Button>
		</div>
	</nav>

	{@render children()}
</div>
