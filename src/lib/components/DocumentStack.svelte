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
	let backSheet3El = $state<HTMLDivElement | null>(null);

	// Gunakan untrack() untuk mengambil nilai awal prop tanpa memicu warning Svelte 5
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
				{ x: [0, 8, 0], rotate: [-2.5, -1, -2.5] },
				{ type: 'spring', stiffness: 300, damping: 18 }
			);
		}
		if (backSheet2El) {
			animate(
				backSheet2El,
				{ x: [0, 5, 0], rotate: [3, 4.2, 3] },
				{ type: 'spring', stiffness: 260, damping: 20 }
			);
		}
		if (backSheet3El) {
			animate(
				backSheet3El,
				{ y: [0, 3, 0], rotate: [-1.2, -0.5, -1.2] },
				{ type: 'spring', stiffness: 240, damping: 22 }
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
				{ y: -4, rotate: -0.6 },
				{ type: 'spring', stiffness: 320, damping: 22 }
			);
			return () => {
				if (isTransitioning) return;
				animate(
					el,
					{ y: 0, rotate: 0 },
					{ type: 'spring', stiffness: 280, damping: 24 }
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

		// 1. Geser kertas dokumen aktif ke arah kanan (GSAP)
		gsap.to(sheetEl, {
			x: 220,
			y: -14,
			rotation: 9,
			opacity: 0,
			scale: 0.96,
			duration: 0.36,
			ease: 'power3.in',
			onComplete: async () => {
				// Setelah Portfolio digeser, pastikan tidak pernah muncul lagi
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

				// 2. Kertas dokumen baru turun/masuk ke posisi paling atas tumpukan
				gsap.fromTo(
					sheetEl,
					{
						x: -24,
						y: -16,
						rotation: -2.5,
						opacity: 0,
						scale: 0.97
					},
					{
						x: 0,
						y: 0,
						rotation: 0,
						opacity: 1,
						scale: 1,
						duration: 0.44,
						ease: 'power3.out',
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
	<!-- Lapisan Kertas Belakang 3 (Paling Bawah) -->
	<div
		bind:this={backSheet3El}
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-3 top-6 bottom-2 -rotate-1 rounded-sm bg-white p-1 shadow-[5px_6px_0_rgba(10,10,10,0.1)]"
	>
		<div class="h-full w-full rounded-sm border-2 border-neutral-950/60 bg-white"></div>
	</div>

	<!-- Lapisan Kertas Belakang 2 -->
	<div
		bind:this={backSheet2El}
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-2 top-5 bottom-3 rotate-3 rounded-sm bg-white p-1 shadow-[5px_6px_0_rgba(10,10,10,0.12)]"
	>
		<div class="h-full w-full rounded-sm border-2 border-neutral-950/75 bg-white">
			<div class="mt-10 space-y-4 px-8 opacity-25">
				<div class="h-0.5 w-1/3 rounded-full bg-neutral-950"></div>
				<div class="h-0.5 w-2/3 rounded-full bg-neutral-950"></div>
			</div>
		</div>
	</div>

	<!-- Lapisan Kertas Belakang 1 -->
	<div
		bind:this={backSheet1El}
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-1 top-4 bottom-4 -rotate-2 rounded-sm bg-white p-1 shadow-[5px_6px_0_rgba(10,10,10,0.14)]"
	>
		<div class="h-full w-full rounded-sm border-2 border-neutral-950/85 bg-white"></div>
	</div>

	<!-- Kertas Paling Atas (Aktif) -->
	<div
		bind:this={sheetEl}
		class="relative z-10 min-h-120 rounded-sm bg-white p-1 shadow-[6px_7px_0_rgba(10,10,10,0.18)] will-change-transform sm:min-h-135 lg:min-h-150"
		{@attach attachStackHover}
	>
		<!-- Selotip kertas di bagian atas dokumen -->
		<div
			aria-hidden="true"
			class="pointer-events-none absolute -top-3.5 left-1/2 z-20 h-6 w-24 -translate-x-1/2 -rotate-2 border-2 border-neutral-950 bg-white"
			style="background-image: repeating-linear-gradient(-45deg, transparent, transparent 3px, rgba(10,10,10,0.2) 3px, rgba(10,10,10,0.2) 4.5px);"
		></div>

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
