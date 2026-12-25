# Panduan Pembuat Proposal Ahli (Dari Ide Hingga Siap Presentasi)

Selamat datang di workspace **Proposal Ahli**. Seluruh skill dari `agy-skripsi-stun` dan `skripsi-agent` telah dipasang ke `.agents/skills/` dan dipadukan ke dalam skill baru **`proposal-ahli-end-to-end`**.

## Mulai Cepat (Quick Start)

Cukup buka chat agen di workspace ini dan gunakan salah satu dari dua cara berikut:

1. **Cara Otomatis (1 Prompt):** Salin **Prompt Master** dari [prompt-library.md](file:///d:/CODING/Proposal/.agents/skills/proposal-ahli-end-to-end/references/prompt-library.md) dan isi bagian dalam tanda kurung `[...]`.
2. **Cara Bertahap (Fase 0 → Fase 6):** Jalankan satu per satu prompt per fase sesuai kebutuhan Anda (misalnya langsung melompat ke Fase 4 jika sudah punya judul & literatur, atau langsung Fase 6 jika naskah sudah jadi dan tinggal membuat PPTX + persiapan Sempro).

---

## Ringkasan Alur 6 Fase

| Fase | Fokus Pekerjaan | Output Utama |
|---|---|---|
| **Fase 0** | Profil mahasiswa, titik mulai, & aturan format kampus | `profil-kampus.yaml` / `thesis_config.json` |
| **Fase 1** | Ide mentah → Tangga Masalah → Skor FINER → Uji Gap 3-Gerbang | `kontrak_topik.json` / `.research/topic_dossier.md` |
| **Fase 2** | Pencarian jurnal, matriks sintesis, & sinkronisasi sitasi | `.research/literature_matrix.md`, `03. Drafts/zotero_map.json` |
| **Fase 3** | Kalibrasi gaya bahasa penulis & kontrak lintas-bab (*Blueprint*) | `03. Drafts/Blueprint Skripsi.md` |
| **Fase 4** | Penulisan BAB I–III, Humanizer, Audit Bahasa (EYD V) & Integritas | `03. Drafts/Bab I..III.md` |
| **Fase 5** | Ekspor Word rapi sesuai format kampus + Daftar Pustaka otomatis | `04. Output DOCX/Proposal_Penelitian.docx` |
| **Fase 6** | Pembuatan slide PPTX *editable* + Speaker Notes + PNG QA + Bank Q&A | `06. Output PPTX/Proposal_Presentation.pptx` & Bank Q&A |

---

## Referensi Lengkap

- **Skill Utama:** [SKILL.md](file:///d:/CODING/Proposal/.agents/skills/proposal-ahli-end-to-end/SKILL.md)
- **Dokumentasi Langkah Teknis:** [workflow-steps.md](file:///d:/CODING/Proposal/.agents/skills/proposal-ahli-end-to-end/references/workflow-steps.md)
- **Pustaka Prompt Lengkap:** [prompt-library.md](file:///d:/CODING/Proposal/.agents/skills/proposal-ahli-end-to-end/references/prompt-library.md)
- **Katalog 47 Skill Terpasang:** [SKILLS_REGISTRY.md](file:///d:/CODING/Proposal/SKILLS_REGISTRY.md)
