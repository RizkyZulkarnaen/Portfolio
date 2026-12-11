<script lang="ts">
	import { onMount, tick } from 'svelte';
	import gsap from 'gsap';
	import * as Dialog from '#lib/components/ui/dialog/index.js';
	import type { Picture } from '@sveltejs/enhanced-img';
	import ImageDiagnosa from '#lib/assets/images/P-Diagnosa.png?enhanced';
	import ImageANRP from '#lib/assets/images/P-ANRP.png?enhanced'

	interface ProjectItem {
		id: string;
		name: string;
		role: string;
		year: string;
		createdAt: string;
		description: string;
		githubUrl: string;
		tags: string[];
		image?: Picture;
	}

	interface Props {
		projects?: ProjectItem[];
		sectionNumber?: string;
		totalSections?: string;
	}

	const DEFAULT_PROJECTS: ProjectItem[] = [
		{
			id: 'diagnosa',
			name: 'Diagnosa Diabetes',
			role: 'Fullstack — WEB',
			year: '2024',
			createdAt: 'Dibuat Maret 2024',
			image: ImageDiagnosa,
			description:
				'Aplikasi berbasis website untuk diagnosa penyakit diabetes menggunakan metode fuzzy logic.',
			githubUrl: 'https://github.com/RizkyZulkarnaen/Fuzzy-logic',
			tags: ['PHP', 'MVC', 'MySQL', 'TailwindCSS']
		},
		{
			id: 'anrp',
			name: 'Plate ANRP',
			role: 'Software — Desktop',
			year: '2023',
			createdAt: 'Dibuat Agustus 2023',
			image: ImageANRP,
			description:
				'Sistem deteksi dan ekstrasi text pada plat nomor kendaraan menggunakan metode efficientdet-lite dan tesseract-OCR ',
			githubUrl: '',
			tags: ['Python', 'TensorFlow', 'Numpy', 'GTK3']
		},
		{
			id: 'keuangan-yayasan',
			name: 'Sistem Keuangan Yayasan',
			role: 'Fullstack — WEB',
			year: '2024',
			createdAt: 'Dibuat',
			image: undefined,
			description:
				'Sistem manajemen keuangan berbasis website untuk yayasan pendidikan SD sampai SMA, mencakup pencatatan transaksi, laporan keuangan, dan perhitungan neraca secara otomatis',
			githubUrl: '',
			tags: ['Django', 'Tailwind CSS', 'Node.js', 'Python']
		},
	];

	let { projects = DEFAULT_PROJECTS, sectionNumber = '02', totalSections = '04' }: Props = $props();

	let containerEl = $state<HTMLDivElement>();
	let modalCardInnerEl = $state<HTMLDivElement>();

	let activeIndex = $state(0);
	let dragOffsetX = $state(0);
	let isDragging = $state(false);
	let isEntering = $state(true);

	let detailOpen = $state(false);
	let selectedIndex = $state(0);

	// State rotasi 360° fleksibel pada tampilan hover full
	let rotationY = $state(0);
	let isRotatingCard = $state(false);

	// Tracking gestur horizontal
	let stackStartX = 0;
	let stackStartY = 0;
	let stackMoved = false;
	let wheelLock = false;

	// Tracking gestur rotasi 360° pada overlay
	let rotateStartX = 0;
	let rotateStartAngle = 0;
	let rotateLastX = 0;
	let rotateLastTime = 0;
	let rotateVelocity = 0;
	let rotateMoved = false;

	const currentProject = $derived(projects[activeIndex] ?? projects[0]);
	const selectedProject = $derived(projects[selectedIndex] ?? projects[0]);

	const normalizedAngle = $derived.by(() => {
		return ((Math.round(rotationY) % 360) + 360) % 360;
	});

	const isShowingBack = $derived(normalizedAngle > 90 && normalizedAngle < 270);

	function reducedMotion() {
		return (
			typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches
		);
	}

	function getRelativeOffset(idx: number, current: number, total: number): number {
		let diff = idx - current;
		if (diff > total / 2) diff -= total;
		if (diff < -total / 2) diff += total;
		return diff;
	}

	function stepCard(direction: 1 | -1) {
		const total = projects.length;
		if (total <= 1) return;
		activeIndex = (activeIndex + direction + total) % total;
	}

	function getSleeveClasses(offset: number) {
		if (offset === 0) {
			return 'z-30 translate-x-0 translate-y-0 rotate-0 scale-100 opacity-100 shadow-[0_14px_28px_-6px_rgba(0,0,0,0.22)]';
		}
		if (offset === -1) {
			return 'z-20 -translate-x-[54px] min-[400px]:-translate-x-[68px] sm:-translate-x-[104px] lg:-translate-x-[116px] translate-y-1.5 -rotate-[2.5deg] scale-[0.85] opacity-90 shadow-[0_8px_18px_-6px_rgba(0,0,0,0.14)]';
		}
		if (offset === 1) {
			return 'z-20 translate-x-[54px] min-[400px]:translate-x-[68px] sm:translate-x-[104px] lg:translate-x-[116px] translate-y-1.5 rotate-[2.5deg] scale-[0.85] opacity-90 shadow-[0_8px_18px_-6px_rgba(0,0,0,0.14)]';
		}
		return 'z-10 translate-x-0 translate-y-2 rotate-0 scale-[0.76] opacity-0 pointer-events-none';
	}

	function finishEntranceImmediately() {
		if (!isEntering) return;
		isEntering = false;
		if (containerEl) {
			const cards = containerEl.querySelectorAll<HTMLElement>('.project-photo-card');
			gsap.killTweensOf(cards);
			gsap.set(cards, { clearProps: 'transform,opacity' });
		}
	}

	function handleStackPointerDown(e: PointerEvent) {
		finishEntranceImmediately();
		isDragging = true;
		stackMoved = false;
		stackStartX = e.clientX;
		stackStartY = e.clientY;
		dragOffsetX = 0;

		try {
			(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
		} catch {
			// Abaikan jika pointer capture tidak didukung
		}
	}

	function handleStackPointerMove(e: PointerEvent) {
		if (!isDragging) return;

		const dx = e.clientX - stackStartX;
		const dy = e.clientY - stackStartY;

		if (Math.abs(dx) > 6 || Math.abs(dy) > 6) {
			stackMoved = true;
		}

		dragOffsetX = Math.max(-75, Math.min(75, dx));
	}

	function handleStackPointerUp(e: PointerEvent, clickedIdx: number, offset: number) {
		if (!isDragging) return;
		isDragging = false;

		try {
			(e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
		} catch {
			// Abaikan
		}

		const finalDx = dragOffsetX;
		dragOffsetX = 0;

		if (!stackMoved) {
			if (offset === 0) {
				openDetail(clickedIdx);
			} else if (offset === -1 || offset === 1) {
				activeIndex = clickedIdx;
			}
			return;
		}

		if (Math.abs(finalDx) > 36) {
			stepCard(finalDx < 0 ? 1 : -1);
		}
	}

	function handleStackWheel(e: WheelEvent) {
		if (projects.length <= 1) return;
		const delta = Math.abs(e.deltaX) > Math.abs(e.deltaY) ? e.deltaX : e.deltaY;
		if (Math.abs(delta) < 12) return;

		e.preventDefault();
		finishEntranceImmediately();
		if (wheelLock) return;

		wheelLock = true;
		stepCard(delta > 0 ? 1 : -1);
		setTimeout(() => {
			wheelLock = false;
		}, 360);
	}

	async function openDetail(index: number) {
		selectedIndex = index;
		rotationY = 0;
		detailOpen = true;
		await tick();

		if (modalCardInnerEl) {
			gsap.set(modalCardInnerEl, { rotationY: 0 });
		}
	}

	function handleRotatePointerDown(e: PointerEvent) {
		if ((e.target as HTMLElement).closest('a')) return;

		isRotatingCard = true;
		rotateMoved = false;
		rotateStartX = e.clientX;
		rotateStartAngle = rotationY;
		rotateLastX = e.clientX;
		rotateLastTime = performance.now();
		rotateVelocity = 0;

		if (modalCardInnerEl) {
			gsap.killTweensOf(modalCardInnerEl);
		}

		try {
			(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
		} catch {
			// Abaikan
		}
	}

	function handleRotatePointerMove(e: PointerEvent) {
		if (!isRotatingCard || !modalCardInnerEl) return;

		const dx = e.clientX - rotateStartX;
		if (Math.abs(dx) > 5) {
			rotateMoved = true;
		}

		const now = performance.now();
		const dt = Math.max(8, now - rotateLastTime);
		rotateVelocity = ((e.clientX - rotateLastX) / dt) * 16;
		rotateLastX = e.clientX;
		rotateLastTime = now;

		rotationY = rotateStartAngle + dx * 0.95;
		gsap.set(modalCardInnerEl, { rotationY });
	}

	function handleRotatePointerUp(e: PointerEvent) {
		if (!isRotatingCard) return;
		isRotatingCard = false;

		try {
			(e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
		} catch {
			// Abaikan
		}

		if (!modalCardInnerEl) return;

		if (!rotateMoved) {
			const targetAngle = rotationY + 180;
			const proxy = { angle: rotationY };
			gsap.to(proxy, {
				angle: targetAngle,
				duration: 0.55,
				ease: 'power3.out',
				onUpdate: () => {
					rotationY = proxy.angle;
					if (modalCardInnerEl) gsap.set(modalCardInnerEl, { rotationY });
				}
			});
			return;
		}

		if (Math.abs(rotateVelocity) > 0.8 && !reducedMotion()) {
			const momentumAngle = rotationY + rotateVelocity * 6;
			const proxy = { angle: rotationY };
			gsap.to(proxy, {
				angle: momentumAngle,
				duration: 0.45,
				ease: 'power2.out',
				onUpdate: () => {
					rotationY = proxy.angle;
					if (modalCardInnerEl) gsap.set(modalCardInnerEl, { rotationY });
				}
			});
		}
	}

	function handleRotateWheel(e: WheelEvent) {
		if (!modalCardInnerEl) return;
		const delta = Math.abs(e.deltaX) > Math.abs(e.deltaY) ? e.deltaX : e.deltaY;
		if (Math.abs(delta) < 2) return;

		e.preventDefault();
		gsap.killTweensOf(modalCardInnerEl);
		rotationY += delta * 0.35;
		gsap.set(modalCardInnerEl, { rotationY });
	}

	onMount(() => {
		if (!containerEl) return;

		const paths = containerEl.querySelectorAll<SVGPathElement>('.ink-stroke');
		const centerCard = containerEl.querySelector<HTMLElement>('.project-photo-card[data-offset="0"]');
		const sideCards = containerEl.querySelectorAll<HTMLElement>(
			'.project-photo-card[data-offset="-1"], .project-photo-card[data-offset="1"]'
		);

		if (reducedMotion()) {
			paths.forEach((path) => gsap.set(path, { strokeDashoffset: 0 }));
			isEntering = false;
			return;
		}

		const ctx = gsap.context(() => {
			paths.forEach((path) => {
				const len = path.getTotalLength();
				gsap.set(path, { strokeDasharray: len, strokeDashoffset: len });
			});

			const tl = gsap.timeline({
				defaults: { ease: 'power3.out' },
				onComplete: () => {
					gsap.set([centerCard, ...sideCards].filter(Boolean), {
						clearProps: 'transform,opacity'
					});
					isEntering = false;
				}
			});

			tl.to(paths, {
				strokeDashoffset: 0,
				duration: 0.65,
				stagger: 0.14,
				delay: 0.08,
				ease: 'power2.out'
			});

			if (centerCard) {
				tl.from(
					centerCard,
					{
						y: 34,
						scale: 0.86,
						rotation: -4,
						opacity: 0,
						duration: 0.5,
						ease: 'back.out(1.4)'
					},
					'-=0.35'
				);
			}

			if (sideCards.length > 0) {
				tl.from(
					sideCards,
					{
						x: 0,
						y: 22,
						scale: 0.8,
						rotation: 0,
						opacity: 0,
						duration: 0.48,
						stagger: 0.08,
						ease: 'back.out(1.3)'
					},
					'-=0.32'
				);
			}

			tl.from(
				'.project-tags-bar',
				{
					y: 8,
					opacity: 0,
					duration: 0.35,
					clearProps: 'transform,opacity'
				},
				'-=0.25'
			);
		}, containerEl);

		return () => ctx.revert();
	});
</script>

{#snippet photoMedia(item: ProjectItem, index: number, heightClass: string)}
	<div class="relative w-full overflow-hidden border border-zinc-900 bg-zinc-100 {heightClass}">
		{#if item.image}
			<enhanced:img
				src={item.image}
				alt={`Foto proyek ${item.name}`}
				draggable="false"
				class="h-full w-full object-cover contrast-125 grayscale"
				loading="lazy"
			/>
		{:else}
			<div class="flex h-full w-full flex-col bg-white p-2 sm:p-2.5">
				<div class="flex items-center gap-1 border-b border-zinc-300 pb-1">
					<span class="h-1.5 w-1.5 rounded-full border border-zinc-900"></span>
					<span class="h-1.5 w-1.5 rounded-full border border-zinc-900"></span>
					<span class="h-1.5 w-1.5 rounded-full border border-zinc-900"></span>
					<span class="ml-1 h-1 flex-1 bg-zinc-200"></span>
				</div>
				<div class="mt-1.5 flex flex-1 gap-1.5 sm:mt-2 sm:gap-2">
					<div class="flex w-1/3 flex-col justify-end gap-1 sm:gap-1.5">
						<span class="h-1.5 w-full bg-zinc-900"></span>
						<span class="h-1.5 w-4/5 bg-zinc-400"></span>
						<span class="h-1.5 w-3/5 bg-zinc-300"></span>
					</div>
					<div
						class="relative flex-1 overflow-hidden border border-zinc-300 bg-[repeating-linear-gradient(45deg,#e4e4e7_0_1px,transparent_1px_6px)]"
					>
						{#if index % 2 === 0}
							<span class="absolute bottom-1.5 left-1.5 h-3.5 w-3/4 border border-zinc-900 bg-white sm:bottom-2 sm:left-2 sm:h-4"
							></span>
						{:else}
							<span class="absolute top-1.5 right-1.5 h-3.5 w-1/2 border border-zinc-900 bg-white sm:top-2 sm:right-2 sm:h-4"
							></span>
						{/if}
					</div>
				</div>
			</div>
		{/if}
		<span
			class="absolute right-0 bottom-0 border-t border-l border-zinc-900 bg-white px-1.5 py-0.5 font-mono text-[8px] tracking-wider text-zinc-600"
		>
			FIG. {sectionNumber}.{index + 1}
		</span>
	</div>
{/snippet}

<div
	bind:this={containerEl}
	class="relative flex h-full w-full flex-col justify-between overflow-hidden p-3.5 text-zinc-900 select-none sm:p-5"
>
	<!-- Header Dokumen -->
	<div
		class="flex shrink-0 items-center justify-between border-b border-zinc-300 pb-2 font-mono text-[11px] tracking-widest text-zinc-500"
	>
		<span>BERKAS // {sectionNumber}</span>
		<span>DAFTAR PROJECT</span>
	</div>

	<!-- Bar Indeks Horizontal Tanpa Judul -->
	<div class="mt-2 flex shrink-0 items-center justify-between gap-2 sm:mt-2.5">
		<div class="flex items-center gap-2 font-mono text-[10px] text-zinc-500">
			<span>ARSIP PROJECT</span>
			<svg class="h-3 w-14 overflow-visible" viewBox="0 0 56 10" fill="none">
				<path
					class="ink-stroke"
					d="M2 5H50M50 5L45 2M50 5L45 8"
					stroke="#18181b"
					stroke-width="1.4"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
		</div>

		<span class="font-mono text-[10px] tracking-wider text-zinc-500">
			{String(activeIndex + 1).padStart(2, '0')} / {String(projects.length).padStart(2, '0')}
		</span>
	</div>

	<!-- Panggung Jejer Horizontal Responsif (Tidak Terpotong di Mobile) -->
	<div
		onwheel={handleStackWheel}
		class="sleeve-stage relative flex min-h-0 w-full flex-1 flex-col items-center justify-center overflow-hidden py-1.5 sm:py-2"
	>
		<div
			class="relative h-[220px] w-[152px] min-[400px]:h-[246px] min-[400px]:w-[172px] sm:h-[300px] sm:w-[210px] lg:h-[324px] lg:w-[224px]"
		>
			{#each projects as item, idx (item.id)}
				{@const offset = getRelativeOffset(idx, activeIndex, projects.length)}
				{@const isCenter = offset === 0}
				{@const isVisible = Math.abs(offset) <= 1}

				<div
					role="button"
					tabindex={isVisible ? 0 : -1}
					aria-hidden={!isVisible}
					data-offset={offset}
					aria-label={isCenter
						? `Buka detail foto proyek ${item.name}`
						: `Tampilkan foto proyek ${item.name}`}
					onpointerdown={handleStackPointerDown}
					onpointermove={handleStackPointerMove}
					onpointerup={(e) => handleStackPointerUp(e, idx, offset)}
					onpointercancel={(e) => handleStackPointerUp(e, idx, offset)}
					onkeydown={(e) => {
						if (e.key === 'Enter' || e.key === ' ') {
							e.preventDefault();
							if (isCenter) openDetail(idx);
							else activeIndex = idx;
						} else if (e.key === 'ArrowRight') {
							stepCard(1);
						} else if (e.key === 'ArrowLeft') {
							stepCard(-1);
						}
					}}
					style={isCenter && isDragging
						? `transform: translate3d(${dragOffsetX * 0.75}px, 0, 0) rotate(${dragOffsetX * 0.03}deg);`
						: undefined}
					class="project-photo-card absolute inset-0 flex cursor-grab touch-pan-y flex-col rounded-sm border-[1.5px] border-zinc-900 bg-white p-2 pb-2.5 active:cursor-grabbing sm:p-2.5 sm:pb-3 {isDragging ||
					isEntering
						? 'transition-none'
						: 'transition-all duration-350 ease-out'} {getSleeveClasses(offset)}"
				>
					<!-- Drafting Crop-Marks pada Kartu Utama -->
					{#if isCenter}
						<span
							aria-hidden="true"
							class="pointer-events-none absolute -top-1.5 -left-1.5 h-2.5 w-2.5 border-t-2 border-l-2 border-zinc-900"
						></span>
						<span
							aria-hidden="true"
							class="pointer-events-none absolute -top-1.5 -right-1.5 h-2.5 w-2.5 border-t-2 border-r-2 border-zinc-900"
						></span>
						<span
							aria-hidden="true"
							class="pointer-events-none absolute -bottom-1.5 -left-1.5 h-2.5 w-2.5 border-b-2 border-l-2 border-zinc-900"
						></span>
						<span
							aria-hidden="true"
							class="pointer-events-none absolute -bottom-1.5 -right-1.5 h-2.5 w-2.5 border-b-2 border-r-2 border-zinc-900"
						></span>
					{/if}

					<!-- Header Foto -->
					<div class="mb-1.5 flex items-baseline justify-between gap-1 px-0.5 sm:mb-2 sm:gap-1.5">
						<h2 class="truncate text-xs font-extrabold tracking-tight text-zinc-900 min-[400px]:text-sm sm:text-base">
							{item.name}
						</h2>
						<span class="shrink-0 font-mono text-[9px] font-semibold text-zinc-500 sm:text-[10px]">
							{item.year}
						</span>
					</div>

					{@render photoMedia(item, idx, 'flex-1 min-h-0')}

					<!-- Footer Foto -->
					<div class="mt-1.5 px-0.5 sm:mt-2">
						<p class="truncate font-mono text-[9px] text-zinc-600 sm:text-[10px]">
							{item.role}
						</p>
						<div
							class="mt-1 flex items-center justify-between border-t border-dashed border-zinc-300 pt-1 font-mono text-[8px] text-zinc-500 sm:mt-1.5 sm:text-[9px]"
						>
							<span>Klik foto</span>
							<span>⇄ Geser</span>
						</div>
					</div>
				</div>
			{/each}
		</div>

		<!-- Tag Proyek Aktif -->
		{#if currentProject}
			<div class="project-tags-bar mt-3 flex flex-wrap items-center justify-center gap-1 sm:mt-4 sm:gap-1.5">
				{#each currentProject.tags as tag (tag)}
					<span
						class="rounded-sm border border-zinc-800 bg-white px-1.5 py-0.5 font-mono text-[9px] font-medium text-zinc-800 sm:px-2 sm:text-[10px]"
					>
						{tag}
					</span>
				{/each}
			</div>
		{/if}
	</div>

	<!-- Footer Dokumen -->
	<div
		class="flex shrink-0 items-center justify-between border-t border-dashed border-zinc-300 pt-2 font-mono text-[11px] text-zinc-500"
	>
		<span>Total: {projects.length} Proyek</span>
		<span>{sectionNumber} / 03</span>
	</div>
</div>

<!-- Tampilan Hover Full (shadcn-svelte Dialog) — Posisi Dead-Center & Tanpa Selotip -->
<Dialog.Root bind:open={detailOpen}>
	<Dialog.Portal>
		<Dialog.Overlay class="!fixed !inset-0 !z-50 bg-zinc-950/20 backdrop-blur-[2px]" />
		<Dialog.Content
			class="!fixed !top-1/2 !left-1/2 !z-50 !flex !w-[min(calc(100vw-2rem),360px)] !-translate-x-1/2 !-translate-y-1/2 flex-col items-center justify-center border-0 bg-transparent p-0 shadow-none sm:!max-w-[385px] [&>button]:-top-10 [&>button]:right-0 [&>button]:h-8 [&>button]:w-8 [&>button]:rounded-sm [&>button]:border [&>button]:border-zinc-100 [&>button]:bg-zinc-900 [&>button]:text-zinc-100 [&>button]:opacity-100 [&>button]:shadow-[2px_2px_0_rgba(0,0,0,0.6)] [&>button]:hover:bg-white [&>button]:hover:text-zinc-900"
		>
			<Dialog.Title class="sr-only">
				Detail Proyek {selectedProject?.name}
			</Dialog.Title>
			<Dialog.Description class="sr-only">
				Geser secara horizontal pada kartu foto untuk memutar hingga 360 derajat dan melihat detail proyek di bagian belakang foto.
			</Dialog.Description>

			{#if selectedProject}
				<div class="flex w-full flex-col items-center select-none">
					<div
						role="region"
						aria-label="Kartu foto interaktif 360 derajat"
						onpointerdown={handleRotatePointerDown}
						onpointermove={handleRotatePointerMove}
						onpointerup={handleRotatePointerUp}
						onpointercancel={handleRotatePointerUp}
						onwheel={handleRotateWheel}
						class="aspect-[4/5] max-h-[75dvh] min-h-[395px] w-full cursor-grab touch-none [perspective:1200px] active:cursor-grabbing"
					>
						<div
							bind:this={modalCardInnerEl}
							class="relative h-full w-full [transform-style:preserve-3d]"
						>
							<!-- SISI DEPAN CARD -->
							<div
								aria-hidden={isShowingBack}
								class="absolute inset-0 flex flex-col rounded-sm border-2 border-zinc-900 bg-white p-3.5 pb-4 shadow-[0_20px_45px_-10px_rgba(0,0,0,0.65)] [backface-visibility:hidden] sm:pb-5 {isShowingBack
									? 'pointer-events-none'
									: 'pointer-events-auto'}"
							>
								{@render photoMedia(selectedProject, selectedIndex, 'h-44 min-[400px]:h-48 sm:h-60')}

								<div class="mt-3 flex flex-1 flex-col justify-between px-0.5 sm:mt-3.5">
									<div>
										<div class="flex items-baseline justify-between gap-2">
											<h2 class="text-lg font-extrabold tracking-tight text-zinc-900 sm:text-xl">
												{selectedProject.name}
											</h2>
											<span class="font-mono text-xs font-semibold text-zinc-500">
												{selectedProject.year}
											</span>
										</div>
										<p class="mt-1 font-mono text-xs text-zinc-600">
											{selectedProject.role}
										</p>
										<p class="mt-1 font-mono text-[11px] text-zinc-400 sm:mt-1.5">
											{selectedProject.createdAt}
										</p>
									</div>

									<div
										class="flex items-center justify-between border-t border-dashed border-zinc-300 pt-2 font-mono text-[10px] text-zinc-500 sm:pt-2.5"
									>
										<span>DEPAN FOTO</span>
										<span>↻ Geser untuk balik & putar</span>
									</div>
								</div>
							</div>

							<!-- SISI BELAKANG CARD (DETAIL PROYEK) -->
							<div
								aria-hidden={!isShowingBack}
								class="absolute inset-0 flex [transform:rotateY(180deg)] flex-col justify-between rounded-sm border-2 border-zinc-900 bg-zinc-50 p-4 shadow-[0_20px_45px_-10px_rgba(0,0,0,0.65)] [backface-visibility:hidden] sm:p-5 {isShowingBack
									? 'pointer-events-auto'
									: 'pointer-events-none'}"
							>
								<div>
									<div
										class="flex items-center justify-between border-b border-zinc-300 pb-2 font-mono text-[10px] tracking-widest text-zinc-500"
									>
										<span>ARSIP // {sectionNumber}.{selectedIndex + 1}</span>
									</div>

									<div class="mt-2.5 sm:mt-3">
										<h3 class="text-lg font-extrabold tracking-tight text-zinc-900 sm:text-xl">
											{selectedProject.name}
										</h3>
										<p class="mt-0.5 font-mono text-[11px] text-zinc-500">
											{selectedProject.role} · {selectedProject.createdAt}
										</p>
									</div>

									<p class="mt-3 border-l-2 border-zinc-900 pl-3 text-xs leading-relaxed text-zinc-700 sm:mt-3.5 sm:text-sm">
										{selectedProject.description}
									</p>

									<div class="mt-3.5 sm:mt-4">
										<span class="block font-mono text-[10px] font-bold tracking-wider text-zinc-500 uppercase">
											Tech Stack
										</span>
										<div class="mt-1.5 flex flex-wrap gap-1.5">
											{#each selectedProject.tags as tag (tag)}
												<span
													class="rounded-sm border border-zinc-900 bg-white px-2 py-0.5 font-mono text-[11px] font-medium text-zinc-900 shadow-[1.5px_1.5px_0px_#18181b]"
												>
													{tag}
												</span>
											{/each}
										</div>
									</div>
								</div>
								{#if selectedProject.githubUrl}
    								<div class="border-t border-dashed border-zinc-300 pt-3">
    									<a
    										href={selectedProject.githubUrl}
    										target="_blank"
    										rel="noopener noreferrer"
    										class="flex w-full items-center justify-center gap-2 rounded-sm border border-zinc-900 bg-zinc-900 px-3 py-2 font-mono text-xs font-semibold tracking-wider text-white shadow-[2px_2px_0px_#71717a] transition-colors hover:bg-zinc-800"
    									>
    										<svg
    											width="14"
    											height="14"
    											class="block h-3.5 w-3.5 shrink-0"
    											viewBox="0 0 24 24"
    											fill="none"
    											stroke="currentColor"
    											stroke-width="2"
    											stroke-linecap="round"
    											stroke-linejoin="round"
    										>
    											<path
    												d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"
    											/>
    											<path d="M9 18c-4.51 2-5-2-7-2" />
    										</svg>
    										Lihat Repositori GitHub →
    									</a>
    								</div>
								{/if}
							</div>
						</div>
					</div>

					<div
						class="mt-3 flex items-center gap-3 rounded-sm border border-zinc-700 bg-zinc-900/90 px-3 py-1.5 font-mono text-[11px] text-zinc-200 sm:mt-4"
					>
						<span>ROTASI: {normalizedAngle}°</span>
						<span class="text-zinc-500">|</span>
						<span class="text-zinc-400">Geser bebas 60° · 180° · 360°</span>
					</div>
				</div>
			{/if}
		</Dialog.Content>
	</Dialog.Portal>
</Dialog.Root>
