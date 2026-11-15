---
title: Foto Struk dan Tabel Kertas Langsung Jadi Excel
short: Foto struk jadi Excel
description: Ubah foto struk belanja atau tabel tulisan tangan jadi file Excel pakai ChatGPT, lalu cek totalnya dengan SUM. Prompt copy-paste dan 4 langkahnya.
video: "007"
tool: ChatGPT
dicek: 2026-11-15
tayang: 2026-11-16
links:
  instagram:
  tiktok:
  youtube:
---

# Foto Struk dan Tabel Kertas Langsung Jadi Excel

Rekap reimburse kantor, struk belanja bulanan, atau tabel absensi dan kas yang masih di kertas biasanya
berarti ngetik angka satu per satu. Dengan **ChatGPT**, lo cukup foto kertasnya, minta tabel, lalu
unduh file Excel-nya. Tugas lo tinggal satu: cocokkan totalnya.

## Yang lo butuhin

- **Tool:** ChatGPT, [chatgpt.com](https://chatgpt.com) (browser laptop atau app HP)
- **Biaya:** gratis, cukup akun ChatGPT (sudah dicoba di plan Free). Plan gratis punya batas unggah file per hari.
- **Bahan:** foto struk atau tabel kertas dari kamera HP.
- **Buat buka file:** Excel, atau Google Sheets / app spreadsheet lain yang bisa membuka `.xlsx`.

## 4 langkah

### 1. Foto kertasnya dengan benar

- Lurus dari atas, cahaya terang, tanpa bayangan tangan.
- **Satu struk satu foto.** Beberapa struk dalam satu foto lebih sering tercampur barisnya.
- Tutup nomor kartu, nama, dan NPWP sebelum diunggah (stiker, jari, atau coret di editor foto).

### 2. Unggah ke ChatGPT dan pakai prompt ini

Klik **+** di kotak chat ("Ask ChatGPT"), pilih fotonya, lalu tempel prompt ini.

```text
Baca foto struk ini dan ubah jadi satu tabel dengan kolom tetap:
Tanggal | Toko | Barang | Jumlah | Harga | Subtotal

Aturan:
- Satu baris per barang, urut seperti di struk.
- Tulis angka tanpa titik ribuan dan tanpa "Rp" (contoh: 25500, bukan 25.500).
- Kalau ada diskon, pajak, atau biaya layanan, jadikan baris sendiri dengan nilainya di kolom Subtotal.
- Tambahkan baris terakhir "TOTAL DI STRUK" berisi total yang tercetak di struk.
- Kalau ada angka yang buram atau ragu, tetap isi tebakan terbaikmu tapi beri tanda (?) di kolom Barang.
```

Untuk tabel tulisan tangan (absensi, kas), ganti baris kolom dengan kolom yang ada di kertasnya, misalnya
`Nama | Minggu 1 | Minggu 2 | Minggu 3 | Minggu 4 | Kas`, dan minta centang ditulis `1`, silang `0`.

### 3. Minta file Excel-nya, lalu unduh

1. Setelah tabelnya muncul, kirim: `Buatkan file Excel (.xlsx)-nya. Simpan angka sebagai angka, bukan teks.`
2. Klik tombol **Download File Excel** di kartu file yang muncul di jawaban.

::: tip Pakai Claude?
Claude juga bisa langsung membuatkan file `.xlsx` dari foto yang sama, termasuk di plan gratis. Pakai
prompt yang sama, lalu tambahkan "buatkan file Excel-nya".
:::

### 4. Cek total dengan SUM

1. Buka filenya, klik sel kosong di bawah kolom Subtotal (di atas baris TOTAL DI STRUK).
2. Ketik `=SUM(F2:F10)` (sesuaikan rentang barisnya), tekan Enter.
3. Bandingkan hasilnya dengan baris **TOTAL DI STRUK**.
   - **Sama:** beres.
   - **Beda:** ada angka yang salah baca. Cek baris bertanda (?) dulu, lalu angka yang pudar di foto.

::: warning Angka berubah jadi desimal, atau SUM hasilnya 0?
Kalau `25.500` muncul sebagai `25,5`, spreadsheet lo memakai format angka Inggris dan titik dianggap koma
desimal; ulangi dengan prompt di atas (angka tanpa titik). Kalau SUM hasilnya 0, angkanya tersimpan
sebagai teks; minta ulang filenya dengan "simpan angka sebagai angka".
:::

## Error yang sering kejadian

| Masalah | Penyebab | Solusi |
| --- | --- | --- |
| Total SUM beda dengan struk | Angka pudar atau tulisan tangan sambung salah dibaca | Cek baris (?), bandingkan dengan foto, betulkan selnya |
| Link file tidak muncul | Jawaban hanya berupa teks, atau batas plan gratis habis | Minta ulang "buatkan file .xlsx yang bisa diunduh", atau coba lagi besok |
| SUM hasilnya 0 | Angka tersimpan sebagai teks | Minta "simpan angka sebagai angka" |
| Angka jadi desimal | Titik ribuan Rupiah dibaca sebagai koma desimal | Prompt "tanpa titik ribuan" |
| Data pribadi ikut terunggah | Nomor kartu/nama tidak ditutup | Tutup sebelum foto diunggah |
