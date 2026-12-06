# 05 - Format JSON

## 1. Pengertian JSON

JSON merupakan singkatan dari **JavaScript Object Notation**.

JSON adalah format pertukaran data yang ringan dan digunakan untuk menyimpan serta mengirimkan informasi antara berbagai sistem.

JSON memiliki struktur yang mudah dibaca manusia dan mudah diproses oleh komputer.

Meskipun berasal dari JavaScript, JSON tidak terbatas pada JavaScript. JSON dapat digunakan oleh berbagai bahasa pemrograman, seperti:

- Python
- Dart
- Java
- PHP
- JavaScript
- C#
- Go

Dalam pengembangan aplikasi mobile, JSON sering digunakan sebagai format data yang dikirimkan oleh backend kepada frontend melalui API.

Contohnya, FastAPI dapat mengirimkan data JSON kepada aplikasi Flutter.

## 2. Mengapa JSON Digunakan?

JSON banyak digunakan dalam pengembangan API karena memiliki beberapa kelebihan:

1. **Ringan:** Struktur datanya relatif sederhana sehingga cocok untuk pertukaran data melalui jaringan.
2. **Mudah dibaca:** Formatnya dapat dibaca dan dipahami manusia.
3. **Mudah diproses:** Banyak bahasa pemrograman menyediakan dukungan untuk membaca dan membuat JSON.
4. **Lintas platform:** Dapat digunakan oleh berbagai sistem dan teknologi.
5. **Struktur fleksibel:** Mendukung object, array, dan berbagai tipe nilai.

JSON merupakan salah satu format representasi data yang umum digunakan dalam REST API.

Namun, GraphQL juga sering menggunakan JSON sebagai format pertukaran data melalui HTTP.

## 3. Struktur Dasar JSON

JSON memiliki dua struktur utama:

### A. JSON Object

Object merupakan kumpulan pasangan key-value yang ditulis menggunakan tanda kurung kurawal `{}`.

Contoh:

```json
{
  "name": "Ilham",
  "age": 20,
  "major": "Informatika"
}
```

Penjelasan:

- `name` merupakan key.
- `Ilham` merupakan value.
- `age` merupakan key.
- `20` merupakan value.
- `major` merupakan key.
- `Informatika` merupakan value.

Setiap pasangan key-value dipisahkan menggunakan koma.

### B. JSON Array

Array merupakan kumpulan nilai yang ditulis menggunakan tanda kurung siku `[]`.

Contoh:

```json
[
  "Flutter",
  "Python",
  "FastAPI",
  "GraphQL"
]
```

Array dapat berisi berbagai nilai dengan tipe yang berbeda.

Contoh:

```json
[
  100,
  "Belajar API",
  true,
  null
]
```

Array juga dapat berisi object.

Contoh:

```json
{
  "transactions": [
    {
      "id": 1,
      "description": "Membeli buku"
    },
    {
      "id": 2,
      "description": "Membeli makanan"
    }
  ]
}
```

## 4. Tipe Data dalam JSON

JSON mendukung enam jenis tipe nilai utama.

| Tipe Data | Contoh | Keterangan |
|---|---|---|
| String | `"Ilham"` | Teks |
| Number | `100` | Angka |
| Object | `{"id": 1}` | Kumpulan key-value |
| Array | `[1, 2, 3]` | Kumpulan nilai |
| Boolean | `true` | Nilai benar atau salah |
| Null | `null` | Tidak memiliki nilai |

### A. String

String digunakan untuk menyimpan teks dan harus menggunakan tanda kutip ganda.

```json
{
  "name": "Ilham Firmansyah"
}
```

### B. Number

Number digunakan untuk menyimpan angka, baik bilangan bulat maupun desimal.

```json
{
  "age": 20,
  "balance": 150000.50
}
```

JSON tidak membedakan tipe integer dan float secara eksplisit.

### C. Boolean

Boolean hanya memiliki dua nilai:

- true
- false

Contoh:

```json
{
  "is_active": true,
  "is_verified": false
}
```

### D. Null

Null digunakan untuk menunjukkan bahwa suatu nilai tidak tersedia atau kosong.

Contoh:

```json
{
  "phone_number": null
}
```

### E. Object

Object digunakan untuk mengelompokkan beberapa informasi berdasarkan key-value.

```json
{
  "user": {
    "name": "Ilham",
    "major": "Informatika"
  }
}
```

### F. Array

Array digunakan untuk menyimpan sekumpulan nilai.

```json
{
  "skills": [
    "Python",
    "Flutter",
    "FastAPI"
  ]
}
```

## 5. Mengenal Nested JSON

Nested JSON merupakan struktur JSON yang memiliki object atau array di dalam object atau array lainnya.

Contoh:

```json
{
  "user": {
    "id": 1,
    "name": "Ilham",
    "profile": {
      "major": "Informatika",
      "university": "Universitas Esa Unggul"
    }
  },
  "transactions": [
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

Pada contoh tersebut:

- `user` merupakan object.
- `profile` merupakan object di dalam object.
- `transactions` merupakan array.
- Setiap transaksi merupakan object di dalam array.

Nested JSON sangat berguna ketika API perlu mengirimkan data yang memiliki hubungan atau struktur bertingkat.

## 6. Aturan Penulisan JSON

JSON memiliki aturan penulisan yang perlu diperhatikan.

### A. Menggunakan Double Quotes

Key dan string harus menggunakan tanda kutip ganda.

Benar:

```json
{
  "name": "Ilham"
}
```

Salah:

```text
{
  'name': 'Ilham'
}
```

### B. Menggunakan Koma

Setiap pasangan key-value dipisahkan menggunakan koma, kecuali elemen terakhir.

Benar:

```json
{
  "name": "Ilham",
  "age": 20
}
```

Salah:

```text
{
  "name": "Ilham",
  "age": 20,
}
```

### C. Key Harus Berupa String

Key dalam JSON harus berupa string.

### D. Tidak Mendukung Komentar

JSON standar tidak mendukung komentar seperti `//` atau `/* */`.

### E. Tidak Mendukung Trailing Comma

Elemen terakhir object maupun array tidak boleh diikuti koma tambahan.

## 7. JSON dalam Komunikasi API

JSON sering digunakan sebagai format pertukaran data antara client dan server.

Misalnya aplikasi Flutter ingin menambahkan transaksi baru.

### A. Client Mengirim Request

```http
POST /transactions HTTP/1.1
Content-Type: application/json
```

Request Body:

```json
{
  "description": "Membeli makanan",
  "amount": 25000,
  "type": "expense"
}
```

### B. Server Memproses Data

FastAPI menerima JSON, kemudian memproses data yang dikirimkan client.

### C. Server Mengirim Response

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

Response Body:

```json
{
  "message": "Transaksi berhasil ditambahkan",
  "data": {
    "id": 1,
    "description": "Membeli makanan",
    "amount": 25000,
    "type": "expense"
  }
}
```

Dengan demikian, JSON menjadi format yang digunakan untuk mengirimkan informasi antara Flutter dan FastAPI.

## 8. JSON dalam Python

Python menyediakan module bawaan bernama `json` untuk bekerja dengan JSON.

### A. Import Module

```python
import json
```

### B. Serialization

Serialization merupakan proses mengubah objek Python menjadi representasi JSON.

Contoh:

```python
import json

transaction = {
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
}

json_data = json.dumps(transaction, indent=4)

print(json_data)
```

Output:

```json
{
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
}
```

### C. Deserialization

Deserialization merupakan proses mengubah string JSON menjadi objek Python.

Contoh:

```python
import json

json_data = '''
{
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
}
'''

transaction = json.loads(json_data)

print(transaction["description"])
print(transaction["amount"])
```

Output:

```text
Membeli buku
50000
```

### D. Perbedaan dumps dan loads

| Method | Fungsi |
|---|---|
| json.dumps() | Python Object menjadi string JSON |
| json.loads() | String JSON menjadi Python Object |
| json.dump() | Menulis JSON ke file |
| json.load() | Membaca JSON dari file |

## 9. JSON dalam FastAPI

FastAPI mendukung penerimaan dan pengiriman JSON secara langsung.

Contoh:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Transaction(BaseModel):
    id: int
    description: str
    amount: float
    type: str


@app.post("/transactions")
def create_transaction(transaction: Transaction):
    return {
        "message": "Transaksi berhasil diterima",
        "data": transaction
    }
```

Penjelasan:

- `BaseModel` digunakan untuk mendefinisikan struktur data.
- `Transaction` merupakan model yang menentukan bentuk data.
- FastAPI membaca request body dan melakukan validasi menggunakan model tersebut.
- FastAPI mengubah hasil response menjadi JSON.

Contoh Request Body:

```json
{
  "id": 1,
  "description": "Membeli buku",
  "amount": 50000,
  "type": "expense"
}
```

## 10. JSON dalam Flutter dan Dart

Flutter menggunakan bahasa pemrograman Dart.

Dart menyediakan beberapa mekanisme untuk bekerja dengan JSON, salah satunya melalui module `dart:convert`.

### A. Import Library

```dart
import 'dart:convert';
```

### B. Decoding JSON

Decoding merupakan proses mengubah string JSON menjadi objek Dart.

```dart
import 'dart:convert';

void main() {
  String jsonData = '''
  {
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
  }
  ''';

  Map<String, dynamic> transaction = jsonDecode(jsonData);

  print(transaction["description"]);
  print(transaction["amount"]);
}
```

Output:

```text
Membeli buku
50000
```

### C. Encoding JSON

Encoding merupakan proses mengubah objek Dart menjadi string JSON.

```dart
import 'dart:convert';

void main() {
  Map<String, dynamic> transaction = {
    "id": 1,
    "description": "Membeli buku",
    "amount": 50000,
    "type": "expense"
  };

  String jsonData = jsonEncode(transaction);

  print(jsonData);
}
```

### D. Perbedaan jsonEncode dan jsonDecode

| Method | Fungsi |
|---|---|
| jsonEncode() | Objek Dart menjadi string JSON |
| jsonDecode() | String JSON menjadi objek Dart |

## 11. Perbandingan JSON pada Python dan Dart

Walaupun Python dan Dart merupakan bahasa pemrograman yang berbeda, keduanya dapat menggunakan format JSON yang sama.

| Kebutuhan | Python | Dart |
|---|---|---|
| Import | `import json` | `import 'dart:convert'` |
| Encoding | `json.dumps()` | `jsonEncode()` |
| Decoding | `json.loads()` | `jsonDecode()` |
| Object | `dict` | `Map` |
| Array | `list` | `List` |

Inilah salah satu alasan JSON banyak digunakan dalam komunikasi API lintas teknologi.

FastAPI dapat menghasilkan JSON menggunakan Python, kemudian Flutter dapat membaca JSON tersebut menggunakan Dart.

## 12. Praktik Pembelajaran

Pada bagian ini, kita akan mencoba memahami JSON melalui beberapa latihan sederhana.

### Praktik 1 - Membuat JSON

Buat sebuah JSON yang memiliki informasi:

- ID pengguna.
- Nama pengguna.
- Email.
- Status aktif.
- Daftar keahlian.

### Praktik 2 - Nested JSON

Buat JSON yang memiliki struktur:

- Informasi pengguna.
- Informasi pendidikan.
- Daftar mata kuliah.
- Daftar nilai.

### Praktik 3 - Serialization Python

Buat dictionary Python kemudian ubah menjadi string JSON menggunakan `json.dumps()`.

### Praktik 4 - Deserialization Python

Ambil string JSON kemudian ubah menjadi dictionary Python menggunakan `json.loads()`.

### Praktik 5 - JSON Flutter

Buat sebuah Map Dart, kemudian lakukan encoding dan decoding menggunakan `jsonEncode()` dan `jsonDecode()`.

## 13. Kesimpulan

JSON merupakan format pertukaran data yang banyak digunakan dalam pengembangan aplikasi dan API.

JSON memiliki dua struktur utama, yaitu Object dan Array, serta mendukung enam tipe nilai: String, Number, Boolean, Null, Object, dan Array.

Python dan Dart sama-sama mendukung JSON sehingga keduanya dapat bertukar data melalui API.

Dalam pembelajaran REST API dan GraphQL, JSON akan menjadi salah satu format penting yang perlu dipahami sebelum melakukan integrasi antara FastAPI dan Flutter.

## 14. Referensi

- [JSON Official Website](https://www.json.org/json-en.html)
- [MDN - JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
- [Python - json Documentation](https://docs.python.org/3/library/json.html)
- [FastAPI - Request Body](https://fastapi.tiangolo.com/tutorial/body/)
- [Dart - dart:convert](https://api.dart.dev/dart-convert/dart-convert-library.html)

---

**Status:** Materi 05 - Format JSON

**Repository:** rest-graphql-lab