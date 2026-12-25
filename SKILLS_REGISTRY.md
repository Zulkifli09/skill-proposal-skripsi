# Daftar & Manajemen Skill Workspace Proposal

Workspace ini mengintegrasikan dan mengelola **47 skill** yang berasal dari dua repositori referensi utama ditambah satu skill orkestrator baru (`proposal-ahli-end-to-end`).

- **Lokasi Skill:** `.agents/skills/`
- **Sumber Referensi 1:** `agy-skripsi-stun` (`https://github.com/adamfadhlurahman/agy-skripsi-stun.git`)
- **Sumber Referensi 2:** `skripsi-agent` (`https://github.com/xrniqbl/skripsi-agent.git`)

---

## 1. Skill Utama (Orkestrator End-to-End)

| Nama Skill | Fungsi Utama | Kapan Dipakai |
|---|---|---|
| **`proposal-ahli-end-to-end`** | Memandu dari ide mentah → validasi topik → literatur → blueprint → BAB I–III DOCX → PPTX siap presentasi → Bank Q&A Sempro/Sidang | Selalu gunakan sebagai pintu masuk utama pembuatan proposal lengkap |
| `thesis-autopilot` | Orkestrator penuh PKN STAN (Phase 0–7, termasuk BAB IV–V) | Jika menyusun skripsi penuh standar PKN STAN (`PER-9/PKN/2020`) |
| `ars_academic_pipeline` | Pipeline riset akademik terstruktur | Untuk alur riset paper/akademik umum |

---

## 2. Skill Ideasi, Topik & Desain Penelitian

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `topik_skripsi` | `skripsi-agent` | Panen fenomena, tangga masalah 5 tingkat, skor FINER, `kontrak_topik.json` |
| `research-ideation` | `agy-skripsi-stun` | Eksplorasi ide riset dari fenomena ekonomi/kebijakan/bidang studi |
| `gap-to-topic` | `agy-skripsi-stun` | Uji kelayakan 3-gerbang (*Open Gap, Contribution, Feasibility*) |
| `research-design-helper` | `agy-skripsi-stun` | Socratic design brief & kontrak rancangan penelitian |

---

## 3. Skill Literatur, Bedah Jurnal & Manajemen Referensi

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `lit-review-assistant` | `agy-skripsi-stun` | Pencarian dan sintesis literatur |
| `literature-triage-matrix` | `agy-skripsi-stun` | Matriks perbandingan antar-paper (`.research/literature_matrix.md`) |
| `paper-summarize` | `agy-skripsi-stun` | Ringkasan terstruktur per paper berdasar sumber PDF |
| `deep_research` / `ars_deep_research` | `skripsi-agent` | Riset literatur mendalam bersitasi |
| `ars_sr_screener` | `skripsi-agent` | Penyaringan (*screening*) studi untuk *systematic review* |
| `zotero_pustaka` | `skripsi-agent` | Integrasi Zotero/DOI/BibTeX ke CSL-JSON & Daftar Pustaka |
| `notion-research-sync` | `agy-skripsi-stun` | Sinkronisasi opsional ke Notion Research Dashboard & Obsidian |
| `research-hub` | `agy-skripsi-stun` | Utilitas hub riset lokal |

---

## 4. Skill Format Kampus, Penulisan Proposal & Naskah

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `format_kampus` | `skripsi-agent` | Ekstraksi buku panduan kampus → `profil-kampus.yaml` + template & audit DOCX |
| `proposal_skripsi` | `skripsi-agent` | Penulisan proposal S1/S2/S3 (BAB I–III) + 28 preset kampus |
| `pkn-stan-thesis-writer` | `agy-skripsi-stun` | Penulisan & audit kepatuhan `PER-9/PKN/2020` & `PER-4/PKN/2020` |
| `skripsi_writing` | `skripsi-agent` | Penulisan skripsi umum (BAB I–V) |
| `skripsi_pacil` | `skripsi-agent` | Skripsi bidang Sistem Informasi / Ilmu Komputer (sitasi IEEE) |
| `bab_iv_v` | `skripsi-agent` | Penulisan BAB IV (Hasil & Pembahasan) dan BAB V (Simpulan & Saran) |
| `jurnal_writing` / `research_paper_writing` / `ars_academic_paper` | `skripsi-agent` | Penulisan artikel ilmiah (IMRAD) untuk jurnal |
| `jurnal_submit_pack` | `skripsi-agent` | Paket submit jurnal OJS (*double-blind*, metadata, orisinalitas) |

---

## 5. Skill Bahasa, Anti-AI, Integritas & Review

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `humanizer-indonesia` | `agy-skripsi-stun` | Kalibrasi gaya penulis & penyuntingan agar tidak terbaca sebagai tulisan AI |
| `bahasa_akademik` | `skripsi-agent` | Pemeriksaan ragam baku Indonesia sesuai EYD Edisi V |
| `integritas_akademik` | `skripsi-agent` | Pernyataan penggunaan AI, verifikasi referensi, pembersihan artefak chatbot |
| `paper-review` / `ars_academic_paper_reviewer` | Keduanya | Review kritis ala reviewer jurnal/penguji |
| `revisi_pembimbing` | `skripsi-agent` | Mengubah catatan pembimbing/penguji menjadi daftar kerja terlacak |

---

## 6. Skill Presentasi (PPTX/Canva) & Persiapan Sidang/Sempro

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `thesis-pptx-builder` | `agy-skripsi-stun` | Pembuatan `.pptx` 100% *editable*, *Speaker Notes*, grafik 300 DPI, Visual PNG QA |
| `canva-thesis-studio` | `agy-skripsi-stun` | Pembuatan/penyuntingan desain presentasi via Canva MCP / `@canva/cli` |
| `sempro-defense-prep` | `agy-skripsi-stun` | Audit *Golden Thread*, bank Q&A 90 pola, & `Sempro_Defense_Studio.html` offline |
| `sidang` | `skripsi-agent` | Struktur slide 10–20 menit, daftar pertanyaan penguji dari naskah, simulasi |

---

## 7. Skill Olah Data, Visualisasi & Office Dokumen

| Nama Skill | Sumber | Fungsi |
|---|---|---|
| `working-with-data` | `agy-skripsi-stun` | Disiplin data, ID unit analisis, & de-identifikas PII |
| `python-panel-data` | `agy-skripsi-stun` | Ekonometrika & data panel di Python (`pyfixest`, `linearmodels`) |
| `r-econometrics` | `agy-skripsi-stun` | Ekonometrika modern di R (`fixest`, DiD, RDD, IV) |
| `stata-data-cleaning` & `stata-regression` | `agy-skripsi-stun` | Pembersihan data & regresi Stata standar DIME |
| `econ-visualization` | `agy-skripsi-stun` | Grafik publikasi 300 DPI (`ggplot2`, `matplotlib`) |
| `office_word_mcp` / `office_word_files` / `office_skripsi*` | `skripsi-agent` | Otomasi baca/tulis DOCX, PDF, PPTX, dan Spreadsheet |
