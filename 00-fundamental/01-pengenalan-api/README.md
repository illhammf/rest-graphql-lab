# 01 - Pengenalan API

## 1. Pengertian API

API merupakan singkatan dari **Application Programming Interface**.

API adalah sekumpulan aturan, mekanisme, dan antarmuka yang memungkinkan satu aplikasi berkomunikasi dan bertukar data dengan aplikasi atau sistem lainnya.

Secara sederhana, API berfungsi sebagai perantara komunikasi antara dua sistem yang berbeda.

Contohnya, ketika kita membuka aplikasi cuaca di smartphone, aplikasi tersebut dapat meminta informasi cuaca dari server melalui API.

Aplikasi tidak harus mengetahui seluruh proses internal server. Aplikasi cukup mengirimkan permintaan sesuai aturan API, kemudian menerima respons yang diberikan.

## 2. Fungsi API

API memiliki beberapa fungsi penting dalam pengembangan perangkat lunak:

1. **Menghubungkan aplikasi:** Memungkinkan frontend dan backend saling berkomunikasi.
2. **Pertukaran data:** Memungkinkan aplikasi mengirim dan menerima informasi.
3. **Integrasi sistem:** Memungkinkan beberapa layanan berbeda bekerja bersama.
4. **Abstraksi:** Client tidak perlu mengetahui seluruh proses internal sistem yang diakses.
5. **Pengembangan modular:** Frontend dan backend dapat dikembangkan secara terpisah selama mengikuti kontrak komunikasi yang disepakati.

## 3. Komponen Dasar Komunikasi API

Dalam komunikasi API, terdapat beberapa komponen utama.

### A. Client

Client merupakan pihak yang meminta atau menggunakan layanan API.

Contoh:
- Aplikasi Flutter.
- Website.
- Aplikasi desktop.
- Aplikasi lain yang membutuhkan data dari server.

### B. Server

Server merupakan pihak yang menyediakan layanan dan memproses permintaan dari client.

Contohnya, backend yang dibuat menggunakan FastAPI.

### C. Request

Request adalah permintaan yang dikirimkan oleh client kepada server.

Request dapat berisi:
- URL atau endpoint.
- HTTP Method.
- Header.
- Parameter.
- Body atau payload.

### D. Response

Response merupakan jawaban yang diberikan server setelah memproses request.

Response umumnya berisi:
- HTTP Status Code.
- Header.
- Data atau pesan respons.

## 4. Bagaimana API Bekerja?

Secara umum, proses komunikasi API dapat dijelaskan melalui tahapan berikut:

1. Client membutuhkan suatu informasi atau ingin melakukan operasi tertentu.
2. Client mengirimkan request kepada server melalui API.
3. Server menerima dan memproses request.
4. Server menentukan hasil pemrosesan.
5. Server mengirimkan response kepada client.
6. Client menerima dan menggunakan response tersebut.

### Ilustrasi Komunikasi API

```text
+----------------------+
|        CLIENT        |
|                      |
|    Flutter App       |
+----------------------+
           |
           | HTTP Request
           v
+----------------------+
|      API SERVER      |
|                      |
|    FastAPI Backend   |
+----------------------+
           |
           | Processing
           v
+----------------------+
|        RESULT        |
|                      |
|   Response Data      |
+----------------------+
           |
           | HTTP Response
           v
+----------------------+
|        CLIENT        |
|                      |
| Display Data         |
+----------------------+
```

Ilustrasi tersebut menunjukkan bahwa client dan server saling berkomunikasi melalui request dan response.

## 5. Contoh API dalam Kehidupan Sehari-hari

### A. Aplikasi Cuaca

Ketika pengguna membuka aplikasi cuaca:

1. Aplikasi meminta informasi cuaca berdasarkan lokasi.
2. Request dikirimkan ke server penyedia informasi cuaca.
3. Server memproses permintaan.
4. Server mengirimkan informasi cuaca.
5. Aplikasi menampilkan informasi tersebut kepada pengguna.

### B. Aplikasi Keuangan

Misalnya aplikasi pencatatan keuangan:

1. Pengguna membuka halaman transaksi.
2. Aplikasi meminta daftar transaksi kepada backend.
3. Backend memproses permintaan.
4. Backend mengirimkan data transaksi.
5. Aplikasi menampilkan daftar transaksi.

### C. Aplikasi E-Commerce

Ketika pengguna membuka halaman produk:

1. Aplikasi meminta daftar produk.
2. Server menerima request.
3. Server mengirimkan informasi produk.
4. Aplikasi menampilkan produk kepada pengguna.

## 6. API dan Hubungannya dengan Frontend dan Backend

Dalam pengembangan aplikasi modern, frontend dan backend memiliki tanggung jawab berbeda.

| Bagian | Tanggung Jawab |
|---|---|
| Frontend | Menampilkan antarmuka dan berinteraksi dengan pengguna |
| Backend | Mengelola proses bisnis dan menyediakan layanan |
| API | Menjadi antarmuka komunikasi antara frontend dan backend |
| Database | Menyimpan dan mengelola data secara persisten |

Contoh arsitektur yang akan kita pelajari:

- Frontend: Flutter.
- Backend: FastAPI.
- Komunikasi: REST API atau GraphQL.

Perlu dipahami bahwa API tidak selalu harus menggunakan database. Untuk pembelajaran awal, data dapat disimpan sementara di dalam program.

## 7. Hubungan API dengan REST dan GraphQL

API merupakan konsep yang lebih umum, sedangkan REST dan GraphQL merupakan pendekatan yang dapat digunakan untuk merancang dan menyediakan API.

### REST API

REST merupakan pendekatan arsitektur untuk membangun layanan berbasis jaringan.

REST umumnya menggunakan HTTP Methods seperti GET, POST, PUT, PATCH, dan DELETE.

### GraphQL

GraphQL merupakan query language untuk API sekaligus runtime untuk mengambil dan mengelola data sesuai kebutuhan client.

GraphQL memungkinkan client menentukan data atau field yang ingin diminta melalui Query.

Keduanya akan kita pelajari lebih mendalam pada bagian selanjutnya.

## 8. Kesimpulan

API merupakan bagian penting dalam pengembangan aplikasi karena memungkinkan berbagai sistem saling berkomunikasi dan bertukar data.

Dalam arsitektur aplikasi mobile, API dapat menghubungkan frontend yang dibuat menggunakan Flutter dengan backend yang dibuat menggunakan FastAPI.

REST API dan GraphQL merupakan dua pendekatan yang akan dipelajari untuk memahami bagaimana komunikasi tersebut dapat dirancang dan diimplementasikan.

## 9. Referensi

- [MDN Web Docs - What is an API?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Client-side_APIs/Introduction)
- [Microsoft - API Design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)
- [GraphQL - Introduction](https://graphql.org/learn/)

---

**Status:** Materi 01 - Pengenalan API

**Repository:** rest-graphql-lab
