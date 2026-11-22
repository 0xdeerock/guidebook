---
title: Coretan Kertas Langsung Jadi Web App Beneran
short: Coretan kertas jadi web app
description: Ubah foto sketsa kasar di kertas jadi aplikasi web interaktif pakai Gemini Canvas gratis, lalu bagikan link-nya buat dipakai di browser HP. Prompt copy-paste dan 4 langkahnya.
video: "012"
tool: Gemini Canvas
dicek: 2026-11-22
tayang: 2026-11-23
links:
  instagram:
  tiktok:
  youtube:
---

# Coretan Kertas Langsung Jadi Web App Beneran

Punya ide kalkulator patungan nongkrong, hitung HPP jualan, atau checklist acara, tapi nggak bisa
ngoding? Lo cukup gambar kasarnya di kertas, foto, lalu kirim ke **Gemini Canvas**. Dalam hitungan
menit jadi aplikasi web interaktif yang link-nya bisa langsung lo kirim ke grup WA.

## Yang lo butuhin

- **Tool:** Gemini di browser, [gemini.google.com](https://gemini.google.com) (pakai fitur **Canvas**)
- **Biaya:** gratis, cukup akun Google pribadi (akun kantor/kampus Google Workspace kadang membatasi fitur Share).
- **Bahan:** kertas, pulpen/spidol, dan kamera HP.
- **Buat teman yang mau pakai:** browser HP biasa (Chrome/Safari) — nggak perlu install apa pun.

## 4 langkah

### 1. Gambar sketsa kasarnya di kertas, lalu foto

Nggak perlu rapi, yang penting strukturnya terbaca:

- Tulis judul aplikasi di paling atas (misalnya **Patungan Nongkrong**).
- Gambar kotak untuk tiap kolom input dan tulis label singkatnya (misalnya `Total Tagihan`, `Pajak/Tip %`, `Jumlah Orang`).
- Gambar kotak tombol utama (misalnya `Hitung`) dan area hasil di bawahnya.
- Foto lurus dari atas dengan cahaya terang. Pastikan tidak ada data pribadi di kertas atau meja.

### 2. Buka Gemini, nyalakan Canvas, unggah foto + prompt ini

1. Buka [gemini.google.com](https://gemini.google.com) dan login pakai akun Google pribadi.
2. Aktifkan mode **Canvas** di kotak chat.
3. Klik ikon unggah foto (**+**), pilih foto sketsa lo, lalu tempel prompt ini:

```text
Ubah foto sketsa kertas ini menjadi aplikasi web interaktif satu halaman yang rapi dan nyaman dipakai di layar HP (mobile-friendly).

Aturan:
- Ikuti tata letak kotak input, label, dan tombol sesuai sketsa.
- Gunakan Bahasa Indonesia dan format angka Rupiah (contoh: Rp 45.000).
- Pastikan perhitungan otomatis akurat, termasuk tombol Reset untuk mulai ulang.
- Tampilan bersih, kontras jelas, tombol cukup besar untuk ditekan jempol di HP.
```

### 3. Tes langsung di panel kanan, revisi lewat chat kalau kurang pas

- Begitu selesai, aplikasi langsung muncul dan bisa diklik di panel **Preview** sebelah kanan.
- Coba masukkan angka contoh dan klik tombolnya untuk memastikan rumusnya benar.
- Ada yang kurang pas? Tidak perlu edit kode—cukup ketik di chat, misalnya:
  - `Tambahkan fitur pisah bayar per orang dengan nama masing-masing.`
  - `Perbesar ukuran huruf hasil akhirnya dan ubah warna tombol utama jadi oranye.`

### 4. Klik Share dan kirim link ke grup WA

1. Di bagian atas panel Canvas, klik **Share & export** → **Share**.
2. Klik **Copy link** untuk menyalin tautan `g.co/gemini/share/...`.
3. Tempel link tersebut ke grup WA. Teman lo tinggal klik dan langsung pakai di **browser HP**.

::: tip Mau cabut link-nya nanti?
Buka [gemini.google.com/sharing](https://gemini.google.com/sharing) untuk melihat dan menghapus link publik yang pernah lo buat kapan saja.
:::

::: tip Pakai Claude Artifacts?
Claude juga bisa mengubah foto sketsa jadi aplikasi interaktif di [claude.ai](https://claude.ai) dengan prompt yang sama (gratis untuk bikin dan tes sendiri). Tapi sejak pembaruan September 2026, fitur berbagi link publik (*Anyone with the link*) untuk artifact baru di Claude memerlukan plan berbayar (Pro ke atas).
:::

## Yang perlu diwaspadai

- **Data hilang saat di-refresh:** aplikasi statis berjalan di sisi browser tanpa database. Kalau mau isian tetap tersimpan di HP masing-masing, tambahkan kalimat `Simpan data sementara di localStorage browser` saat revisi di chat.
- **Link bersifat publik:** siapa pun yang memegang link `g.co/gemini/share/...` bisa melihat isi aplikasinya. Jangan pernah menaruh data pribadi, nomor rekening asli, password, atau API key di dalam sketsa maupun prompt.
- **Buka lewat browser HP:** tautan Canvas dibuka lewat browser web (Chrome/Safari), bukan di dalam aplikasi mobile Gemini.
- **Snapshot statis:** kalau lo mengedit aplikasinya lagi setelah di-share, buat link Share baru supaya teman lo dapat versi terbaru.

## Error yang sering kejadian

| Masalah | Penyebab | Solusi |
| --- | --- | --- |
| Gemini cuma balas teks, bukan aplikasi | Mode **Canvas** belum dinyalakan | Aktifkan **Canvas** dulu sebelum mengirim prompt, atau balas *"tampilkan di Canvas"* |
| Tombol Share tidak muncul | Login pakai akun kantor/kampus (Google Workspace) | Ganti ke akun Google pribadi (`@gmail.com`) |
| Tampilan berantakan di HP | Prompt tidak menyebut mobile-friendly | Balas di chat: *"rapikan tata letak untuk layar HP lebar 390 px, tanpa scroll menyamping"* |
| Link gagal dibuka di app Gemini HP | Link Canvas hanya jalan di browser web | Buka link lewat Chrome/Safari di HP |
| Hasil hitung keliru | Rumus pajak/pembulatan kurang jelas di sketsa | Tulis rumus persisnya di chat (mis. `total akhir = tagihan + (tagihan * pajak/100), lalu dibagi jumlah orang`) |
