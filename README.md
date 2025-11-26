# 🧠 Laporan Proyek Machine Learning - Muhammad Fariduddin Athar

## 📌 Project Overview

### 1. **Domain Proyek**

Emas merupakan salah satu komoditas investasi yang telah digunakan secara luas selama berabad-abad karena sifatnya yang relatif stabil dan nilainya yang cenderung meningkat dalam jangka panjang. Dalam konteks ekonomi global, harga emas sering dijadikan indikator utama dalam menilai kestabilan ekonomi dan persepsi pasar terhadap risiko [[1]](https://www.researchgate.net/profile/Iftikhar-Sami/publication/322222520_Predicting_Future_Gold_Rates_using_Machine_Learning_Approach/links/5a4c76d0458515a6bc6c905d/Predicting-Future-Gold-Rates-using-Machine-Learning-Approach.pdf). Di tengah ketidakpastian ekonomi dan geopolitik, prediksi harga emas menjadi sangat penting bagi investor, analis keuangan, dan pengambil kebijakan untuk membuat keputusan yang lebih tepat waktu dan strategis [[1]](https://www.researchgate.net/profile/Iftikhar-Sami/publication/322222520_Predicting_Future_Gold_Rates_using_Machine_Learning_Approach/links/5a4c76d0458515a6bc6c905d/Predicting-Future-Gold-Rates-using-Machine-Learning-Approach.pdf).

Namun, fluktuasi harga emas tidak selalu mudah diprediksi. Harga emas dipengaruhi oleh berbagai faktor ekonomi makro seperti inflasi, suku bunga, nilai tukar mata uang, serta sentimen pasar global  [[2]](https://link.springer.com/article/10.1007/s10479-021-04187-w). Variabilitas ini seringkali menjadi tantangan bagi investor, analis keuangan, maupun pengambil kebijakan dalam membuat keputusan strategis.

Seiring perkembangan teknologi informasi dan ketersediaan data keuangan secara real-time, pendekatan berbasis data seperti machine learning menjadi alternatif yang menjanjikan dalam memprediksi harga emas. Berbagai model seperti XGBoost, ARIMA, dan Prophet dapat digunakan untuk mengidentifikasi pola historis dan menangkap tren musiman atau anomali yang sulit dideteksi secara manual [[3]](http://192.248.104.6/bitstream/handle/345/7544/IJRC%202024%20V2-ISSUE%202%20-3.pdf?sequence=1&isAllowed=y),[[4]](https://www.atlantis-press.com/article/55911762.pdf). Dengan membangun model prediktif yang kuat, stakeholder dapat mengambil keputusan investasi yang lebih terinformasi, serta meningkatkan efektivitas dalam manajemen risiko portofolio.

### 2. **Masalah dan Penyelesaian**
Harga emas merupakan salah satu indikator penting dalam sistem keuangan global. Ketidakpastian yang tinggi dalam pergerakan harga emas dapat berdampak langsung pada keputusan investasi, stabilitas portofolio, serta strategi kebijakan moneter, terutama dalam menghadapi inflasi dan ketidakstabilan ekonomi  [[1]](https://www.researchgate.net/profile/Iftikhar-Sami/publication/322222520_Predicting_Future_Gold_Rates_using_Machine_Learning_Approach/links/5a4c76d0458515a6bc6c905d/Predicting-Future-Gold-Rates-using-Machine-Learning-Approach.pdf). Dalam jangka pendek, fluktuasi harga emas sering kali sulit diprediksi karena sifatnya yang sangat dipengaruhi oleh faktor eksternal seperti kondisi geopolitik, perubahan suku bunga, dan dinamika pasar valuta asing [[2]](https://link.springer.com/article/10.1007/s10479-021-04187-w).

Keterbatasan metode prediksi konvensional, seperti analisis teknikal dan fundamental, terletak pada ketidakmampuannya dalam mengidentifikasi pola kompleks dan hubungan non-linear antar variabel. Oleh karena itu, pendekatan berbasis machine learning dan time-series forecasting dinilai lebih unggul karena mampu menganalisis data historis secara lebih mendalam dan menyesuaikan model prediksi terhadap dinamika pasar yang terus berubah [[4]](https://www.atlantis-press.com/article/55911762.pdf).

Dengan mengembangkan model prediktif berbasis algoritma seperti XGBoost, Prophet, dan ARIMA, proyek ini bertujuan untuk:
- Menghasilkan estimasi harga emas yang lebih akurat dalam jangka pendek.
- Mengurangi ketidakpastian dalam pengambilan keputusan finansial oleh investor, lembaga keuangan, dan pengelola risiko.
- Menyediakan pendekatan berbasis data yang dapat digunakan dalam pengembangan sistem prediktif masa depan di bidang keuangan dan ekonomi makro.

Implementasi dari solusi ini akan dilakukan melalui pendekatan supervised learning dan analisis deret waktu, dengan mengevaluasi performa model menggunakan metrik seperti Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), dan R-squared (R²).

### 3. **Riset Terkait & Referensi**

1. ul Sami, I., & Junejo, K. N. (2017). *Predicting future gold rates using machine learning approach*. International Journal of Advanced Computer Science and Applications, 8(12).
2.  Jabeur, S. B., Mefteh-Wali, S., & Viviani, J. L. (2024). *Forecasting gold price with the XGBoost algorithm and SHAP interaction values*. Annals of Operations Research, 334(1), 679-699.  
3.  Senadheera, J. R., Madushanka, M. K. P., & Gunathilake, H. R. W. P. (2024). *Integrated Approach for Asset Price Forecasting via Prophet Model and Optimizing Investment Strategies through Genetic Algorithms*.
4.  Yang, X. (2019, January). *The prediction of gold price using ARIMA model*. In 2nd International Conference on Social Science, Public Health and Education (SSPHE 2018) (pp. 273-276). Atlantis Press.

---

## 💼 Business Understanding

Pada tahap ini, dilakukan identifikasi dan klarifikasi terhadap permasalahan utama yang dihadapi dalam prediksi harga emas, serta tujuan strategis yang ingin dicapai melalui penerapan metode machine learning dan analisis deret waktu. Pemahaman yang komprehensif terhadap konteks permasalahan sangat penting agar solusi yang dikembangkan dapat bersifat relevan dan aplikatif dalam konteks nyata.

### Problem Statements
- Bagaimana cara memprediksi harga emas harian berdasarkan data historis secara akurat?
- Model prediksi seperti apa yang paling tepat dan stabil untuk memproyeksikan pergerakan harga emas?

### Goals
- Mengembangkan model prediksi harga emas harian berbasis data historis.

- Menghasilkan model yang mampu memprediksi harga emas secara akurat dan stabil untuk jangka pendek.

- Membandingkan performa tiga model prediktif (ARIMA, Prophet, XGBoost) untuk menentukan model terbaik.

- Menyediakan insight yang dapat digunakan investor atau analis dalam pengambilan keputusan berbasis data.

### Solution Statements
Tujuan utama dari proyek ini adalah mengembangkan sistem prediksi harga emas harian yang mampu memberikan estimasi yang lebih akurat dan konsisten terhadap pergerakan harga, guna mendukung pengambilan keputusan yang lebih baik di sektor keuangan. Sasaran spesifik dari proyek ini meliputi:

- Membangun dan membandingkan performa beberapa model prediktif, yaitu XGBoost, Prophet, dan ARIMA, dalam melakukan prediksi harga emas berdasarkan data historis.
- Melakukan evaluasi model menggunakan metrik regresi yang sesuai, yaitu Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), dan R-squared (R²), untuk menilai seberapa baik model mampu merepresentasikan data aktual.
- Mengidentifikasi model terbaik berdasarkan performa dan stabilitasnya dalam proses inferensi, untuk kemudian digunakan dalam prediksi harga emas jangka pendek.

---

## Metodologi
Permasalahan prediksi harga emas dalam proyek ini diselesaikan melalui kombinasi pendekatan machine learning dan time-series forecasting, yang masing-masing memiliki keunggulan dalam menangkap hubungan non-linear antar fitur dan pola musiman dalam data historis.

Proses metodologi dilakukan melalui serangkaian tahapan berikut:
1. **Transformasi Dataset**

Dataset harga emas harian yang diperoleh dari Kaggle terlebih dahulu dikonversi ke format deret waktu dengan menyusun data berdasarkan tanggal. Selanjutnya, dilakukan pembersihan data termasuk pengecekan terhadap nilai hilang (missing values), duplikasi, serta outlier, guna memastikan integritas data sebelum dimasukkan ke dalam model prediktif.

Untuk model machine learning (XGBoost), data deret waktu diubah menjadi bentuk supervised learning, dengan menjadikan harga penutupan (Close) sebagai target, dan fitur-fitur seperti Open, High, dan Low sebagai prediktor.

2. **Pemilihan Model**

Tiga pendekatan dipilih untuk membandingkan performa prediksi harga emas:

 - XGBoost Regressor, model berbasis pohon yang unggul dalam memetakan hubungan non-linear antara fitur numerik dan target.

 - Prophet, model dari Meta/Facebook yang dirancang untuk menangani pola musiman, tren jangka panjang, dan efek libur pada data deret waktu.

 - ARIMA, model statistik klasik yang menangkap pola autoregressive dan moving average pada data stasioner.

Setiap model dilatih menggunakan 80% data sebagai data pelatihan dan 20% sebagai data pengujian.

3. **Evaluasi Model**

Kinerja masing-masing model dievaluasi menggunakan tiga metrik regresi yang umum digunakan:

 - Mean Absolute Error (MAE) – mengukur rata-rata absolut kesalahan prediksi.

 - Root Mean Squared Error (RMSE) – memberikan penalti lebih besar terhadap kesalahan prediksi yang besar.

 - R-squared (R²) – mengukur proporsi variabilitas target yang dapat dijelaskan oleh model.

4. **Hyperparameter Tuning**

Model XGBoost dilakukan proses grid search untuk menemukan kombinasi parameter terbaik seperti learning_rate, max_depth, dan n_estimators. Sedangkan Prophet dan ARIMA digunakan dengan konfigurasi default dan penyesuaian ringan sesuai karakteristik data.

Melalui pendekatan ini, proyek ini tidak hanya membandingkan performa antar model, tetapi juga menyajikan gambaran tentang model mana yang paling efisien dan stabil dalam menangani prediksi harga emas jangka pendek berbasis data historis.

---
## 📊 Data Understanding

Dataset yang digunakan dalam proyek ini diperoleh dari platform Kaggle, dengan judul [Gold (XAU/USD) prediction and forcast using ARIMA](https://www.kaggle.com/datasets/alireza151/gold-xauusd-prediction-and-forcast-using-arima). Dataset ini berisi informasi historis mengenai pergerakan harga emas harian terhadap dolar Amerika Serikat (USD), yang direpresentasikan dalam format deret waktu.

**Struktur Dataset:**
Dataset terdiri dari 622 entri dengan tujuh kolom utama, masing-masing merepresentasikan informasi harga dan perubahan nilai dari hari ke hari. Deskripsi masing-masing fitur adalah sebagai berikut:
- `Date` : Tanggal pencatatan harga
- `Open` : Harga pembukaan
- `High` : Harga tertinggi
- `Low`  : Harga terendah
- `Close`: Harga penutupan
- `Change(Pips)` : Perubahan harga dalam pips
- `Change(%)` : Perubahan harga dalam persen

**Pembersihan Data**
Sebelum masuk ke tahap pemodelan, dilakukan beberapa langkah pra-pemrosesan data, antara lain:

- Pengecekan Missing Values dan Duplikasi

Tidak ditemukan nilai kosong `NaN` maupun data duplikat dalam dataset, sehingga tidak diperlukan proses imputasi atau penghapusan data.

- Identifikasi Outlier

Distribusi harga dievaluasi untuk mendeteksi nilai ekstrem. Meski terdapat beberapa fluktuasi tajam, hal ini dianggap sebagai karakteristik alami dari pasar komoditas dan tetap dipertahankan dalam analisis.

**Insight Awal**

Distribusi harga emas menunjukkan adanya fluktuasi musiman dan tren yang dapat dimanfaatkan oleh model prediksi. Beberapa pola peningkatan harga terdeteksi pada periode ketidakpastian global, yang menegaskan pentingnya pendekatan prediktif dalam mendukung keputusan investasi.

---

## 🛠 Data Preparation

Tahap data preparation merupakan proses krusial dalam proyek machine learning, karena kualitas dan format data yang baik akan sangat menentukan performa model. Pada proyek ini, dilakukan sejumlah langkah untuk memastikan data berada dalam kondisi optimal sebelum dimasukkan ke dalam algoritma prediktif.

1. **Konversi Format Tanggal, Penyusunan Deret Waktu dan Pembersihan kolom**
Kolom Date dikonversi ke format datetime menggunakan pustaka pandas, agar dapat dikenali sebagai indeks waktu oleh model berbasis time-series seperti ARIMA dan Prophet. Setelah dikonversi, data kemudian disortir secara kronologis untuk memastikan urutan waktu yang benar dan menghindari ketidaksesuaian dalam proses pelatihan model.

- Penghapusan Fitur yang Tidak Digunakan
   Dua kolom `Change(Pips)` dan `Change(%)` dihapus dari dataset karena tidak digunakan dalam proses pemodelan. Penghapusan dilakukan untuk mengurangi noise dan menjaga kesederhanaan fitur, terutama karena kolom tersebut bersifat derivatif dari data harga yang sudah tersedia (`Open`, `High`, `Low`, `Close`).

- Konversi Format Tanggal dan Penyusunan Deret Waktu
   Kolom `Date` dikonversi ke format `datetime` menggunakan pustaka `pandas`, lalu disortir berdasarkan urutan waktu agar dapat digunakan dengan benar oleh model time-series seperti ARIMA dan Prophet.

```Python
df['Date'] = pd.to_datetime(df['Date'])
df = df.sort_values('Date')
```
2. **Strukturisasi untuk Supervised Learning**
Untuk model XGBoost, data perlu disusun dalam format supervised learning. Fitur yang digunakan adalah `Open`, `High`, dan `Low`, sedangkan targetnya adalah `Close`.

```python
X = df[['Open', 'High', 'Low']]
y = df['Close']
```
3. **Pembagian Data (Train-Test Split)**
Pembagian data dilakukan secara manual, bukan menggunakan fungsi `train_test_split` dari scikit-learn. Data dibagi 80% sebagai data latih dan 20% sebagai data uji dengan tetap menjaga urutan waktu agar model dapat mempelajari pola secara kronologis.

```python
split_idx_prophet = int(len(df_prophet) * 0.8)
df_train_prophet = df_prophet[:split_idx_prophet]
df_test_prophet = df_prophet[split_idx_prophet:]
```
Parameter shuffle=False dipilih agar urutan waktu tetap terjaga, mengingat pentingnya kontinuitas dalam data deret waktu.

4. **Penyesuaian untuk Model Time-Series**
Untuk model Prophet, struktur data disesuaikan dengan format yang dibutuhkan: kolom `ds` untuk tanggal dan `y` untuk nilai harga. Sementara itu, ARIMA langsung menggunakan data `Close` yang telah disortir secara waktu.
```python
df_prophet = df[['Date', 'Close']].rename(columns={'Date': 'ds', 'Close': 'y'})
```
Model Prophet dan ARIMA juga memerlukan data stasioner dalam kasus tertentu, sehingga dilakukan diferensiasi atau transformasi jika dibutuhkan, tergantung pada visualisasi awal dan hasil uji stasioneritas.

---

## 🤖 Modeling

Dalam proyek ini digunakan tiga pendekatan model untuk memprediksi harga penutupan emas (`Close`), yaitu: **XGBoost Regressor**, **Prophet**, dan **ARIMA**. Masing-masing model dipilih karena memiliki keunggulan dalam menangani pola deret waktu dan hubungan non-linear.

---

1. **XGBoost**

XGBoost merupakan algoritma ensemble learning berbasis gradient boosting, yang dirancang untuk mengatasi kelemahan model-model regresi klasik dengan menggabungkan banyak pohon keputusan. Model ini mampu menangkap hubungan non-linear antar fitur dan sangat efektif untuk prediksi berbasis data numerik.
Pada proyek ini, fitur `Open`, `High`, dan `Low` digunakan sebagai prediktor untuk memproyeksikan harga `Close`.

Parameter Default:
- `learning_rate=0.1`: Mengatur seberapa besar kontribusi setiap pohon baru terhadap hasil akhir.
- `max_depth=6`: Batas kedalaman tiap pohon keputusan.
- `n_estimators=100`: Jumlah total pohon yang akan dibangun.
- `subsample=1.0`: Proporsi data yang digunakan untuk melatih tiap pohon.

Hyperparameter Tuning:
Tuning dilakukan menggunakan `GridSearchCV` untuk mencari kombinasi parameter terbaik.

Parameter Terbaik:
```python
{
  'learning_rate': 0.3,
  'max_depth': 3,
  'n_estimators': 100,
  'subsample': 0.8
}
```
Model kemudian dievaluasi berdasarkan hasil prediksi terhadap data uji.

```python
from xgboost import XGBRegressor
from sklearn.model_selection import GridSearchCV
```
📌 Catatan: Model XGBoost menunjukkan performa terbaik di antara ketiga model yang diuji dalam hal akurasi.

2. **Prophet**

Prophet adalah model time-series dari Meta (Facebook) yang menangani tren, musiman, dan outlier dengan fleksibel. Model ini cocok untuk data dengan pola tren jangka panjang dan seasonal effects. Struktur data diubah menjadi dua kolom (`ds`, `y`) sesuai kebutuhan Prophet. Proses pelatihan dilakukan pada data historis, dan model digunakan untuk melakukan prediksi harga beberapa hari ke depan.
```python
from prophet import Prophet
```

Parameter yang digunakan:
- `seasonality_mode='additive'`: Menentukan bagaimana efek musiman ditambahkan terhadap tren (bisa `additive` atau `multiplicative`).

- Parameter default lain seperti `changepoint_prior_scale`, `seasonality_prior_scale`, dan `holidays_prior_scale` digunakan tanpa modifikasi karena data tidak menunjukkan perubahan mendadak atau efek musiman kompleks.

📌 Catatan: Prophet unggul dalam memodelkan tren dan pola umum, namun cenderung kurang presisi untuk prediksi jangka pendek pada data yang sangat fluktuatif.

3. **ARIMA**

ARIMA (AutoRegressive Integrated Moving Average) adalah model statistik klasik untuk data deret waktu stasioner. Model ini efektif untuk data yang memiliki autokorelasi kuat.

```python
from statsmodels.tsa.arima.model import ARIMA
```

Parameter yang digunakan:

- `p=5`: Jumlah lag observasi dalam model autoregressive (AR).

- `d=1`: Jumlah differencing yang diperlukan agar data stasioner.

- `q=0`: Ukuran jendela moving average.

📌 Catatan: Meskipun sederhana dan cepat, ARIMA tidak menangkap pola musiman dan non-linear kompleks sebaik XGBoost atau Prophet.

---

## 📈 Evaluation

Setelah model dilatih dan diuji, performanya dievaluasi menggunakan metrik regresi untuk menentukan model yang paling akurat dan stabil. Hasil lengkapnya dijabarkan pada bagian berikutnya: Evaluation.

Metode evaluasi:
- **MAE** (Mean Absolute Error)
- **RMSE** (Root Mean Squared Error)
- **R² Score**

| Model    | MAE     | RMSE    | R² Score |
|----------|---------|---------|----------|
| XGBoost | ~13.55  | ~19.60  | ~0.90    |
| Prophet | ~144.19 | ~165.62 | —        |
| ARIMA   | ~88.27  | ~98.90  | —        |

Hasil menunjukkan bahwa **XGBoost memberikan akurasi terbaik** dalam prediksi harga emas harian.

### 🧩 Apakah Problem Statement Terjawab?

✅ Ya. Permasalahan utama terkait kesulitan dalam memprediksi harga emas telah dijawab dengan membangun model prediktif berbasis data historis. Model XGBoost secara konsisten menunjukkan performa terbaik dalam meminimalkan error, yang membuktikan bahwa pendekatan machine learning mampu menangani kompleksitas harga emas lebih baik dibanding model tradisional.

### 🎯 Apakah Goals Tercapai?

✅ Ya. Proyek ini berhasil:
- Mengembangkan sistem prediksi harga emas menggunakan data historis.
- Membangun dan membandingkan performa tiga model (XGBoost, Prophet, ARIMA).
- Menghasilkan model prediksi terbaik (XGBoost) untuk digunakan pada prediksi jangka pendek.
- Menyediakan evaluasi kuantitatif yang jelas untuk mendukung insight bisnis.

### 🧪 Dampak Solusi terhadap Business Understanding

Setiap solusi yang dirancang di tahap awal terbukti berdampak:

- **Model XGBoost**, dengan performa tertinggi (MAE ~12.9, R² > 0.91), mampu menghasilkan prediksi yang cukup akurat untuk membantu investor dan analis mengambil keputusan berbasis data.
- **Model Prophet dan ARIMA**, meskipun memberikan wawasan tren musiman dan pola historis, ternyata kurang presisi untuk prediksi jangka pendek — sesuai asumsi awal bahwa fluktuasi harga emas sulit ditangani model tradisional/statistik.
- Proyek ini mendemonstrasikan pentingnya penggunaan machine learning dalam menangani masalah keuangan yang kompleks dan dinamis.

### ✅ Kesimpulan dari Evaluasi

Model XGBoost direkomendasikan sebagai solusi prediksi harga emas jangka pendek karena mampu memberikan hasil paling akurat dan stabil. Hal ini selaras dengan tujuan awal proyek serta menjawab tantangan bisnis yang telah diidentifikasi.

---

## ⚙️ Tuning Parameter

Model **XGBoost** telah dilakukan tuning hyperparameter menggunakan pendekatan grid search sehingga diperoleh kombinasi parameter terbaik sebagai berikut:

**Best Parameters:**
```python
{
  'learning_rate': 0.3,
  'max_depth': 3,
  'n_estimators': 100,
  'subsample': 0.8
}
```

### 📊 Perbandingan Performa XGBoost

| Model              | MAE     | RMSE    | R²     |
|--------------------|---------|---------|--------|
| XGBoost (Default)  | 13.5517 | 19.5981 | 0.9004 |
| XGBoost (Tuned)    | 12.9034 | 18.4115 | 0.9153 |


## ✅ Kesimpulan

- Pendekatan machine learning seperti XGBoost efektif untuk memprediksi harga emas.
- Prophet dan ARIMA belum mampu menangkap fluktuasi harga secara akurat untuk dataset ini.
- Proyek ini menunjukkan pentingnya pemilihan model yang sesuai dan evaluasi berbasis metrik yang tepat.

---
