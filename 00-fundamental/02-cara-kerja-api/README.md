# 02 - Cara Kerja API

## 1. Pendahuluan

Setelah memahami pengertian API, selanjutnya kita perlu mengetahui bagaimana API bekerja dalam sebuah aplikasi.

API memungkinkan dua sistem atau lebih untuk saling berkomunikasi melalui mekanisme request dan response.

Dalam pengembangan aplikasi mobile, komunikasi ini biasanya terjadi antara frontend sebagai client dan backend sebagai server.

Contohnya, ketika pengguna membuka halaman daftar transaksi pada aplikasi Flutter, aplikasi akan meminta data kepada backend. Backend kemudian memproses permintaan tersebut dan mengirimkan hasilnya kembali kepada aplikasi.

## 2. Konsep Client dan Server

Sebelum memahami alur komunikasi API, kita perlu mengenal dua komponen utama.

### A. Client

Client adalah aplikasi atau sistem yang meminta layanan dari server.

Contohnya:

- Aplikasi Flutter.
- Website yang berjalan di browser.
- Aplikasi desktop.
- Aplikasi mobile lainnya.

Client bertugas mengirimkan request dan menerima response dari server.

### B. Server

Server adalah sistem yang menyediakan layanan dan menangani permintaan dari client.

Dalam pembelajaran kita, server akan dibuat menggunakan FastAPI.

Server bertanggung jawab untuk:

- Menerima request dari client.
- Memeriksa dan memvalidasi data.
- Menjalankan proses sesuai permintaan.
- Menghasilkan response.
- Mengirimkan response kembali kepada client.

## 3. Alur Kerja API (Request dan Response)

Komunikasi API secara umum terdiri dari beberapa tahapan.

1. Client melakukan suatu tindakan yang membutuhkan data atau layanan.
2. Client membuat HTTP Request.
3. Request dikirimkan ke alamat server melalui jaringan.
4. Server menerima request.
5. Server memvalidasi dan memproses permintaan.
6. Server membuat HTTP Response.
7. Response dikirimkan kembali kepada client.
8. Client membaca dan menggunakan data dari response.

### Ilustrasi Request dan Response

```text
+----------------------------+
|           CLIENT           |
|                            |
|       Flutter App          |
+----------------------------+
              |
              |
              | 1. HTTP Request
              |    GET /transactions
              |
              v
+----------------------------+
|           SERVER           |
|                            |
|       FastAPI Backend      |
|                            |
| 2. Menerima Request        |
| 3. Validasi Request        |
| 4. Memproses Permintaan    |
| 5. Membuat Response        |
+----------------------------+
              |
              |
              | 6. HTTP Response
              |    Status: 200 OK
              |    Data: JSON
              |
              v
+----------------------------+
|           CLIENT           |
|                            |
| 7. Membaca Response        |
| 8. Menampilkan Data        |
+----------------------------+
```

Dari ilustrasi tersebut, dapat dipahami bahwa client dan server memiliki tanggung jawab yang berbeda.

Client tidak harus mengetahui seluruh proses internal server. Client cukup mengetahui bagaimana mengirimkan request sesuai aturan API dan bagaimana membaca response yang diberikan.

## 4. Mengenal HTTP Request

HTTP Request merupakan pesan yang dikirimkan oleh client kepada server untuk meminta suatu layanan atau melakukan operasi tertentu.

Sebuah HTTP Request umumnya memiliki beberapa bagian.

### A. HTTP Method

HTTP Method menentukan jenis tindakan yang ingin dilakukan client.

Contoh:

- GET: Mengambil data.
- POST: Mengirimkan data atau membuat resource.
- PUT: Mengganti representasi resource.
- PATCH: Memperbarui sebagian data.
- DELETE: Menghapus resource.

Pembahasan lebih mendalam mengenai HTTP Methods akan dipelajari pada materi berikutnya.

### B. URL atau Endpoint

URL merupakan alamat tujuan request.

Contoh:

```http
https://api.example.com/transactions
```

Endpoint merupakan alamat atau jalur API yang digunakan untuk mengakses resource atau layanan tertentu.

Contoh endpoint:

```text
/users
/transactions
/categories
/products
```

### C. Headers

Headers merupakan informasi tambahan yang dikirimkan bersama request.

Contoh:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer example-token
```

Penjelasan:

- Content-Type: Menjelaskan format data yang dikirimkan.
- Accept: Menjelaskan format response yang diharapkan.
- Authorization: Membawa informasi autentikasi jika diperlukan.

### D. Request Body

Request Body merupakan bagian yang membawa data dari client kepada server.

Biasanya digunakan ketika client mengirimkan data menggunakan POST, PUT, atau PATCH.

Contoh:

```json
{
  "description": "Membeli buku",
  "amount": 50000,
  "type": "expense"
}
```

Data tersebut merupakan contoh informasi transaksi yang ingin dikirimkan kepada server.

## 5. Mengenal HTTP Response

HTTP Response merupakan pesan yang dikirimkan server sebagai jawaban atas request dari client.

Response umumnya memiliki beberapa bagian.

### A. Status Code

Status Code merupakan kode angka yang menunjukkan hasil pemrosesan request.

Contoh:

- 200 OK: Request berhasil.
- 201 Created: Resource berhasil dibuat.
- 400 Bad Request: Request tidak valid.
- 401 Unauthorized: Autentikasi diperlukan atau tidak valid.
- 403 Forbidden: Akses ditolak.
- 404 Not Found: Resource tidak ditemukan.
- 500 Internal Server Error: Terjadi kesalahan pada server.

Status Code akan dibahas lebih mendalam pada materi tersendiri.

### B. Response Headers

Response Headers memberikan informasi tambahan mengenai response yang dikirimkan server.

Contoh:

```http
Content-Type: application/json
Cache-Control: no-cache
```

### C. Response Body

Response Body merupakan bagian yang berisi hasil atau data yang dikirimkan oleh server.

Contoh:

```json
{
  "message": "Data transaksi berhasil ditemukan",
  "data": [
    {
      "id": 1,
      "description": "Membeli buku",
      "amount": 50000,
      "type": "expense"
    }
  ]
}
```

Client dapat membaca data tersebut dan menampilkannya pada antarmuka aplikasi.

## 6. Contoh Proses Komunikasi API

Sekarang kita gunakan contoh aplikasi pencatatan keuangan.

Misalnya pengguna membuka halaman riwayat transaksi.

### Tahap 1: Client Mengirim Request

Flutter mengirimkan permintaan untuk mendapatkan daftar transaksi.

Contoh HTTP Request:

```http
GET /transactions HTTP/1.1
Host: localhost:8000
Accept: application/json
```

Artinya, client meminta server untuk memberikan daftar transaksi.

### Tahap 2: Server Menerima Request

FastAPI menerima request melalui endpoint yang sesuai.

Server kemudian memproses permintaan tersebut.

Pada tahap pembelajaran ini, data dapat disediakan langsung melalui program tanpa menggunakan database.

### Tahap 3: Server Mengirim Response

Setelah permintaan berhasil diproses, server mengirimkan response.

Contoh:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response Body:

```json
{
  "message": "Berhasil mengambil data transaksi",
  "data": [
    {
      "id": 1,
      "description": "Membeli buku",
      "amount": 50000,
      "type": "expense"
    },
    {
      "id": 2,
      "description": "Uang saku",
      "amount": 200000,
      "type": "income"
    }
  ]
}
```

### Tahap 4: Client Mengolah Response

Flutter menerima response dari server.

Selanjutnya aplikasi dapat:

1. Membaca data JSON.
2. Mengubah data menjadi objek yang dapat digunakan aplikasi.
3. Menampilkan daftar transaksi kepada pengguna.

Dengan demikian, komunikasi antara Flutter dan FastAPI berhasil dilakukan.

## 7. Bagaimana Request dan Response Dikirimkan?

Dalam komunikasi HTTP, request dan response dikirimkan melalui jaringan menggunakan protokol HTTP atau HTTPS.

### HTTP

HTTP merupakan singkatan dari Hypertext Transfer Protocol.

HTTP merupakan protokol komunikasi yang digunakan untuk pertukaran pesan antara client dan server.

### HTTPS

HTTPS merupakan HTTP yang dilindungi menggunakan enkripsi melalui TLS.

HTTPS membantu menjaga kerahasiaan dan integritas data selama komunikasi berlangsung.

Dalam pengembangan aplikasi, HTTPS sangat penting terutama ketika mengirimkan informasi sensitif seperti kredensial autentikasi.

## 8. Apakah API Selalu Membutuhkan Database?

Tidak.

API tidak harus selalu terhubung dengan database.

Server dapat memberikan response menggunakan:

- Data yang ditulis langsung di dalam program.
- Data yang disimpan sementara di memori.
- Data dari file.
- Data yang diperoleh dari layanan API lainnya.
- Data dari database.

Untuk praktik awal, kita akan menggunakan data sederhana yang ditulis langsung di dalam program.

Tujuannya agar kita dapat memahami komunikasi request dan response tanpa harus mempelajari pengelolaan database terlebih dahulu.

## 9. Perbedaan Tugas Client dan Server

| Aktivitas | Client | Server |
|---|---|---|
| Mengirim request | Ya | Tidak |
| Menerima request | Tidak | Ya |
| Memproses logika backend | Tidak | Ya |
| Mengirim response | Tidak | Ya |
| Menerima response | Ya | Tidak |
| Menampilkan antarmuka | Ya | Tidak |

Perlu diingat bahwa tabel tersebut menggambarkan pola umum aplikasi client-server. Dalam praktiknya, sebuah sistem dapat memiliki lebih banyak komponen dan layanan.

## 10. Kesimpulan

API bekerja menggunakan mekanisme komunikasi antara client dan server.

Client mengirimkan request kepada server, kemudian server memproses permintaan dan mengembalikan response.

HTTP Request terdiri dari method, URL, headers, dan dapat memiliki body. Sementara HTTP Response berisi status code, headers, dan dapat memiliki body.

Pemahaman mengenai request dan response merupakan fondasi penting sebelum mempelajari REST API dan GraphQL.

## 11. Referensi

- [MDN - HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN - HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [MDN - HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)

---

**Status:** Materi 02 - Cara Kerja API

**Repository:** rest-graphql-lab
