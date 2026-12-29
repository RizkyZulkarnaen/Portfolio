<script lang="ts">
	import { tick, untrack, type Component } from 'svelte';
	import gsap from 'gsap';
	import PortfolioCover from '#lib/components/PortfolioCover.svelte';

	interface Props {
		activeKey: string;
		activeComponent?: Component;
		showCover: boolean;
		onCoverDismissed?: () => void;
	}

	let { activeKey, activeComponent, showCover, onCoverDismissed }: Props = $props();

	let sheetEl = $state<HTMLDivElement | null>(null);

	let displayedComponent = $state<Component | undefined>(untrack(() => activeComponent));
	let displayedShowCover = $state(untrack(() => showCover));
	let lastHandledKey = untrack(() => activeKey);

	$effect(() => {
		const targetKey = activeKey;
		const nextComponent = activeComponent;
		const nextShowCover = showCover;

		if (targetKey === lastHandledKey) return;
		lastHandledKey = targetKey;

		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

		if (!sheetEl || reduced) {
			if (displayedShowCover) {
				displayedShowCover = false;
				onCoverDismissed?.();
			} else {
				displayedShowCover = nextShowCover;
			}
			displayedComponent = nextComponent;
			return;
		}

		gsap.killTweensOf(sheetEl);

		gsap.to(sheetEl, {
			y: 8,
			opacity: 0,
			force3D: false,
			duration: 0.22,
			ease: 'power2.in',
			onComplete: async () => {
				if (displayedShowCover) {
					displayedShowCover = false;
					onCoverDismissed?.();
				} else {
					displayedShowCover = nextShowCover;
				}

				displayedComponent = nextComponent;
				await tick();

				if (!sheetEl) return;

				gsap.fromTo(
					sheetEl,
					{
						y: -10,
						opacity: 0
					},
					{
						y: 0,
						opacity: 1,
						force3D: false,
						duration: 0.32,
						ease: 'power2.out',
						clearProps: 'transform,opacity'
					}
				);
			}
		});
	});
</script>

<div class="relative mx-auto w-full max-w-xl lg:max-w-2xl">
	<!-- Panel datar dengan garis tipis -->
	<div bind:this={sheetEl} class="relative border border-rule bg-paper-raised">
		<div class="flex min-h-118 flex-col p-6 sm:min-h-133 sm:p-8 lg:min-h-148 lg:p-10">
			{#if displayedShowCover}
				<PortfolioCover />
			{:else if displayedComponent}
				{@const DynamicComponent = displayedComponent}
				<DynamicComponent />
			{/if}
		</div>
	</div>
</div>
