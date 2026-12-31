# Bug Report — Aplikasi E-Commerce Dummy (Web)

Dokumentasi contoh pelaporan *bug* berdasarkan pengujian manual dan skenario negatif.

## BUG-01: Tombol "Checkout" Tetap Aktif Saat Keranjang Kosong
* **Severity:** Medium
* **Priority:** High
* **Environment:** Google Chrome (Windows 11) — Staging / Demo Web
* **Status:** Open

### Steps to Reproduce
1. Login ke aplikasi menggunakan akun *standard user*.
2. Buka halaman **Cart (Keranjang)** tanpa menambahkan produk apa pun.
3. Klik tombol **Checkout**.

### Expected Result
Tombol **Checkout** dalam kondisi *disabled* atau muncul pesan peringatan *"Keranjang belanja Anda masih kosong"*.

### Actual Result
User tetap diarahkan ke halaman pengisian data pengiriman (*Checkout Step One*) meskipun jumlah item `0`.

### Evidence
*(Lampirkan screenshot / screen recording di sini jika menggunakan bukti visual)*

---

## BUG-02: Input Kode Pos Menerima Karakter Huruf & Simbol
* **Severity:** Low
* **Priority:** Medium
* **Environment:** Google Chrome (Windows 11) — Staging / Demo Web
* **Status:** Open

### Steps to Reproduce
1. Tambahkan minimal 1 produk ke keranjang, lalu klik **Checkout**.
2. Isi First Name dan Last Name dengan data valid.
3. Pada kolom **Postal Code**, masukkan teks `abc!@#`.
4. Klik **Continue**.

### Expected Result
Muncul validasi error bahwa kode pos hanya boleh berisi angka.

### Actual Result
Sistem menerima input `abc!@#` dan melanjutkan ke halaman konfirmasi pesanan.
