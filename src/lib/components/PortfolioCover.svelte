<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	let containerEl = $state<HTMLDivElement>();

	const meta = [
		{ label: 'Peran', value: 'Fullstack Developer' },
		{ label: 'Status', value: 'Terbuka untuk kolaborasi' }
	];

	onMount(() => {
		if (!containerEl) return;

		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (reduced) return;

		const ctx = gsap.context(() => {
			gsap.fromTo(
				'.cover-block',
				{ y: 8, opacity: 0 },
				{
					y: 0,
					opacity: 1,
					duration: 0.4,
					stagger: 0.1,
					clearProps: 'transform,opacity'
				}
			);
		}, containerEl);

		return () => ctx.revert();
	});
</script>

<div
	bind:this={containerEl}
	class="relative flex h-full flex-1 flex-col justify-between text-ink"
>
	<!-- Header Dokumen -->
	<div
		class="flex items-center justify-between border-b border-rule pb-2 font-mono text-[11px] tracking-[0.18em] text-ink-soft uppercase select-none"
	>
		<span>BERKAS // 00</span>
		<span>DOKUMEN PORTOFOLIO</span>
	</div>

	<!-- Halaman Judul -->
	<div class="cover-block my-auto py-10 text-center">
		<p class="flex items-center justify-center gap-2 font-mono text-[10px] tracking-[0.18em] text-violet-accent uppercase">
			<span class="h-px w-6 bg-violet-accent"></span>
			Catatan Kerja &amp; Arsip Proyek
			<span class="h-px w-6 bg-violet-accent"></span>
		</p>

		<h1 class="mt-3 text-5xl font-black tracking-[-0.04em] text-ink sm:text-6xl">
			Portfolio<span class="text-violet-accent">.</span>
		</h1>

		<p class="mx-auto mt-5 max-w-xs text-sm leading-relaxed text-ink-soft">
			Dokumen ini merangkum profil, proyek terpilih, dan jalur kontak dalam satu berkas.
		</p>
	</div>

	<!-- Keterangan Dokumen -->
	<dl
		class="cover-block flex flex-wrap items-baseline justify-center gap-x-8 gap-y-1 border-t border-dashed border-rule pt-3 font-mono text-[10px] tracking-[0.12em] select-none"
	>
		{#each meta as row}
			<div class="flex items-baseline gap-2">
				<dt class="text-ink-soft uppercase">{row.label}</dt>
				<dd class="text-ink">{row.value}</dd>
			</div>
		{/each}
	</dl>

	<!-- Footer Dokumen -->
	<div
		class="mt-3 flex items-center justify-between border-t border-dashed border-rule pt-3 font-mono text-[10px] tracking-[0.12em] text-ink-soft uppercase select-none"
	>
		<span>Pilih pertanyaan untuk membuka dokumen terkait.</span>
		<span>00 / 03</span>
	</div>
</div>
