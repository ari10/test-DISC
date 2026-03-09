# 📊 Tes Kepribadian DISC - Web Application

## 📌 Deskripsi Project

Tes Kepribadian DISC berbasis web ini adalah aplikasi interaktif untuk mengukur kecenderungan tipe kepribadian seseorang berdasarkan model DISC:

* **D (Dominance)** – Tegas, berorientasi hasil, suka tantangan
* **I (Influence)** – Komunikatif, persuasif, energik
* **S (Steadiness)** – Stabil, sabar, suportif
* **C (Compliance)** – Teliti, analitis, terstruktur

Aplikasi ini menggunakan metode **Most – Least**, di mana peserta memilih:

* 1 pernyataan yang paling menggambarkan dirinya (Most)
* 1 pernyataan yang paling tidak menggambarkan dirinya (Least)

Total terdapat **30 pertanyaan unik**, masing-masing berisi 4 pilihan pernyataan.

---

## 🚀 Fitur Utama

### ✅ 1. 30 Pertanyaan Unik

* Setiap soal memiliki pernyataan berbeda
* Mewakili keempat tipe DISC secara seimbang

### ✅ 2. Validasi Jawaban

* Tidak bisa memilih Most dan Least yang sama
* Semua nomor wajib diisi sebelum hasil dihitung

### ✅ 3. Progress Bar Otomatis

* Menampilkan jumlah soal yang sudah lengkap diisi
* Format: `x / 30`

### ✅ 4. Perhitungan Skor Otomatis

* Most = +1 poin
* Least = -1 poin
* Sistem menentukan tipe dominan secara otomatis

### ✅ 5. Grafik Radar DISC

* Visualisasi skor D, I, S, C menggunakan Chart.js
* Memudahkan interpretasi profil kepribadian

### ✅ 6. Interpretasi Otomatis

Sistem menampilkan penjelasan singkat sesuai tipe dominan:

* Dominance
* Influence
* Steadiness
* Compliance

### ✅ 7. Export Hasil

* Export ke **PDF**
* Export ke **Excel (.xlsx)**

---

## 🛠 Teknologi yang Digunakan

* HTML5
* CSS3
* Bootstrap 5
* JavaScript (Vanilla JS)
* Chart.js (Radar Chart)
* jsPDF (Export PDF)
* SheetJS / XLSX (Export Excel)

---

## 📂 Cara Menjalankan

1. Download file HTML
2. Buka file di browser (Chrome / Edge / Firefox)
3. Isi seluruh pertanyaan
4. Klik "Hitung Hasil"
5. Unduh hasil jika diperlukan

Tidak memerlukan server atau database. Dapat dijalankan secara offline.

---

## 📈 Sistem Skoring

Untuk setiap nomor:

* Most → +1
* Least → -1

Total skor dihitung untuk masing-masing tipe (D, I, S, C).
Tipe dengan skor tertinggi menjadi tipe dominan.

---

## 🎯 Kegunaan

Aplikasi ini cocok digunakan untuk:

* Rekrutmen dan seleksi karyawan
* Pengembangan SDM
* Assessment training
* Konseling karir
* Self development

---

## 🔮 Pengembangan Selanjutnya (Opsional)

* Penyimpanan hasil ke database
* Sistem login peserta
* Randomisasi soal
* Timer otomatis
* Dashboard admin
* Multi bahasa

---

## 👨‍💻 Author

Project Tes Kepribadian DISC berbasis web.

---

Jika membutuhkan versi profesional dengan database dan dashboard admin, sistem ini dapat dikembangkan lebih lanjut sesuai kebutuhan organisasi.
