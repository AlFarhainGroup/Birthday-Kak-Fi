# Untuk Rafiah

Laman ucapan hari jadi interaktif. Ia web statik biasa: HTML, gambar dan video, tanpa build dan tanpa server.

## Kandungan

```
index.html        Laman utama (CSS dan JS semua dalam fail ni)
photos/           10 gambar (p01.jpg – p10.jpg)
video/            kak-fi.mp4 + poster.jpg
robots.txt        Halang Google index
.nojekyll         Untuk GitHub Pages
```

## Flow

1. Sampul surat → tekan untuk buka (muzik kotak mula main)
2. Countdown 3‑2‑1 → Selamat Hari Jadi, Isteri Tercinta, Rafiah
3. Pilih Kejutan: Kenangan · Ucapan · Lagu
4. Hadiah (terbuka lepas 3 kejutan) → gambar jadi bentuk hati → video kejutan

## Deploy

**Vercel (disyorkan):** Add New Project → Import repo ni → Framework: *Other* → Deploy.
Tiada build command, tiada output directory.

**GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → `main` / root.
Nota: Pages untuk repo *private* perlukan pelan berbayar GitHub. Kalau repo private, guna Vercel.

## Edit

| Nak tukar | Cari dalam `index.html` |
|---|---|
| Surat ucapan | `const MSG=` |
| Kapsyen Kenangan | `const GAL=` |
| Nama dalam countdown | `const NAME=` |
| Link lagu | `class="lk` |
| Gambar | ganti fail dalam `photos/` (nama sama) |

## Privasi

Laman ni ada gambar keluarga. Simpan repo sebagai **Private**, dan kongsi link terus kepada penerima sahaja.
