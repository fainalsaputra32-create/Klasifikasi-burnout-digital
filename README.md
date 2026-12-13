# Klasifikasi-burnout-digital

Klasifikasi Tingkat Burnout Digital dan Rekomendasi Digital Detox Mahasiswa UHO
Repositori ini berisi kode sumber, dataset, dan artefak pendukung untuk Proyek Akhir (UAS) mata kuliah Kecerdasan Buatan.

Informasi Penulis
Nama: Fainal

NIM: E1E125008

Program Studi: Teknik Informatika

Fakultas: Fakultas Teknik, Universitas Halu Oleo 

📝 Deskripsi Proyek
Penelitian ini membangun sebuah sistem hibrida (Hybrid AI) yang menggabungkan Machine Learning dan Sistem Pakar untuk mengklasifikasikan tingkat burnout digital pada mahasiswa, sekaligus memberikan rekomendasi digital detox yang terpersonalisasi.

Sistem ini terdiri dari tiga komponen utama:

Machine Learning: Membandingkan algoritma Gradient Boosting dan k-Nearest Neighbors (k-NN) menggunakan Nested Cross-Validation untuk memprediksi tingkat burnout (Low, Moderate, High/Severe).

Sistem Pakar (AI Klasik): Menggunakan metode Forward Chaining dan Certainty Factor (CF) dengan 13 aturan (rules) untuk menelusuri fakta kebiasaan mahasiswa dan memberikan rekomendasi intervensi.

Antarmuka (UI): Diimplementasikan menggunakan framework Gradio agar dapat digunakan secara interaktif.

Struktur Direktori
Klasifikasi burnout digital.ipynb: File Google Colab yang berisi kode untuk praproses data, EDA, pelatihan model ML, dan sistem pakar.

data_bersih_burnout.csv: Dataset yang telah melalui tahap pembersihan dan encoding (siap digunakan untuk pemodelan).

Kuesioner...xlsx: Data mentah hasil kuesioner (identitas responden telah dianonimkan sesuai UU PDP No. 27 Tahun 2022).

README.md: Dokumentasi proyek.

Cara Menjalankan Kode
Buka file Klasifikasi burnout digital.ipynb menggunakan Google Colab.

Pastikan Anda mengunggah file dataset (data_bersih_burnout.csv atau file Excel asli) ke dalam runtime Colab.

Jalankan seluruh cell kode secara berurutan dari atas ke bawah.

Pada cell terakhir, sistem akan menjalankan server Gradio untuk menampilkan antarmuka aplikasi.

Hasil Evaluasi Model
Gradient Boosting: Memperoleh Macro F1-score sebesar 0.524 pada data uji.

k-NN: Memperoleh Macro F1-score sebesar 0.443 pada data uji.

Gradient Boosting dipilih sebagai model utama karena lebih baik dalam mengenali kelas High/Severe.

🔗 Tautan Pendukung
Link Demo Aplikasi (Gradio): [Masukkan link Gradio Anda di sini jika sudah di-deploy, jika belum hapus saja baris ini]

Poster Penelitian: [Masukkan link poster jika ada]
 Etika & Privasi
Seluruh data yang digunakan dalam penelitian ini telah dianonimkan dengan menghapus kolom identitas (nama/inisial) untuk menjaga privasi responden sesuai dengan Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi.

Pernyataan Penggunaan AI
Penulis menggunakan alat bantu AI (Claude dan ChatGPT) hanya untuk membantu proses debugging kode, penyuntingan bahasa, dan perbaikan format. Seluruh analisis data, hasil, dan kesimpulan merupakan hasil pemikiran penulis sendiri.
