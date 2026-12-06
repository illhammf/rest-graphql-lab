# 04 - HTTP Status Codes

## 1. Pengertian HTTP Status Codes

HTTP Status Codes merupakan kode numerik yang dikirimkan oleh server sebagai bagian dari HTTP Response untuk menunjukkan hasil dari pemrosesan request yang dikirimkan oleh client.

Status Code membantu client mengetahui apakah request berhasil, membutuhkan tindakan tambahan, mengalami kesalahan dari sisi client, atau mengalami masalah pada server.

Contohnya:

- 200 OK: Request berhasil diproses.
- 201 Created: Resource berhasil dibuat.
- 400 Bad Request: Request tidak valid.
- 404 Not Found: Resource tidak ditemukan.
- 500 Internal Server Error: Terjadi kesalahan pada server.

Dalam pengembangan API, HTTP Status Codes sangat penting karena membantu client memahami hasil komunikasi tanpa harus menebak berdasarkan isi pesan response.

## 2. Kategori HTTP Status Codes

HTTP Status Codes dibagi menjadi lima kategori utama berdasarkan digit pertamanya.

| Kategori | Rentang | Keterangan |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Success |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client Error |
| 5xx | 500–599 | Server Error |

### A. 1xx - Informational

Kategori ini menunjukkan bahwa server telah menerima bagian awal request dan proses komunikasi masih berlangsung.

Contoh:

- 100 Continue: Client dapat melanjutkan pengiriman request.

### B. 2xx - Success

Kategori ini menunjukkan bahwa request berhasil diterima dan diproses oleh server.

Beberapa status code yang umum digunakan:

| Status Code | Nama | Keterangan |
|---|---|---|
| 200 | OK | Request berhasil |
| 201 | Created | Resource berhasil dibuat |
| 202 | Accepted | Request diterima untuk diproses |
| 204 | No Content | Request berhasil, tanpa response body |

Contoh penggunaan:

- GET /transactions menghasilkan 200 OK.
- POST /transactions menghasilkan 201 Created.
- DELETE /transactions/1 menghasilkan 204 No Content.

### C. 3xx - Redirection

Kategori ini menunjukkan bahwa client perlu melakukan tindakan tambahan untuk menyelesaikan request, biasanya mengikuti pengalihan ke lokasi lain.

Beberapa status code:

| Status Code | Nama | Keterangan |
|---|---|---|
| 301 | Moved Permanently | Resource berpindah secara permanen |
| 302 | Found | Pengalihan sementara |
| 304 | Not Modified | Resource belum berubah berdasarkan kondisi request |

### D. 4xx - Client Error

Kategori ini menunjukkan adanya masalah pada request yang dikirimkan oleh client.

Beberapa status code yang sering digunakan:

| Status Code | Nama | Keterangan |
|---|---|---|
| 400 | Bad Request | Request tidak valid |
| 401 | Unauthorized | Autentikasi diperlukan atau gagal |
| 403 | Forbidden | Client tidak memiliki izin |
| 404 | Not Found | Resource tidak ditemukan |
| 405 | Method Not Allowed | HTTP Method tidak diizinkan |
| 409 | Conflict | Terjadi konflik dengan kondisi resource |
| 415 | Unsupported Media Type | Format media request tidak didukung |
| 422 | Unprocessable Content | Isi request tidak dapat diproses sesuai aturan server |
| 429 | Too Many Requests | Client mengirim terlalu banyak request |

### E. 5xx - Server Error

Kategori ini menunjukkan bahwa server mengalami masalah ketika memproses request yang sebenarnya dapat diterima.

Beberapa status code:

| Status Code | Nama | Keterangan |
|---|---|---|
| 500 | Internal Server Error | Kesalahan internal server |
| 501 | Not Implemented | Fungsionalitas belum didukung |
| 502 | Bad Gateway | Server menerima respons tidak valid dari upstream |
| 503 | Service Unavailable | Layanan sementara tidak tersedia |
| 504 | Gateway Timeout | Upstream tidak memberikan respons tepat waktu |

## 3. Perbedaan Status Code yang Sering Tertukar

Ada beberapa status code yang terlihat mirip, tetapi memiliki arti berbeda.

### A. 200 OK vs 201 Created

**200 OK** digunakan ketika request berhasil diproses.

**201 Created** digunakan ketika request berhasil menghasilkan resource baru.

Contoh:

- Mengambil daftar transaksi: 200 OK.
- Membuat transaksi baru: 201 Created.

### B. 400 Bad Request vs 422 Unprocessable Content

**400 Bad Request** menunjukkan bahwa request memiliki masalah sehingga tidak dapat diproses sebagaimana diminta.

**422 Unprocessable Content** menunjukkan bahwa server memahami format request, tetapi isi atau instruksi di dalamnya tidak dapat diproses sesuai aturan yang berlaku.

Dalam FastAPI, kesalahan validasi request secara default biasanya menghasilkan 422.

### C. 401 Unauthorized vs 403 Forbidden

**401 Unauthorized** berkaitan dengan autentikasi. Client belum memberikan kredensial yang valid atau belum terautentikasi.

**403 Forbidden** berarti server memahami identitas atau request client, tetapi akses ke resource yang diminta tidak diizinkan.

Contoh:

- 401: Pengguna belum login.
- 403: Pengguna sudah login, tetapi tidak memiliki izin mengakses fitur administrator.

### D. 404 Not Found vs 405 Method Not Allowed

**404 Not Found** berarti endpoint atau resource yang diminta tidak ditemukan.

**405 Method Not Allowed** berarti endpoint tersedia, tetapi HTTP Method yang digunakan tidak diizinkan untuk endpoint tersebut.

## 4. Hubungan HTTP Status Codes dengan HTTP Response

HTTP Status Code merupakan bagian dari HTTP Response.

Contoh:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response Body:

```json
{
  "message": "Data berhasil ditemukan",
  "data": {
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000
  }
}
```

Pada contoh tersebut:

- HTTP/1.1 menunjukkan versi protokol.
- 200 merupakan Status Code.
- OK merupakan alasan atau status text.
- Content-Type menunjukkan format response.
- Response Body berisi data yang dikirimkan server.

## 5. Implementasi HTTP Status Codes Menggunakan FastAPI

Sekarang kita praktikkan penggunaan HTTP Status Codes menggunakan FastAPI.

### A. Persiapan Project

Buat folder praktik:

```text
04-http-status-code/
│
├── README.md
│
└── practice/
    └── main.py
```

Buat folder praktik:

```powershell
New-Item -ItemType Directory -Force -Path "00-fundamental/04-http-status-code/practice" | Out-Null
New-Item -ItemType File -Force -Path "00-fundamental/04-http-status-code/practice/main.py" | Out-Null
```

Pastikan FastAPI sudah terinstal:

```bash
pip install "fastapi[standard]"
```

### B. Membuat main.py

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()

transactions = [
    {
        "id": 1,
        "description": "Membeli buku",
        "amount": 50000,
        "type": "expense"
    }
]


@app.get("/transactions")
def get_transactions():
    return {
        "message": "Data berhasil ditemukan",
        "data": transactions
    }


@app.post(
    "/transactions",
    status_code=status.HTTP_201_CREATED
)
def create_transaction(transaction: dict):
    transactions.append(transaction)

    return {
        "message": "Transaksi berhasil ditambahkan",
        "data": transaction
    }


@app.get("/transactions/{transaction_id}")
def get_transaction(transaction_id: int):
    for transaction in transactions:
        if transaction["id"] == transaction_id:
            return {
                "message": "Transaksi ditemukan",
                "data": transaction
            }

    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Transaksi tidak ditemukan"
    )


@app.delete(
    "/transactions/{transaction_id}",
    status_code=status.HTTP_204_NO_CONTENT
)
def delete_transaction(transaction_id: int):
    for transaction in transactions:
        if transaction["id"] == transaction_id:
            transactions.remove(transaction)
            return None

    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Transaksi tidak ditemukan"
    )
```

### C. Menjalankan Server

```bash
fastapi dev main.py
```

Buka Swagger UI:

```text
http://127.0.0.1:8000/docs
```

### D. Menguji Status Codes

Coba beberapa skenario berikut:

| Skenario | Endpoint | Expected Status |
|---|---|---|
| Mengambil semua transaksi | GET /transactions | 200 |
| Menambahkan transaksi | POST /transactions | 201 |
| Mengambil transaksi yang ada | GET /transactions/1 | 200 |
| Mengambil ID yang tidak tersedia | GET /transactions/999 | 404 |
| Menghapus transaksi yang ada | DELETE /transactions/1 | 204 |
| Menghapus ID yang tidak tersedia | DELETE /transactions/999 | 404 |

Catatan: Contoh ini menggunakan list Python sebagai penyimpanan sementara. Data akan kembali ke kondisi awal ketika server dimulai ulang.

## 6. Menggunakan HTTPException

FastAPI menyediakan HTTPException untuk mengembalikan error response dengan HTTP Status Code tertentu.

Contoh:

```python
from fastapi import HTTPException

raise HTTPException(
    status_code=404,
    detail="Data tidak ditemukan"
)
```

Hasil response:

```json
{
  "detail": "Data tidak ditemukan"
}
```

HTTPException dapat digunakan untuk menangani kondisi seperti:

- Resource tidak ditemukan.
- Autentikasi gagal.
- Akses ditolak.
- Request mengalami konflik.

## 7. Mengapa HTTP Status Codes Penting untuk Flutter?

Ketika Flutter berkomunikasi dengan FastAPI, Flutter perlu mengetahui hasil dari setiap request.

Misalnya:

| Status Code | Respons yang dapat dilakukan Flutter |
|---|---|
| 200 | Menampilkan data |
| 201 | Menampilkan konfirmasi berhasil |
| 204 | Memperbarui tampilan tanpa menunggu body |
| 401 | Meminta pengguna melakukan autentikasi |
| 403 | Menampilkan pesan akses ditolak |
| 404 | Menampilkan informasi data tidak ditemukan |
| 422 | Menampilkan informasi validasi |
| 500 | Menampilkan pesan kesalahan server |

Dengan menggunakan Status Codes yang sesuai, frontend dapat menentukan bagaimana aplikasi harus merespons setiap kondisi.

## 8. Kesimpulan

HTTP Status Codes merupakan bagian penting dari HTTP Response yang menunjukkan hasil pemrosesan request oleh server.

Terdapat lima kategori utama, yaitu Informational, Success, Redirection, Client Error, dan Server Error.

Dalam pengembangan REST API menggunakan FastAPI, HTTP Status Codes dapat ditentukan menggunakan parameter status_code dan ditangani menggunakan HTTPException.

Pemahaman mengenai Status Codes membantu developer membangun komunikasi API yang lebih jelas, konsisten, dan mudah ditangani oleh frontend seperti Flutter.

## 9. Referensi

- [MDN - HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [FastAPI - Response Status Code](https://fastapi.tiangolo.com/tutorial/response-status-code/)
- [FastAPI - Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)

---

**Status:** Materi 04 - HTTP Status Codes

**Repository:** rest-graphql-lab
