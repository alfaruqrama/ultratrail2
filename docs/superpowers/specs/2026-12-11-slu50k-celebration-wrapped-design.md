# SLU 50K 2026 — Race Wrapped untuk Ziya

Tanggal: 2026-12-11
Status: menunggu approval

## Intent & why

Ziya menyelesaikan ultra trail pertamanya: Siksorogo Lawu Ultra 2026, 50K,
5 Desember 2026. Waktu finis **16:45:36** (net), **13 menit sebelum cut-off 17:00**.
Halaman `index.html` sekarang masih berupa *race plan* (checklist, Plan A/B/C,
split per WS) — dokumen tentang cara finis. Setelah lomba selesai, halaman itu
diganti menjadi perayaan: bukan lagi "cara finis", tapi "kamu sudah finis".

Audiens: Ziya. Halaman ini untuk dibuka sendiri, diulang, dan mungkin dibagikan
ke teman/keluarga. Nada: hangat, personal, bangga — tapi tidak berlebihan.
Semua angka asli dari timing system, tidak ada yang dibuat-buat.

## Goals

- Merayakan finis ultra pertama dengan data asli.
- Cerita mengalir satu per satu (bukan satu dokumen panjang).
- Tetap terasa satu keluarga desain dengan race plan lama (cream, Georgia, pine/clay).
- Bisa dibuka offline setelah load pertama, tanpa dependensi eksternal.

## Non-goals

- Bukan halaman statistik/leaderboard. Tidak ada tabel lengkap semua pelari.
- Tidak menampilkan checklist lagi sebagai hal yang perlu dicentang.
- Tidak ada backend, build step, atau library eksternal.
- Tidak mengklaim penyebab kejadian yang tidak ada di data (mis. kenapa lama di Cemoro Sewu).

## Constraints

- Satu file HTML dengan CSS/JS inline (sama seperti `index.html` sekarang), agar
  bisa dibuka langsung dari disk dan di-deploy ke GitHub Pages tanpa build.
- Video replay 15 MB (30 detik, 1080×1920, tanpa audio). Disimpan lokal di
  `assets/replay.mp4` + poster `assets/replay-poster.jpg`. Tidak di-embed dari
  rutegpx (tidak ada mekanisme embed, dan lokal lebih tahan lama).
- Mobile-first: mayoritas dibuka dari HP. Harus nyaman di 375×667 sampai desktop.
- Hormati `prefers-reduced-motion`.

## Data (sumber: screenshot STS + video replay)

Gun time 16:46:19 · Net time **16:45:36** · Start line 00:00:42.
Overall 752 · Gender rank 84 · Category rank 84 (Open, Female) · BIB 5673.

Checkpoint (jam dinding, 5 Des 2026):

| Titik | Km | Jam |
|---|---|---|
| Start Line | 0 | 00:00:42 |
| Cemoro Wayang | 6,4 | 01:24:59 |
| Pipa Laverpool | 9,8 | 02:36:41 |
| BC Cemoro Sewu | 21,4 | 05:10:50 |
| POS 5 Cemoro Sewu (CP2) | 21,4 | 08:43:05 |
| Puncak Lawu | 22,5 | 09:23:43 |
| Candi Cetho (CP3) | 31,4 | 12:12:34 |
| Segoro Gunung | 37,6 | 13:53:58 |
| Madirda | 43,4 | 15:22:41 |
| WS Pancot | 47,5 | 16:26:36 |
| Finish Line | ±49 | 16:46:19 |

Turunan yang dipakai di halaman (elapsed dari start):

- Cemoro Wayang **1:24:17** vs plan Plan C 1:50 → **26 menit lebih cepat**.
- CP2 **8:42:23** vs plan 8:10 → 32 menit di belakang; **17 menit sebelum cut-off 9:00**.
- Candi Cetho → finish **4 jam 34 menit** vs perkiraan plan 4:45.
- Rencana Plan C finis 16:15; kenyataan 16:45:36 — 30 menit di belakang plan,
  13 menit sebelum cut-off.

Catatan kejujuran: posisi km Candi Cetho di hasil (31,4) sedikit berbeda dari plan
(33), jadi perbandingan CP3 diberi catatan kaki. Tidak ada klaim tentang apa yang
terjadi selama rentang 05:10–08:43 di Cemoro Sewu selain fakta jamnya.

## Approaches (dipilih user)

1. "Surat untuk Ziya" — babak naratif berbasis checkpoint. Ditolak user.
2. **"Race Wrapped" — kartu-kartu angka besar, dibuka satu per satu. DIPILIH.**
3. "Rencana, selesai" — plan lama dibalik ke bentuk lampau. Ditolak, tapi
   tabel "Plan C vs Kamu" dipakai sebagai bagian penutup.

Format buka halaman: **story / swipe vertikal** (dipilih user) — tiap babak
100dvh, scroll-snap vertikal, progress bar tersegmentasi di atas seperti
Instagram Stories, plus tombol ↑/↓ dan keyboard.

Plan lama: **disimpan sebagai arsip** (`plan.html`), ditautkan dari babak
"Plan vs Kamu" dan dari footer.

## Struktur 12 babak

1. **Cover** — "16:45:36" raksasa, badge FINISHED, "Ziya finis ultra pertamanya."
2. **00:00:42 · Start** — latar malam. "50 km dimulai dalam gelap."
3. **Km 6,4–9,8 · Dua jam pertama** — 01:24:59 & 02:36:41; 26 menit lebih cepat dari plan.
4. **05:10:50 · Cemoro Sewu, terbit** — latar fajar. Tiba di basecamp saat langit mulai terang.
5. **08:43:05 · 17 menit** — babak inti. CP2, cut-off 9:00. Kutipan dari plan sendiri:
   "Yang dilawan adalah berhenti."
6. **09:23:43 · Puncak Lawu** — 3.265 m; titik tertinggi.
7. **12:12:34 · Candi Cetho** — drop bag, ganti kaos kaki; setengah perjalanan lebih.
8. **4:34 · 17 km terakhir** — 13:53 / 15:22 / 16:26; lebih cepat dari perkiraan plan.
9. **16:45:36 · Finish** — 13 menit sebelum 17:00; 752 overall, 84 perempuan, 84 kategori.
10. **Replay 30 detik** — video lokal, autoplay saat terlihat, pause saat keluar, poster
    sebelum main, tombol tonton ulang.
11. **Plan vs Kamu** — tabel 5 baris + catatan kaki + tautan ke `plan.html`.
12. **Penutup** — "Ultra pertama. Selesai." + tanggal, BIB, tanda tangan kecil.

## Desain visual

- Palet tetap dari plan: `--bg #FAFAF7`, `--ink #1B1D19`, `--pine #3F5B44`,
  `--clay #AD7440`. Tambahan varian per babak: malam (ink gelap, aksen lampu),
  fajar (gradien clay→cream), siang (cream), finis (pine).
- Tipografi: Georgia untuk angka besar dan judul; sans untuk label.
- Angka besar (`clamp(64px, 22vw, 180px)`) dengan `font-variant-numeric: tabular-nums`,
  count-up saat masuk layar.
- Progress bar atas: 12 segmen tipis, terisi sesuai posisi; label babak kecil di bawahnya.
- Rail elevasi mini (SVG vertikal) di kanan: titik bergerak sesuai km babak.
  Disembunyikan di layar < 720px agar tidak berdesakan.
- Animasi masuk: fade + translate 12px, stagger 60ms; satu garis yang tumbuh.
- `prefers-reduced-motion: reduce` → tanpa count-up/animasi, langsung tampil.

## Interaksi

- Scroll-snap vertikal (`scroll-snap-type: y mandatory`), plus tombol ↑/↓ fixed,
  keyboard ArrowUp/Down/PageUp/PageDown/Home/End, dan swipe (native scroll).
- `history.replaceState` hash `#babak-n` agar posisi bisa dibagikan/di-refresh.
- Babak video: `IntersectionObserver` (threshold .6) mainkan `video.play()`; keluar → pause + reset.
- Semua konten terbaca tanpa JS (fallback: scroll biasa, angka sudah final di HTML).

## File

- `index.html` — baru: Race Wrapped (12 babak).
- `plan.html` — pindahan `index.html` lama, ditambah tautan kembali ke wrapped di atas.
- `assets/replay.mp4` — salinan video 30 detik.
- `assets/replay-poster.jpg` — frame akhir (finish) sebagai poster.

## Yang diserahkan ke builder

- Nada copy tiap babak (maks 2 kalimat per babak; jangan menjelaskan mekanisme).
- Efek masuk mana yang dipakai per babak.
- Detail layout di desktop (kolom sempit di tengah, maks 720px).
