# Portfolio — Rizki Zulkarnaen

Portfolio pribadi bergaya **dokumen kertas monokrom**: satu lembar kertas bertumpuk yang bisa dibalik halaman, dengan tinta hitam, garis tegas, dan coretan tangan.

Dibangun dengan SvelteKit 5 (runes), Tailwind CSS v4, dan shadcn-svelte. Animasi memakai GSAP untuk coretan tinta dan `motion` untuk interaksi spring.

## Stack

| Bagian | Teknologi |
| --- | --- |
| Framework | SvelteKit 5 (`runes` dipaksa aktif) + TypeScript |
| Build | Vite 8 |
| Styling | Tailwind CSS v4 (`@tailwindcss/vite`) + `@tailwindcss/forms` |
| Komponen | shadcn-svelte (`bits-ui`), ikon `@iconify/svelte` / `@lucide/svelte` |
| Animasi | `gsap`, `motion` |
| Gambar | `@sveltejs/enhanced-img` |
| Konten | `mdsvex` (`.svx`, `.md`) |
| Testing / docs | Storybook 10 + Vitest (browser mode, Playwright) |
| Deploy | `@sveltejs/adapter-static` → GitHub Pages |

## Menjalankan proyek

Butuh Node.js 22 (sama seperti workflow deploy). File `.npmrc` berisi `engine-strict=true`, jadi `npm install` akan menolak versi Node yang tidak cocok bila `engines` ditambahkan ke `package.json`.

```sh
npm install
npm run dev
```

Buka `http://localhost:5173`. Untuk membuka tab browser otomatis:

```sh
npm run dev -- --open
```

## Perintah

| Perintah | Fungsi |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Build produksi ke `build/` (static, prerender) |
| `npm run preview` | Pratinjau hasil build |
| `npm run check` | `svelte-check` + sinkronisasi tipe |
| `npm run check:watch` | Sama, mode watch |
| `npm run lint` | Cek format dengan Prettier |
| `npm run format` | Tulis ulang format dengan Prettier |
| `npm run storybook` | Storybook di `localhost:6006` |
| `npm run build-storybook` | Build Storybook statis |

## Struktur

```
src/
├── app.html
├── routes/
│   ├── +layout.svelte        # nav, latar kertas, import CSS global
│   ├── +layout.ts            # prerender = true
│   ├── +page.svelte          # karakter, daftar pertanyaan, bubble dialog
│   └── layout.css
├── lib/
│   ├── components/
│   │   ├── PaperBackground.svelte  # latar dot-paper + scrap kertas
│   │   ├── DocumentStack.svelte    # tumpukan kertas & transisi halaman
│   │   ├── PortfolioCover.svelte   # halaman sampul (BERKAS // 00)
│   │   ├── Aboutme.svelte          # profil (BERKAS // 01)
│   │   ├── Project.svelte          # daftar proyek (BERKAS // 02)
│   │   ├── Contact.svelte          # kontak (BERKAS // 03)
│   │   └── ui/                     # komponen shadcn-svelte
│   ├── assets/
│   │   ├── app.css                 # token Tailwind + tema shadcn
│   │   ├── styles/fonts.css        # @font-face lokal
│   │   ├── fonts/
│   │   └── images/                 # foto proyek & potret karakter
│   ├── hooks/                      # kosong, disiapkan untuk hook shadcn
│   ├── utils.ts
│   └── index.ts
└── stories/                        # story bawaan Storybook
```

Import memakai alias `#lib/*` (didefinisikan di `package.json` → `imports`), misalnya:

```ts
import DocumentStack from '#lib/components/DocumentStack.svelte';
```

Catatan: entri `#lib` (tanpa `/*`) mengarah ke `./src/lib/index.js`, sedangkan berkas yang ada adalah `src/lib/index.ts`. Pakai bentuk `#lib/*` agar tidak bergantung pada barrel file tersebut.

## Alur halaman

`+page.svelte` menyimpan satu state `selectedValue` (`A`–`D`), default `D`. Setiap pilihan memetakan ke komponen dokumen:

| Pilihan | Komponen | Isi |
| --- | --- | --- |
| `A` | `Aboutme` | Profil, foto, dan tech stack |
| `B` | `Project` | Carousel kartu proyek + dialog detail 3D |
| `C` | `Contact` | Form kontak |
| `D` | — | Sampul (`PortfolioCover`), tampil saat `showCover` masih `true` |

`DocumentStack` menerima `activeKey`, `activeComponent`, dan `showCover`, lalu menganimasikan pergantian halaman dengan GSAP. Sampul otomatis ditutup pada interaksi pertama dan tidak muncul kembali.

## Konfigurasi

Sebagian besar konfigurasi SvelteKit ada di dalam `vite.config.ts` (tidak ada `svelte.config.js`), termasuk adapter static, prerender, dan preprocess mdsvex.

Build static memakai `fallback: 'index.html'` dan `strict: true`, sehingga setiap route harus bisa diprerender.

## Variabel lingkungan

Form kontak mengirim ke [Web3Forms](https://web3forms.com/) dan dilindungi hCaptcha.

Buat `.env` di root:

```sh
VITE_WEB3FORMS_ACCESS_KEY=your_access_key
```

Tanpa key ini form tetap tampil, tetapi pengiriman akan gagal. Variabel `VITE_*` ikut ter-bundle ke sisi klien — jangan simpan rahasia selain access key publik di sini.

Untuk deploy, key dibaca dari GitHub Actions secret `VITE_WEB3FORMS_ACCESS_KEY`.

## Deploy

Workflow `.github/workflows/deploy.yml` menjalankan build dan deploy ke GitHub Pages setiap push ke `main` (atau manual lewat `workflow_dispatch`).

`BASE_PATH` diisi otomatis dari output `actions/configure-pages`, lalu dipakai sebagai `paths.base` di `vite.config.ts` — jadi situs bisa jalan di `<user>.github.io` maupun di path `/<repo>`.

## Konvensi kode

Prettier dikonfigurasi di `prettier.config.js`: tab, kutip tunggal, tanpa trailing comma, `printWidth` 100, dengan plugin Svelte dan Tailwind.

Panduan desain ada di `.agents/skills/`:

- `portfolio-paper-theme` — aturan komponen di dalam kertas: monokrom `zinc`, `rounded-sm`, hard shadow, header/footer `BERKAS // 0X`, coretan `.ink-stroke` yang dianimasikan lewat `gsap.context`.
- `antislop-ui` — daftar pola UI yang harus dihindari.

Saat membuat komponen section baru, ikuti struktur dokumen: header `BERKAS // 0X`, isi, lalu footer `0X / 0Y`.

## Kredit

Dibuat oleh [Rizki Zulkarnaen](https://github.com/RizkyZulkarnaen).
