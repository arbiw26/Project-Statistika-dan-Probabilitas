# Tugas Analisis Statistik: Deskriptif, Korelasi, dan Regresi

## 1. Informasi Penyusun

- **Nama:** `[I Made Arbi Wiratama]`
- **NIM:** `[2515202063]`
- **Program Studi:** `[Ilmu Komputer]`
- **Mata Kuliah:** Statistika dan Probabilitas

---

## 2. Deskripsi Proyek

Dataset yang digunakan dalam proyek ini adalah data startup yang berisi informasi 
mengenai nilai pelanggan dan pendapatan tahunan perusahaan. Variabel utama yang 
dianalisis dalam dataset ini adalah Nilai_Pelanggan_Juta_IDR sebagai variabel 
independen dan Pendapatan_Tahunan_Miliar_IDR sebagai variabel dependen.

Tujuan dari analisis ini adalah untuk memahami karakteristik data melalui 
statistik deskriptif, menguji asumsi normalitas data, menganalisis hubungan
antara nilai pelanggan dan pendapatan tahunan menggunakan analisis korelasi, 
serta membangun model regresi linear sederhana untuk memprediksi pendapatan 
tahunan berdasarkan nilai pelanggan.

---

## 3. Struktur Proyek

Proyek ini diorganisir ke dalam beberapa folder:
- `/data`: Berisi dataset mentah yang digunakan untuk analisis.
- `/scripts`: Berisi semua skrip R yang digunakan dalam analisis, diurutkan berdasarkan alur kerja.
- `/results`: Berisi output dari analisis, seperti plot, gambar, atau tabel ringkasan.

---

## 4. Cara Menjalankan Analisis

Untuk mereproduksi hasil analisis ini, ikuti langkah-langkah berikut:
1. Pastikan Anda memiliki R dan RStudio terinstal.
2. Buka proyek R ini di RStudio.
3. Instal paket yang diperlukan dengan menjalankan perintah berikut di konsol R:
   ```R
   # install.packages(c("tidyverse", "corrplot", "knitr"))
   ```
4. Jalankan skrip di dalam folder `/scripts` secara berurutan, mulai dari `01_data_preparation.R` hingga `05_analisis_regresi.R`.

---

## 5. Hasil dan Interpretasi

Di bagian ini, mahasiswa diharapkan untuk menyajikan dan menginterpretasikan hasil dari setiap tahap analisis.

### 5.1. Statistik Deskriptif
- **Ukuran Pemusatan (Mean, Median, Modus):**
  - Berdasarkan hasil analisis statistik deskriptif, diperoleh nilai mean sebesar 32,
    median sebesar 31,47, dan modus sebesar 1,87.
    
  - *Interpretasi:* Nilai mean dan median pada variabel Pendapatan_Tahunan_Miliar_IDR
                    yang hampir sama menunjukkan bahwa data pendapatan secara umum
                    tersebar cukup seimbang di sekitar nilai tengah dan tidak
                    terlalu berat ke salah satu sisi.
                    
- **Ukuran Sebaran (Standar Deviasi, Range, Kuartil):**
  - Nilai standar deviasi dari data pendapatan adalah 19,75, dengan range data 
    dari 1 hingga 66,89. Kuartil pertama (Q1) sebesar 14,37, median (Q2) 
    sebesar 31,47, dan kuartil ketiga (Q3) sebesar 49,12.
    
  - *Interpretasi:* Nilai standar deviasi yang cukup besar serta rentang data 
                    yang lebar menunjukkan bahwa variabel Pendapatan_Tahunan_Miliar_IDR
                    memiliki variasi yang cukup tinggi. Hal ini berarti terdapat
                    perbedaan tingkat pendapatan yang cukup signifikan antar startup
                    dalam dataset.

- **Visualisasi (Histogram/Boxplot):**
  - ![Histogram Pendapatan](results/histogram_Pendapatan_Tahunan_Miliar_IDR.png)  
    ![Boxplot Pendapatan](results/boxplot_Pendapatan_Tahunan_Miliar_IDR.png)
    
  - *Interpretasi:* Histogram menunjukkan bahwa data pendapatan tersebar di berbagai
                    rentang nilai dan tidak membentuk pola distribusi normal. Boxplot
                    juga memperlihatkan bahwa data memiliki rentang yang cukup 
                    lebar dengan median berada di sekitar tengah, yang menunjukkan
                    variasi data yang cukup tinggi dan tidak terlalu condong ke 
                    salah satu sisi.

### 5.2. Uji Normalitas
- **Hasil Uji Shapiro-Wilk:**
  - Hasil uji Shapiro-Wilk terhadap variabel Pendapatan_Tahunan_Miliar_IDR
    menghasilkan nilai p-value sebesar 1,985e-14.
    
  - *Interpretasi:* Karena nilai p-value lebih kecil dari 0,05, maka dapat disimpulkan
                    bahwa variabel Pendapatan_Tahunan_Miliar_IDR tidak terdistribusi normal
                    secara statistik.
                    
- **Plot Q-Q:**
  - ![Q-Q Plot Normalitas](results/qqplot_Pendapatan_Tahunan_Miliar_IDR.png)
  - *Interpretasi:* Pada Q-Q plot, titik-titik data dari variabel Pendapatan_Tahunan_Miliar_IDR
                    tidak mengikuti garis lurus, terutama pada bagian awal dan akhir. 
                    Hal ini memperkuat hasil uji Shapiro-Wilk bahwa data pendapatan 
                    tidak mengikuti distribusi normal.

### 5.3. Analisis Korelasi
- **Nilai Koefisien Korelasi:**
  - Hasil uji korelasi Pearson antara variabel Nilai_Pelanggan_Juta_IDR dan 
    Pendapatan_Tahunan_Miliar_IDR menghasilkan nilai koefisien korelasi (r) 
    sebesar 0,997 dengan p-value < 2,2e-16.
    
  - *Interpretasi:* Nilai koefisien korelasi yang sangat mendekati 1 menunjukkan 
                    adanya hubungan positif kuat antara variabel Nilai_Pelanggan_Juta_IDR
                    dan Pendapatan_Tahunan_Miliar_IDR. Artinya, semakin tinggi nilai pelanggan,
                    maka pendapatan tahunan startup cenderung semakin tinggi.
                    
- **Visualisasi (Scatter Plot):**
  - ![Scatter Plot](results/scatterplot_Nilai_Pelanggan_Juta_IDR_vs_Pendapatan_Tahunan_Miliar_IDR.png)
  - *Interpretasi:* Scatter plot menunjukkan pola hubungan yang jelas dan meningkat
                    antara variabel Nilai_Pelanggan_Juta_IDR dan Pendapatan_Tahunan_Miliar_IDR.
                    Pola ini mendukung hasil uji korelasi yang menunjukkan hubungan positif
                    yang sangat kuat antara kedua variabel.

### 5.4. Analisis Regresi
- **Model Regresi:**
  - Model regresi linear yang diperoleh adalah sebagai berikut:
    Pendapatan_Tahunan_Miliar_IDR = -0,98 + 0,33 × Nilai_Pelanggan_Juta_IDR
    
  - *Interpretasi:* Nilai intercept (-0,98) menunjukkan nilai Pendapatan_Tahunan_Miliar_IDR
                    yang diprediksi ketika Nilai_Pelanggan_Juta_IDR bernilai nol.
                    Sementara itu, nilai slope sebesar 0,33 menunjukkan bahwa
                    setiap kenaikan satu satuan pada variabel Nilai_Pelanggan_Juta_IDR
                    diperkirakan akan meningkatkan Pendapatan_Tahunan_Miliar_IDR
                    sebesar 0,33 satuan.
                    
- **Evaluasi Model (R-squared):**
  - Nilai Adjusted R-squared dari model regresi adalah sebesar 0,994 atau 99,4%.
  
  - *Interpretasi:* Nilai tersebut menunjukkan bahwa sebesar 99,4% variasi pada 
                    variabel Pendapatan_Tahunan_Miliar_IDR dapat dijelaskan oleh
                    variabel Nilai_Pelanggan_Juta_IDR melalui model regresi 
                    linear ini.
                    
- **Visualisasi (Garis Regresi pada Scatter Plot):**
  - ![Garis Regresi](results/plot_regresi_Nilai_Pelanggan_Juta_IDR_vs_Pendapatan_Tahunan_Miliar_IDR.png)

  - *Interpretasi:* Garis regresi mengikuti sebaran data antara variabel Nilai_Pelanggan_Juta_IDR
                    dan Pendapatan_Tahunan_Miliar_IDR dengan sangat baik, yang menunjukkan
                    bahwa model regresi linear mampu merepresentasikan hubungan
                    kedua variabel secara akurat.

---

## 6. Kesimpulan

Berdasarkan hasil analisis yang telah dilakukan, variabel Pendapatan_Tahunan_Miliar_IDR
memiliki nilai mean dan median yang relatif seimbang, yang menunjukkan bahwa data pendapatan
tidak terlalu condong ke satu sisi, namun memiliki variasi yang cukup tinggi antar
startup yang terlihat dari nilai standar deviasi dan rentang data yang lebar.

Hasil uji normalitas Shapiro-Wilk serta Q-Q plot menunjukkan bahwa data pendapatan
tidak terdistribusi normal secara statistik. 

Selanjutnya, analisis korelasi Pearson menunjukkan adanya hubungan positif yang
sangat kuat antara variabel Nilai_Pelanggan_Juta_IDR dan Pendapatan_Tahunan_Miliar_IDR,
yang berarti peningkatan nilai pelanggan diikuti oleh peningkatan pendapatan tahunan.

Hasil analisis regresi linear juga menunjukkan bahwa Nilai_Pelanggan_Juta_IDR memiliki
pengaruh yang sangat besar terhadap Pendapatan_Tahunan_Miliar_IDR, di mana model regresi
mampu menjelaskan sebesar 99,4% variasi pendapatan tahunan, sehingga model yang dibangun
dapat dikatakan sangat baik dalam merepresentasikan hubungan antara kedua variabel.
