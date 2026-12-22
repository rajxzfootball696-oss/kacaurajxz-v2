# 🌐 Panduan Universal — Memakai Skill `kacaurajxz-v2` di Berbagai AI

Skill ini ditulis dalam **Markdown polos + frontmatter YAML**, format yang
(hampir) semua asisten AI berbasis LLM bisa baca dan ikuti. Dokumen ini
menjelaskan cara memuat skill `kacaurajxz-v2` ke berbagai platform AI populer.

> Catatan penting: setiap platform punya mekanisme "skill/plugin/knowledge"
> sendiri. Panduan di bawah ini bersifat umum — sesuaikan dengan versi UI
> platform yang kamu pakai saat ini.

---

## 1. Claude (claude.ai / Claude Code)

- **Claude Code / Claude dengan fitur Skills**: letakkan folder `kacaurajxz-v2/`
  pada direktori skills proyek (biasanya `.claude/skills/kacaurajxz-v2/SKILL.md`).
  Claude akan membaca `name` dan `description` di frontmatter untuk tahu kapan
  skill ini relevan dipakai otomatis.
- **Claude.ai biasa (tanpa fitur skill)**: unggah `SKILL.md` sebagai file referensi
  di awal percakapan, lalu minta: *"Ikuti instruksi di file ini sebagai panduan
  kerja kamu."*

## 2. ChatGPT (OpenAI)

- **Custom GPT**: buka *Configure → Knowledge*, unggah `SKILL.md` (dan opsional
  `README.md`), lalu tempelkan ringkasan isi `description` ke kolom *Instructions*
  custom GPT.
- **Percakapan biasa**: tempel isi `SKILL.md` di pesan pertama, awali dengan:
  *"Gunakan dokumen berikut sebagai skill/SOP kamu untuk tugas ini:"*

## 3. Google Gemini

- **Gems**: buat Gem baru, isi *System Instructions* dengan ringkasan `SKILL.md`,
  lalu lampirkan file lengkap sebagai *Knowledge file* bila fitur tersedia.
- **AI Studio**: tempelkan isi `SKILL.md` sebagai bagian dari system prompt.

## 4. Microsoft Copilot / Copilot Studio

- Tambahkan `SKILL.md` sebagai *knowledge source* pada topik/agent custom,
  lalu buat trigger topic berdasarkan kata kunci di bagian **"1. Kapan skill
  ini dipakai"**.

## 5. Platform AI lain / Agent framework generik (LangChain, AutoGen, dll.)

- Perlakukan `SKILL.md` sebagai **system prompt tambahan** (prepend ke system
  message) atau sebagai dokumen yang di-retrieve lewat RAG (embed per-section).
- Frontmatter (`name`, `description`, `version`) bisa dipakai sebagai metadata
  routing/tool-selection pada arsitektur multi-agent.

---

## 6. Struktur Frontmatter (Universal)

```yaml
---
name: kacaurajxz-v2
description: <kapan skill ini harus dipicu>
version: 2.0.0
author: kacaurajxz
license: MIT
---
```

Field `description` sengaja ditulis selengkap mungkin (bukan cuma judul) agar
sistem *auto-routing* skill di berbagai platform (yang bekerja dengan mencocokkan
niat user ke deskripsi skill) bisa memicu skill ini dengan akurat.

---

## 7. Prinsip Portabilitas

Agar skill ini tetap "universal" dan tidak terkunci ke satu vendor:

1. **Tidak** memakai sintaks/tool-call spesifik satu platform di dalam `SKILL.md`.
2. Semua instruksi ditulis sebagai **langkah logis** (checklist, workflow) yang
   bisa dieksekusi AI apa pun, dengan atau tanpa tool eksternal (ffmpeg, dsb).
3. Jika AI target tidak punya akses ke tool teknis (ffmpeg/ffprobe), AI tetap
   bisa memakai bagian **checklist kualitatif** (kamera statis? hard cut? caption
   chunking?) secara manual berdasarkan pengamatan visual.

---

<p align="center"><i>kacaurajxz-v2 — satu skill, berlaku di semua AI.</i></p>
