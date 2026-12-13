# SLU 50K Race Wrapped — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the race-plan `index.html` with a 12-slide, scroll-snapped celebration page ("Race Wrapped") for Ziya's first 50K finish, and archive the old plan as `plan.html`.

**Architecture:** One static HTML file with inline CSS/JS, no build step and no external dependencies. Slides are `<section>`s of 100svh inside a scroll-snap container; a small script drives the progress bar, slide counter, hash, count-up reveals, the elevation rail, and the replay video's play/pause via `IntersectionObserver`.

**Tech Stack:** HTML5, CSS (custom properties, `scroll-snap`, `clamp`, `prefers-reduced-motion`), vanilla JS. Local assets in `assets/`.

**Spec:** `docs/superpowers/specs/2026-12-11-slu50k-celebration-wrapped-design.md`

## Global Constraints

- No external network requests at runtime (no fonts, no CDN, no iframe to rutegpx).
- Content must be readable with JS disabled: all final numbers hard-coded in HTML.
- Mobile-first: correct at 375×667; desktop content column max 720px.
- Honor `prefers-reduced-motion: reduce`: no count-up, no entrance transitions.
- Copy is Indonesian, informal "kamu", max ~2 sentences per slide body.
- Numbers are exactly: net **16:45:36**, gun 16:46:19, start 00:00:42, overall **752**, gender **84**, category **84**, BIB **5673**.
- Never claim a pace/distance comparison the data does not support; use time-of-day comparisons with the footnote about plan km 53 vs result km 49,2.

## Review Focus

- A slide's text overflows the viewport on a small phone (320px wide / short landscape) — expected: no clipping, no horizontal scroll, long words wrap.
- Replay video autoplays with sound or never starts because autoplay is blocked — expected: starts muted, and if blocked shows a tappable play overlay.
- User lands on `index.html#babak-9` from a shared link or refresh — expected: deck opens at that slide.
- Keyboard-only or screen-reader user navigates the deck — expected: slides reachable in order, buttons labelled, decorative elements `aria-hidden`.
- Reduced-motion user opens the page — expected: all numbers visible immediately, no animation-dependent content hidden.

---

### Task 1: Archive the old plan as `plan.html`

**Files:**
- Create: `plan.html` (from current `index.html`)
- Modify: `index.html` (replaced in Task 2)

**Interfaces:**
- Produces: `plan.html` reachable at relative path `plan.html` from the wrapped page.

- [ ] **Step 1: Copy the old plan**

Run: `git mv index.html plan.html`

- [ ] **Step 2: Add a back-link banner**

In `plan.html`, immediately after `<body>`, insert a slim bar linking back:

```html
<div style="background:#DEE7DE;color:#3F5B44;font-size:13px;padding:10px 20px;text-align:center;">
  Arsip · rencana yang dibawa ke garis start — <a href="index.html" style="color:#3F5B44;font-weight:600;">kembali ke Race Wrapped →</a>
</div>
```

- [ ] **Step 3: Verify**

Run: `open plan.html` (or serve it) — banner shows, checklist still toggles, tabs still switch.

- [ ] **Step 4: Commit**

```bash
git add plan.html index.html
git commit -m "chore: archive race plan as plan.html"
```

---

### Task 2: Build the deck shell, themes, and all 12 slides

**Files:**
- Create: `index.html`
- Read: `assets/replay.mp4`, `assets/replay-poster.jpg`

**Interfaces:**
- Produces: `.slide` sections with `id="babak-N"` and `data-km` (number, 0–49.2); `.js-progress` container; `#count`; `#prev`/`#next`; `#replay` video element; `[data-count]` numeric reveals.

- [ ] **Step 1: Write the HTML shell + CSS tokens/themes**

Slides use a shared `.slide` with theme classes: `.t-cover`, `.t-night`, `.t-dawn`, `.t-day`, `.t-peak`, `.t-dusk`, `.t-finish`, `.t-paper`. Each theme sets `--fg`, `--fg-soft`, `--accent`, `background`.

- [ ] **Step 2: Write slide content (copy below, verbatim)**

1. Cover — kicker `Siksorogo Lawu Ultra 2026 · 50K`; big `16:45:36`; h1 `Ziya finis ultra pertamanya.`; lede `5 Desember 2026 · BIB 5673 · start tengah malam, finis sore hari.`; badges `✓ FINISHED`, `Open · Female`.
2. `00:00:42 · Start Line` — `Dimulai dalam gelap.` — `Headlamp di kepala, 50 kilometer di depan. Tidak ada yang tahu bagaimana hari itu akan berjalan — termasuk kamu.` — stats `53 km`, `+3.599 m`, `17:00 cut-off`.
3. `01:24:59 · 02:36:41` — `Dua jam pertama, lebih cepat dari rencana.` — `Cemoro Wayang di 1:24:59, 26 menit lebih cepat dari target plan. Pipa Laverpool 02:36:41. Kamu menahan diri, dan itu bekerja.`
4. `05:10:50 · BC Cemoro Sewu` — `Langit mulai terang di ketinggian.` — `Kamu mendaki sepanjang malam dan sampai di basecamp saat fajar. Lawu menyambut dengan cahaya pertama.`
5. `08:43:05 · Pos 5 Cemoro Sewu · km 21,4` — big `17` `menit` — `Itu sisa waktumu sebelum pintu CP2 ditutup pukul 09:00. Di plan kamu menulis: lewat 8:40, masuk mode survival. Kamu tiba 8:43 — dan tetap melangkah.` — quote `Cut-off bukan lawan; yang dilawan adalah berhenti.`
6. `09:23:43 · Puncak Lawu · km 22,5` — `Titik tertinggi. 3.265 m.` — `Semua tanjakan besar sudah di belakang. Yang tersisa: turun panjang, dan menjaga kaki tetap utuh.`
7. `12:12:34 · Candi Cetho · CP3` — `Drop bag. Kaos kaki kering. Terus.` — `Titik paling tertinggal dari rencana — dan justru di sini kamu mengisi ulang: kaki kering, bekal, tekad.`
8. `13:53 · 15:22 · 16:26` — `17 km terakhir: 4 jam 34 menit.` — `Di Candi Cetho kamu 42 menit di belakang jadwal. Di garis finis, 30 menit. Kamu memangkas 12 menit di bagian yang paling menyakitkan.`
9. Finish — big `16:45:36`; `Finis.` — `14 menit sebelum pintu ditutup. Ultra pertama. Selesai.` — stats `752 overall`, `84 perempuan`, `84 kategori`.
10. Replay — `30 detik. 16 jam 45 menit.` — video `assets/replay.mp4`, poster `assets/replay-poster.jpg`, muted, playsinline, loop, controls.
11. Plan vs Kamu — table rows: Cemoro Wayang `1:50` / `1:24:59` / `−26 mnt`; CP2 `8:10` / `8:43:05` / `+33 mnt`; Candi Cetho `11:30` / `12:12:34` / `+42 mnt`; Finish `16:15` / `16:45:36` / `+30 mnt`. Footnote: plan memakai 53 km (Cetho km 33), hasil mencatat 49,2 km (km 31,4) — perbandingan berbasis jam. Link `plan.html`.
12. Closing — `Ultra pertama. Selesai.` — `Siksorogo Lawu Ultra 2026 · 5 Desember 2026 · BIB 5673` — `Untuk Ziya.`

- [ ] **Step 3: Verify layout at 375px and 1440px**

Use the browser preview; screenshot both widths. Expected: no horizontal scrollbar, every slide fits 100svh without clipping body copy.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add Race Wrapped deck for Ziya's SLU 50K finish"
```

---

### Task 3: Behavior script

**Files:**
- Modify: `index.html` (bottom `<script>`)

**Interfaces:**
- Consumes: `.slide`, `#count`, `#prev`, `#next`, `[data-count]`, `#replay`, `.js-progress`.

- [ ] **Step 1: Implement slide tracking**

`IntersectionObserver` on slides (threshold .5) → set active index; update `#count` to `N/12`, fill `.js-progress` segments up to N, update rail dot `top = (data-km / 49.2 * 100)%`, `history.replaceState` to `#babak-N`.

- [ ] **Step 2: Implement navigation**

`#prev`/`#next` scroll by one viewport with `scrollIntoView({behavior:'smooth'})`; ArrowUp/ArrowDown/PageUp/PageDown/Home/End; buttons disabled at ends. On load, if `location.hash` matches a slide, `scrollIntoView({behavior:'auto'})`.

- [ ] **Step 3: Implement reveals**

On first activation of a slide, add `.in`; for `[data-count]`, animate 0→value over 900ms with `requestAnimationFrame`, formatting with `toLocaleString('id-ID')`. Skip animation when `matchMedia('(prefers-reduced-motion: reduce)').matches`.

- [ ] **Step 4: Implement video control**

`IntersectionObserver` threshold .6 on `#replay`: entering → `play().catch(() => show play overlay)`; leaving → `pause()`. Tap on overlay plays.

- [ ] **Step 5: Verify**

Check: progress fills and counter updates on scroll; refresh at `#babak-5` opens slide 5; video plays only when visible; keyboard arrows move slides; with reduced motion enabled numbers are final immediately.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add deck navigation, progress, reveals and replay control"
```

---

### Task 4: Preview and polish

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Screenshot every slide** at 375×812 and one desktop width; fix overflow, contrast, or spacing issues found.
- [ ] **Step 2: Check contrast** of body text on night/dawn/dusk themes ≥ 4.5:1 for body, ≥ 3:1 for display.
- [ ] **Step 3: Commit** any polish as `fix: polish wrapped deck spacing and contrast`.
