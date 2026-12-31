# Real Case Studies (Anonymized)

Rangkuman studi kasus pengujian aplikasi (web & mobile) yang telah dianonimkan tanpa menyertakan *source code*, kredensial, maupun data sensitif perusahaan.

Seluruh pengujian dilakukan secara manual dengan pendekatan ***black-box testing***, mulai dari penyusunan skenario uji, eksekusi *test case*, dokumentasi bukti temuan (*evidence*), hingga pencatatan *bug report* terstruktur untuk ditindaklanjuti oleh tim *developer*.

**Tools & Workflow:** Plane (Issue & Sprint Tracking), Spreadsheet (Test Case & Documentation), Web Browser DevTools, Android Device Testing.

---

## Daftar Proyek

### 1. Aplikasi AI Template & Pembayaran (Production)
* **Fokus Pengujian:** Pengujian alur *production*, validasi ratusan template berbasis AI, simulasi *dummy payment*, dan pengujian *in-app tour*.
* **Aktivitas Utama:**
  * Memastikan akurasi tampilan, responsivitas, dan ketersediaan template di berbagai kategori.
  * Memvalidasi alur transaksi (*top-up*/pembelian paket) menggunakan akun penguji hingga verifikasi status pembayaran berhasil.
  * Mengecek alur *onboarding* pengguna baru melalui fitur *in-app tour* agar tidak ada langkah yang terputus atau *bug* UI.
* **Dampak:** Membantu menjaga stabilitas rilis produksi dan memastikan pengalaman transaksi pengguna berjalan lancar sebelum digunakan publik.

### 2. Aplikasi Distribusi Musik (Staging)
* **Fokus Pengujian:** Pengujian seluruh menu utama, alur dasar pengguna, dan validasi fitur inti.
* **Aktivitas Utama:**
  * Melakukan *exploratory* dan *functional testing* pada setiap modul navigasi serta formulir input.
  * Memvalidasi alur kerja utama dari sisi pengguna akhir untuk mengidentifikasi kendala fungsional maupun ketidaksesuaian tampilan.
  * Melaporkan *bug* lengkap dengan *steps to reproduce* dan bukti tangkapan layar ke sistem pelacakan isu.
* **Dampak:** Mengurangi risiko *defect* dasar lolos ke tahap rilis dan membantu tim dev memprioritaskan perbaikan.

### 3. Aplikasi Manajemen & Survey (Staging)
* **Fokus Pengujian:** Pengujian *end-to-end* platform web & mobile serta validasi hak akses (*role-based access control*).
* **Aktivitas Utama:**
  * Menguji sinkronisasi data dan konsistensi alur kerja antar platform web dan aplikasi mobile.
  * Memastikan pembatasan hak akses (*role*) berjalan sesuai matriks izin sehingga setiap pengguna hanya dapat mengakses menu dan data yang sesuai.
  * Melakukan pengecekan ulang (*re-testing*) terhadap setiap perbaikan yang telah dilakukan tim *developer*.
* **Dampak:** Memastikan keamanan akses antar peran pengguna dan konsistensi alur data lintas platform.

### 4. Sistem Parkir Terintegrasi (Staging / Demo Web)
* **Fokus Pengujian:** *User Acceptance Testing* (UAT) simulasi web, perangkuman *Minutes of Meeting* (MOM) klien, dan verifikasi alur pembayaran.
* **Aktivitas Utama:**
  * Menjalankan simulasi operasional sistem parkir berbasis web sesuai skenario bisnis klien.
  * Mendokumentasikan masukan serta hasil diskusi klien dalam bentuk MOM untuk diterjemahkan menjadi daftar tindak lanjut teknis.
  * Memverifikasi alur perhitungan dan penyelesaian transaksi pembayaran dari awal hingga akhir.
* **Dampak:** Memastikan kesesuaian fitur aplikasi dengan kebutuhan operasional klien sebelum tahap demo dan implementasi.

### 5. Aplikasi Layanan & Mitra (Staging)
* **Fokus Pengujian:** *Regression testing* perbaikan *bug* web admin & mobile, validasi fitur pilihan negara, dan pengecekan *landing page*.
* **Aktivitas Utama:**
  * Menguji ulang modul yang terdampak perbaikan *bug* di panel web admin maupun aplikasi mobile untuk memastikan tidak muncul *bug* baru.
  * Memvalidasi akurasi daftar dan perilaku fitur pilihan negara pada formulir terkait.
  * Memeriksa tautan, tata letak, dan responsivitas halaman *landing page*.
* **Dampak:** Menjaga kualitas rilis setelah siklus perbaikan *bug* dan memastikan antarmuka publik tampil konsisten.

---

## Ringkasan Metodologi Pengujian
* **Pendekatan:** *Manual Black-Box Testing* (Positive & Negative Scenarios).
* **Jenis Pengujian:** *Functional Testing*, *End-to-End Testing*, *Regression Testing*, *UAT*, dan *Exploratory Testing*.
* **Dokumentasi Temuan:** Setiap laporan *bug* mencakup judul ringkas, lingkungan uji, *steps to reproduce*, *expected vs actual result*, tingkat prioritas, serta lampiran *screenshot/video*.
