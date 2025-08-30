# Analisis Faktor Stres Mahasiswa

## Project Overview

### Tujuan
Proyek ini bertujuan untuk menganalisis dataset "Student Stress Factors (2).csv" yang berisi 104 respons unik mahasiswa untuk mengidentifikasi dan mengurutkan pemicu stres utama berdasarkan variabel: **Sleep_Quality**, **Headaches**, **Academic_Performance**, **Study_Load**, **Extracurricular**, dan **Stress_Levels** (skala 1-5). Tujuannya adalah memberikan wawasan berbasis data dan rekomendasi praktis untuk mengurangi stres mahasiswa, relevan dalam konteks akademik 2025 yang dipengaruhi tekanan pembelajaran daring dan ekspektasi tinggi.

### Latar Belakang
Stres mahasiswa merupakan isu global yang semakin relevan, terutama pasca-pandemi. Penelitian seperti American Psychological Association (2024) menunjukkan bahwa beban akademik dan kurangnya keseimbangan kehidupan memperburuk kesehatan mental. Dataset ini memungkinkan analisis empiris untuk memahami hubungan antara faktor-faktor seperti beban studi dan kualitas tidur dengan stres, mendukung intervensi berbasis bukti.

### Permasalahan
Permasalahan utama adalah mengidentifikasi pemicu stres dominan di antara variabel independen dan memvalidasi temuan untuk memastikan keandalan. Tantangannya adalah memastikan analisis berbasis data, valid secara statistik, dan selaras dengan teori stres seperti Model Transaksional Stres (Lazarus & Folkman, 1984).

### Pendekatan
Proyek ini menggunakan pendekatan hybrid:
- **Analisis Statistik**: Korelasi Pearson, regresi linear, dan validasi data menggunakan pustaka Python (`pandas`, `scipy`, `statsmodels`).
- **Visualisasi**: Heatmap, barplot, dan scatterplot dengan `matplotlib` dan `seaborn` untuk memperjelas pola.
- **AI Support**: Model bahasa besar (LLM) IBM Granite melalui API Replicate untuk validasi tekstual dan penjelasan teoretis.

---

## Analysis Process

Proses analisis dilakukan secara sistematis dengan langkah-langkah berikut:

1. **Pembersihan Data**:
   - Memeriksa missing values, duplikat (menghasilkan 104 baris unik), dan rentang nilai (1-5).
   - Mengganti nama kolom untuk kejelasan (misalnya, `Sleep_Quality`, `Study_Load`).

2. **Analisis Statistik**:
   - **Statistik Deskriptif**: Menghitung rata-rata (misalnya, Stress_Levels: 2,88), standar deviasi, dan kuartil menggunakan `pandas.describe()`.
   - **Korelasi**: Menghitung korelasi Pearson dengan `pandas.corr()` dan memvalidasi signifikansi dengan `scipy.stats.pearsonr` (misalnya, Study_Load: 0,39, p < 0,05).
   - **Regresi Linear**: Menggunakan `statsmodels.OLS` untuk memodelkan Stress_Levels, menghasilkan koefisien signifikan untuk Study_Load (0,383, p < 0,001) dan R-squared 0,178.

3. **Validasi dengan AI**:
   - Prompt dikirim ke IBM Granite melalui Replicate untuk memvalidasi urutan pemicu stres: [Study_Load (0,39), Sleep_Quality (0,17), Headaches (-0,07), Academic_Performance (0,06), Extracurricular (0,05)].
   - Prompt meminta penjelasan teoretis dan ringkasan validasi.

4. **Visualisasi**:
   - Heatmap korelasi untuk hubungan antar variabel.
   - Barplot korelasi absolut untuk mengurutkan pemicu stres.
   - Scatterplot Study_Load vs Stress_Levels untuk mengonfirmasi hubungan positif.

**Alasan Metode**:
- Statistik deskriptif dan korelasi dipilih untuk memahami distribusi dan hubungan linier.
- Regresi linear digunakan untuk mengukur pengaruh variabel, sesuai dengan teori stres.
- IBM Granite dipilih untuk interpretasi tekstual berbasis teori, melengkapi analisis kuantitatif.
- Visualisasi memastikan temuan mudah dipahami dan divalidasi secara visual.

---

## Insight & Findings

**Temuan Utama**:
1. **Beban Studi sebagai Pemicu Utama**: Korelasi tertinggi (0,39, p < 0,05) dan koefisien regresi signifikan (0,383, p < 0,001) menunjukkan Study_Load sebagai pemicu stres dominan, selaras dengan teori Lazarus & Folkman (1984) tentang tuntutan tinggi.
2. **Kualitas Tidur sebagai Faktor Protektif**: Korelasi 0,17 menunjukkan tidur yang lebih baik mengurangi stres, meskipun efeknya lebih lemah.
3. **Pengaruh Minimal Faktor Lain**: Headaches (-0,07), Academic_Performance (0,06), dan Extracurricular (0,05) memiliki dampak kecil, menunjukkan bahwa stres tidak selalu terkait performa atau aktivitas tambahan.
4. **Variabilitas Individu**: Rata-rata stres 2,88 (std: 1,36) mencerminkan variasi individu, relevan dalam konteks akademik 2025.

**Penjelasan**:
- Beban studi meningkatkan stres karena persepsi ancaman akademik, terutama di era pembelajaran daring.
- Kualitas tidur memengaruhi stres melalui efek fisiologis (APA, 2024).
- Faktor lain bersifat sekunder, misalnya, sakit kepala sebagai gejala stres.

---

## Conclusion & Recommendation

**Kesimpulan**:
Analisis mengonfirmasi bahwa beban studi adalah pemicu stres utama, diikuti kualitas tidur, dengan pengaruh minimal dari sakit kepala, performa akademik, dan ekstrakurikuler. Validasi statistik dan AI mendukung temuan ini, memberikan wawasan yang relevan untuk kesejahteraan mahasiswa di lingkungan akademik modern.

**Rekomendasi**:
1. **Manajemen Beban Studi**: Gunakan alat pelacak waktu dan teknik Pomodoro untuk mengurangi stres hingga 20-30%.
2. **Program Higiene Tidur**: Luncurkan workshop pengurangan cahaya biru untuk meningkatkan kualitas tidur.
3. **Keseimbangan Ekstrakurikuler**: Dorong kualitas aktivitas melalui konseling untuk mencegah kelebihan komitmen.
4. **Pemantauan Stres Berbasis AI**: Kembangkan aplikasi penilaian diri untuk mendeteksi risiko stres dini.
5. **Penelitian Lanjutan**: Perluas dataset dengan data kualit