# 📊 Capstone Project: Analisis Penduduk Maluku 2022

## 📌 Project Overview
Proyek ini bertujuan untuk menganalisis **data penduduk Provinsi Maluku tahun 2022** dengan menggunakan pendekatan **data classification** dan **summarization**.  
Data yang digunakan mencakup jumlah penduduk laki-laki, perempuan, dan total di setiap kabupaten/kota di Maluku.  

### Tujuan:
- Mengklasifikasikan kabupaten/kota berdasarkan jumlah penduduk.
- Meringkas pola distribusi penduduk menggunakan AI.
- Memberikan insight sederhana terkait implikasi ekonomi pembangunan.

---

## 📂 Dataset
- **Sumber:** Badan Pusat Statistik (BPS)  
- **File:** `PDRB_2022.xlsx`  
- **Isi:** Nama kabupaten/kota, jumlah penduduk laki-laki, perempuan, dan total.  

Contoh data:

| Kabupaten/Kota        | Laki-laki | Perempuan | Total   |
|-----------------------|-----------|-----------|---------|
| Maluku Tengah         | 216086    | 210964    | 427050  |
| Kepulauan Aru         | 53608     | 50252     | 103860  |

---

## ⚙️ Analysis Process
1. **Preprocessing Data**  
   - Membersihkan baris kosong.  
   - Menyamakan tipe data (`int` untuk penduduk, `str` untuk nama daerah).  

2. **Classification**  
   - Mengelompokkan kabupaten/kota berdasarkan jumlah penduduk:  
     - **Besar** (> 200.000 jiwa)  
     - **Sedang** (100.000 – 200.000 jiwa)  
     - **Kecil** (< 100.000 jiwa)  

3. **Summarization**  
   - Menggunakan model AI (HuggingFace `facebook/bart-large-cnn`) untuk meringkas insight dari data.  

4. **Visualization**  
   - Membuat grafik batang jumlah penduduk per kabupaten/kota.  

---

## 📊 Insight & Findings
- **Kabupaten dengan penduduk terbesar:** Maluku Tengah (427 ribu jiwa).  
- **Kabupaten dengan penduduk terkecil:** Kepulauan Aru (103 ribu jiwa).  
- Rasio gender relatif seimbang di seluruh kabupaten/kota.  
- Sebaran penduduk tidak merata → daerah tertentu menjadi pusat konsentrasi ekonomi.  

---

## ✅ Conclusion & Recommendations
1. Daerah berpenduduk besar seperti **Maluku Tengah** perlu prioritas pembangunan infrastruktur, pendidikan, dan lapangan kerja.  
2. Daerah berpenduduk kecil seperti **Kepulauan Aru** sebaiknya fokus pada pemerataan pelayanan dasar.  
3. Data demografi dapat digunakan sebagai dasar kebijakan pembangunan ekonomi regional di Maluku.  

---

## 🤖 AI Support Explanation
- **Transformers (HuggingFace)** digunakan untuk summarization.  
- **Pandas & Matplotlib** digunakan untuk analisis dan visualisasi data.  
- AI membantu menyederhanakan pola data menjadi insight yang mudah dipahami.  

---

## 📌 How to Run
1. Buka [Google Colab](https://colab.research.google.com/).  
2. Upload file `PDRB_2022.xlsx`.  
3. Jalankan kode Python dalam notebook:  
   - Preprocessing data  
   - Analisis klasifikasi  
   - Summarization dengan AI  
   - Visualisasi data  

---

## 👨‍🎓 Author
Capstone Project — Ekonomi Pembangunan  
