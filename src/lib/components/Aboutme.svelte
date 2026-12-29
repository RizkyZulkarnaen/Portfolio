<script lang="ts">
  import { onMount } from 'svelte';
  import gsap from 'gsap';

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

<div bind:this={containerEl} class="relative flex h-full flex-col justify-between p-8 text-ink select-none">
  <!-- Header Tipis ala Halaman Catatan -->
  <div>
    <div class="flex items-center justify-between border-b border-rule pb-2 font-mono text-[11px] tracking-[0.18em] text-ink-soft uppercase">
      <span>BERKAS // 01</span>
      <span>PROFIL DIRI</span>
    </div>

    <!-- Bagian Atas: Nama & Foto Tempel Asimetris -->
    <div class="mt-6 flex items-start justify-between gap-6">
      <div class="flex-1 pt-1">
        <span class="flex items-center gap-2 font-mono text-[10px] tracking-[0.18em] text-violet-accent uppercase">
          <span class="h-px w-6 bg-violet-accent"></span>
          Halo, Kenalkan Saya
        </span>

        <!-- Nama dengan Coretan Garis Bawah SVG -->
        <div class="relative mt-1 inline-block">
          <h1 class="text-3xl font-black tracking-[-0.03em] text-ink sm:text-4xl">
            Rizki <span class="text-violet-accent">Zulkarnaen</span>
          </h1>
          <svg class="mt-0.5 h-3 w-full overflow-visible" viewBox="0 0 220 12" fill="none">
            <path
              class="ink-stroke"
              d="M2 5.5C55 2.5 160 2 218 4.5"
              stroke="#141414"
              stroke-width="2.2"
              stroke-linecap="round"
            />
            <path
              class="ink-stroke"
              d="M18 9.5C75 7.5 145 7.5 198 9"
              stroke="#141414"
              stroke-width="1.4"
              stroke-linecap="round"
            />
          </svg>
        </div>

        <p class="mt-2 font-mono text-[11px] font-semibold tracking-[0.16em] text-ink-soft uppercase">
          Fullstack Developer &amp; Software Engineer
        </p>

        <!-- Paragraf Bio dengan Lingkaran Tinta di Kata Kunci -->
        <p class="mt-4 text-sm leading-relaxed text-ink-soft">
          Lulusan Teknik Informatika yang fokus membangun aplikasi web modern mulai dari antarmuka yang
          <span class="relative inline-block px-1 font-semibold text-violet-accent">
            interaktif
            <svg class="pointer-events-none absolute -inset-x-1.5 -inset-y-1 h-[calc(100%+8px)] w-[calc(100%+12px)] overflow-visible" viewBox="0 0 90 32" fill="none">
              <path
                class="ink-stroke"
                d="M12 5C35 1 82 3 85 15C88 26 42 30 14 27C-2 25 2 8 24 6"
                stroke="#7c3aed"
                stroke-width="1.6"
                stroke-linecap="round"
              />
            </svg>
          </span>
          di sisi frontend hingga integrasi backend dan basis data.
        </p>
      </div>
    </div>

    <!-- Bagian Skills dengan Coretan Panah Organik -->
    <div class="mt-7">
      <div class="flex items-center gap-2">
        <h2 class="text-sm font-bold tracking-tight text-ink">
          Tools &amp; Tech Stack
        </h2>
        <!-- Panah Tinta Melengkung -->
        <svg class="h-5 w-10 overflow-visible" viewBox="0 0 42 20" fill="none" aria-hidden="true">
          <path
            class="ink-stroke"
            d="M2 12C14 5 26 6 36 14M36 14L30 15M36 14L35 8"
            stroke="#7c3aed"
            stroke-width="1.6"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </div>

      <div class="mt-3 space-y-2.5">
        {#each skillGroups as group}
          <div class="skill-group flex flex-col gap-1 sm:flex-row sm:items-baseline sm:gap-4">
            <span class="skill-label shrink-0 font-mono text-[10px] tracking-[0.16em] text-ink-soft uppercase sm:w-24">
              {group.label}
            </span>
            <div class="flex flex-wrap gap-1.5">
              {#each group.items as skill}
                <span class="skill-chip rounded-none border border-rule bg-paper-raised px-2 py-0.5 text-[11px] font-medium text-ink">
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
  <div class="mt-2 flex items-center justify-between border-t border-dashed border-rule pt-3 font-mono text-[10px] tracking-[0.12em] text-ink-soft uppercase">
    <span>Status: Terbuka untuk Proyek &amp; Kolaborasi</span>
    <span>01 / 03</span>
  </div>
</div>
