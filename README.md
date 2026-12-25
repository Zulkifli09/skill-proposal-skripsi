# Skill Proposal Skripsi — Pembuat Proposal Ahli (Ide → DOCX & PPTX Siap Presentasi)

Paket skill AI agent terlengkap untuk menyusun **proposal penelitian / skripsi / tesis** dari nol (ide mentah) hingga paket **siap presentasi** (naskah **BAB I–III `.docx`/`.md`**, slide presentasi **`.pptx` / Canva** *editable* + *Speaker Notes*, **Bank Tanya-Jawab Penguji**, dan audit kualitas).

Repositori ini mengintegrasikan **47 skill aktif** dari dua ekosistem utama (`agy-skripsi-stun` dan `skripsi-agent`) serta menghadirkan skill orkestrator baru **`proposal-ahli-end-to-end`** beserta dokumentasi langkah dan pustaka prompt lengkap.

---

## Fitur Utama

- **Mulai dari Tahap Mana Saja:** Bisa dari nol (belum punya ide), sudah punya ide kasar, sudah punya judul, atau sudah punya draf sebagian.
- **Validasi Topik & Gap Ilmiah:** Tangga Masalah 5 tingkat + skoring **FINER** (`topik_skripsi`) + uji kelayakan 3-Gerbang (*Open Gap, Contribution, Feasibility* via `gap-to-topic`).
- **Adaptasi Format Kampus:** Ekstraksi pedoman kampus ke `profil-kampus.yaml` + **28+ preset kampus Indonesia** (`format_kampus`, `proposal_skripsi`) dan kepatuhan standar `PER-9/PKN/2020` & `PER-4/PKN/2020`.
- **Anti-Halusinasi Sitasi:** Pencarian literatur terverifikasi (`search_papers.py`, `lit-review-assistant`, `deep_research`), matriks sintesis, dan integrasi Zotero/Mendeley/BibTeX (`zotero_pustaka`).
- **Anti-AI & Bahasa Akademik Baku:** Kalibrasi gaya bahasa penulis (`humanizer-indonesia`), pemeriksaan EYD Edisi V (`bahasa_akademik`), dan audit integritas akademik (`integritas_akademik`).
- **PPTX Siap Presentasi + Visual QA:** Pembuatan dek `.pptx` 100% *editable* (`thesis-pptx-builder` + `sidang`), grafik 300 DPI, *Speaker Notes* lisan, Lampiran Q&A, serta opsi integrasi Canva (`canva-thesis-studio`).
- **Persiapan Sempro / Sidang:** Bank 25–30 pertanyaan penguji berbasis titik lemah naskah + studio latihan offline (`sempro-defense-prep`).

---

## Cara Pasang & Pakai (Untuk Pengguna Lain)

### 1. Clone Repositori
```bash
git clone https://github.com/Zulkifli09/skill-proposal-skripsi.git
cd skill-proposal-skripsi
```

### 2. Buka di AI Agent Favorit Anda
Folder `.agents/skills/` akan terdeteksi otomatis oleh AI agent modern:
- **Antigravity (AGY):** Buka folder ini sebagai workspace.
- **Claude Code / Cursor / OpenAI Codex / Gemini CLI:** Buka folder ini dan langsung panggil skill `proposal-ahli-end-to-end`.

*(Opsional)* Jika ingin menjalankan skrip ekspor `.docx` / `.pptx` dan audit otomatis di komputer lokal, pastikan **Python 3.10+** sudah terpasang lalu instal paket yang dibutuhkan:
```bash
pip install python-docx python-pptx Pillow matplotlib pypdf pdfplumber pyyaml
```

### 3. Mulai dengan 1 Prompt Master (Copy-Paste)
Salin prompt di bawah ini ke chat AI agent Anda (ganti bagian `[...]` sesuai kondisi Anda):

> *"Aktifkan skill `proposal-ahli-end-to-end`. Saya ingin membuat proposal penelitian/skripsi dari awal hingga menjadi dokumen proposal siap uji (DOCX) beserta slide presentasi (PPTX) dan persiapan tanya-jawab penguji.*
> *Data awal saya:*
> *- Jenjang & Prodi: `[S1 / S2 / S3 - Nama Prodi & Kampus]`*
> *- Kondisi saat ini: `[Belum punya ide sama sekali / Punya ide kasar tentang ... / Sudah punya judul: ...]`*
> *- Pedoman kampus: `[Terlampir file pedoman / Gunakan preset kampus ... / Standar umum APA 7]`*
>
> *Tolong pandu saya fase demi fase (Fase 0 sampai Fase 6), selalu gunakan Bahasa Indonesia yang jelas dan akademik untuk naskah, jangan mengarang sitasi atau data, dan minta persetujuan saya di setiap gerbang keputusan sebelum lanjut ke fase berikutnya."*

Untuk prompt siap pakai tiap fase (Fase 0 hingga Fase 6B + Revisi Pembimbing), buka:
- [`PANDUAN_PROPOSAL_AHLI.md`](./PANDUAN_PROPOSAL_AHLI.md)
- [`.agents/skills/proposal-ahli-end-to-end/references/prompt-library.md`](./.agents/skills/proposal-ahli-end-to-end/references/prompt-library.md)

---

## Alur Kerja 6 Fase (Ide → Proposal & PPT Siap Presentasi)

| Fase | Fokus Pekerjaan | Skill Utama | Output |
|---|---|---|---|
| **Fase 0** | Profil mahasiswa & penguncian format kampus | `format_kampus`, `thesis-autopilot` | `profil-kampus.yaml` / `thesis_config.json` |
| **Fase 1** | Ide mentah → Tangga Masalah → Skor FINER → Uji Gap 3-Gerbang | `topik_skripsi`, `research-ideation`, `gap-to-topic` | `kontrak_topik.json` / `topic_dossier.md` |
| **Fase 2** | Riset literatur, matriks sintesis, & manajemen sitasi | `lit-review-assistant`, `literature-triage-matrix`, `zotero_pustaka` | `literature_matrix.md`, `zotero_map.json` |
| **Fase 3** | Kalibrasi gaya bahasa alami & kontrak lintas-bab | `humanizer-indonesia`, `research-design-helper` | `03. Drafts/Blueprint Skripsi.md` |
| **Fase 4** | Penulisan BAB I–III, Humanizer, Audit Bahasa (EYD V) & Integritas | `proposal_skripsi`, `bahasa_akademik`, `integritas_akademik`, `paper-review` | `03. Drafts/Bab I..III.md` |
| **Fase 5** | Ekspor Word rapi sesuai format kampus + Daftar Pustaka otomatis | `office_skripsi_docx`, `scripts/build_thesis_docx.py` | `04. Output DOCX/Proposal_Penelitian.docx` |
| **Fase 6** | Slide PPTX *editable* + Speaker Notes + Visual PNG QA + Bank Q&A | `thesis-pptx-builder`, `canva-thesis-studio`, `sidang`, `sempro-defense-prep` | `06. Output PPTX/Proposal_Presentation.pptx` & Bank Q&A |

---

## Struktur Repositori

```text
.
├── .agents/
│   └── skills/
│       ├── proposal-ahli-end-to-end/   # Skill utama orkestrator + workflow + pustaka prompt
│       ├── topik_skripsi/              # Ideasi, tangga masalah, skor FINER
│       ├── format_kampus/              # Ekstraktor pedoman kampus & audit DOCX
│       ├── proposal_skripsi/           # Penulisan BAB I–III lintas jenjang + 28 preset
│       ├── thesis-pptx-builder/        # Pembuat PPTX editable + Visual PNG QA
│       ├── sempro-defense-prep/        # Persiapan Sempro, Q&A bank, & studio offline
│       ├── humanizer-indonesia/        # Kalibrasi gaya penulis anti-AI
│       └── ... (total 47 skill aktif)
├── scripts/                            # Skrip bantu Python (DOCX, PPTX, PDF, sitasi, audit)
├── templates/                          # Template Word & aset slide
├── PANDUAN_PROPOSAL_AHLI.md            # Panduan cepat penggunaan workspace
├── SKILLS_REGISTRY.md                  # Katalog lengkap 47 skill & fungsinya
└── README.md                           # Dokumentasi utama repositori
```

---

## Referensi & Kredit

Repositori ini disusun dengan mengintegrasikan dan mengadaptasi skill open-source dari:
- **[adamfadhlurahman/agy-skripsi-stun](https://github.com/adamfadhlurahman/agy-skripsi-stun)**
- **[xrniqbl/skripsi-agent](https://github.com/xrniqbl/skripsi-agent)**
