# 03 - HTTP Methods

## 1. Pengertian HTTP Methods

HTTP Methods merupakan metode atau instruksi yang digunakan oleh client untuk menentukan tindakan yang ingin dilakukan terhadap suatu resource pada server.

HTTP Methods menjadi bagian penting dalam komunikasi HTTP karena membantu server memahami jenis operasi yang diminta oleh client.

Contohnya, ketika aplikasi Flutter ingin mengambil daftar transaksi, Flutter dapat mengirimkan request menggunakan method GET.

Jika Flutter ingin menambahkan transaksi baru, Flutter dapat menggunakan method POST.

HTTP Methods sering digunakan dalam pengembangan REST API.

## 2. Jenis-Jenis HTTP Methods

Terdapat beberapa HTTP Methods yang umum digunakan dalam pengembangan API.

### A. GET

GET digunakan untuk mengambil atau membaca data dari server.

Contoh penggunaan:
- Mengambil daftar pengguna.
- Mengambil daftar transaksi.
- Melihat detail produk.
- Mengambil informasi profil.

Contoh Request:

```http
GET /transactions HTTP/1.1
Host: localhost:8000
Accept: application/json
```

Contoh Response:

```json
{
  "message": "Berhasil mengambil data transaksi",
  "data": [
    {
      "id": 1,
      "description": "Membeli buku",
      "amount": 50000
    }
  ]
}
```

GET tidak digunakan untuk meminta perubahan data pada server.

### B. POST

POST digunakan untuk mengirimkan data kepada server. Salah satu penggunaan umumnya adalah membuat resource baru.

Contoh penggunaan:
- Registrasi pengguna.
- Menambahkan transaksi.
- Membuat produk baru.
- Mengirimkan data formulir.

Contoh Request:

```http
POST /transactions HTTP/1.1
Host: localhost:8000
Content-Type: application/json
```

Request Body:

```json
{
  "description": "Membeli buku",
  "amount": 50000,
  "type": "expense"
}
```

Contoh Response:

```json
{
  "message": "Transaksi berhasil ditambahkan",
  "data": {
    "id": 2,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
  }
}
```

POST dapat digunakan untuk mengirimkan data dan meminta server menjalankan suatu operasi.

### C. PUT

PUT digunakan untuk mengganti representasi suatu resource secara keseluruhan.

Contoh penggunaan:

Mengubah seluruh informasi transaksi yang memiliki ID 2.

Contoh Request:

```http
PUT /transactions/2 HTTP/1.1
Host: localhost:8000
Content-Type: application/json
```

Request Body:

```json
{
  "description": "Membeli buku pemrograman",
  "amount": 75000,
  "type": "expense"
}
```

Contoh Response:

```json
{
  "message": "Transaksi berhasil diperbarui",
  "data": {
    "id": 2,
    "description": "Membeli buku pemrograman",
    "amount": 75000,
    "type": "expense"
  }
}
```

PUT umumnya digunakan ketika client mengirimkan representasi lengkap resource yang ingin diganti.

### D. PATCH

PATCH digunakan untuk memperbarui sebagian informasi dari suatu resource.

Misalnya, kita hanya ingin mengubah nominal transaksi tanpa mengubah deskripsi dan jenis transaksi.

Contoh Request:

```http
PATCH /transactions/2 HTTP/1.1
Host: localhost:8000
Content-Type: application/json
```

Request Body:

```json
{
  "amount": 80000
}
```

Contoh Response:

```json
{
  "message": "Nominal transaksi berhasil diperbarui",
  "data": {
    "id": 2,
    "description": "Membeli buku pemrograman",
    "amount": 80000,
    "type": "expense"
  }
}
```

Dengan PATCH, client cukup mengirimkan bagian data yang ingin diperbarui.

### E. DELETE

DELETE digunakan untuk menghapus suatu resource dari server.

Contoh penggunaan:
- Menghapus transaksi.
- Menghapus akun pengguna.
- Menghapus kategori.
- Menghapus produk.

Contoh Request:

```http
DELETE /transactions/2 HTTP/1.1
Host: localhost:8000
```

Contoh Response:

```json
{
  "message": "Transaksi berhasil dihapus"
}
```

Server dapat memberikan response dengan status 204 No Content apabila penghapusan berhasil dan tidak perlu mengirimkan response body.

## 3. Perbandingan HTTP Methods

| Method | Fungsi | Contoh |
|---|---|---|
| GET | Mengambil data | Melihat transaksi |
| POST | Mengirim data atau membuat resource | Menambah transaksi |
| PUT | Mengganti seluruh representasi resource | Mengganti seluruh data transaksi |
| PATCH | Memperbarui sebagian resource | Mengubah nominal transaksi |
| DELETE | Menghapus resource | Menghapus transaksi |

## 4. Hubungan HTTP Methods dengan CRUD

CRUD merupakan singkatan dari:

- Create: Membuat data.
- Read: Membaca data.
- Update: Memperbarui data.
- Delete: Menghapus data.

Dalam REST API, HTTP Methods sering dipetakan dengan operasi CRUD.

| Operasi CRUD | HTTP Method | Contoh Endpoint |
|---|---|---|
| Create | POST | /transactions |
| Read | GET | /transactions |
| Update | PUT / PATCH | /transactions/1 |
| Delete | DELETE | /transactions/1 |

Perlu dipahami bahwa CRUD dan HTTP Methods bukan hal yang sama.

CRUD menggambarkan operasi pengelolaan data, sedangkan HTTP Methods merupakan metode komunikasi HTTP yang digunakan untuk menyampaikan tindakan kepada server.

## 5. Mengenal Resource dan Endpoint

Dalam REST API, resource merupakan objek atau sumber daya yang disediakan oleh server.

Contohnya:
- Users.
- Transactions.
- Products.
- Categories.

Setiap resource dapat memiliki endpoint tertentu.

Contoh:

```text
GET     /transactions
GET     /transactions/1
POST    /transactions
PUT     /transactions/1
PATCH   /transactions/1
DELETE  /transactions/1
```

Penjelasan:

- GET /transactions: Mengambil seluruh transaksi.
- GET /transactions/1: Mengambil transaksi dengan ID 1.
- POST /transactions: Membuat transaksi baru.
- PUT /transactions/1: Mengganti representasi transaksi ID 1.
- PATCH /transactions/1: Memperbarui sebagian data transaksi ID 1.
- DELETE /transactions/1: Menghapus transaksi ID 1.

## 6. Mengenal Idempotency dan Safety

Selain fungsi setiap method, terdapat dua konsep penting dalam HTTP.

### A. Safe Method

Safe Method merupakan method yang dirancang untuk tidak meminta perubahan terhadap state resource pada server.

Contohnya:
- GET
- HEAD
- OPTIONS

Misalnya, ketika client melakukan GET /transactions, server memberikan daftar transaksi tanpa meminta perubahan pada data tersebut.

### B. Idempotent Method

Idempotent berarti beberapa request yang identik memiliki efek yang sama terhadap state resource di server seperti satu request saja.

Contoh method yang bersifat idempotent:

- GET
- PUT
- DELETE
- HEAD
- OPTIONS

POST umumnya tidak idempotent, sedangkan PATCH bergantung pada operasi yang diterapkan.

Contoh:

Jika client mengirimkan PUT dengan representasi data yang sama beberapa kali, hasil akhir resource seharusnya tetap sama.

Sementara itu, mengirim POST untuk membuat transaksi beberapa kali dapat menghasilkan beberapa transaksi baru.

## 7. Praktik HTTP Methods Menggunakan FastAPI

Setelah memahami teori, kita dapat mencoba mengimplementasikan HTTP Methods menggunakan FastAPI.

Pada tahap ini kita belum membutuhkan database. Data akan disimpan sementara menggunakan list Python.

### A. Instalasi FastAPI

```bash
pip install "fastapi[standard]"
```

### B. Membuat File main.py

```python
from fastapi import FastAPI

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
    return transactions


@app.post("/transactions")
def create_transaction(transaction: dict):
    transactions.append(transaction)
    return {
        "message": "Transaksi berhasil ditambahkan",
        "data": transaction
    }


@app.put("/transactions/{transaction_id}")
def update_transaction(transaction_id: int, transaction: dict):
    for index, item in enumerate(transactions):
        if item["id"] == transaction_id:
            transactions[index] = transaction
            return {
                "message": "Transaksi berhasil diperbarui",
                "data": transaction
            }

    return {"message": "Transaksi tidak ditemukan"}


@app.patch("/transactions/{transaction_id}")
def patch_transaction(transaction_id: int, data: dict):
    for item in transactions:
        if item["id"] == transaction_id:
            item.update(data)
            return {
                "message": "Transaksi berhasil diperbarui",
                "data": item
            }

    return {"message": "Transaksi tidak ditemukan"}


@app.delete("/transactions/{transaction_id}")
def delete_transaction(transaction_id: int):
    for item in transactions:
        if item["id"] == transaction_id:
            transactions.remove(item)
            return {"message": "Transaksi berhasil dihapus"}

    return {"message": "Transaksi tidak ditemukan"}
```

Catatan: Contoh di atas merupakan implementasi edukatif untuk memahami HTTP Methods. Pada aplikasi sebenarnya, kita perlu menggunakan validasi data, model Pydantic, penanganan error HTTP, dan pengelolaan resource yang lebih baik.

### C. Menjalankan Server

```bash
fastapi dev main.py
```

Server akan berjalan pada alamat lokal yang ditampilkan oleh terminal.

### D. Menguji API

FastAPI menyediakan dokumentasi interaktif melalui Swagger UI.

Buka:

```text
http://127.0.0.1:8000/docs
```

Kita dapat mencoba:
- GET untuk mengambil transaksi.
- POST untuk menambahkan transaksi.
- PUT untuk mengganti transaksi.
- PATCH untuk memperbarui sebagian data.
- DELETE untuk menghapus transaksi.

Karena menggunakan penyimpanan in-memory, data akan kembali ke kondisi awal ketika server dimulai ulang.

## 8. Kesimpulan

HTTP Methods merupakan bagian penting dalam komunikasi API karena menentukan tindakan yang ingin dilakukan client terhadap resource di server.

GET digunakan untuk mengambil data, POST untuk mengirimkan data atau membuat resource, PUT untuk mengganti representasi resource, PATCH untuk memperbarui sebagian resource, dan DELETE untuk menghapus resource.

Pemahaman HTTP Methods akan menjadi fondasi dalam mempelajari REST API menggunakan FastAPI.

Selain itu, konsep ini juga membantu memahami bagaimana operasi data dilakukan melalui komunikasi HTTP.

## 9. Referensi

- [MDN - HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN - GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET)
- [MDN - POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST)
- [MDN - PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT)
- [MDN - PATCH](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PATCH)
- [MDN - DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/DELETE)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)

---

**Status:** Materi 03 - HTTP Methods

**Repository:** rest-graphql-lab
