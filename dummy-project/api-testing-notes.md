# API Testing Practice Notes (Hoppscotch)

**Tanggal:** 31 Desember 2026  
**Tool:** Hoppscotch (Self-hosted: `hopps.aindosoft.com`)  
**Target Public API:** `https://jsonplaceholder.typicode.com`  
**Tujuan:** Pemanasan dasar operasi CRUD dan validasi *status code* untuk persiapan kompetensi QA Level 2 (Januari 2027).

---

## Ringkasan Hasil Pengujian

| No | Skenario | Method | Endpoint | Status Code | Response Time | Size | Hasil Validasi |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | Ambil detail data post | `GET` | `/posts/1` | `200 OK` | `356 ms` | `409 B` | Struktur JSON lengkap (`userId`, `id`, `title`, `body`) |
| 2 | Tambah data post baru | `POST` | `/posts` | `201 Created` | `602 ms` | `310 B` | Payload terpantul dengan benar + ID baru (`"id": 101`) |
| 3 | Perbarui data post | `PUT` | `/posts/1` | `200 OK` | `1598 ms` | `218 B` | Field `title` dan `body` berubah sesuai payload input |
| 4 | Negative test (ID tidak ditemukan) | `PUT` | `/posts/99999` | `404 Not Found` | `1531 ms` | `135 B` | Server mengembalikan objek kosong `{}` |
| 5 | Hapus data post | `DELETE` | `/posts/1` | `200 OK` | `641 ms` | `135 B` | Request hapus diterima, respon berupa objek kosong `{}` |

---

## Detail Payload yang Digunakan

### 1. `POST /posts`
```json
{
  "title": "Latihan API Testing QA",
  "body": "Percobaan pertama pakai Hoppscotch",
  "userId": 1
}
