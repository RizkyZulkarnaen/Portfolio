<script lang="ts">
    import gsap from 'gsap'
    import { TextPlugin } from 'gsap/TextPlugin'
    import { animate, hover, press } from 'motion'
    import type { Action } from 'svelte/action'
    import Aboutme from '#lib/components/Aboutme.svelte'
    import Project from '#lib/components/Project.svelte'
    import Contact from '#lib/components/Contact.svelte'
    import DocumentStack from '#lib/components/DocumentStack.svelte'
    import Button from '#lib/components/ui/button/button.svelte'
    import ExsB1 from '#lib/assets/images/Portraits/ExsB1.png?enhanced'
    import ExsB2 from '#lib/assets/images/Portraits/ExsB2.png?enhanced'
    import ExsB3 from '#lib/assets/images/Portraits/ExsB3.png?enhanced'
    import ExsB4 from '#lib/assets/images/Portraits/ExsB4.png?enhanced'

    const items = [
      {
        id: 1,
        value: 'A',
        image : ExsB2,
        component : Aboutme,
        question : 'Perkenalkan nama kamu?',
        dialog : 'Halo! Saya <span class="inline-block! -rotate-1 border border-ink bg-paper-raised px-1.5 py-0.5 font-mono text-[11px] font-bold tracking-wide text-ink">Rizki Zulkarnaen</span> — <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">Fullstack Developer</span> <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">Software Engineer</span>. Fokus merancang antarmuka web yang <span class="p-1 bg-violet-accent px-1 text-white">interaktif</span>, bersih, dan terstruktur, dengan pengalaman mengerjakan berbagai project web secara freelance.'
      },
      {
        id: 2,
        value: 'B',
        image : ExsB3,
        component : Project,
        question : 'Project apa saja yang pernah kamu kerjakan?',
        dialog : 'Tentu — ini <span class="p-1 bg-violet-accent px-1 text-white">kumpulan proyek</span> yang pernah saya kembangkan. <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">Klik</span> untuk membuka detail lengkapnya, atau <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">Geser</span> untuk berpindah kartu.'
      },
      {
        id : 3,
        value : 'C',
        image : ExsB4,
        component : Contact,
        question : 'Cara menghubungimu?',
        dialog : 'Mau ngobrol soal project, kolaborasi, atau sekadar bertanya? Isi <span class="p-1 bg-violet-accent px-1 text-white">formulir pesan</span> di samping, atau sapa saya lewat <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">Email</span> <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">GitHub</span> <span class="inline-block! border border-rule bg-paper-raised px-1.5 py-0.5 font-mono text-[9px] tracking-[0.12em] uppercase text-ink-soft">LinkedIn</span> di atas. Saya balas dalam <span class="inline-block! -rotate-1 border border-ink bg-paper-raised px-1.5 py-0.5 font-mono text-[10px] font-bold tracking-wide text-ink">1x24 jam</span>.'

      },
      {
        id : 0,
        value : 'D',
        image : ExsB1,
        dialog : 'hallo ada yang mau kamu tanyakan mengenai saya?'
      }
    ];

    let selectedValue = $state('D');
    let visibleItems = $derived(items.filter((item) => item.value === selectedValue));
    let activeItem = $derived(items.find((item) => item.value === selectedValue));
    let hasSwitchedExpression = $state(false);
    let showPortfolioCover = $state(true);

    function selectItem(value: string) {
        if (value !== selectedValue) {
            hasSwitchedExpression = true;
            selectedValue = value;
        }
    }

    function attachPortraitExpression(el: HTMLElement, value: string) {
        const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        if (reduced) return;

        const tiltStart = value === 'B' ? 3 : -2.4;

        animate(
            el,
            { opacity: hasSwitchedExpression ? [0.4, 1] : [0, 1] },
            { duration: 0.22, ease: 'easeOut' }
        );

        animate(
            el,
            hasSwitchedExpression
                ? {
                      y: [14, 0],
                      scaleX: [1.06, 1],
                      scaleY: [0.92, 1],
                      rotate: [tiltStart, 0]
                  }
                : {
                      y: [18, 0],
                      scaleX: [1.03, 1],
                      scaleY: [0.95, 1],
                      rotate: [0, 0]
                  },
            {
                type: 'spring',
                stiffness: 360,
                damping: 16,
                mass: 0.85
            }
        );

        const stopHover = hover(el, () => {
            animate(
                el,
                { y: -4, scaleX: 1.025, scaleY: 1.025, rotate: value === 'B' ? 1.2 : -1.2 },
                { type: 'spring', stiffness: 320, damping: 20 }
            );
            return () => {
                animate(
                    el,
                    { y: 0, scaleX: 1, scaleY: 1, rotate: 0 },
                    { type: 'spring', stiffness: 280, damping: 22 }
                );
            };
        });

        const stopPress = press(el, () => {
            animate(
                el,
                { y: 3, scaleX: 1.05, scaleY: 0.94 },
                { type: 'spring', stiffness: 520, damping: 24 }
            );
            return () => {
                animate(
                    el,
                    { y: -3, scaleX: 1.025, scaleY: 1.025 },
                    { type: 'spring', stiffness: 360, damping: 16 }
                );
            };
        });

        return () => {
            stopHover();
            stopPress();
        };
    }

    function attachPortraitIdle(el: HTMLElement) {
        const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        if (reduced) return;

        const tween = gsap.to(el, {
            y: -2.5,
            scaleY: 1.012,
            rotation: 0.45,
            duration: 2.8,
            repeat: -1,
            yoyo: true,
            ease: 'sine.inOut'
        });

        return () => {
            tween.kill();
        };
    }

    const typewriter: Action<HTMLElement, string> = (node, text) => {
        gsap.registerPlugin(TextPlugin);
        let tween: gsap.core.Tween | null = null;

        const play = (value: string) => {
            tween?.kill();
            node.textContent = '';
            tween = gsap.to(node, {
                text: {
                    value,
                    speed: 2.5
                },
                ease: 'none'
            });
        };

        play(text);

        return {
            update(newText) {
                play(newText);
            },
            destroy() {
                tween?.kill();
            }
        };
    };
</script>

<div class="pointer-events-none flex min-h-[calc(100dvh-3.25rem)] flex-col justify-between lg:flex-row lg:items-end lg:gap-8">
    <!-- Karakter, Pilihan Pertanyaan, dan Bubble Dialog -->
    <div class="pointer-events-auto order-2 mt-auto w-full max-w-2xl px-4 pb-5 sm:px-6 lg:order-1">
        <div class="flex flex-col">
            <div class="flex items-end justify-between gap-2 sm:gap-4">
                <!-- View image karakter -->
                {#each visibleItems as item (item.id)}
                    <div
                        class="relative z-0 ml-4 shrink-0 origin-bottom will-change-transform focus-visible:outline-2 focus-visible:outline-ink sm:-mb-5"
                        {@attach (el) => attachPortraitExpression(el, item.value)}
                    >
                        <div class="origin-bottom will-change-transform" {@attach attachPortraitIdle}>
                            <enhanced:img
                                src={item.image}
                                alt="Character portrait"
                                class="h-auto w-36 cursor-pointer select-none object-contain drop-shadow-[4px_5px_0_rgba(10,10,10,0.16)] sm:w-56 md:w-60"
                            />
                        </div>
                    </div>
                {/each}

                <div class="mb-3 rounded-none border border-rule bg-paper-raised p-2">
                    <div class="grid grid-cols-1 gap-0.5">
                        {#each items as item (item.id)}
                            {@const isActive = selectedValue === item.value}
                            {#if item.id > 0}
                                <Button
                                    variant="ghost"
                                    class="h-auto justify-start gap-2 whitespace-normal rounded-none px-2 py-1.5 text-left font-mono text-[11px] tracking-[0.06em] uppercase transition-colors {isActive
                                        ? 'bg-ink text-paper hover:bg-ink hover:text-paper'
                                        : 'text-ink-soft hover:bg-paper hover:text-ink'}"
                                    onclick={() => selectItem(item.value)}
                                    aria-pressed={isActive}
                                >
                                    <span class="w-3 shrink-0 font-mono text-[10px] {isActive ? 'text-violet-accent' : 'text-ink-soft/50'}">
                                        {String(item.id).padStart(2, '0')}
                                    </span>
                                    {item.question}
                                </Button>
                            {/if}
                        {/each}
                    </div>
                </div>
            </div>

            <!-- bubble text dialog -->
            {#each visibleItems as item (item.id)}
                <div class="relative z-10 min-h-24 w-full rounded-none border border-ink bg-paper-raised">
                    <div class="flex items-center justify-between border-b border-rule px-4 py-1.5 font-mono text-[10px] tracking-[0.18em] text-ink-soft uppercase">
                        <span>// Dialog</span>
                        <span class="text-violet-accent">{String(item.id).padStart(2, '0')} / 03</span>
                    </div>
                    <div class="min-h-24 p-4">
                        <div use:typewriter={item.dialog} class="leading-relaxed **:inline font-mono text-[11px] tracking-[0.06em] text-ink uppercase">
                            {@html item.dialog}
                        </div>
                    </div>
                </div>
            {/each}
        </div>
    </div>

    <!-- Dokumen Component -->
    <div class="pointer-events-auto order-1 flex w-full flex-1 items-center justify-center p-6 sm:p-10 lg:order-2 lg:self-center lg:pr-14">
        <DocumentStack
            activeKey={selectedValue}
            activeComponent={activeItem?.component}
            showCover={showPortfolioCover}
            onCoverDismissed={() => (showPortfolioCover = false)}
        />
    </div>
</div>
