<script lang="ts">
  import { onMount } from 'svelte';
  import gsap from 'gsap';
  import imageProfile from '#lib/assets/images/Portraits/Potrait.gif'

  let { avatarUrl = imageProfile }: { avatarUrl?: string } = $props();
  let containerEl = $state<HTMLDivElement>();

  const skillGroups = [
    {
      label: 'Antarmuka',
      items: ['HTML', 'CSS', 'JavaScript', 'Svelte', 'Vue', 'Tailwind CSS', 'GSAP']
    },
    {
      label: 'Backend & API',
      items: ['Python', 'FastAPI', 'Django', 'Node.js', 'LUA']
    },
    {
      label: 'Basis Data',
      items: ['PostgreSQL', 'MySQL']
    }
  ];

  onMount(() => {
    if (!containerEl) return;

    const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    const paths = containerEl.querySelectorAll<SVGPathElement>('.ink-stroke');
    const groups = containerEl.querySelectorAll<HTMLElement>('.skill-group');
    const labels = containerEl.querySelectorAll<HTMLElement>('.skill-label');
    const chips = containerEl.querySelectorAll<HTMLElement>('.skill-chip');

    if (reduced) {
      paths.forEach((path) => gsap.set(path, { strokeDashoffset: 0 }));
      return;
    }

    const ctx = gsap.context(() => {
      paths.forEach((path) => {
        const len = path.getTotalLength();
        gsap.set(path, { strokeDasharray: len, strokeDashoffset: len });
      });

      // Sembunyikan label & chip sebelum animasi agar tidak berkedip saat mount
      gsap.set(labels, { opacity: 0, x: -6 });
      gsap.set(chips, { opacity: 0, y: 8 });

      const tl = gsap.timeline({ defaults: { ease: 'power2.out' } });

      tl.to(paths, {
        strokeDashoffset: 0,
        duration: 0.75,
        stagger: 0.2,
        delay: 0.15
      });

      // Tiap grup skill muncul berurutan, chip di dalamnya menyusul
      groups.forEach((group, groupIndex) => {
        const label = group.querySelector<HTMLElement>('.skill-label');
        const groupChips = group.querySelectorAll<HTMLElement>('.skill-chip');
        const at = 0.55 + groupIndex * 0.14;

        if (label) {
          tl.to(
            label,
            { opacity: 1, x: 0, duration: 0.35, clearProps: 'transform,opacity' },
            at
          );
        }

        tl.to(
          groupChips,
          {
            opacity: 1,
            y: 0,
            duration: 0.34,
            stagger: 0.04,
            clearProps: 'transform,opacity'
          },
          at + 0.06
        );
      });
    }, containerEl);

    return () => ctx.revert();
  });
</script>

<div bind:this={containerEl} class="relative flex h-full flex-col justify-between p-8 text-zinc-900 select-none">
  <!-- Header Tipis ala Halaman Catatan -->
  <div>
    <div class="flex items-center justify-between border-b border-zinc-300 pb-2 font-mono text-[11px] tracking-widest text-zinc-500">
      <span>BERKAS // 01</span>
      <span>PROFIL DIRI</span>
    </div>

    <!-- Bagian Atas: Nama & Foto Tempel Asimetris -->
    <div class="mt-6 flex items-start justify-between gap-6">
      <div class="flex-1 pt-1">
        <span class="font-mono text-xs text-zinc-500">Halo, Kenalkan Saya —</span>

        <!-- Nama dengan Coretan Garis Bawah SVG -->
        <div class="relative mt-1 inline-block">
          <h1 class="text-2xl font-extrabold tracking-tight text-zinc-900 sm:text-3xl">
            Rizki Zulkarnaen
          </h1>
          <svg class="mt-0.5 h-3 w-full overflow-visible" viewBox="0 0 220 12" fill="none">
            <path
              class="ink-stroke"
              d="M2 5.5C55 2.5 160 2 218 4.5"
              stroke="#18181b"
              stroke-width="2.2"
              stroke-linecap="round"
            />
            <path
              class="ink-stroke"
              d="M18 9.5C75 7.5 145 7.5 198 9"
              stroke="#18181b"
              stroke-width="1.4"
              stroke-linecap="round"
            />
          </svg>
        </div>

        <p class="mt-2 font-mono text-xs font-semibold text-zinc-700">
          Fullstack Developer & Software Engineer
        </p>

        <!-- Paragraf Bio dengan Lingkaran Tinta di Kata Kunci -->
        <p class="mt-4 text-sm leading-relaxed text-zinc-700">
          Lulusan Teknik Informatika yang fokus membangun aplikasi web modern—mulai dari antarmuka yang
          <span class="relative inline-block px-1 font-semibold text-zinc-900">
            interaktif
            <svg class="pointer-events-none absolute -inset-x-1.5 -inset-y-1 h-[calc(100%+8px)] w-[calc(100%+12px)] overflow-visible" viewBox="0 0 90 32" fill="none">
              <path
                class="ink-stroke"
                d="M12 5C35 1 82 3 85 15C88 26 42 30 14 27C-2 25 2 8 24 6"
                stroke="#18181b"
                stroke-width="1.6"
                stroke-linecap="round"
              />
            </svg>
          </span>
          di sisi frontend hingga integrasi backend dan basis data.
        </p>
      </div>

      <!-- Foto Profil Ditempel Selotip Arsir -->
      <div class="relative shrink-0 rotate-2 border border-zinc-900 bg-white p-1.5 pb-4 shadow-[2px_3px_0px_#18181b]">
        <div class="h-28 w-24 overflow-hidden border border-zinc-300 bg-zinc-100">
          <img
            src={avatarUrl}
            alt="Rizki Zulkarnaen"
            class="h-full w-full object-cover grayscale contrast-125"
          />
        </div>
        <span class="mt-1.5 block text-center font-mono text-[9px] tracking-wider text-zinc-500">
          FIG. 01 — ME
        </span>
      </div>
    </div>

    <!-- Bagian Skills dengan Coretan Panah Organik -->
    <div class="mt-7">
      <div class="flex items-center gap-2">
        <h2 class="text-sm font-bold tracking-tight text-zinc-900">
          Tools & Tech Stack
        </h2>
        <!-- Panah Tinta Melengkung -->
        <svg class="h-5 w-10 overflow-visible" viewBox="0 0 42 20" fill="none" aria-hidden="true">
          <path
            class="ink-stroke"
            d="M2 12C14 5 26 6 36 14M36 14L30 15M36 14L35 8"
            stroke="#18181b"
            stroke-width="1.6"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </div>

      <div class="mt-3 space-y-2.5">
        {#each skillGroups as group}
          <div class="skill-group flex flex-col gap-1 sm:flex-row sm:items-baseline sm:gap-4">
            <span class="skill-label shrink-0 font-mono text-[10px] tracking-wider text-zinc-500 uppercase sm:w-24">
              {group.label}
            </span>
            <div class="flex flex-wrap gap-1.5">
              {#each group.items as skill}
                <span class="skill-chip rounded-sm border border-zinc-800 bg-white px-2 py-0.5 text-[11px] font-medium text-zinc-800">
                  {skill}
                </span>
              {/each}
            </div>
          </div>
        {/each}
      </div>
    </div>
  </div>

  <!-- Footer Coretan Tipis -->
  <div class="flex items-center justify-between mt-2 border-t border-dashed border-zinc-300 pt-3 font-mono text-[11px] text-zinc-500">
    <span>Status: Terbuka untuk Proyek & Kolaborasi</span>
    <span>01 / 03</span>
  </div>
</div>
