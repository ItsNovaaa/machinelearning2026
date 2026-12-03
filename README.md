# Machine Learning 2026

Kumpulan praktikum dan tugas pembelajaran mesin dalam format Jupyter Notebook. Materi disusun per pertemuan pada folder `JS01` sampai `JS11` yang tersedia di repository ini.

## Struktur Materi

| Folder | Topik utama | Dataset atau sumber data |
|---|---|---|
| **JS01** | Pengantar AI: penggunaan library, etika, hukum, dan dampak lingkungan AI | Tidak menggunakan dataset eksternal |
| **JS02** | Eksplorasi dan pemahaman data, visualisasi, serta preprocessing data tabular | Titanic pada `JS02/data/` dan gambar `Lenna_(test_image).png` |
| **JS03** | Preprocessing data: pembersihan data, encoding, standardisasi, pembagian data, dan validasi | Titanic, `wbc.csv`, serta contoh pengolahan citra |
| **JS04** | Unsupervised learning dan clustering | `Iris.csv`, `Mall_Customers.csv`, dan data sintetis |
| **JS05** | Density-based clustering | Data sintetis dan dataset Iris dari `scikit-learn` |
| **JS06** | Approximate Nearest Neighbor (ANN) dan pencarian kemiripan | Data sintetis dan simulasi dataset Spotify |
| **JS07** | Regresi linear dan Support Vector Regression (SVR) | `dataset.csv`, `Posisi_gaji.csv`, `insurance.csv` |
| **JS09** | Klasifikasi dengan KNN/Naive Bayes dan klasifikasi teks | `iris.csv`, `voice.csv`, `spam.csv` |
| **JS11** | Support Vector Machine (SVM), klasifikasi suara, dan klasifikasi citra | `voice.csv` serta dataset citra lokal |

> Folder **JS08** dan **JS10** belum tersedia pada repository ini.

## Ringkasan per Folder

### JS01 — Pengantar AI dan Etika

Notebook membahas fungsi berbagai library Python serta aspek etika dan hukum dalam pengembangan AI. Materi juga menyoroti konsumsi energi, dampak lingkungan, dan langkah mitigasi sistem AI.

### JS02 — Eksplorasi Data dan Citra

Notebook menggunakan dataset Titanic untuk:

- melihat struktur dan kualitas data;
- menganalisis distribusi fitur numerik dan kategorikal;
- memvisualisasikan korelasi serta hubungan antarfitur;
- menangani nilai hilang dan melakukan preprocessing.

Tersedia pula materi pengolahan gambar menggunakan `Lenna_(test_image).png`.

### JS03 — Preprocessing dan Validasi Data

Materi meliputi pembersihan data, encoding fitur kategorikal, standardisasi fitur numerik, serta perbandingan metode pembagian data:

- random split;
- stratified split;
- cross-validation.

`Tugas1.ipynb` menerapkan alur preprocessing dan klasifikasi pada dataset kanker payudara `wbc.csv`. Beberapa notebook juga melanjutkan preprocessing dataset Titanic dan pengenalan fitur citra.

### JS04 — K-Means, DBSCAN, dan Clustering

Notebook membahas clustering menggunakan:

- K-Means pada Iris dan data sintetis;
- perbandingan bentuk cluster menggunakan data `make_blobs` dan `make_moons`;
- Spectral Clustering;
- DBSCAN, termasuk pengaruh parameter `eps` dan `min_samples`.

`tugas.ipynb` menerapkan K-Means pada `Mall_Customers.csv`, memilih jumlah cluster, dan mengevaluasi hasil menggunakan silhouette score. Tugas tersebut juga membahas DBSCAN.

### JS05 — Density-Based Clustering Lanjutan

Praktikum membandingkan DBSCAN dan HDBSCAN pada data sintetis, termasuk pengaruh skala dan parameter kepadatan. Tugas menerapkan HDBSCAN pada dataset Iris, melakukan reduksi dimensi dengan PCA, menampilkan noise/cluster, serta menghitung metrik evaluasi seperti silhouette score dan Davies–Bouldin index.

### JS06 — Approximate Nearest Neighbor

Materi membandingkan pencarian tetangga terdekat secara exact dengan metode ANN menggunakan:

- Annoy;
- FAISS;
- HNSW (`hnswlib`).

Eksperimen mengukur waktu query, recall, metrik jarak, dimensi data, dan jumlah data. Notebook juga memuat simulasi dataset Spotify serta perbandingan performa pada lingkungan komputer dan perangkat mobile.

### JS07 — Regresi

Notebook membahas eksplorasi data dan pemodelan regresi:

- analisis dataset tabular pada `dataset.csv`;
- Support Vector Regression pada `Posisi_gaji.csv` untuk memprediksi gaji berdasarkan tingkat posisi;
- Linear Regression pada `insurance.csv` untuk memprediksi biaya asuransi.

Tahapan yang digunakan mencakup preprocessing, pembagian data, standardisasi, pelatihan model, visualisasi, prediksi, dan evaluasi.

### JS09 — Klasifikasi dan Text Mining

Materi klasifikasi mencakup:

- KNN pada dataset Iris, termasuk pemilihan nilai `k`;
- Gaussian Naive Bayes;
- klasifikasi gender berdasarkan fitur akustik pada `voice.csv`;
- klasifikasi SMS spam pada `spam.csv`.

Pada pengolahan teks digunakan Bag-of-Words/`CountVectorizer`, TF-IDF, stopwords, Multinomial Naive Bayes, evaluasi confusion matrix, precision, recall, dan akurasi.

### JS11 — SVM, Suara, dan Citra

Praktikum mengenalkan SVM dengan kernel linear dan RBF, margin, decision boundary, serta penerapan SVM pada data sintetis. `praktikum4.ipynb` menerapkan PCA dan SVM RBF untuk pengenalan wajah menggunakan dataset LFW.

Tugas yang tersedia:

1. **Klasifikasi gender berdasarkan suara** menggunakan `voice.csv`, beberapa kernel SVM, standardisasi, dan perbandingan rasio train-test.
2. **Klasifikasi citra siang/malam** menggunakan fitur histogram/brightness dan SVM RBF.

Dataset citra tugas kedua berada di:

```text
JS11/images/images/training
JS11/images/images/test
```

Notebook JS11 yang berkaitan dengan citra menggunakan path lokal `images/images` saat dijalankan dari folder `JS11`.

## Menjalankan Notebook

1. Buka repository sebagai project di Jupyter Notebook, JupyterLab, atau VS Code.
2. Jalankan notebook dari folder yang sesuai agar path dataset relatif dapat ditemukan.
3. Install library yang diperlukan sesuai notebook, misalnya:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy opencv-python hdbscan annoy faiss-cpu hnswlib
```

4. Jalankan cell secara berurutan dari atas ke bawah.

Sebagian notebook berisi output eksperimen sebelumnya. Untuk memperoleh hasil terbaru, jalankan ulang seluruh cell setelah environment dan dataset tersedia.

## Dataset Lokal

Seluruh dataset yang tersedia di repository digunakan melalui path lokal, antara lain:

```text
JS02/data/
JS03/wbc.csv
JS04/Iris.csv
JS04/Mall_Customers.csv
JS07/dataset.csv
JS07/Posisi_gaji.csv
JS07/insurance.csv
JS09/iris.csv
JS09/voice.csv
JS09/spam.csv
JS11/voice.csv
JS11/images/images/
```
