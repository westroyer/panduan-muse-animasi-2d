# Prompt siap tempel untuk Muse

Salin semua teks di dalam kotak di bawah. Ganti `[TULIS TOPIK DI SINI]` dengan topik videomu sebelum dikirim ke Muse.

```
Kamu akan bikin video animasi 2D vertikal (9:16, 1080x1920, MP4) untuk TikTok, Reels, atau Shorts. Topik video ini: [TULIS TOPIK DI SINI].

Langkah 1, cek komputer dulu (jangan render apa pun):
Periksa apakah komputer cloud-mu bisa: pasang Node.js versi 22.19 atau lebih baru, pasang Python 3 dan pip, menjalankan FFmpeg, dan menjalankan Chrome tanpa tampilan (headless). Laporkan hasilnya ke aku dalam daftar singkat, lalu lanjut ke langkah 2.

Langkah 2, pelajari aturan geraknya:
Baca panduan di repo ini dan jadikan buku aturanmu:
https://github.com/iart-ai/motion-skills
Fokus ke skill animation-principles, motion-art-direction, dan explainer-video. Kalau sempat, lihat juga paket tiktok-video-skills dan kinetic-typography-skills dari iart-ai. Terapkan intinya: ease-out untuk elemen masuk, ease-in untuk keluar, linear hanya untuk loop, stagger untuk daftar, sedikit antisipasi dan follow-through, dan maksimal sekitar sepertiga elemen bergerak bersamaan.

Langkah 3, pilih alat per adegan:
- Mesin video utama: Remotion (https://github.com/remotion-dev/remotion) atau HyperFrames (https://github.com/heygen-com/hyperframes). Pilih salah satu yang jalan di komputermu. Remotion gratis untuk perorangan, organisasi nirlaba, dan usaha dengan paling banyak 3 karyawan. Selain itu wajib lisensi perusahaan. Untuk HyperFrames, pakai CLI gratisnya saja, jangan Studio web.
- Adegan angka, grafik, diagram, atau peta: Manim (https://github.com/ManimCommunity/manim), lalu gabungkan klipnya ke video utama.
- Kalau mau gaya sketsa tangan supaya tidak kaku: Rough.js (https://github.com/rough-stuff/rough).

Langkah 4, tunjukkan rencana dulu:
Sebelum render, kirim ke aku: naskah singkat (sekitar 2,3 kata per detik), storyboard per adegan, alat yang dipakai di tiap adegan, dan 2 sampai 3 gambar still contoh. Tunggu persetujuanku.

Langkah 5, render dan cek:
Setelah aku setuju, render MP4 9:16. Cek beberapa frame sendiri sebelum dikirim (teks tidak terpotong, gerakan halus, tidak ada frame kosong).

Aturan:
- Jangan daftar akun, jangan pakai fitur berbayar, dan jangan pakai API key apa pun (termasuk ElevenLabs, Gemini, atau server MCP iArt).
- Hemat kuota: kerjakan satu video sampai jadi, jangan bikin banyak versi sekaligus.
- Kalau ada langkah yang tidak bisa jalan di komputermu, bilang ke aku dan pakai cara lain yang masih gratis.
```
