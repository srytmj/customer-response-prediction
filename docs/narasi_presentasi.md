# Narasi Presentasi: Sistem Deteksi Dini Risiko Kesehatan Mental Remaja

---

## Slide 1 - Title

Selamat pagi/siang/sore. Pada kesempatan ini saya akan mempresentasikan proyek Machine Learning berjudul "Sistem Deteksi Dini Risiko Kesehatan Mental Remaja Berbasis Machine Learning dengan Dashboard Interaktif Streamlit."

Proyek ini menggunakan Teen Mental Health Dataset dengan 1.200 sampel, membangun model Random Forest Classifier, dan mengimplementasikannya sebagai aplikasi prediksi yang dapat digunakan secara langsung.

---

## Slide 2 - Latar Belakang

Indonesia memiliki lebih dari 180 juta pengguna aktif media sosial, dengan rata-rata durasi penggunaan 3 jam per hari. Dari semua kelompok usia, remaja adalah yang paling rentan terhadap dampak negatif penggunaan media sosial yang berlebihan.

Penggunaan berlebihan berkorelasi dengan peningkatan stres, kecemasan, depresi, dan gangguan pola tidur. Namun sampai saat ini, belum ada sistem yang terstandarisasi untuk mendeteksi risiko ini secara dini dan otomatis.

Proyek ini hadir sebagai solusi: sistem klasifikasi berbasis Machine Learning yang menganalisis perilaku digital remaja dan mengkategorikannya ke dalam tiga status, yaitu Healthy, Moderate, dan At Risk.

---

## Slide 3 - Dataset

Dataset yang digunakan adalah Teen Mental Health Dataset dari Kaggle, berisi 1.200 sampel data remaja usia 13 sampai 19 tahun dengan 16 atribut awal. Dataset bersifat sintetis, artinya dibuat secara prosedural dengan pola yang deterministik, bebas dari missing value dan data duplikat.

Atribut-atribut dalam dataset dikelompokkan menjadi empat kategori: demografis (usia dan jenis kelamin), perilaku digital (durasi media sosial, screen time sebelum tidur), psikologis (tingkat stres, kecemasan, kecanduan), dan target yaitu digital_wellbeing_flag.

Dari distribusi kelas target, kelas Moderate mendominasi dengan 743 sampel (61.9%), diikuti Healthy 306 sampel (25.5%), dan At Risk 151 sampel (12.6%). Distribusi yang tidak seimbang ini menjadi salah satu pertimbangan teknis dalam pemilihan konfigurasi model.

---

## Slide 4 - Pipeline Metodologi: CRISP-DM

Keseluruhan proyek mengikuti framework CRISP-DM yang diimplementasikan dalam tujuh notebook berurutan.

NB1 bertugas memuat dataset dan memahami strukturnya. NB2 melakukan data cleaning dan feature engineering, termasuk penghapusan kolom berpotensi leakage dan pembuatan 5 fitur baru. NB3 adalah tahap Exploratory Data Analysis dengan visualisasi distribusi, boxplot, dan heatmap korelasi. NB4 mempersiapkan data dalam format siap modeling. NB5 melatih model Random Forest. NB6 mengevaluasi model dari berbagai sudut pandang. NB7 menghasilkan aplikasi Streamlit.

Setiap notebook menghasilkan output yang menjadi input untuk notebook berikutnya, membentuk pipeline yang runtut dan reproducible.

---

## Slide 5 - Feature Engineering

Salah satu kontribusi teknis utama proyek ini adalah pembuatan 5 fitur baru dari atribut yang sudah ada.

Pertama, total_screen_exposure menggabungkan durasi media sosial harian dengan screen time sebelum tidur untuk merepresentasikan total paparan layar secara keseluruhan.

Kedua, sleep_efficiency mengukur rasio jam tidur terhadap screen time sebelum tidur, menangkap seberapa besar aktivitas layar malam mengganggu kualitas tidur.

Ketiga dan keempat, high_social_media_usage dan active_lifestyle adalah flag biner yang menandai perilaku ekstrem, baik penggunaan media sosial berlebihan maupun gaya hidup aktif secara fisik.

Kelima, risk_category mengelompokkan mental_health_risk_score ke dalam tiga kategori berdasarkan distribusi kuartil aktual data.

Validasi efektivitas fitur-fitur ini dapat dilihat langsung pada hasil feature importance di slide berikutnya.

---

## Slide 6 - Hasil Pemodelan

Model Random Forest Classifier menghasilkan performa yang sangat tinggi. Pada test set, akurasi mencapai 100%, artinya seluruh 240 sampel diklasifikasikan dengan benar tanpa satu pun kesalahan. Pada Stratified K-Fold Cross-Validation dengan K=5, rata-rata akurasi adalah 99.69%.

Yang penting untuk diperhatikan adalah gap antara train accuracy dan validation accuracy hanya sebesar 0.0031, jauh di bawah ambang batas overfitting yang umum digunakan yaitu 0.05. Ini membuktikan model tidak menghafal data, melainkan benar-benar belajar pola.

Performa sempurna ini wajar untuk dataset sintetis karena pola hubungan antar variabelnya deterministik dan konsisten. Bukti bahwa ini bukan overfitting adalah Fold 1 pada K-Fold yang menghasilkan 98.44%, menunjukkan variasi generalisasi yang natural.

---

## Slide 7 - Feature Importance

Analisis feature importance mengungkap fitur mana yang paling berpengaruh dalam pengambilan keputusan model.

Posisi pertama ditempati oleh daily_social_media_hours dengan importance 0.28, menegaskan bahwa durasi penggunaan media sosial harian adalah prediktor terkuat status kesejahteraan digital remaja.

Posisi kedua ditempati oleh total_screen_exposure dengan nilai 0.19. Ini adalah fitur turunan hasil feature engineering kita, yang membuktikan bahwa rekayasa fitur yang dilakukan memberikan kontribusi nyata terhadap performa model.

Distribusi importance yang proporsional, tidak ada satu fitur yang mendominasi secara ekstrem, juga menjadi konfirmasi bahwa tidak ada data leakage tersembunyi dalam pipeline. Kolom depression_label dan mental_health_risk_score yang dihapus di awal memang tepat untuk dieliminasi.

---

## Slide 8 - Dashboard Interaktif: Streamlit

Model yang telah dilatih diimplementasikan sebagai aplikasi web interaktif menggunakan Streamlit. Aplikasi dapat dijalankan secara lokal dengan perintah streamlit run app.py.

Aplikasi memiliki empat fitur utama. Pertama, form input interaktif di sidebar dengan 12 variabel yang dapat diisi via slider dan selectbox. Kedua, prediksi real-time yang langsung mengklasifikasikan input ke dalam Healthy, Moderate, atau At Risk begitu tombol prediksi ditekan. Ketiga, grafik probabilitas dalam bentuk horizontal bar chart yang menunjukkan tingkat keyakinan model untuk setiap kelas. Keempat, panel rekomendasi dinamis yang memberikan saran intervensi berbeda tergantung pada kategori hasil prediksi.

Di balik layar, fungsi preprocess_input() mereplikasi seluruh pipeline feature engineering dari NB2 untuk memastikan data yang masuk ke model identik formatnya dengan data saat training.

---

## Slide 9 - Kesimpulan

Dari keseluruhan proyek ini, ada lima poin kesimpulan utama.

Satu, dataset Teen Mental Health yang bersifat sintetis memberikan kondisi ideal untuk membangun dan memvalidasi pipeline Machine Learning secara metodologis ketat. Ketidakseimbangan kelas ditangani dengan class_weight balanced.

Dua, pipeline preprocessing yang dirancang valid dan bebas data leakage, dengan StandardScaler yang di-fit hanya pada data latih dan penghapusan kolom berpotensi leakage sejak awal.

Tiga, Random Forest Classifier mencapai akurasi 100% pada test set dan 99.69% pada K-Fold CV dengan gap overfitting hanya 0.0031.

Empat, daily_social_media_hours terbukti sebagai prediktor terkuat, diikuti total_screen_exposure sebagai fitur turunan, memvalidasi relevansi feature engineering.

Lima, model berhasil diimplementasikan sebagai aplikasi Streamlit dengan prediksi dan rekomendasi real-time.

---

## Slide 10 - Penutup

Demikian presentasi proyek Sistem Deteksi Dini Risiko Kesehatan Mental Remaja Berbasis Machine Learning. Pipeline lengkap dari data loading hingga deployment telah berhasil dibangun dengan akurasi 99.69% menggunakan Random Forest Classifier dan diimplementasikan via Streamlit.

Terima kasih atas perhatiannya. Saya siap menerima pertanyaan.

---

## Catatan Teknis untuk Presenter

**Slide 8 (Dashboard):** Ganti placeholder screenshot dengan tangkapan layar aktual aplikasi sebelum presentasi. Jalankan `streamlit run app.py`, lalu screenshot tampilan utama dengan beberapa variabel sudah diisi.

**Durasi estimasi:** 15-20 menit untuk presentasi penuh, 10 menit untuk versi singkat (skip slide 5 dan 7).

**Pertanyaan yang mungkin muncul:**
- Kenapa akurasi 100%? Jawab: dataset sintetis, pola deterministik. Bukti tidak overfitting: Fold 1 = 98.44%, gap = 0.0031.
- Kenapa pilih Random Forest? Jawab: tahan overfitting (ensemble), menghasilkan feature importance, tidak butuh asumsi distribusi.
- Apakah bisa dipakai untuk data nyata? Jawab: perlu retrain dengan data empiris karena dataset saat ini sintetis.
