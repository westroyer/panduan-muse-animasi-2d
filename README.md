# Panduan Animasi 2D untuk Muse

Kumpulan 5 repo GitHub gratis yang bisa bikin agen AI Muse membuat animasi 2D yang lebih kreatif, khususnya video vertikal untuk TikTok. Isinya ringkasan tiap repo, catatan lisensi, cara pakai, dan prompt siap tempel.

Disusun 25 Desember 2026. Jumlah bintang dan tanggal update diambil dari GitHub pada hari itu, jadi bisa berubah.

## Kenapa repo ini ada

Muse bisa bikin video 2D dengan menggambar frame lewat kode. Cara itu hemat kuota, tapi hasilnya sering kaku. Lima repo di bawah memberi Muse dua hal: aturan gerak yang bikin animasi terasa hidup, dan alat untuk merender video dari kode.

## 5 repo pilihan

| # | Repo | Fungsinya buat Muse | Lisensi |
|---|------|---------------------|---------|
| 1 | [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | Buku aturan: prinsip gerak, arahan gaya, alur video explainer dari naskah sampai render | MIT |
| 2 | [Remotion](https://github.com/remotion-dev/remotion) | Mesin video dari kode (React) | Lisensi sendiri, lihat catatan |
| 3 | [HyperFrames](https://github.com/heygen-com/hyperframes) | Mesin video dari HTML dan CSS | Apache-2.0 |
| 4 | [Manim](https://github.com/ManimCommunity/manim) | Adegan angka, grafik, diagram, peta (Python) | MIT |
| 5 | [Rough.js](https://github.com/rough-stuff/rough) | Gaya gambar sketsa tangan | MIT |

### 1. iart-ai/motion-skills

Kumpulan panduan dalam bentuk file `SKILL.md` untuk agen AI. Yang paling berguna:

- **animation-principles:** kapan pakai easing apa, berapa lama durasi gerak, jeda bertahap (stagger) untuk daftar, antisipasi dan follow-through.
- **motion-art-direction:** cara memilih gaya visual yang konsisten.
- **explainer-video:** alur kerja naskah, storyboard, bangun adegan, narasi dan teks, edit, lalu poles.

Ada juga paket tambahan dari pembuat yang sama, misalnya `tiktok-video-skills` dan `kinetic-typography-skills`.

Catatan: panduannya gratis. Pembuatnya juga menawarkan layanan berbayar (aplikasi dan server MCP iArt) serta integrasi opsional yang butuh API key (ElevenLabs, Gemini). Semua itu tidak dibutuhkan.

### 2. Remotion

Video dibuat sebagai kode React, setiap gerakan dihitung dari nomor frame. Ada skill resmi untuk agen AI di [remotion-dev/skills](https://github.com/remotion-dev/skills).

Catatan lisensi: gratis untuk perorangan, organisasi nirlaba, dan usaha dengan paling banyak 3 karyawan. Di atas itu wajib membeli lisensi perusahaan. Baca [LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md) sebelum dipakai untuk usaha.

Butuh: Node.js dan Chrome tanpa tampilan (headless).

### 3. HyperFrames

Muse cukup menulis halaman HTML, CSS, dan JavaScript, lalu HyperFrames mengubahnya jadi MP4.

Catatan: alat baris perintah (CLI) gratis. Versi Studio di web punya paket berbayar, tapi Muse tidak butuh itu.

Butuh: Node.js 22.19 atau lebih baru, dan FFmpeg.

### 4. Manim

Library Python untuk animasi penjelasan ala video matematika. Cocok untuk bagian analisis: angka yang naik turun, grafik, diagram alur, peta.

Butuh: Python 3 dan FFmpeg. Jalan tanpa GPU.

### 5. Rough.js

Menggambar garis dan bentuk dengan gaya coretan tangan. Bisa dipakai di dalam Remotion atau HyperFrames supaya videonya terasa lebih santai dan tidak kaku.

## Cara pakai

1. Buka file [PROMPT-MUSE.md](PROMPT-MUSE.md).
2. Salin promptnya, lalu ganti bagian `[TULIS TOPIK DI SINI]` dengan topik videomu.
3. Tempel ke Muse.
4. Muse akan mengecek komputernya dulu dan melapor. Setelah itu dia mengirim rencana (naskah, storyboard, contoh gambar). Setujui atau minta ubah.
5. Setelah kamu setuju, Muse merender MP4 9:16.

## Yang belum dipastikan

- Belum dicek apakah komputer cloud Muse bisa memasang Node.js, Python, dan Chrome headless. Karena itu prompt menyuruh Muse mengecek dulu.
- Kelima repo belum dicoba dijalankan langsung. Informasi di sini berasal dari halaman dan README tiap repo.
- Belum ketemu repo yang masih aktif diurus untuk tokoh stick figure dengan rig (tulang gerak).
