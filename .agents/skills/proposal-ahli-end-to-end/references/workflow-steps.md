# Dokumentasi Langkah Lengkap: Ide Mentah Menjadi Proposal & PPT Siap Presentasi

Dokumen ini merinci langkah demi langkah (*end-to-end*), masukan (*input*), keluaran (*output*), skill referensi yang dipakai, serta gerbang verifikasi (*quality gate*) dari ide awal hingga proposal dan presentasi siap diuji.

---

## Peta Integrasi Skill Referensi

Skill `proposal-ahli-end-to-end` menggabungkan kekuatan dua repositori referensi:
1. **`agy-skripsi-stun`** — Unggul pada orkestrasi *end-to-end* (`thesis-autopilot`), validasi topik 3-gerbang (`gap-to-topic`), kalibrasi gaya penulis (`humanizer-indonesia`), pembangunan `.pptx` *editable* dengan Visual PNG QA (`thesis-pptx-builder`), integrasi Canva (`canva-thesis-studio`), dan studio latihan Sempro offline (`sempro-defense-prep`).
2. **`skripsi-agent`** — Unggul pada adaptasi format kampus Indonesia secara umum (`format_kampus` dengan 28+ preset kampus), panen fenomena + skor FINER (`topik_skripsi`), penyusunan proposal lintas jenjang S1/S2/S3 (`proposal_skripsi`), audit EYD V (`bahasa_akademik`), audit integritas AI (`integritas_akademik`), dan strategi presentasi/tanya-jawab (`sidang`).

---

## Rincian Langkah per Fase

### Fase 0: Persiapan Ruang Kerja & Penguncian Format Kampus
- **Tujuan:** Menyiapkan struktur folder, memeriksa kesiapan alat (Python, `python-docx`, `python-pptx`, `pandoc` jika ada), dan mengunci aturan format kampus.
- **Skill Aktif:** `format_kampus`, `thesis-autopilot`
- **Input:** Nama, NIM/NPM, Program Studi, Jenjang (S1/S2/S3), dan file panduan kampus (jika ada) atau nama kampus.
- **Langkah:**
  1. Tentukan titik mulai pengguna (dari nol / ide kasar / judul jadi / draf sebagian).
  2. Ekstrak aturan kampus ke `profil-kampus.yaml` atau `thesis_config.json` (margin, font, spasi, sistem sitasi APA/IEEE/Chicago, format caption tabel/gambar, penomoran halaman).
  3. Buat direktori kerja: `01. Literature/`, `02. Data & Analysis/`, `03. Drafts/`, `04. Output DOCX/`, `05. Voice Reference/`, `06. Output PPTX/`.
- **Quality Gate 0:** Profil format terkunci dan dikonfirmasi pengguna.

---

### Fase 1: Dari Ide Mentah Menjadi Judul Tervalidasi
- **Tujuan:** Mengubah ide samar atau ketertarikan topik menjadi 1 judul penelitian yang tajam, memiliki celah riset nyata, dan datanya realistis didapat.
- **Skill Aktif:** `topik_skripsi`, `research-ideation`, `gap-to-topic`
- **Input:** Minat mata kuliah/bidang, fenomena di lapangan, preferensi metode (kuantitatif/kualitatif/R&D/simulasi), dan akses data.
- **Langkah:**
  1. **Panen Fenomena & Tangga Masalah (`topik_skripsi`):** Ubah ide menjadi 5 tingkat tangga masalah (Fakta → Kesenjangan → Dampak → Urgensi → Kelayakan).
  2. **Skoring FINER:** Nilai kandidat topik berdasarkan bobot *Feasible* (30%), *Novel* (20%), *Relevant* (20%), *Interesting* (15%), *Ethical* (15%).
  3. **Uji 3 Gerbang (`gap-to-topic`):** Cek literatur riil untuk memastikan *gap* masih terbuka, kontribusi jelas, dan data tersedia.
  4. **Rumus Judul:** Susun 3 opsi judul dengan variabel/objek/lokus yang presisi.
- **Output:** `kontrak_topik.json` atau `.research/topic_dossier.md` + 1 Judul Utama terpilih.
- **Quality Gate 1:** Pengguna memilih dan mengunci 1 Judul Utama + Jenis Penelitian.

---

### Fase 2: Riset Literatur, Matriks Sintesis & Manajemen Sitasi
- **Tujuan:** Membangun fondasi ilmiah yang solid tanpa satu pun sitasi halusinasi.
- **Skill Aktif:** `lit-review-assistant`, `literature-triage-matrix`, `paper-summarize`, `deep_research`, `zotero_pustaka`
- **Input:** Judul terkunci dan kata kunci pencarian.
- **Langkah:**
  1. Kumpulkan artikel jurnal bereputasi (5–10 tahun terakhir) dan regulasi resmi ke `01. Literature/` (bisa menggunakan `scripts/search_papers.py` atau unggahan PDF pengguna).
  2. Bedah setiap jurnal kunci dan buat matriks perbandingan di `.research/literature_matrix.md` (Penulis, Tahun, Metode, Sampel/Data, Temuan, Keterbatasan/Gap).
  3. Sinkronkan ke Zotero/Mendeley atau ekspor CSL-JSON/BibTeX (`03. Drafts/zotero_map.json`) via `zotero_pustaka` / `scripts/build_zotero_map.py`.
- **Quality Gate 2:** Minimal 10–15 rujukan primer terverifikasi masuk matriks dan `zotero_map.json`.

---

### Fase 3: Kalibrasi Gaya Bahasa & Blueprint Penelitian
- **Tujuan:** Memastikan naskah tidak terasa seperti tulisan robot AI dan seluruh bab saling terhubung 100% (*Golden Thread*).
- **Skill Aktif:** `humanizer-indonesia`, `research-design-helper`
- **Input:** 1–2 contoh tulisan asli pengguna di `05. Voice Reference/` + matriks literatur.
- **Langkah:**
  1. Analisis ritme kalimat dan kebiasaan kosakata pengguna (`humanizer-indonesia`).
  2. Susun `03. Drafts/Blueprint Skripsi.md` berisi:
     - Matriks *Golden Thread*: Rumusan Masalah ↔ Tujuan ↔ Hipotesis/Pertanyaan ↔ Variabel/Indikator ↔ Teknik Analisis.
     - Definisi Operasional & Sumber Data (`02. Data & Analysis/`).
     - Kerangka Sub-bab BAB I–III sesuai `profil-kampus.yaml`.
- **Quality Gate 3:** Pengguna menyetujui `Blueprint Skripsi.md` sebelum penulisan narasi dimulai.

---

### Fase 4: Penulisan Proposal (BAB I–III) & Audit Kualitas
- **Tujuan:** Menghasilkan draf proposal utuh yang siap dibaca pembimbing dan penguji.
- **Skill Aktif:** `proposal_skripsi`, `pkn-stan-thesis-writer`, `bahasa_akademik`, `integritas_akademik`, `paper-review`
- **Input:** `Blueprint Skripsi.md`, `literature_matrix.md`, `zotero_map.json`.
- **Langkah:**
  1. Tulis **BAB I (Pendahuluan):** Latar belakang piramida terbalik berbasis data/fakta, identifikasi/rumusan masalah, tujuan, manfaat, dan sistematika/ruang lingkup.
  2. Tulis **BAB II (Tinjauan Pustaka):** Grand theory, konsep variabel, penelitian terdahulu (tabel sintesis), kerangka pemikiran, dan hipotesis/proposisi.
  3. Tulis **BAB III (Metode Penelitian):** Desain, objek/populasi/sampel, teknik pengumpulan data, definisi operasional, dan metode analisis data (kuantitatif/kualitatif/R&D).
  4. **Poles & Audit:**
     - Jalankan `humanizer-indonesia` (hapus klise AI, perbaiki transisi antarparagraf).
     - Jalankan `bahasa_akademik` (cek EYD V, kata baku, singkatan).
     - Jalankan `integritas_akademik` (pastikan tidak ada klaim tanpa rujukan dan tidak ada sisa artefak prompt).
     - Jalankan `paper-review` untuk simulasi kritik reviewer sebelum masuk Word.
- **Quality Gate 4:** Draf Markdown `03. Drafts/Bab I..III.md` lolos audit bahasa, integritas, dan konsistensi lintas-bab.

---

### Fase 5: Ekspor Dokumen Word (.docx) Siap Uji
- **Tujuan:** Menghasilkan dokumen `.docx` yang rapi secara tipografi dan mematuhi aturan kampus.
- **Skill Aktif:** `office_skripsi_docx`, `format_kampus`
- **Input:** Draf BAB I–III teraudit, `profil-kampus.yaml` / `thesis_config.json`, `zotero_map.json`.
- **Langkah:**
  1. Kompilasi ke `04. Output DOCX/Proposal_Penelitian.docx` (via `scripts/build_thesis_docx.py` atau `pandoc` + template kampus).
  2. Pastikan halaman judul, daftar isi otomatis, caption tabel/gambar, penomoran halaman, dan Daftar Pustaka APA/IEEE/Harvard ter-render sempurna.
  3. Buat dokumen pelengkap jika diperlukan (mis. Lembar Persetujuan / Formulir Konsultasi).

---

### Fase 6: Pembuatan Slide PPTX Siap Presentasi & Persiapan Sidang/Sempro
- **Tujuan:** Menghasilkan dek presentasi yang ringkas, visual, 100% *editable*, beserta kesiapan mental dan materi tanya-jawab.
- **Skill Aktif:** `thesis-pptx-builder`, `canva-thesis-studio`, `sidang`, `sempro-defense-prep`
- **Input:** `Proposal_Penelitian.docx` / `Bab I..III.md`, `Blueprint Skripsi.md`.
- **Langkah:**
  1. **Pilih Track Desain:** Default Editorial (bersih & kontras tinggi), Custom Template Clone (dari template milik pengguna), atau Canva Link (`canva-thesis-studio`).
  2. **Rancang Struktur 11–14 Slide Inti:**
     - Slide 1: Judul & Identitas
     - Slide 2: Latar Belakang & Urgensi (1 grafik/angka kunci)
     - Slide 3: Kesenjangan Riset (*Research Gap*) & Posisi Penelitian
     - Slide 4: Rumusan Masalah & Tujuan (*Golden Thread*)
     - Slide 5: Landasan Teori & Penelitian Terdahulu (tabel ringkas)
     - Slide 6: Kerangka Pemikiran & Hipotesis
     - Slide 7–9: Metode Penelitian (Desain, Sampel/Data, Variabel/Instrumen, Teknik Analisis)
     - Slide 10: Rencana Jadwal & Kontribusi yang Diharapkan
     - Slide 11–12: Daftar Pustaka Utama & Penutup
     - Slide Lampiran (`Lampiran 1–5`): Matriks Literatur, Persamaan Model, Instrumen/Kuesioner, Detail Operasional Variabel (untuk amunisi Q&A).
  3. **Tambahkan Speaker Notes** lisan di setiap slide agar pengguna tahu persis apa yang harus diucapkan dalam batas waktu 10–15 menit.
  4. **Visual PNG QA:** Render setiap slide menjadi PNG (`scripts/render_pptx_qa.py`) dan periksa secara visual untuk memastikan tidak ada teks tumpang tindih atau terpotong.
  5. **Bank Q&A & Simulasi:** Buat daftar 20–30 pertanyaan penguji paling tajam dari titik lemah proposal + jawaban berbasis bukti, plus `Sempro_Defense_Studio.html` (jika diinginkan).
- **Quality Gate 6:** `06. Output PPTX/Proposal_Presentation.pptx` lolos `verify_pptx.py` + Visual PNG QA, dan Bank Q&A siap dipakai latihan.
