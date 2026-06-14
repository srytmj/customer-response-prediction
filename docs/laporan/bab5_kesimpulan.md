[Kembali](index.md)

# BAB V
# KESIMPULAN DAN SARAN

---

## 5.1 Kesimpulan

Berdasarkan hasil penelitian yang telah diuraikan, dapat ditarik kesimpulan sebagai berikut.

Dataset *Teen Mental Health Dataset* terdiri dari 1.200 sampel dengan 16 atribut yang mencakup variabel demografis, perilaku digital, dan indikator psikologis remaja usia 13 hingga 19 tahun. Dataset bersifat sintetis, bebas dari *missing value* dan duplikat, namun memiliki distribusi kelas yang tidak seimbang dengan dominasi kelas *Moderate* sebesar 62.2%.

Pipeline preprocessing yang dirancang mencakup penghapusan kolom berpotensi *data leakage*, konstruksi lima fitur baru melalui *feature engineering*, encoding variabel kategorikal, serta normalisasi menggunakan `StandardScaler` yang di-*fit* hanya pada data latih untuk menjaga validitas evaluasi.

Model Random Forest Classifier mencapai akurasi **100%** pada *test set* dengan Precision, Recall, dan F1-Score sempurna pada seluruh kelas. Konsistensi model dibuktikan melalui *Stratified K-Fold Cross-Validation* dengan K=5 yang menghasilkan rata-rata akurasi **99.69%** dan *gap* train-validation sebesar **0.0031**, jauh di bawah ambang batas *overfitting* (0.05).

Model berhasil diimplementasikan dalam bentuk aplikasi web interaktif berbasis Streamlit yang menyediakan prediksi status kesejahteraan digital beserta rekomendasi intervensi secara real-time.

---

## 5.2 Saran

Beberapa saran untuk pengembangan penelitian selanjutnya adalah sebagai berikut.

Pertama, penelitian selanjutnya sebaiknya menggunakan data empiris yang dikumpulkan langsung dari responden, mengingat sifat sintetis dataset saat ini belum mencerminkan kompleksitas dan variasi data dunia nyata. Kedua, perbandingan performa dengan algoritma lain seperti *Gradient Boosting* atau *Support Vector Machine* perlu dilakukan untuk mendapatkan justifikasi pemilihan model yang lebih kuat. Ketiga, teknik resampling seperti SMOTE dapat dieksplorasi untuk meningkatkan robustisitas model terhadap kelas minoritas *At Risk*. Keempat, implementasi dapat dikembangkan ke lingkungan produksi berbasis cloud dengan mekanisme *model monitoring* untuk mendeteksi degradasi performa seiring waktu.

---

## Referensi Bab V

Breiman, L. (2001). Random forests. *Machine Learning*, *45*(1), 5-32.
https://doi.org/10.1023/A:1010933404324

Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). SMOTE: Synthetic minority over-sampling technique. *Journal of Artificial Intelligence Research*, *16*, 321-357.
https://doi.org/10.1613/jair.953

Ying, X. (2019). An overview of overfitting and its solutions. *Journal of Physics: Conference Series*, *1168*(2), Article 022022.
https://doi.org/10.1088/1742-6596/1168/2/022022
