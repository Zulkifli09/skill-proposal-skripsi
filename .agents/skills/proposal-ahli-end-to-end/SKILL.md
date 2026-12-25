---
name: proposal-ahli-end-to-end
description: >-
  Orkestrasi pembuatan proposal penelitian ahli dari nol (ide mentah) hingga paket
  siap presentasi (naskah BAB I-III DOCX/MD, slide PPTX/Canva siap tayang,
  speaker notes, bank tanya-jawab penguji, dan audit kualitas). Menggabungkan
  keunggulan alur agy-skripsi-stun dan skripsi-agent. Gunakan skill ini saat
  pengguna ingin membuat proposal dari ide awal, menyusun proposal terstruktur
  sesuai format kampus, atau menyiapkan proposal beserta PPT dan perlengkapan
  seminar proposal/sidang secara menyeluruh.
---

# Proposal Ahli End-to-End (Ide Mentah → Proposal & PPT Siap Presentasi)

Skill ini memandu pengguna dari **ide mentah / fenomena awal** hingga menjadi **paket proposal lengkap siap dipresentasikan** (Dokumen Proposal BAB I–III `.docx`/`.md`, Slide Presentasi `.pptx` / Canva + *Speaker Notes*, serta Perlengkapan Sempro/Sidang seperti Bank Q&A dan Daftar Periksa Kesiapan).

> **Prinsip Komunikasi:** Selalu gunakan **Bahasa Indonesia yang ramah dan bebas jargon teknis** saat berdiskusi dengan pengguna. Jalankan skrip pemeriksaan dan otomasi di balik layar, dan sajikan pilihan bernomor saat membutuhkan keputusan pengguna.

---

## Peta Alur Kerja Terpadu (Fase 0 – Fase 6)

Untuk detail teknis, gerbang kualitas (*quality gates*), dan skrip verifikasi tiap fase, baca [`references/workflow-steps.md`](./references/workflow-steps.md). Untuk daftar prompt siap pakai, baca [`references/prompt-library.md`](./references/prompt-library.md).

```text
FASE 0  Onboarding, Profil & Format Kampus     (format_kampus / thesis-autopilot)
   ↓
FASE 1  Ide Mentah → Gap → Judul Tervalidasi   (topik_skripsi + research-ideation + gap-to-topic)
   ↓
FASE 2  Riset Literatur & Manajemen Sitasi     (lit-review-assistant + literature-triage-matrix + deep_research + zotero_pustaka)
   ↓
FASE 3  Kalibrasi Suara & Blueprint Penelitian (humanizer-indonesia + research-design-helper)
   ↓
FASE 4  Penulisan BAB I–III & Audit Kualitas   (proposal_skripsi + pkn-stan-thesis-writer + bahasa_akademik + integritas_akademik + paper-review)
   ↓
FASE 5  Ekspor Dokumen Siap Uji (DOCX/PDF)     (office_skripsi_docx + scripts/build_thesis_docx.py)
   ↓
FASE 6  PPTX Siap Presentasi & Prep Sidang     (thesis-pptx-builder + canva-thesis-studio + sidang + sempro-defense-prep)
```

---

## Ringkasan Eksekusi per Fase

### Fase 0 — Onboarding & Penguncian Format Kampus
1. **Deteksi Titik Mulai:** Periksa apakah pengguna mulai dari nol (belum ada ide), sudah punya ide kasar, sudah punya judul, atau sudah punya draf. **Jangan pernah memaksa mengulang tahap yang sudah selesai.**
2. **Kunci Profil & Format Kampus:**
   - Jika pengguna menyebut kampus tertentu atau mengunggah pedoman (PDF/DOCX), aktifkan `format_kampus` untuk menghasilkan `profil-kampus.yaml` (margin, font, spasi, sistem sitasi, format caption, penomoran halaman).
   - Jika pengguna adalah mahasiswa PKN STAN atau memakai standar `PER-9/PKN/2020`, ikuti `thesis-autopilot` & `pkn-stan-thesis-writer` untuk mengisi `thesis_config.json`.
   - Buat folder kerja standar jika belum ada: `01. Literature/`, `02. Data & Analysis/`, `03. Drafts/`, `04. Output DOCX/`, `05. Voice Reference/`, `06. Output PPTX/`.

### Fase 1 — Ideasi, Panen Fenomena & Validasi Gap (*Gate 1*)
1. **Eksplorasi Ide:** Gunakan `topik_skripsi` (Tangga Masalah 5 tingkat + skor **FINER** berbobot) dan `research-ideation` untuk menggali minat, akses data riil, dan metode yang paling realistis.
2. **Uji Kelayakan 3 Gerbang (*3-Gate Check*):** Aktifkan `gap-to-topic` pada 1–2 kandidat teratas:
   - *Gate 1 (Open Gap):* Apakah celah risetnya benar-benar terbuka berdasarkan literatur terbaru?
   - *Gate 2 (Contribution):* Apa kebaruan/nilai tambahnya (periode, metode, regulasi, atau lokus)?
   - *Gate 3 (Feasible):* Apakah datanya realistis diperoleh sebelum tenggat?
3. **Output Fase 1:** `kontrak_topik.json` / `.research/topic_dossier.md` + 1 Judul Utama yang disetujui pengguna.

### Fase 2 — Riset Literatur, Bedah Jurnal & Sitasi
1. **Pencarian Literatur Terverifikasi:** Gunakan `lit-review-assistant` / `deep_research` (atau `scripts/search_papers.py` untuk OpenAlex/CrossRef + unduh PDF Open Access) guna mengumpulkan minimal 15–25 rujukan primer relevan (5–10 tahun terakhir) dan regulasi resmi ke `01. Literature/`.
2. **Matriks Sintesis:** Gunakan `literature-triage-matrix` dan `paper-summarize` untuk menyusun `.research/literature_matrix.md` (penulis, tahun, metode, sampel, temuan utama, keterbatasan).
3. **Manajemen Referensi:** Aktifkan `zotero_pustaka` (atau `scripts/build_zotero_map.py`) untuk menyusun metadata CSL-JSON / BibTeX / `zotero_map.json`. **Dilarang keras mengarang sitasi atau DOI.**

### Fase 3 — Kalibrasi Gaya Penulis & Blueprint (*Gate 2*)
1. **Kalibrasi Suara (*Anti-AI Voice*):** Minta 1–2 contoh tulisan asli pengguna ke `05. Voice Reference/` (atau gunakan draf awal pengguna), lalu jalankan alur `humanizer-indonesia` untuk membentuk profil gaya bahasa alami.
2. **Blueprint Penelitian:** Aktifkan `research-design-helper` untuk mengunci kontrak lintas-bab di `03. Drafts/Blueprint Skripsi.md`:
   - Keselarasan 1-ke-1: Rumusan Masalah (`RM1..RMk`) ↔ Tujuan ↔ Pertanyaan/Hipotesis ↔ Rancangan Analisis.
   - Definisi Operasional Variabel / Kriteria Evaluasi / Arsitektur Sistem.
   - Peta Data & Rencana Kontinjensi.

### Fase 4 — Penulisan Proposal (BAB I–III) & Audit Mutu
1. **Penyusunan Draf:** Aktifkan `proposal_skripsi` (atau `pkn-stan-thesis-writer` untuk PKN STAN) guna menulis BAB I (Pendahuluan), BAB II (Tinjauan Pustaka & Kerangka Pemikiran), dan BAB III (Metode Penelitian) secara utuh dan berbasis bukti dari `01. Literature/` dan `02. Data & Analysis/`.
2. **Polesan Bahasa & Anti-AI:** Terapkan `humanizer-indonesia` dan `bahasa_akademik` (EYD V, nol *em-dash* berlebih, nol kata klise AI, nol kata ganti orang pertama/kedua jika dilarang pedoman).
3. **Audit Integritas & Reviewer:** Jalankan `integritas_akademik` dan `paper-review` untuk memastikan tidak ada klaim tanpa sumber, tidak ada sitasi yatim, dan alur logika (*Golden Thread*) kokoh.

### Fase 5 — Ekspor Dokumen Proposal Siap Uji (DOCX)
1. Bangun file Word rapi (`04. Output DOCX/Proposal_Penelitian.docx`) menggunakan `office_skripsi_docx` / `scripts/build_thesis_docx.py` atau `pandoc` sesuai profil `format_kampus`.
2. Pastikan Daftar Isi otomatis, penomoran halaman (Romawi kecil vs Arab), caption tabel/gambar, serta Daftar Pustaka tersusun otomatis.
3. Siapkan dokumen pendukung jika dibutuhkan: `Formulir_Konsultasi_Proposal.docx` / lembar persetujuan.

### Fase 6 — Pembuatan PPTX Siap Presentasi & Persiapan Sidang/Sempro
1. **Pilih Jalur Desain Presentasi:**
   - **Jalur 1 (Default Editorial):** Canvas bersih, kontras tinggi (WCAG `>= 4.5:1`), tabel horizontal-rule, diagram alur vektor, grafik `300 DPI`.
   - **Jalur 2 (Adaptasi Template Sendiri):** Kloning palet warna, font, dan rasio dari template `.pptx`/PDF/screenshot milik pengguna.
   - **Jalur 3 (Canva Studio):** Aktifkan `canva-thesis-studio` jika pengguna memberikan tautan Canva.
2. **Bangun Slide (`thesis-pptx-builder` + aturan `sidang`):**
   - Target **11–14 slide inti** (durasi 10–15 menit, 1 slide = 1 gagasan utama) + **Slide Daftar Pustaka** + **Lampiran B1–B5** (amunisi tanya-jawab).
   - Wajib memiliki **Speaker Notes** lisan berbahasa Indonesia di setiap slide.
   - Wajib lolos audit skrip & **Visual PNG QA** (periksa setiap gambar hasil render slide agar tidak ada teks bertumpuk, terpotong, atau kontras rendah).
3. **Persiapan Tanya-Jawab & Simulasi (`sempro-defense-prep` + `sidang`):**
   - Bangkitkan **Bank Pertanyaan Penguji** berbasis titik lemah naskah sendiri + jawaban berbasis bukti.
   - Susun **Kartu Angka / Ringkasan Cepat 30 Detik** dan (opsional) kompilasi `Sempro_Defense_Studio.html` untuk latihan timer dan *mock-sidang*.

---

## Gerbang Verifikasi Akhir (Sebelum Diserahkan ke Pengguna)

Pastikan seluruh artefak berikut sudah ada dan terverifikasi:
- [ ] `03. Drafts/Blueprint Skripsi.md` (kontrak penelitian terkunci)
- [ ] `.research/literature_matrix.md` & `03. Drafts/zotero_map.json` (semua sitasi terverifikasi)
- [ ] `04. Output DOCX/Proposal_Penelitian.docx` (lolos cek format, bahasa, dan daftar pustaka)
- [ ] `06. Output PPTX/Proposal_Presentation.pptx` (100% editable, Speaker Notes lengkap, lolos Visual PNG QA)
- [ ] Bank Pertanyaan & Jawaban Penguji / `Sempro_Defense_Studio.html`
