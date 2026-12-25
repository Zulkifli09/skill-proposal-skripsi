# Pustaka Prompt Lengkap: Dari Ide Mentah Hingga Proposal & PPT Siap Presentasi

Salin dan tempel (*copy-paste*) prompt di bawah ini sesuai tahap yang sedang Anda kerjakan, atau gunakan **Prompt Master** jika ingin agen memandu dari awal hingga akhir secara otomatis. Ganti bagian di dalam tanda kurung siku `[...]` dengan data Anda.

---

## 0. Prompt Master (Autopilot End-to-End)

Gunakan prompt ini jika Anda ingin memulai proyek baru dan dipandu penuh dari ide mentah sampai proposal + PPT siap presentasi:

> **Prompt:**
> "Aktifkan skill `proposal-ahli-end-to-end`. Saya ingin membuat proposal penelitian/skripsi dari awal hingga menjadi dokumen proposal siap uji (DOCX) beserta slide presentasi (PPTX) dan persiapan tanya-jawab penguji.
> Data awal saya:
> - Jenjang & Prodi: `[S1 / S2 / S3 - Nama Prodi & Kampus]`
> - Kondisi saat ini: `[Belum punya ide sama sekali / Punya ide kasar tentang ... / Sudah punya judul: ...]`
> - Pedoman kampus: `[Terlampir file pedoman / Gunakan preset kampus ... / Standar umum APA 7]`
>
> Tolong pandu saya fase demi fase (Fase 0 sampai Fase 6), selalu gunakan Bahasa Indonesia yang jelas dan akademik untuk naskah, jangan mengarang sitasi atau data, dan minta persetujuan saya di setiap gerbang keputusan sebelum lanjut ke fase berikutnya."

---

## 1. Prompt Fase 0 — Setup Workspace & Penguncian Format Kampus

> **Prompt:**
> "Jalankan Fase 0 dari `proposal-ahli-end-to-end` (`format_kampus`).
> Berikut identitas dan aturan kampus saya:
> - Nama & NIM: `[Nama Lengkap / NIM]`
> - Kampus / Fakultas / Prodi: `[Nama Kampus / Fakultas / Prodi]`
> - Pembimbing (jika ada): `[Nama Pembimbing]`
> - File pedoman kampus: `[Sebutkan path file PDF/DOCX jika ada, atau minta cek preset kampus]`
>
> Tolong buat struktur folder kerja, kunci profil format kampus (`profil-kampus.yaml` atau `thesis_config.json`), dan ringkas aturan teknis utamanya (margin, font, spasi, gaya sitasi, dan struktur bab) agar saya konfirmasi."

---

## 2. Prompt Fase 1 — Ide Mentah → Fenomena → Gap → Judul Tervalidasi

Gunakan ini jika Anda baru punya minat samar atau isu lapangan:

> **Prompt:**
> "Jalankan Fase 1 (`topik_skripsi`, `research-ideation`, `gap-to-topic`).
> Saya tertarik pada bidang `[sebutkan bidang/mata kuliah favorit, mis. audit sektor publik / sistem informasi / pemasaran digital / pajak]`.
> Fenomena atau masalah yang saya lihat adalah: `[jelaskan singkat ide mentah atau pengalaman PKL/kerja]`.
> Preferensi metode saya: `[Kuantitatif / Kualitatif / Mixed-Methods / R&D / Belum yakin]`.
> Akses data yang saya miliki: `[Data publik BPS/BEI/Kemenkeu / Data instansi tempat PKL / Survei responden]`.
>
> Tolong:
> 1. Petakan menjadi Tangga Masalah 5 tingkat.
> 2. Berikan 3–5 kandidat topik dan nilai dengan skor FINER berbobot.
> 3. Lakukan uji 3-Gerbang (*Open Gap, Contribution, Feasibility*) dengan mencari literatur nyata untuk 2 kandidat teratas.
> 4. Rekomendasikan 1–2 rumusan judul terbaik beserta alasan kelayakannya."

---

## 3. Prompt Fase 2 — Riset Literatur, Matriks Sintesis & Sitasi

> **Prompt:**
> "Jalankan Fase 2 (`lit-review-assistant`, `literature-triage-matrix`, `zotero_pustaka`).
> Judul yang sudah saya kunci adalah: `[Tulis Judul Resmi]`.
> Tolong:
> 1. Cari minimal 15–20 artikel jurnal terakreditasi/bereputasi (5–10 tahun terakhir) dan regulasi terkait, lalu simpan/daftarkan di `01. Literature/`.
> 2. Buat tabel perbandingan literatur di `.research/literature_matrix.md` yang memuat: Penulis & Tahun, Tujuan, Metode & Sampel, Temuan Utama, serta Keterbatasan/Gap.
> 3. Petakan posisi penelitian saya dibandingkan studi-studi tersebut.
> 4. Simpan seluruh metadata referensi terverifikasi ke `03. Drafts/zotero_map.json` (atau format BibTeX/RIS untuk Zotero/Mendeley). Pastikan tidak ada satu pun sitasi atau DOI fiktif."

---

## 4. Prompt Fase 3 — Kalibrasi Gaya Bahasa & Blueprint Penelitian

> **Prompt:**
> "Jalankan Fase 3 (`humanizer-indonesia`, `research-design-helper`).
> Saya sudah menaruh contoh tulisan asli saya di `05. Voice Reference/` `[atau: tolong bantu buat profil gaya bahasa akademik yang natural tanpa gaya AI]`.
> Berdasarkan matriks literatur di Fase 2, tolong susun `03. Drafts/Blueprint Skripsi.md` yang mengunci:
> 1. Matriks *Golden Thread* (Rumusan Masalah ↔ Tujuan ↔ Hipotesis/Pertanyaan Penelitian ↔ Variabel/Indikator ↔ Teknik Analisis).
> 2. Definisi Operasional Variabel / Kriteria Evaluasi dan skala pengukurannya.
> 3. Peta sumber data dan rencana kontinjensi jika data utama terkendala.
> 4. Kerangka sub-bab lengkap BAB I–III sesuai format kampus."

---

## 5. Prompt Fase 4 — Penulisan Proposal Lengkap (BAB I–III) & Audit

> **Prompt:**
> "Jalankan Fase 4 (`proposal_skripsi`, `bahasa_akademik`, `integritas_akademik`, `humanizer-indonesia`, `paper-review`).
> Dengan berpegang teguh pada `03. Drafts/Blueprint Skripsi.md` dan `03. Drafts/zotero_map.json`:
> 1. Tulis naskah lengkap **BAB I (Pendahuluan)**, **BAB II (Tinjauan Pustaka)**, dan **BAB III (Metode Penelitian)** ke dalam `03. Drafts/` dengan bahasa Indonesia akademik baku (EYD V).
> 2. Pastikan setiap klaim empiris dan angka merujuk pada sumber yang ada di matriks literatur.
> 3. Terapkan `humanizer-indonesia` agar alur kalimat mengalir alami, bebas klise AI, dan bebas *em-dash* berlebihan.
> 4. Jalankan audit `bahasa_akademik`, `integritas_akademik`, dan kritik `paper-review` untuk memastikan konsistensi antar-bab dan tidak ada sitasi yatim."

---

## 6. Prompt Fase 5 — Ekspor Dokumen Word (.docx) Siap Uji

> **Prompt:**
> "Jalankan Fase 5 (`office_skripsi_docx`, `format_kampus`).
> Tolong kompilasi seluruh draf BAB I–III beserta Halaman Sampul, Daftar Isi otomatis, Daftar Tabel/Gambar, dan Daftar Pustaka menjadi file Word yang rapi di `04. Output DOCX/Proposal_Penelitian.docx` sesuai profil format kampus yang sudah dikunci.
> Periksa kembali penomoran halaman (Romawi kecil di bagian awal, Arab di isi), margin, spasi, dan format caption tabel/gambar."

---

## 7. Prompt Fase 6A — Pembuatan Slide PPTX Siap Presentasi

> **Prompt:**
> "Jalankan Fase 6A (`thesis-pptx-builder`, `sidang`).
> Saya akan mempresentasikan proposal ini dalam durasi `[10 / 15 / 20]` menit.
> Pilihan gaya desain saya: `[Desain Default Editorial bersih / Ikuti template di templates/custom_pptx_reference/ / Adaptasi link Canva: ...]`.
> Tolong buatkan dek presentasi di `06. Output PPTX/Proposal_Presentation.pptx` dengan ketentuan:
> 1. 11–14 slide inti yang padat, visual, dan *1 slide = 1 gagasan utama* (hindari tembok teks dan hindari tata letak kartu yang monoton).
> 2. Judul slide berupa kalimat kesimpulan/inti, bukan sekadar label bab.
> 3. Sertakan diagram alur/kerangka pemikiran vektor native, tabel ringkas bersih, serta grafik data (jika ada) minimal 300 DPI.
> 4. Tambahkan Slide Daftar Pustaka dan Slide **Lampiran 1–5** (matriks gap, definisi operasional, instrumen/persamaan) untuk amunisi tanya-jawab.
> 5. Tulis **Speaker Notes** lisan berbahasa Indonesia yang natural di setiap slide lengkap dengan estimasi waktu bicara.
> 6. Jalankan verifikasi teknis dan **Visual PNG QA** pada setiap slide untuk memastikan tidak ada teks terpotong, tumpang tindih, atau kontras rendah."

---

## 8. Prompt Fase 6B — Bank Pertanyaan Penguji & Simulasi Sempro/Sidang

> **Prompt:**
> "Jalankan Fase 6B (`sempro-defense-prep`, `sidang`).
> Berdasarkan naskah proposal saya di `03. Drafts/` dan `04. Output DOCX/`:
> 1. Audit titik lemah logika dan konsistensi *Golden Thread* dari naskah saya.
> 2. Susun **25–30 pertanyaan penguji yang paling mungkin muncul** (mulai dari urgensi masalah, celah riset, pemilihan teori, justifikasi metode/sampel, hingga keterbatasan), lengkap dengan **jawaban strategis berbasis bukti naskah** dan **kalimat pembuka 30 detik**.
> 3. Buatkan **Lembar Contekan Angka & Konsep Kunci (1 halaman)** untuk dibawa saat presentasi.
> 4. *(Opsional)* Kompilasi studio latihan interaktif offline `06. Output PPTX/Sempro_Defense_Studio.html` lengkap dengan timer presentasi."

---

## 9. Prompt Tambahan — Revisi Pasca-Bimbingan atau Pasca-Sempro

> **Prompt:**
> "Aktifkan skill `revisi_pembimbing`.
> Berikut adalah daftar catatan revisi dari dosen pembimbing/penguji saya:
> `[Tempel catatan revisi / sebutkan file komentar Word atau foto catatan]`
> Tolong ubah menjadi daftar tugas terstruktur dengan prioritas, petakan ke bagian bab/slide yang terdampak, kerjakan revisinya di naskah & PPTX, lalu verifikasi bahwa setiap butir revisi benar-benar sudah tertangani."
