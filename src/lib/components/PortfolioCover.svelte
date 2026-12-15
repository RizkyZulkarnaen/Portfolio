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
	class="relative flex h-full flex-1 flex-col justify-between text-zinc-900"
>
	<!-- Header Dokumen -->
	<div
		class="flex items-center justify-between border-b border-zinc-300 pb-2 font-mono text-[11px] tracking-widest text-zinc-500 select-none"
	>
		<span>BERKAS // 00</span>
		<span>DOKUMEN PORTOFOLIO</span>
	</div>

	<!-- Halaman Judul -->
	<div class="cover-block my-auto py-10 text-center">
		<p class="font-mono text-[11px] tracking-widest text-zinc-500 uppercase">
			Catatan Kerja &amp; Arsip Proyek
		</p>

		<h1 class="mt-3 text-4xl font-extrabold tracking-tight text-zinc-900 sm:text-5xl">
			Portfolio
		</h1>

		<p class="mx-auto mt-5 max-w-xs text-sm leading-relaxed text-zinc-700">
			Dokumen ini merangkum profil, proyek terpilih, dan jalur kontak dalam satu berkas.
		</p>
	</div>

	<!-- Keterangan Dokumen -->
	<dl
		class="cover-block flex flex-wrap items-baseline justify-center gap-x-8 gap-y-1 border-t border-dashed border-zinc-300 pt-3 font-mono text-[11px] select-none"
	>
		{#each meta as row}
			<div class="flex items-baseline gap-2">
				<dt class="tracking-widest text-zinc-500 uppercase">{row.label}</dt>
				<dd class="text-zinc-800">{row.value}</dd>
			</div>
		{/each}
	</dl>

	<!-- Footer Dokumen -->
	<div
		class="mt-3 flex items-center justify-between border-t border-dashed border-zinc-300 pt-3 font-mono text-[11px] text-zinc-500 select-none"
	>
		<span>Pilih pertanyaan untuk membuka dokumen terkait.</span>
		<span>00 / 03</span>
	</div>
</div>
