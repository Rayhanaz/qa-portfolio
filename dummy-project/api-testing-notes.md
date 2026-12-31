# Catatan & Skenario API Testing (Postman)

Dokumentasi latihan dasar *API Testing* menggunakan Postman (fokus pada validasi *status code*, *response body*, dan skenario negatif).

## Daftar Endpoint Uji (Dummy REST API)

| ID | Method | Endpoint | Skenario | Expected Status | Validasi Utama |
|---|---|---|---|---|---|
| API-01 | `GET` | `/api/users?page=2` | Ambil daftar user valid | `200 OK` | Response JSON berisi array `data` dan `page: 2` |
| API-02 | `GET` | `/api/users/23` | Ambil user dengan ID tidak ada | `404 Not Found` | Response body kosong `{}` |
| API-03 | `POST` | `/api/login` | Login dengan email & password valid | `200 OK` | Mengembalikan field `token` |
| API-04 | `POST` | `/api/login` | Login tanpa mengisi password | `400 Bad Request` | Muncul pesan `error: "Missing password"` |

## Hal yang Dicek Saat API Testing
1. **Status Code:** Pastikan sesuai standar (`200`/`201` untuk sukses, `400`/`401`/`404` untuk *error*).
2. **Response Body:** Pastikan tipe data dan isi *field* sesuai dokumentasi/kontrak API.
3. **Response Time:** Pantau kecepatan respon agar tidak ada *timeout* atau *bottleneck*.
