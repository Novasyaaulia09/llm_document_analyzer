# LLM Document Analyzer (Structured JSON Extraction)

Eksperimen sederhana pemanfaatan Large Language Model (LLM) API menggunakan Python untuk mengotomatisasi analisis teks dan dokumen PDF: **klasifikasi kategori, penentuan tingkat urgensi, ringkasan otomatis, ekstraksi entitas penting, dan rekomendasi tindakan** dalam format **JSON terstruktur**.

## Fitur Utama
- **Structured JSON Output:** Memanfaatkan `response_schema` (Pydantic) agar output LLM konsisten dan siap diintegrasikan ke aplikasi web maupun database.
- **Prompt & System Instruction:** Mengatur peran model dan `temperature` rendah (`0.1`) untuk menjaga konsistensi fakta serta meminimalkan halusinasi.
- **Dukungan Input PDF:** Mengekstrak teks dari dokumen PDF menggunakan `pypdf` (dibatasi maksimal 3 halaman pertama untuk efisiensi token) lengkap dengan deteksi awal jika PDF berupa hasil *scan*.
- **Monitoring Dasar:** Mencatat latensi respon (detik) serta pemakaian token (input, output, dan total) pada setiap permintaan API.
- **Keamanan API Key:** Menyimpan kredensial di *environment secrets* (Google Colab Secrets) sehingga tidak tertulis langsung di dalam kode.

## Teknologi
- Python 3
- Google GenAI SDK (`gemini-3.5-flash-lite`)
- Pydantic (Validasi skema JSON)
- PyPDF (Ekstraksi teks PDF)
- Google Colab

## Hasil Pengujian & Perbandingan Performa

| Skenario Uji | Kategori / Urgensi | Latensi (detik) | Token Input | Token Output | Total Token |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **1. Teks Komplain Pelanggan** | Komplain Pelanggan / Tinggi | 1.14 | 147 | 200 | 347 |
| **2. PDF Surat Resmi (1 hal, 1.982 kar.)** | Surat Resmi / Sedang | 0.93 | 672 | 252 | 924 |

### Contoh Output 1 — Teks Komplain Pelanggan
```json
{
  "kategori": "Komplain Pelanggan",
  "tingkat_urgensi": "Tinggi",
  "ringkasan": "Halaman checkout website PT Maju Sejahtera Surabaya menampilkan error 500 saat pembayaran QRIS sejak 2 Januari 2027 pukul 08.30 WIB. Sebanyak 15 transaksi tertahan dan diminta penanganan segera sebelum jam 17.00 WIB.",
  "entitas_penting": [
    "Budi Santoso",
    "PT Maju Sejahtera Surabaya",
    "2 Januari 2027",
    "08.30 WIB",
    "15",
    "17.00 WIB"
  ],
  "tindakan_disarankan": "Segera perbaiki error 500 pada pembayaran QRIS sebelum jam 17.00 WIB."
}
```

### Contoh Output 2 — PDF Surat Resmi *(nama pejabat disamarkan)*
```json
{
  "kategori": "Surat Resmi",
  "tingkat_urgensi": "Sedang",
  "ringkasan": "Fakultas Teknik UNESA mengumumkan pemberitahuan pembagian Kartu Tanda Mahasiswa (KTM) ATM bagi 1.363 mahasiswa angkatan 2024 yang belum mengambil. Pengambilan dijadwalkan pada Rabu, 16 Desember 2026 di Auditorium Lantai 3 Gedung E1 Fakultas Teknik.",
  "entitas_penting": [
    "Universitas Negeri Surabaya",
    "Fakultas Teknik",
    "PT Bank Tabungan Negara (Persero) KCP Unesa",
    "14 Desember 2026",
    "1.363",
    "2024",
    "16 Desember 2026",
    "[Nama Pejabat]"
  ],
  "tindakan_disarankan": "Meneruskan informasi pembagian KTM ATM kepada mahasiswa Angkatan Tahun 2024 di program studi masing-masing."
}
```

## Evaluasi & Rencana Pengembangan
- **Konteks entitas angka:** Pada kedua pengujian, model mengekstrak angka tanpa satuan (`"15"`, `"1.363"`, `"2024"`). Perbaikan selanjutnya adalah memperjelas deskripsi skema Pydantic agar output menyertakan konteks (mis. `"15 transaksi"`, `"1.363 mahasiswa"`, `"angkatan 2024"`).
- **PDF hasil scan:** Saat ini hanya mendukung PDF berbasis teks; perlu penambahan OCR atau input multimodal untuk dokumen gambar.
- **Keamanan data (PII):** Untuk penggunaan produksi, perlu mekanisme *redaction*/penyamaran data pribadi sebelum teks dikirim ke API eksternal.

## Cara Menjalankan
1. Buka file `ai_document_analyzer_llm.ipynb` di Google Colab.
2. Buat API Key di Google AI Studio dan simpan di menu **Secrets** Colab dengan nama `GEMINI_API_KEY` (aktifkan *Notebook access*).
3. Jalankan setiap sel kode secara berurutan (Cell 4 bersifat opsional untuk uji coba unggah file PDF).
