# 🎬 KACAURAJXZ v2

**Skill editing-style analysis** untuk video animasi vertikal gaya serial drama pendek
(ala *Kacaurus*) — kamera statis, hard cut mengikuti beat dialog, caption karaoke-chunk,
watermark permanen, audio dialog-forward, dan penutup cliffhanger "Bersambung...".

> Dibuat untuk dipakai sebagai **skill AI** (Claude, ChatGPT, Gemini, dkk) maupun
> sebagai **referensi manual** bagi editor video.

---

## ✨ Fitur

| Dimensi | Yang Dianalisis |
|---|---|
| 📐 Format & Teknis | Resolusi, aspect ratio, fps, durasi |
| 🎥 Kamera & Shot | Statis vs dinamis, hard cut vs transisi |
| ⏱️ Pacing | Interval rata-rata antar potongan |
| 💬 Caption | Chunking per-frasa, label pembicara, sinkronisasi |
| 🏷️ Branding | Watermark channel, ikon sosial media |
| 🔊 Audio | Dialog-forward mixing, ada/tidaknya music bed |
| 📺 Struktur Episode | Cliffhanger, penomoran bagian |

---

## 📦 Isi Paket

```
kacaurajxz-v2/
├── SKILL.md                 # Instruksi inti skill (format skill AI)
├── README.md                 # Dokumen ini
├── UNIVERSAL_AI_GUIDE.md      # Panduan pakai skill ini di berbagai platform AI
├── NPM_PUBLISHING_GUIDE.md    # Panduan lengkap publish paket ini ke npm
├── package.json               # Metadata paket npm
└── LICENSE                    # Lisensi MIT
```

---

## 🚀 Cara Pakai (Ringkas)

### Sebagai skill AI
1. Salin folder `kacaurajxz-v2/` ke direktori skill asisten AI kamu.
2. Panggil dengan nama **kacaurajxz-v2** atau trigger natural seperti:
   *"analisis gaya editing video ini"*.
3. AI akan mengikuti checklist 7 dimensi di `SKILL.md`.

### Sebagai paket npm
```bash
npm install kacaurajxz-v2
```
Lihat `NPM_PUBLISHING_GUIDE.md` jika kamu ingin publish versi kamu sendiri.

### Secara manual (tanpa AI)
Buka `SKILL.md`, ikuti bagian **"2. Checklist Analisis Gaya Editing"** sebagai
lembar kerja manual saat review video kamu sendiri.

---

## 🧩 Kompatibilitas

Skill ini ditulis dalam format Markdown + frontmatter universal, sehingga bisa
dipakai lintas platform AI. Detail lengkap ada di `UNIVERSAL_AI_GUIDE.md`.

---

## 🏷️ Versi

**v2.0.0** — rilis kedua, menambahkan struktur npm-ready + panduan universal AI.

---

## 📄 Lisensi

MIT — bebas dipakai, dimodifikasi, dan didistribusikan ulang dengan atribusi.

---

<p align="center"><i>Dibuat dari hasil analisis editing style video "Kacaurus" —
dikemas ulang menjadi skill reusable oleh <b>kacaurajxz</b>.</i></p>
