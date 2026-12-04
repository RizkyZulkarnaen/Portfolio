<script lang="ts">
	import { onMount, tick } from 'svelte';
	import gsap from 'gsap';
	import { animate, hover, press } from 'motion';

	type PaperTheme = 'white' | 'grid' | 'lined';

	interface PaperScrap {
		id: number;
		xPct: number;
		yPct: number;
		size: number;
		shape: 'triangle' | 'diamond';
		fill: '#ffffff' | '#0a0a0a';
		baseRotate: number;
		depth: number;
	}

	interface BurstScrap {
		id: number;
		x: number;
		y: number;
		fill: '#ffffff' | '#0a0a0a';
		shape: 'triangle' | 'diamond';
		size: number;
	}

	interface CreaseRipple {
		id: number;
		x: number;
		y: number;
	}

	const PAPER_THEMES: { id: PaperTheme; label: string }[] = [
		// { id: 'white', label: 'Ink Paper' },
		{ id: 'grid', label: 'Sketch Grid' },
		{ id: 'lined', label: 'Notebook Ink' }
	];

	const INITIAL_SCRAPS: PaperScrap[] = [
		{ id: 1, xPct: 16, yPct: 22, size: 15, shape: 'triangle', fill: '#ffffff', baseRotate: -16, depth: 0.7 },
		{ id: 2, xPct: 68, yPct: 70, size: 14, shape: 'diamond', fill: '#0a0a0a', baseRotate: 24, depth: 0.75 }
	];

	const BURST_FILLS: ('#ffffff' | '#0a0a0a')[] = ['#ffffff', '#0a0a0a', '#ffffff'];

	let themeIndex = $state(0);
	let currentTheme = $derived(PAPER_THEMES[themeIndex]);

	let burstScraps = $state<BurstScrap[]>([]);
	let ripples = $state<CreaseRipple[]>([]);
	let nextEffectId = 1;

	let farLayerEl = $state<HTMLDivElement | null>(null);
	let midLayerEl = $state<HTMLDivElement | null>(null);
	let nearLayerEl = $state<HTMLDivElement | null>(null);
	let lightGlowEl = $state<HTMLDivElement | null>(null);
	let surfaceEl = $state<HTMLDivElement | null>(null);
	let scrapEls = $state<(HTMLDivElement | null)[]>([]);

	let reducedMotion = false;

	interface ScrapPhysics {
		ox: number;
		oy: number;
		vx: number;
		vy: number;
		rx: number;
		ry: number;
		rz: number;
	}

	const scrapStates: ScrapPhysics[] = INITIAL_SCRAPS.map(() => ({
		ox: 0,
		oy: 0,
		vx: 0,
		vy: 0,
		rx: 0,
		ry: 0,
		rz: 0
	}));

	let pointerX = 0;
	let pointerY = 0;
	let pointerVX = 0;
	let pointerVY = 0;
	let hasPointer = false;

	function triggerBreezeGust(strength = 1) {
		if (reducedMotion) return;
		scrapStates.forEach((st, idx) => {
			const dir = idx % 2 === 0 ? 1 : -1;
			st.vx += (Math.random() * 5 + 3) * strength * dir;
			st.vy += (Math.random() - 0.5) * 6 * strength;
			st.rz += (Math.random() * 45 + 15) * dir;
		});
	}

	async function spawnBurst(clientX: number, clientY: number, count = 3) {
		if (reducedMotion) return;

		const rippleId = nextEffectId++;
		ripples = [...ripples.slice(-3), { id: rippleId, x: clientX, y: clientY }];

		const newScraps: BurstScrap[] = Array.from({ length: count }, (_, i) => ({
			id: nextEffectId++,
			x: clientX,
			y: clientY,
			fill: BURST_FILLS[i % BURST_FILLS.length],
			shape: (['triangle', 'diamond'] as const)[i % 2],
			size: 10 + Math.random() * 6
		}));

		burstScraps = [...burstScraps.slice(-9), ...newScraps];

		await tick();

		const rippleNode = document.querySelector(`[data-ripple-id="${rippleId}"]`);
		if (rippleNode) {
			animate(
				rippleNode,
				{
					scale: [0.15, 1.25],
					opacity: [0.75, 0]
				},
				{
					duration: 0.68,
					ease: [0.16, 1, 0.3, 1]
				}
			).finished.then(() => {
				ripples = ripples.filter((r) => r.id !== rippleId);
			});
		}

		newScraps.forEach((scrap, index) => {
			const node = document.querySelector(`[data-burst-id="${scrap.id}"]`);
			if (!node) return;

			const angle = (Math.PI * 2 * index) / count + (Math.random() - 0.5) * 0.5;
			const dist = 38 + Math.random() * 56;
			const dx = Math.cos(angle) * dist;
			const dy = Math.sin(angle) * dist + 20;

			gsap.fromTo(
				node,
				{
					x: 0,
					y: 0,
					scale: 0.3,
					rotation: Math.random() * 90 - 45,
					rotationX: 0,
					rotationY: 0,
					opacity: 1
				},
				{
					x: dx,
					y: dy,
					scale: 1,
					rotation: (Math.random() - 0.5) * 260,
					rotationX: (Math.random() - 0.5) * 200,
					rotationY: (Math.random() - 0.5) * 200,
					opacity: 0,
					duration: 0.8 + Math.random() * 0.25,
					ease: 'power2.out',
					onComplete: () => {
						burstScraps = burstScraps.filter((b) => b.id !== scrap.id);
					}
				}
			);
		});
	}

	function cyclePaperTheme(ev?: Event) {
		ev?.stopPropagation();
		themeIndex = (themeIndex + 1) % PAPER_THEMES.length;
		triggerBreezeGust(1.3);

		if (surfaceEl && !reducedMotion) {
			animate(
				surfaceEl,
				{ opacity: [0.78, 1] },
				{ duration: 0.4, ease: [0.22, 1, 0.36, 1] }
			);
		}
	}

	function attachPaperLift(
		el: HTMLElement,
		options: { hoverRotate?: number; hoverY?: number; hoverScale?: number; burstCount?: number } = {}
	) {
		const {
			hoverRotate = 22,
			hoverY = -12,
			hoverScale = 1.1,
			burstCount = 3
		} = options;

		const stopHover = hover(el, () => {
			if (!reducedMotion) {
				animate(
					el,
					{
						y: hoverY,
						scale: hoverScale,
						rotate: hoverRotate
					},
					{
						type: 'spring',
						stiffness: 360,
						damping: 20
					}
				);
			}
			return () => {
				if (!reducedMotion) {
					animate(
						el,
						{
							y: 0,
							scale: 1,
							rotate: 0
						},
						{
							type: 'spring',
							stiffness: 280,
							damping: 22
						}
					);
				}
			};
		});

		const stopPress = press(el, (_target, event) => {
			if (!reducedMotion) {
				animate(
					el,
					{
						scale: 0.92,
						y: -2,
						rotate: -hoverRotate * 0.65
					},
					{
						type: 'spring',
						stiffness: 520,
						damping: 26
					}
				);
			}

			const rect = el.getBoundingClientRect();
			const cx = event.clientX || rect.left + rect.width / 2;
			const cy = event.clientY || rect.top + rect.height / 2;
			spawnBurst(cx, cy, burstCount);
			triggerBreezeGust(0.9);

			return () => {
				if (!reducedMotion) {
					animate(
						el,
						{
							scale: hoverScale,
							y: hoverY,
							rotate: hoverRotate
						},
						{
							type: 'spring',
							stiffness: 360,
							damping: 18
						}
					);
				}
			};
		});

		return () => {
			stopHover();
			stopPress();
		};
	}

	function attachCornerPeel(el: HTMLElement) {
		const flap = el.querySelector('[data-corner-flap]');
		const badge = el.querySelector('[data-corner-badge]');

		const stopHover = hover(el, () => {
			if (!reducedMotion) {
				if (flap) {
					animate(
						flap,
						{ scale: 1.22, x: -3, y: 3 },
						{ type: 'spring', stiffness: 360, damping: 22 }
					);
				}
				if (badge) {
					animate(
						badge,
						{ opacity: 1, x: -8, scale: 1 },
						{ type: 'spring', stiffness: 360, damping: 24 }
					);
				}
			}
			return () => {
				if (!reducedMotion) {
					if (flap) {
						animate(
							flap,
							{ scale: 1, x: 0, y: 0 },
							{ type: 'spring', stiffness: 280, damping: 24 }
						);
					}
					if (badge) {
						animate(
							badge,
							{ opacity: 0, x: 6, scale: 0.94 },
							{ duration: 0.2 }
						);
					}
				}
			};
		});

		const stopPress = press(el, () => {
			if (flap && !reducedMotion) {
				animate(
					flap,
					{ scale: 0.9, rotate: -6 },
					{ type: 'spring', stiffness: 520, damping: 25 }
				);
			}
			return () => {
				if (flap && !reducedMotion) {
					animate(
						flap,
						{ scale: 1.18, rotate: 0 },
						{ type: 'spring', stiffness: 350, damping: 20 }
					);
				}
			};
		});

		return () => {
			stopHover();
			stopPress();
		};
	}

	onMount(() => {
		reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		pointerX = window.innerWidth * 0.5;
		pointerY = window.innerHeight * 0.5;

		const ctx = gsap.context(() => {
			if (reducedMotion) return;

			gsap.from('[data-paper-cutout]', {
				opacity: 0,
				y: 20,
				scale: 0.94,
				duration: 0.9,
				stagger: 0.14,
				ease: 'power3.out'
			});

			gsap.utils.toArray<HTMLElement>('[data-paper-sway]').forEach((node, index) => {
				gsap.to(node, {
					y: index % 2 === 0 ? -10 : 9,
					x: index % 2 === 0 ? 5 : -5,
					rotation: index % 2 === 0 ? 3.5 : -2.5,
					duration: 4.4 + index * 0.7,
					repeat: -1,
					yoyo: true,
					ease: 'sine.inOut'
				});
			});

			gsap.utils.toArray<HTMLElement>('[data-scrap-float]').forEach((node, index) => {
				gsap.to(node, {
					y: (index % 2 === 0 ? 1 : -1) * 8,
					x: (index % 2 === 0 ? -1 : 1) * 5,
					rotation: (index % 2 === 0 ? 1 : -1) * 7,
					duration: 3.8 + index * 0.8,
					repeat: -1,
					yoyo: true,
					ease: 'sine.inOut',
					delay: index * 0.2
				});
			});
		});

		const farX = farLayerEl ? gsap.quickTo(farLayerEl, 'x', { duration: 1.0, ease: 'power3.out' }) : null;
		const farY = farLayerEl ? gsap.quickTo(farLayerEl, 'y', { duration: 1.0, ease: 'power3.out' }) : null;

		const midX = midLayerEl ? gsap.quickTo(midLayerEl, 'x', { duration: 0.75, ease: 'power3.out' }) : null;
		const midY = midLayerEl ? gsap.quickTo(midLayerEl, 'y', { duration: 0.75, ease: 'power3.out' }) : null;
		const midRX = midLayerEl ? gsap.quickTo(midLayerEl, 'rotationX', { duration: 0.85, ease: 'power3.out' }) : null;
		const midRY = midLayerEl ? gsap.quickTo(midLayerEl, 'rotationY', { duration: 0.85, ease: 'power3.out' }) : null;

		const nearX = nearLayerEl ? gsap.quickTo(nearLayerEl, 'x', { duration: 0.55, ease: 'power3.out' }) : null;
		const nearY = nearLayerEl ? gsap.quickTo(nearLayerEl, 'y', { duration: 0.55, ease: 'power3.out' }) : null;

		const glowX = lightGlowEl ? gsap.quickTo(lightGlowEl, 'x', { duration: 0.9, ease: 'power2.out' }) : null;
		const glowY = lightGlowEl ? gsap.quickTo(lightGlowEl, 'y', { duration: 0.9, ease: 'power2.out' }) : null;

		const onPointerMove = (e: PointerEvent) => {
			const w = window.innerWidth || 1;
			const h = window.innerHeight || 1;

			if (!hasPointer) {
				pointerX = e.clientX;
				pointerY = e.clientY;
				hasPointer = true;
			}

			pointerVX = Math.max(-40, Math.min(40, e.clientX - pointerX));
			pointerVY = Math.max(-40, Math.min(40, e.clientY - pointerY));
			pointerX = e.clientX;
			pointerY = e.clientY;

			if (reducedMotion) return;

			const nx = e.clientX / w - 0.5;
			const ny = e.clientY / h - 0.5;

			farX?.(-nx * 14);
			farY?.(-ny * 10);

			midX?.(-nx * 26);
			midY?.(-ny * 18);
			midRX?.(ny * 3);
			midRY?.(-nx * 3.5);

			nearX?.(-nx * 40);
			nearY?.(-ny * 28);

			glowX?.(e.clientX - w * 0.5);
			glowY?.(e.clientY - h * 0.5);
		};

		const onPointerDown = (e: PointerEvent) => {
			if (e.button !== 0 || reducedMotion) return;
			const target = e.target as HTMLElement | null;
			if (!target) return;

			if (target.closest('button, a, input, textarea, select, [role="button"], [data-paper-interactive]')) {
				return;
			}

			spawnBurst(e.clientX, e.clientY, 3);
		};

		const tickPhysics = () => {
			if (reducedMotion) return;
			const w = window.innerWidth || 1;
			const h = window.innerHeight || 1;
			const radius = 165;

			for (let i = 0; i < INITIAL_SCRAPS.length; i++) {
				const el = scrapEls[i];
				const st = scrapStates[i];
				const cfg = INITIAL_SCRAPS[i];
				if (!el) continue;

				if (hasPointer) {
					const homeX = (cfg.xPct / 100) * w;
					const homeY = (cfg.yPct / 100) * h;
					const curX = homeX + st.ox;
					const curY = homeY + st.oy;
					const dx = curX - pointerX;
					const dy = curY - pointerY;
					const dist = Math.hypot(dx, dy);

					if (dist < radius && dist > 0.01) {
						const falloff = 1 - dist / radius;
						const push = falloff * falloff * 2.1 * cfg.depth;
						st.vx += (dx / dist) * push + pointerVX * 0.045 * falloff;
						st.vy += (dy / dist) * push + pointerVY * 0.045 * falloff;
						st.rx += (dy / radius) * falloff * 18;
						st.ry += (dx / radius) * falloff * 18;
						st.rz += (pointerVX * 0.14 - pointerVY * 0.08) * falloff;
					}
				}

				st.vx += -st.ox * 0.018;
				st.vy += -st.oy * 0.018;
				st.vx *= 0.88;
				st.vy *= 0.88;
				st.ox += st.vx;
				st.oy += st.vy;

				st.rx *= 0.9;
				st.ry *= 0.9;
				st.rz *= 0.92;

				gsap.set(el, {
					x: st.ox,
					y: st.oy,
					rotationX: st.rx,
					rotationY: st.ry,
					rotationZ: cfg.baseRotate + st.rz
				});
			}

			pointerVX *= 0.82;
			pointerVY *= 0.82;
		};

		window.addEventListener('pointermove', onPointerMove, { passive: true });
		window.addEventListener('pointerdown', onPointerDown);
		gsap.ticker.add(tickPhysics);

		return () => {
			window.removeEventListener('pointermove', onPointerMove);
			window.removeEventListener('pointerdown', onPointerDown);
			gsap.ticker.remove(tickPhysics);
			ctx.revert();
		};
	});
</script>

<!-- Clean Interactive Ink-Line Paper Background -->
<div
	class="pointer-events-none fixed inset-0 z-0 overflow-hidden select-none"
	style="perspective: 1100px;"
	aria-hidden="false"
>
	<!-- Base Crisp White Paper Surface + Pattern Mode -->
	<div
		bind:this={surfaceEl}
		class="paper-surface absolute inset-0 transition-colors duration-500"
		data-paper-theme={currentTheme.id}
	></div>

	<!-- Subtle Pure-White Paper Highlight Following Pointer -->
	<div
		bind:this={lightGlowEl}
		class="absolute left-1/2 top-1/2 h-[216] w-[216] -translate-x-1/2 -translate-y-1/2 rounded-full opacity-75 will-change-transform"
		style="background: radial-gradient(circle, rgba(255, 255, 255, 0.95) 0%, rgba(255, 255, 255, 0.25) 45%, transparent 72%);"
	></div>

	<!-- Subtle Paper Grain Texture -->
	<svg class="pointer-events-none absolute h-0 w-0" aria-hidden="true">
		<defs>
			<filter id="cotton-paper-grain" x="0%" y="0%" width="100%" height="100%">
				<feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves="3" stitchTiles="stitch" result="noise" />
				<feColorMatrix type="saturate" values="0" in="noise" result="grayNoise" />
				<feComponentTransfer in="grayNoise" result="softGrain">
					<feFuncA type="linear" slope="0.05" />
				</feComponentTransfer>
			</filter>
		</defs>
	</svg>
	<div
		class="pointer-events-none absolute inset-0 opacity-65 mix-blend-multiply"
		style="filter: url(#cotton-paper-grain);"
	></div>

	<!-- LAYER 1: Far Desk Layered Ink-Bordered Paper Sheets -->
	<div bind:this={farLayerEl} class="pointer-events-none absolute -inset-8 will-change-transform">
		<!-- Top-left ink-bordered sheet with hatched masking tape -->
		<div
			data-paper-cutout
			class="absolute -left-10 -top-8 h-64 w-80 -rotate-6 rounded-sm bg-white p-1 shadow-[6px_6px_0_rgba(10,10,10,0.08)] sm:h-80 sm:w-md"
		>
			<div class="relative h-full w-full rounded-sm border-2 border-neutral-950/75 bg-white">
				<div
					class="absolute -bottom-3.5 right-12 h-6 w-20 rotate-12 border-2 border-neutral-950/80 bg-white"
					style="background-image: repeating-linear-gradient(-45deg, transparent, transparent 4px, rgba(10,10,10,0.18) 4px, rgba(10,10,10,0.18) 5.5px);"
				></div>
			</div>
		</div>

		<!-- Bottom-right ink-bordered zine sheet -->
		<div
			data-paper-cutout
			class="absolute -bottom-16 -right-14 h-64 w-72 rotate-12 rounded-sm bg-white p-1 shadow-[6px_6px_0_rgba(10,10,10,0.08)] sm:h-80 sm:w-96"
		>
			<div class="h-full w-full rounded-sm border-2 border-neutral-950/65 bg-white">
				<div class="mt-8 space-y-5 px-8">
					<div class="h-0.5 w-full rounded-full bg-neutral-950/20"></div>
					<div class="h-0.5 w-4/5 rounded-full bg-neutral-950/20"></div>
				</div>
			</div>
		</div>
	</div>

	<!-- LAYER 2: Top-Left Writing Memo Board + Single Origami Star -->
	<div
		bind:this={midLayerEl}
		class="pointer-events-none absolute inset-0 will-change-transform"
		style="transform-style: preserve-3d;"
	>
		<!-- Sticker-Style Taped Writing Memo Card (Top-Left) -->
		<div
			data-paper-cutout
			class="pointer-events-none absolute left-[4%] top-[24%] hidden md:block lg:left-[6%]"
		>
			<div data-paper-sway>
				<button
					type="button"
					data-paper-interactive
					aria-label="Taped paper note card decoration"
					class="pointer-events-auto relative cursor-pointer text-left focus-visible:outline-2 focus-visible:outline-neutral-950"
					{@attach (el) => attachPaperLift(el, { hoverRotate: 6, hoverY: -10, hoverScale: 1.07, burstCount: 3 })}
				>
					<!-- Ink-Outlined Tape -->
					<div
						class="absolute -top-3 left-1/2 z-20 h-4 w-14 -translate-x-1/2 -rotate-3 border-2 border-neutral-950 bg-white"
						style="background-image: repeating-linear-gradient(-45deg, transparent, transparent 3px, rgba(10,10,10,0.2) 3px, rgba(10,10,10,0.2) 4.5px);"
					></div>
					<!-- Outer White Sticker Rim + Inner Ink Border -->
					<div class="-rotate-3 rounded-sm bg-white p-1 shadow-[5px_5px_0_rgba(10,10,10,0.18)]">
						<div class="relative h-28 w-24 rounded-sm border-2 border-neutral-950 bg-white p-3">
							<div class="mt-2 space-y-2.5">
								<div class="h-0.5 w-full rounded-full bg-neutral-950"></div>
								<div class="h-0.5 w-5/6 rounded-full bg-neutral-950"></div>
								<div class="h-0.5 w-4/5 rounded-full bg-neutral-950"></div>
								<div class="h-0.5 w-2/3 rounded-full bg-neutral-950"></div>
							</div>
							<!-- Bold Ink Folded Corner -->
							<div
								class="absolute -bottom-0.5 -right-0.5 h-4 w-4 border-l-2 border-t-2 border-neutral-950 bg-neutral-950"
								style="clip-path: polygon(0 100%, 100% 0, 0 0);"
							></div>
						</div>
					</div>
				</button>
			</div>
		</div>
	</div>

	<!-- LAYER 3: Minimal Floating Ink-Outlined Paper Particles (2 Pieces) -->
	<div
		bind:this={nearLayerEl}
		class="pointer-events-none absolute inset-0 will-change-transform"
		style="transform-style: preserve-3d;"
	>
		{#each INITIAL_SCRAPS as scrap, i (scrap.id)}
			<div
				bind:this={scrapEls[i]}
				class="pointer-events-none absolute will-change-transform"
				style={`left: ${scrap.xPct}%; top: ${scrap.yPct}%; transform: rotate(${scrap.baseRotate}deg);`}
			>
				<div data-scrap-float>
					{#if scrap.shape === 'triangle'}
						<svg
							width={scrap.size}
							height={scrap.size}
							viewBox="0 0 24 24"
							fill="none"
							class="drop-shadow-[2px_3px_0_rgba(10,10,10,0.14)]"
						>
							<polygon
								points="12,3 21,20 3,20"
								fill={scrap.fill}
								stroke="#0a0a0a"
								stroke-width="2"
								stroke-linejoin="round"
							/>
						</svg>
					{:else}
						<svg
							width={scrap.size}
							height={scrap.size}
							viewBox="0 0 24 24"
							fill="none"
							class="drop-shadow-[2px_3px_0_rgba(10,10,10,0.14)]"
						>
							<polygon
								points="12,2.5 21.5,12 12,21.5 2.5,12"
								fill={scrap.fill}
								stroke="#0a0a0a"
								stroke-width="2"
								stroke-linejoin="round"
							/>
						</svg>
					{/if}
				</div>
			</div>
		{/each}
	</div>

	<!-- Click-Anywhere Bold Ink Crease Ripples (Motion) -->
	{#each ripples as ripple (ripple.id)}
		<div
			data-ripple-id={ripple.id}
			class="pointer-events-none fixed h-24 w-24 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-neutral-950/55"
			style={`left: ${ripple.x}px; top: ${ripple.y}px;`}
		></div>
	{/each}

	<!-- Click-Anywhere Burst Ink-Line Paper Confetti (GSAP) -->
	{#each burstScraps as b (b.id)}
		<div
			data-burst-id={b.id}
			class="pointer-events-none fixed -translate-x-1/2 -translate-y-1/2 will-change-transform"
			style={`left: ${b.x}px; top: ${b.y}px;`}
		>
			{#if b.shape === 'triangle'}
				<svg width={b.size} height={b.size} viewBox="0 0 20 20" fill="none">
					<polygon points="10,2 18,17 2,17" fill={b.fill} stroke="#0a0a0a" stroke-width="2" stroke-linejoin="round" />
				</svg>
			{:else}
				<svg width={b.size} height={b.size} viewBox="0 0 20 20" fill="none">
					<polygon points="10,2 18,10 10,18 2,10" fill={b.fill} stroke="#0a0a0a" stroke-width="2" stroke-linejoin="round" />
				</svg>
			{/if}
		</div>
	{/each}

	<!-- Interactive Top-Right Dog-Ear Page Peel (Matches Comic Dialog Card Style) -->
	<button
		type="button"
		data-paper-interactive
		onclick={cyclePaperTheme}
		aria-label={`Switch paper texture (current: ${currentTheme.label})`}
		title={`Paper style: ${currentTheme.label} — click to switch`}
		class="pointer-events-auto fixed right-0 top-0 z-20 h-16 w-16 cursor-pointer overflow-visible focus-visible:outline-2 focus-visible:outline-neutral-950"
		{@attach attachCornerPeel}
	>
		<!-- Revealed Solid Ink Underlay -->
		<span
			class="pointer-events-none absolute right-0 top-0 h-14 w-14 bg-neutral-950"
			style="clip-path: polygon(0 0, 100% 0, 100% 100%);"
		></span>

		<!-- Folded Page Flap with Bold Ink Outline -->
		<svg
			data-corner-flap
			width="56"
			height="56"
			viewBox="0 0 56 56"
			fill="none"
			class="pointer-events-none absolute right-0 top-0 origin-top-right drop-shadow-[-3px_4px_0_rgba(10,10,10,0.2)]"
		>
			<polygon
				points="2,2 54,54 2,54"
				fill="#ffffff"
				stroke="#0a0a0a"
				stroke-width="2.5"
				stroke-linejoin="round"
			/>
		</svg>

		<!-- Sticker-Style Label Badge on Hover -->
		<span
			data-corner-badge
			class="pointer-events-none absolute right-14 top-3 whitespace-nowrap rounded-sm bg-white p-0.5 opacity-0 shadow-[3px_3px_0_#0a0a0a]"
		>
			<span class="block rounded-sm border-2 border-neutral-950 bg-white px-2.5 py-0.5 text-[11px] font-semibold tracking-wide text-neutral-950">
				{currentTheme.label}
			</span>
		</span>
	</button>
</div>

<style>
	.paper-surface[data-paper-theme='white'] {
		background-color: #f8f8f8;
		background-image: radial-gradient(circle at 42% 34%, #ffffff 0%, #f8f8f8 65%, #efefef 100%);
	}

	.paper-surface[data-paper-theme='grid'] {
		background-color: #fafafa;
		background-image:
			linear-gradient(to right, rgba(10, 10, 10, 0.14) 1px, transparent 1px),
			linear-gradient(to bottom, rgba(10, 10, 10, 0.14) 1px, transparent 1px),
			linear-gradient(to right, rgba(10, 10, 10, 0.06) 1px, transparent 1px),
			linear-gradient(to bottom, rgba(10, 10, 10, 0.06) 1px, transparent 1px);
		background-size:
			120px 120px,
			120px 120px,
			24px 24px,
			24px 24px;
	}

	.paper-surface[data-paper-theme='lined'] {
		background-color: #fafafa;
		background-image:
			linear-gradient(to right, transparent 60px, rgba(10, 10, 10, 0.25) 60px, rgba(10, 10, 10, 0.25) 61.5px, transparent 61.5px, transparent 65px, rgba(10, 10, 10, 0.14) 65px, rgba(10, 10, 10, 0.14) 66.5px, transparent 66.5px),
			repeating-linear-gradient(to bottom, transparent 0px, transparent 31px, rgba(10, 10, 10, 0.14) 31px, rgba(10, 10, 10, 0.14) 32px);
	}
</style>
