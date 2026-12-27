# Tabel Evaluasi Iterasi Prompt (V1 - V4)

| Versi Prompt | Teknik yang Digunakan | Lolos `json.loads()` | Akurasi Skema & Edge Case | Catatan Utama |
| :--- | :--- | :---: | :---: | :--- |
| **V1 (Baseline)** | *Zero-shot* sederhana | 0 / 5 (0%) | 0 / 5 (0%) | Ada kalimat pengantar & blok markdown, field `error_code` & `retryable` hilang, muncul field `message`, dan `timestamp` dihilangkan saat kosong. |
| **V2 (+Struktur)** | Delimiter `"""` + definisi skema baku | 5 / 5 (100%)* | 5 / 5 (100%) | Kelima field wajib sudah lengkap dan *edge case* (`null`) ditangani dengan benar. (*Sesuaikan jika di balasan asli masih ada blok markdown.) |
| **V3 (+Role & Few-Shot)** | Persona SRE + 2 contoh (*normal & edge case*) + larangan markdown | 5 / 5 (100%) | 5 / 5 (100%) | Output berupa satu baris JSON murni tanpa basa-basi dan tanpa blok markdown. |
| **V4 (+Optimasi)** | Aturan ekstraksi, *fallback* eksplisit, & verifikasi internal | 5 / 5 (100%) | 5 / 5 (100%) | Konsistensi tipe data (`integer`, `boolean`, `null`) dan kepatuhan format terjaga penuh pada semua sampel. Pengujian memakai parameter default antarmuka web Gemini Helium. |