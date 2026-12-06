<script lang="ts">
	import { tick, untrack, type Component } from 'svelte';
	import gsap from 'gsap';
	import { animate, hover } from 'motion';
	import PortfolioCover from '#lib/components/PortfolioCover.svelte';

	interface Props {
		activeKey: string;
		activeComponent?: Component;
		showCover: boolean;
		onCoverDismissed?: () => void;
	}

	let { activeKey, activeComponent, showCover, onCoverDismissed }: Props = $props();

	let sheetEl = $state<HTMLDivElement | null>(null);
	let backSheet1El = $state<HTMLDivElement | null>(null);
	let backSheet2El = $state<HTMLDivElement | null>(null);

	let displayedComponent = $state<Component | undefined>(untrack(() => activeComponent));
	let displayedShowCover = $state(untrack(() => showCover));
	let lastHandledKey = untrack(() => activeKey);
	let isTransitioning = false;

	function animateBackStackNudge() {
		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (reduced) return;

		if (backSheet1El) {
			animate(
				backSheet1El,
				{ x: [0, 5, 0], rotate: [-0.6, 0, -0.6] },
				{ type: 'spring', stiffness: 320, damping: 22 }
			);
		}
		if (backSheet2El) {
			animate(
				backSheet2El,
				{ x: [0, 3, 0], rotate: [0.7, 1.2, 0.7] },
				{ type: 'spring', stiffness: 280, damping: 24 }
			);
		}
	}

	function attachStackHover(el: HTMLElement) {
		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (reduced) return;

		const stopHover = hover(el, () => {
			if (isTransitioning) return;
			animate(
				el,
				{ y: -4 },
				{ type: 'spring', stiffness: 340, damping: 24 }
			);
			return () => {
				if (isTransitioning) return;
				animate(
					el,
					{ y: 0 },
					{ type: 'spring', stiffness: 300, damping: 26 }
				);
			};
		});

		return () => stopHover();
	}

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

		isTransitioning = true;
		gsap.killTweensOf(sheetEl);
		animateBackStackNudge();

		gsap.to(sheetEl, {
			x: 200,
			y: -10,
			rotation: 6,
			opacity: 0,
			force3D: false,
			duration: 0.34,
			ease: 'power3.in',
			onComplete: async () => {
				if (displayedShowCover) {
					displayedShowCover = false;
					onCoverDismissed?.();
				} else {
					displayedShowCover = nextShowCover;
				}

				displayedComponent = nextComponent;
				await tick();

				if (!sheetEl) {
					isTransitioning = false;
					return;
				}

				gsap.fromTo(
					sheetEl,
					{
						x: -20,
						y: -12,
						rotation: -1.5,
						opacity: 0
					},
					{
						x: 0,
						y: 0,
						rotation: 0,
						opacity: 1,
						force3D: false,
						duration: 0.42,
						ease: 'power3.out',
						clearProps: 'transform',
						onComplete: () => {
							isTransitioning = false;
						}
					}
				);
			}
		});
	});
</script>

<div class="relative mx-auto w-full max-w-xl py-4 select-none lg:max-w-2xl">
	<!-- Lapisan Kertas Belakang 2 (Shadow lembut) -->
	<div
		bind:this={backSheet2El}
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-0 top-4 bottom-4 rounded-sm bg-white p-1 shadow-[0_6px_16px_-4px_rgba(0,0,0,0.28)] transition-transform duration-300 {displayedShowCover
			? 'translate-x-3 translate-y-3 rotate-0'
			: 'translate-x-2.5 translate-y-2.5 rotate-[0.7deg]'}"
	>
		<div class="h-full w-full rounded-sm border-2 border-neutral-950/70 bg-white"></div>
	</div>

	<!-- Lapisan Kertas Belakang 1 (Shadow lembut) -->
	<div
		bind:this={backSheet1El}
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-0 top-4 bottom-4 rounded-sm bg-white p-1 shadow-[0_8px_18px_-4px_rgba(0,0,0,0.32)] transition-transform duration-300 {displayedShowCover
			? 'translate-x-1.5 translate-y-1.5 rotate-0'
			: 'translate-x-1.5 translate-y-1.5 rotate-[-0.6deg]'}"
	>
		<div class="h-full w-full rounded-sm border-2 border-neutral-950/85 bg-white"></div>
	</div>

	<!-- Kertas Paling Atas (Aktif — Soft Diffused Shadow) -->
	<div
		bind:this={sheetEl}
		class="relative z-10 min-h-120 rounded-sm bg-white p-1 shadow-[0_12px_28px_-6px_rgba(0,0,0,0.38)] sm:min-h-135 lg:min-h-150"
		{@attach attachStackHover}
	>
		<div class="relative flex min-h-118 flex-col rounded-sm border-2 border-neutral-950 bg-white p-6 sm:min-h-133 sm:p-8 lg:min-h-148 lg:p-10">
			{#if displayedShowCover}
				<PortfolioCover />
			{:else if displayedComponent}
				{@const DynamicComponent = displayedComponent}
				<DynamicComponent />
			{/if}

			<!-- Sudut lipatan kertas kanan bawah -->
			<div
				aria-hidden="true"
				class="pointer-events-none absolute -right-0.5 -bottom-0.5 h-6 w-6 border-t-2 border-l-2 border-neutral-950 bg-neutral-950"
				style="clip-path: polygon(0 100%, 100% 0, 0 0);"
			></div>
		</div>
	</div>
</div>
