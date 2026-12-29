<script lang="ts">
  import { onMount, tick } from 'svelte';
  import gsap from 'gsap';
  import Input from '#lib/components/ui/input/input.svelte';
  import Textarea from '#lib/components/ui/textarea/textarea.svelte';
  import Label from '#lib/components/ui/label/label.svelte';
  import Button from '#lib/components/ui/button/button.svelte';

  interface Props {
    accessKey?: string;
    githubUrl?: string;
    linkedinUrl?: string;
    instagramUrl?: string;
    emailAddress?: string;
  }

  let {
    accessKey = import.meta.env.VITE_WEB3FORMS_ACCESS_KEY ?? '',
    githubUrl = 'https://github.com/RizkyZulkarnaen',
    linkedinUrl = 'https://linkedin.com',
    emailAddress = 'rizkizul38@gmail.com'
  }: Props = $props();

  let containerEl = $state<HTMLDivElement>();
  let statusBannerEl = $state<HTMLDivElement>();

  let name = $state('');
  let email = $state('');
  let message = $state('');
  let botcheck = $state(false);
  let status = $state<'idle' | 'submitting' | 'success' | 'error'>('idle');
  let feedbackText = $state('');

  const socials = $derived([
    {
      label: 'GitHub',
      href: githubUrl,
      handle: '@rizkizulkarnaen',
      icon: 'github'
    },
    {
      label: 'LinkedIn',
      href: linkedinUrl,
      handle: 'Rizki Zulkarnaen',
      icon: 'linkedin'
    },
    {
      label: 'Email',
      href: `mailto:${emailAddress}`,
      handle: emailAddress,
      icon: 'mail'
    }
  ]);

  onMount(() => {
    if (!containerEl) return;

    const ctx = gsap.context(() => {
      const paths = containerEl!.querySelectorAll<SVGPathElement>('.ink-stroke');
      paths.forEach((path) => {
        const len = path.getTotalLength();
        gsap.set(path, { strokeDasharray: len, strokeDashoffset: len });
      });

      const tl = gsap.timeline({ defaults: { ease: 'power2.out' } });

      tl.to(paths, {
        strokeDashoffset: 0,
        duration: 0.75,
        stagger: 0.18,
        delay: 0.12
      })
        .fromTo(
          '.social-card',
          { y: 8, opacity: 0 },
          {
            y: 0,
            opacity: 1,
            duration: 0.4,
            stagger: 0.07,
            clearProps: 'transform,opacity'
          },
          '-=0.45'
        )
        .fromTo(
          '.form-item',
          { y: 10, opacity: 0 },
          {
            y: 0,
            opacity: 1,
            duration: 0.4,
            stagger: 0.08,
            clearProps: 'transform,opacity'
          },
          '-=0.3'
        );
    }, containerEl);

    return () => ctx.revert();
  });

  async function animateStatusStamp() {
    await tick();
    if (!statusBannerEl) return;

    const checkPath = statusBannerEl.querySelector<SVGPathElement>('.stamp-stroke');
    if (checkPath) {
      const len = checkPath.getTotalLength();
      gsap.set(checkPath, { strokeDasharray: len, strokeDashoffset: len });
      gsap.to(checkPath, { strokeDashoffset: 0, duration: 0.5, ease: 'power2.out' });
    }

    gsap.fromTo(
      statusBannerEl,
      { scale: 0.96, y: 4, opacity: 0 },
      { scale: 1, y: 0, opacity: 1, duration: 0.3, ease: 'back.out(1.6)', clearProps: 'transform,opacity' }
    );
  }

  async function handleSubmit(event: SubmitEvent) {
    event.preventDefault();
    if (botcheck || status === 'submitting') return;

    if (!captchaToken) {
      status = 'error';
      feedbackText = 'Selesaikan verifikasi captcha terlebih dahulu.';
      await animateStatusStamp();
      return;
    }

    status = 'submitting';
    feedbackText = '';

    try {
      const response = await fetch('https://api.web3forms.com/submit', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Accept: 'application/json'
        },
        body: JSON.stringify({
          access_key: accessKey,
          name: name.trim(),
          email: email.trim(),
          subject: `Pesan Portfolio dari ${name.trim()}`,
          message: message.trim(),
          'h-captcha-response': captchaToken
        })
      });

      const result = await response.json();

      if (result.success) {
        status = 'success';
        feedbackText = 'Pesan terkirim! Terima kasih sudah menghubungi saya.';
        name = '';
        email = '';
        message = '';
      } else {
        status = 'error';
        feedbackText = result.message || 'Gagal mengirim pesan. Silakan coba lagi.';
      }
    } catch {
      status = 'error';
      feedbackText = 'Terjadi gangguan jaringan. Periksa koneksi Anda dan coba lagi.';
    }

    resetCaptcha();
    await animateStatusStamp();
  }

  const HCAPTCHA_SITEKEY = '50b2fe65-b00b-4b9e-ad62-3ba471098be2';

  type HCaptchaApi = {
    render: (el: HTMLElement, opts: Record<string, unknown>) => string;
    reset: (widgetId?: string) => void;
  };

  function getHCaptcha(): HCaptchaApi | undefined {
    if (typeof window === 'undefined') return undefined;
    return (window as unknown as { hcaptcha?: HCaptchaApi }).hcaptcha;
  }

  let captchaToken = $state('');
  let captchaEl = $state<HTMLDivElement>();
  let captchaFailed = $state(false);
  let captchaWidgetId: string | undefined;

  function loadHCaptcha(): Promise<void> {
    if (typeof window === 'undefined') return Promise.resolve();
    if (getHCaptcha()) return Promise.resolve();

    const existing = document.querySelector<HTMLScriptElement>('script[data-hcaptcha]');
    if (existing) {
      return new Promise((resolve) => {
        if (getHCaptcha()) return resolve();
        existing.addEventListener('load', () => resolve(), { once: true });
      });
    }

    return new Promise((resolve, reject) => {
      const script = document.createElement('script');
      script.src = 'https://js.hcaptcha.com/1/api.js?render=explicit&onload=__onHCaptchaLoad';
      script.async = true;
      script.defer = true;
      script.dataset.hcaptcha = 'true';
      (window as unknown as { __onHCaptchaLoad?: () => void }).__onHCaptchaLoad = () => resolve();
      script.onerror = () => reject(new Error('Gagal memuat hCaptcha'));
      document.head.appendChild(script);
    });
  }

  function resetCaptcha() {
    const hcaptcha = getHCaptcha();
    if (hcaptcha && captchaWidgetId) hcaptcha.reset(captchaWidgetId);
    captchaToken = '';
  }

  onMount(() => {
    let disposed = false;

    loadHCaptcha()
      .then(() => {
        const hcaptcha = getHCaptcha();
        if (disposed || !hcaptcha || !captchaEl) return;

        captchaWidgetId = hcaptcha.render(captchaEl, {
          sitekey: HCAPTCHA_SITEKEY,
          theme: 'light',
          size: 'normal',
          callback: (token: string) => {
            captchaToken = token;
            captchaFailed = false;
            if (status === 'error') {
              status = 'idle';
              feedbackText = '';
            }
          },
          'expired-callback': () => {
            captchaToken = '';
          },
          'error-callback': () => {
            captchaToken = '';
            captchaFailed = true;
          }
        });
      })
      .catch(() => {
        if (!disposed) captchaFailed = true;
      });

    return () => {
      disposed = true;
    };
  });
</script>

<div bind:this={containerEl} class="relative flex h-full flex-col justify-between p-7 text-ink">
  <div>
    <!-- Header Dokumen -->
    <div class="flex items-center justify-between border-b border-rule pb-2 font-mono text-[11px] tracking-[0.18em] text-ink-soft uppercase select-none">
      <span>BERKAS // 03</span>
      <span>KONTAK &amp; KOLABORASI</span>
    </div>

    <!-- Judul & Coretan Tinta -->
    <div class="mt-4 flex flex-wrap items-end justify-between gap-4 select-none">
      <div>
        <span class="flex items-center gap-2 font-mono text-[10px] tracking-[0.18em] text-violet-accent uppercase">
          <span class="h-px w-6 bg-violet-accent"></span>
          Mari Terhubung
        </span>
        <div class="relative mt-0.5 inline-block">
          <h1 class="text-3xl font-black tracking-[-0.03em] text-ink sm:text-4xl">
            Hubungi <span class="text-violet-accent">Saya</span>
          </h1>
          <svg class="mt-0.5 h-3 w-full overflow-visible" viewBox="0 0 210 12" fill="none">
            <path
              class="ink-stroke"
              d="M2 5.5C55 2.5 152 2 208 4.5"
              stroke="#141414"
              stroke-width="2.2"
              stroke-linecap="round"
            />
            <path
              class="ink-stroke"
              d="M16 9.5C72 7.5 140 7.5 190 9"
              stroke="#141414"
              stroke-width="1.4"
              stroke-linecap="round"
            />
          </svg>
        </div>
      </div>

      <!-- Ikon Sosial Media Monokrom -->
      <div class="flex items-center gap-2">
        {#each socials as item}
          <a
            href={item.href}
            target={item.icon === 'mail' ? undefined : '_blank'}
            rel={item.icon === 'mail' ? undefined : 'noopener noreferrer'}
            aria-label={item.label}
            title={`${item.label} (${item.handle})`}
            class="social-card flex h-9 w-9 shrink-0 items-center justify-center rounded-none border border-rule bg-paper-raised text-ink transition-[background-color,border-color,color] duration-150 hover:border-ink hover:bg-ink hover:text-paper"
          >
            {#if item.icon === 'github'}
              <svg width="16" height="16" class="block h-4 w-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4" />
                <path d="M9 18c-4.51 2-5-2-7-2" />
              </svg>
            {:else if item.icon === 'linkedin'}
              <svg width="16" height="16" class="block h-4 w-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z" />
                <rect width="4" height="12" x="2" y="9" />
                <circle cx="4" cy="4" r="2" />
              </svg>
            {:else}
              <svg width="16" height="16" class="block h-4 w-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect width="20" height="16" x="2" y="4" rx="2" />
                <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
              </svg>
            {/if}
          </a>
        {/each}
      </div>
    </div>

    <!-- Sub-header Form dengan Panah Coretan -->
    <div class="mt-4 flex items-center gap-2 select-none">
      <span class="font-mono text-[10px] font-bold tracking-[0.18em] text-ink uppercase">
        Formulir Pesan Langsung
      </span>
      <svg class="h-5 w-10 overflow-visible" viewBox="0 0 42 20" fill="none">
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

    <!-- Form Email (shadcn-svelte + Web3Forms) -->
    <form onsubmit={handleSubmit} class="mt-2.5 space-y-2.5">
      <input type="checkbox" name="botcheck" class="hidden" bind:checked={botcheck} tabindex="-1" autocomplete="off" />

      <div class="grid grid-cols-1 gap-2.5 sm:grid-cols-2">
        <div class="form-item space-y-1">
          <Label for="contact-name" class="font-mono text-[10px] font-semibold uppercase tracking-[0.16em] text-ink-soft">
            Nama
          </Label>
          <Input
            id="contact-name"
            name="name"
            type="text"
            required
            bind:value={name}
            placeholder="Nama kamu"
            class="h-8.5 rounded-none border-rule bg-paper-raised text-xs text-ink placeholder:text-ink-soft/60 focus-visible:border-ink focus-visible:ring-1 focus-visible:ring-ink focus-visible:ring-offset-0"
          />
        </div>

        <div class="form-item space-y-1">
          <Label for="contact-email" class="font-mono text-[10px] font-semibold uppercase tracking-[0.16em] text-ink-soft">
            Email
          </Label>
          <Input
            id="contact-email"
            name="email"
            type="email"
            required
            bind:value={email}
            placeholder="nama@email.com"
            class="h-8.5 rounded-none border-rule bg-paper-raised text-xs text-ink placeholder:text-ink-soft/60 focus-visible:border-ink focus-visible:ring-1 focus-visible:ring-ink focus-visible:ring-offset-0"
          />
        </div>
      </div>

      <div class="form-item space-y-1">
        <Label for="contact-message" class="font-mono text-[10px] font-semibold uppercase tracking-[0.16em] text-ink-soft">
          Pesan
        </Label>
        <Textarea
          id="contact-message"
          name="message"
          required
          rows={2}
          bind:value={message}
          placeholder="Ceritakan singkat proyek atau topik yang ingin didiskusikan..."
          class="min-h-16.5 resize-none rounded-none border-rule bg-paper-raised text-xs text-ink placeholder:text-ink-soft/60 focus-visible:border-ink focus-visible:ring-1 focus-visible:ring-ink focus-visible:ring-offset-0"
        />
      </div>

      <!-- Baris Captcha Ringkas & Tombol Kirim -->
      <div class="form-item flex flex-wrap items-center justify-between gap-2.5 pt-0.5">
        <!-- Kontainer pembatas dimensi hasil scale 0.75 (304x78 -> 228x59) -->
        <div class="relative h-18 w-60 shrink-0 overflow-hidden rounded-none">
          <div bind:this={captchaEl} class="origin-top-left scale-[0.75]"></div>
        </div>

        <Button
          type="submit"
          disabled={status === 'submitting'}
          class="h-9 shrink-0 cursor-pointer rounded-none border border-ink bg-ink px-4 font-mono text-[11px] font-semibold tracking-[0.16em] text-paper uppercase transition-colors hover:bg-ink-soft disabled:opacity-60"
        >
          {#if status === 'submitting'}
            Mengirim...
          {:else}
            Kirim Pesan →
          {/if}
        </Button>
      </div>

      {#if captchaFailed}
        <p class="font-mono text-[11px] text-red-600">
          Captcha gagal dimuat. Muat ulang halaman untuk mencoba lagi.
        </p>
      {/if}

      {#if status === 'success' || status === 'error'}
        <div
          bind:this={statusBannerEl}
          class="flex items-center gap-2 rounded-none border border-ink bg-paper-raised px-2.5 py-1 font-mono text-[11px] text-ink"
        >
          {#if status === 'success'}
            <svg width="14" height="14" class="block h-3.5 w-3.5 shrink-0 overflow-visible" viewBox="0 0 16 16" fill="none">
              <path
                class="stamp-stroke"
                d="M2.5 8.5L6.5 12.5L13.5 4"
                stroke="#7c3aed"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          {:else}
            <span class="font-bold">!</span>
          {/if}
          <span class="truncate">{feedbackText}</span>
        </div>
      {/if}
    </form>
  </div>

  <!-- Footer Coretan Tipis -->
  <div class="mt-2 flex items-center justify-between border-t border-dashed border-rule pt-2.5 font-mono text-[10px] tracking-[0.12em] text-ink-soft uppercase select-none">
    <span>Respon: Maks. 1x24 Jam</span>
    <span>03 / 03</span>
  </div>
</div>
