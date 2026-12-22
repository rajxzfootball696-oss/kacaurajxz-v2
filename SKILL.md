---
name: kacaurajxz-v2
description: Gunakan skill ini ketika ingin menganalisis, mereplikasi, atau menerapkan gaya editing ala serial animasi vertikal bertema drama keluarga/slice-of-life (gaya "Kacaurus") — kamera statis, hard cut mengikuti beat dialog, caption burned-in per-frasa dengan label pembicara, watermark channel permanen, mixing audio dialog-forward tanpa musik latar, dan penutup cliffhanger "Bersambung...". Cocok dipakai saat user minta "analisis gaya editing video pendek", "buatkan video ala serial drama TikTok", atau "review pacing/caption style video vertikal".
version: 2.0.0
author: kacaurajxz
license: MIT
---

# KACAURAJXZ v2 — Editing Style Skill

Skill ini merangkum hasil **analisis gaya editing** sebuah video animasi 3D vertikal
format serial drama pendek (kategori "Kacaurus-style"), dan mengubahnya menjadi
panduan yang bisa dipakai ulang — baik untuk **menganalisis** video sejenis,
maupun untuk **membangun/mereplikasi** gaya edit tersebut pada proyek baru.

> Fokus skill ini murni pada *craft* editing (shot, cut, caption, audio, branding,
> struktur episode) — bukan pada konten/cerita/tema video sumber.

---

## 1. Kapan skill ini dipakai

Trigger skill ini bila permintaan user menyinggung salah satu dari:

- "Analisis gaya editing video [vertikal/TikTok/Reels/Shorts]"
- "Buatkan konten ala serial animasi drama pendek"
- "Review pacing / cut / caption style sebuah video"
- "Replikasi gaya KACAURUS / kacaurajxz"
- Menilai apakah sebuah video pendek punya ritme edit yang "dialog-forward"

Jangan dipakai untuk menilai **isi cerita, tema, atau pesan moral** video — itu
di luar cakupan skill ini.

---

## 2. Checklist Analisis Gaya Editing

Saat menganalisis video dengan skill ini, Claude (atau AI lain) mengevaluasi
7 dimensi berikut secara berurutan:

### A. Format & Teknis
- Rasio aspek (umumnya 9:16, resolusi 1080×1920), frame rate (umumnya 30fps)
- Durasi total — biasanya 60–120 detik per episode
- Deteksi: `ffprobe -show_streams` untuk resolusi/fps/durasi

### B. Gaya Kamera & Shot
- Apakah kamera **statis/locked-off** (tanpa pan/tilt/zoom) di tiap shot?
- Apakah transisi antar-shot **hard cut** saja (tanpa fade/wipe/dissolve)?
- Deteksi: `ffmpeg -vf "select='gt(scene,0.25)',showinfo"` untuk mapping titik potong

### C. Ritme Potongan (Pacing)
- Hitung interval rata-rata antar-cut (biasanya tiap 2–4 detik)
- Pastikan potongan mengikuti **beat dialog**, bukan beat aksi/musik
- Rumus cepat: `durasi_total / jumlah_cut` → rata-rata detik per shot

### D. Caption / Subtitle
- Burned-in, font sans-serif bold, warna putih untuk dialog utama
- Dipecah per **frasa pendek** (bukan kalimat penuh) — gaya karaoke-chunk
- Label nama pembicara dalam pil warna kecil di atas teks (contoh: biru/hijau)
- Sinkronisasi presisi antara potongan caption dan potongan audio

### E. Branding Overlay
- Watermark nama channel konsisten di satu pojok (biasanya kiri atas)
- Ikon sosial media (IG/TikTok/YouTube/FB) konsisten di pojok lain
- Overlay ini **permanen** sepanjang video (bukan hanya di intro/outro)

### F. Audio Editing
- Mixing **dialog-forward**: voice over/VA jadi elemen utama
- Cek apakah ada *music bed* konstan atau tidak (lihat waveform)
- Jeda hening alami di antar baris dialog, bukan dipadatkan terus-menerus
- Deteksi: `ffmpeg -filter_complex showwavespic` untuk visualisasi waveform

### G. Struktur Episode
- Apakah diakhiri kartu "Bersambung..." / "To be continued"?
- Apakah ada nomor & judul bagian (contoh: "Bagian 6: ...")?
- Ini menandakan strategi **serial/cliffhanger** untuk retensi penonton

---

## 3. Alur Kerja (Workflow)

1. **Ambil metadata** video dengan `ffprobe` (resolusi, fps, durasi, codec).
2. **Deteksi titik potong** dengan filter `scene` di ffmpeg → dapatkan timestamp cut.
3. **Ekstrak sample frame** (misal tiap 5 detik + di sekitar titik cut) untuk inspeksi visual.
4. **Analisis waveform audio** untuk menilai ada/tidaknya musik latar.
5. **Susun laporan** memakai 7 dimensi di atas (A–G), tanpa membahas isi/tema.
6. **(Opsional) Replikasi**: jika user minta dibuatkan video baru dengan gaya ini,
   terapkan ketujuh dimensi di atas sebagai spesifikasi teknis edit — bukan hanya
   deskripsi, tapi parameter konkret (contoh: cut tiap 3 detik, caption per 3-5 kata,
   watermark pojok kiri atas, no music bed, closing card "Bersambung...").

---

## 4. Output Format yang Disarankan

Saat melaporkan hasil analisis, gunakan struktur ringkas dengan heading per dimensi
(A–G di atas), hindari bullet list yang terlalu panjang, dan tutup dengan satu
baris kesimpulan gaya editing secara keseluruhan (contoh: "fungsional & ekonomis"
vs "show-off visual/VFX-heavy").

---

## 5. Batasan

- Skill ini **tidak** menilai legalitas konten, hak cipta footage, atau kualitas
  cerita — murni teknis editing.
- Jika video sumber tidak tersedia secara lokal, minta user mengunggah file
  sebelum analisis dijalankan.
