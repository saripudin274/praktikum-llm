# Praktikum LLM: Prompt Engineering (Kasus A - Log to JSON)

Repositori ini berisi dokumentasi, dataset, prompt, hasil pengujian, evaluasi, dan tangkapan layar (*screenshots*) dari praktikum peningkatan kualitas output LLM melalui 4 tahap iterasi prompt (**V1–V4**).

## Identitas
- **Nama:** Edin Saripudin
- **NIM:** 312310556
- **Program Studi:** S1 Teknik Informatika - Universitas Pelita Bangsa
- **Model LLM:** Google Gemini Helium (Web Interface)

## Struktur Folder
- `dataset/` : Berisi 5 baris log server uji (`sample_logs.txt`) termasuk *edge case*.
- `prompts/` : Kumpulan teks prompt dari V1 hingga V4.
- `outputs/` : Catatan hasil keluaran mentah dari LLM untuk setiap pengujian.
- `evaluation/` : Tabel rekap evaluasi validasi `json.loads()` dan kepatuhan skema.
- `screenshots/` : Bukti tangkapan layar pengujian prompt dan output dari Gemini Helium.

## Ringkasan Hasil
- **V1 (Zero-Shot Baseline):** 0% valid (masih ada teks pengantar/markdown dan field tidak sesuai skema).
- **V2 (+Struktur & Skema):** 100% sesuai skema 5 field (`timestamp`, `level`, `service`, `error_code`, `retryable`).
- **V3 (+Role & Few-Shot):** 100% valid `json.loads()` langsung (JSON murni tanpa markdown).
- **V4 (+Optimasi Aturan & Fallback):** 100% valid `json.loads()`, konsisten menangani tipe data dan *edge case* (`null`).