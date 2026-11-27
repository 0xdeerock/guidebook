---
title: Riset Tren 30 Hari Lintas Platform Pakai 1 Perintah (last30days-skill)
short: Riset tren 30 hari (last30days)
description: "Cheat sheet pasang dan 5 contoh prompt siap pakai untuk last30days-skill (MIT): menyisir Reddit, transkrip YouTube, Hacker News, dan X dalam satu perintah."
video: "015"
tool: last30days-skill
dicek: 2026-11-27
tayang: 2026-11-27
links:
  instagram:
  tiktok:
  youtube:
---

# Riset Tren 30 Hari Lintas Platform Pakai 1 Perintah

**`last30days-skill`** adalah skill open-source buatan Matt Van Horn yang mengubah AI coding agent (Claude Code, Cursor, Codex, Gemini CLI, dan Copilot) menjadi mesin riset tren 30 hari terakhir.

Satu perintah `/last30days` menyisir diskusi publik secara paralel di banyak platform, lalu memberi skor berdasarkan interaksi asli (upvote, komentar, transkrip YouTube, sampai odds pasar prediksi). Setelah itu, skill ini mengadu sinyal antarplatform (*cross-platform convergence*) agar langsung kelihatan topik mana yang benar-benar naik dan mana yang hanya ramai di satu tempat.

| Repo | Pembuat | Lisensi | Alamat |
| --- | --- | --- | --- |
| `last30days-skill` | Matt Van Horn (`mvanhorn`) | MIT (gratis, open-source) | [github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) |

## Yang lo butuhin

- **AI Agent Host** yang mendukung Agent Skills: Claude Code, Cursor, Codex CLI, Gemini CLI, atau Copilot. *(Skill-nya gratis MIT, tetapi kuota atau langganan tetap mengikuti agent yang lo pakai.)*
- **Python 3.12+** terpasang di komputer (`python --version` atau `python3 --version`).
- **`yt-dlp`** terpasang di `PATH` supaya skill bisa menarik metadata dan transkrip video YouTube tanpa memerlukan YouTube API key.
- **Node.js** (hanya jika memasang lewat `npx skills add`).

::: tip Cek cepat di terminal sebelum mulai
```bash
python --version
yt-dlp --version
```
Kalau `yt-dlp` belum ada, pasang cepat lewat `winget install yt-dlp.yt-dlp` (Windows) atau `brew install yt-dlp` (macOS).
:::

## Cara pasang (pilih 1 sesuai tool lo)

### Opsi 1: Claude Code (paling cepat lewat plugin)

Ketik dua baris ini satu per satu di Claude Code:

```text
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

### Opsi 2: Lintas agent (Cursor, Codex, Gemini CLI, Copilot)

Jalankan satu baris ini di terminal agar skill terpasang global di semua proyek lo:

```bash
npx skills add mvanhorn/last30days-skill -g
```

### Opsi 3: Manual (clone repo)

Kalau mau pegang berkasnya sendiri dan mengecek kodenya dulu:

```bash
git clone https://github.com/mvanhorn/last30days-skill.git
ln -s "$(pwd)/last30days-skill/skills/last30days" ~/.claude/skills/last30days
```

*(Di Windows PowerShell, salin folder `last30days-skill\skills\last30days` ke `$HOME\.claude\skills\last30days`.)*

## Platform mana yang langsung jalan gratis vs butuh setup?

| Platform | Status | Yang dibutuhkan |
| --- | --- | --- |
| **Reddit** (thread dan top comments) | Langsung jalan (zero-config) | Tidak perlu API key |
| **YouTube** (video dan transkrip penuh) | Langsung jalan (gratis) | `yt-dlp` di `PATH` |
| **Hacker News** | Langsung jalan (zero-config) | Tidak perlu API key |
| **Polymarket** (sentimen dan odds uang asli) | Langsung jalan (zero-config) | Tidak perlu API key |
| **GitHub** | Langsung jalan | `gh` CLI yang sudah login |
| **X (Twitter)** | Opsional (BYOK) | Cookie peramban lokal, xAI API key, atau Grok CLI |
| **TikTok, Instagram, dan sumber ekstra** | Opsional | Setup wizard atau fallback web (`yt-dlp` di v4.6+) |

Saat pertama kali dijalankan, setup wizard bawaan membantu mengonfigurasi sumber opsional dan menyimpan kredensial lokal di `~/.config/last30days/.env`.

## 5 Prompt Copy-Paste Siap Pakai

Skill ini ditulis dalam bahasa Inggris, jadi tambahkan arahan di belakang kalau mau ringkasannya keluar dalam bahasa Indonesia.

### 1. Cari ide konten yang lagi naik daun (mode cepat)

```text
/last30days AI coding agents --quick. Ringkas dalam bahasa Indonesia: pisahkan 3 topik yang serentak ramai di minimal 2 platform dari 2 topik yang hanya hype sesaat, lengkap dengan kutipan sumbernya.
```

### 2. Riset keluhan dan kebutuhan calon pembeli (riset produk/SaaS)

```text
/last30days masalah terbesar pengguna Notion dan Obsidian. Tulis dalam bahasa Indonesia: kumpulkan 5 keluhan paling sering muncul di komentar Reddit dan YouTube 30 hari terakhir beserta link thread aslinya.
```

### 3. Adu dua tool atau kompetitor pakai sentimen nyata

```text
/last30days Cursor vs Claude Code --competitors. Bandingkan dalam bahasa Indonesia: mana yang paling sering dipuji, mana yang paling sering dikeluhkan 30 hari terakhir, dan sebutkan sumber komentarnya.
```

### 4. Fokus ke sumber gratis saja (Reddit, YouTube, dan Hacker News)

```text
/last30days workflow editing video pakai AI --sources=reddit,youtube,hn. Buat ringkasan bahasa Indonesia berisi 5 tool yang paling sering direkomendasikan pengguna nyata, bukan artikel sponsor.
```

### 5. Cari sudut pandang anti-hype dari rilis besar

```text
/last30days rilis model AI terbaru --quick. Cari 3 jebakan atau kritik tajam yang ramai dibahas pengembang di Hacker News dan Reddit, tetapi jarang disebut di pengumuman resminya. Tulis dalam bahasa Indonesia.
```

## Cheat Sheet Flag Penting

| Flag | Gunanya |
| --- | --- |
| `--quick` | Mode cepat dengan kuota sumber lebih ringan (cocok buat cek tren harian) |
| `--sources=reddit,youtube,hn` | Batasi pencarian ke platform tertentu saja |
| `--competitors` | Aktifkan perbandingan kompetitor secara paralel |
| `watchlist` | Simpan topik ke basis data SQLite lokal buat pemantauan berkala |

## Catatan Jujur dan Keamanan

::: warning Cek berkas sebelum memberi akses dan jaga API key
- **X (Twitter) tidak otomatis jalan tanpa setup.** Jika belum mau memasang cookie peramban atau API key xAI, cukup pakai sumber gratis (Reddit, YouTube, Hacker News, dan Polymarket); hasilnya sudah kuat untuk riset tren.
- **Durasi riset tidak selalu persis 60 detik.** Mode `--quick` biasanya selesai dalam hitungan puluhan detik, sedangkan pencarian lengkap lintas banyak platform plus transkrip YouTube bisa memakan 1–2 menit tergantung koneksi.
- **Amankan berkas `.env` lokal.** Jika mengisi API key di `~/.config/last30days/.env`, pastikan izin berkasnya ketat (`chmod 600` di macOS/Linux) dan jangan sampai ikut ter-commit ke Git.
- **Bukan bot auto-posting.** Skill ini hanya mengumpulkan dan meringkas riset; verifikasi fakta serta produksi konten tetap berada di tangan lo.
:::
