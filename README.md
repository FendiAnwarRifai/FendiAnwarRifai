# Dokumentasi Project: TableLink Backoffice Portal

Selamat datang! Dokumentasi ini dibuat secara ramah pemula untuk membantu Anda memahami struktur project, hubungan antar file, dan cara menjalankannya secara mendetail.

---

## 💡 Penjelasan Singkat Mengenai Teknologi yang Digunakan

### 1. Backend (Golang - Super Simple & Flat)
Backend Golang ini telah disederhanakan agar rata (*flat*) seperti Express.js. Tidak ada lagi arsitektur berlapis (Clean Architecture) yang memisahkan file secara berlebihan.
- **Fiber Server (`cmd/api/main.go`)**: Berjalan di port `3000`. Berisi semua rute HTTP REST API, logika bisnis/validasi, dan query database PostgreSQL secara langsung dalam satu file.
- **gRPC Server (`cmd/grpc/main.go`)**: Berjalan di port `50051`. Berisi logika internal untuk mengelola relasi bahan makanan (tabel `tm_item_ingredient`) langsung menggunakan query SQL.

### 2. Frontend (Vue 3 + JavaScript Murni)
Frontend dibangun menggunakan **Vue 3** dan **JavaScript murni** (tanpa menggunakan TypeScript).
- Seluruh pemanggilan API backend dilakukan langsung menggunakan **Axios** di dalam komponen Vue (`.vue`).
- Tidak ada file bertipe `.ts` (TypeScript) atau folder berbelit-belit untuk mempermudah Anda mempelajari kodenya secara langsung.

---

## 📖 Kamus & Penjelasan Kode Golang bagi Pemula

Bila Anda memiliki pengetahuan pemula (0 di Golang), bagian ini akan menjelaskan simbol, kata kunci, dan paket yang digunakan.

### 1. Arti Simbol & Sintaks Khusus Golang

| Simbol / Sintaks | Apa Itu? | Contoh & Padanan di JavaScript |
| :--- | :--- | :--- |
| **`:=`** | **Short Variable Declaration**.<br>Membuat variabel baru sekaligus mengisi nilainya tanpa perlu mengetik tipe data. | Di JS: `let nama = "Budi"`<br>Di Go: `nama := "Budi"` |
| **`!=`** | **Not Equal** (Tidak Sama Dengan). | Sama seperti di JS (`!==` atau `!=`). |
| **`+=`** | **Addition Assignment**.<br>Menambahkan nilai baru ke variabel yang sudah ada. | Sama seperti di JS (`x += 5`). |
| **`[]interface{}`** | **Slice of Any** (Array Dinamis).<br>Daftar yang bisa menampung data tipe apa saja (angka, teks, boolean, dll). | Di JS: `let params = []`<br>Di Go: `var params []interface{}` |
| **`strconv.Atoi`** | **String Conversion (ASCII to Integer)**.<br>Mengubah teks angka menjadi angka asli (*integer*). | Di JS: `parseInt("10")`<br>Di Go: `strconv.Atoi("10")` |
| **`c *fiber.Ctx`** | **Fiber Context Pointer**.<br>Objek penampung data request dari browser dan response dari server. | Di Express: Gabungan antara parameter `req` dan `res`. Tanda `*` menandakan *Pointer* (mengakses alamat memori langsung agar cepat). |

---

### 2. Penjelasan Paket yang Di-import (`import`)

#### 📦 Paket Standar Bawaan Golang:
- **`context`**: Digunakan untuk mengontrol durasi waktu request (timeout) agar database tidak menggantung lama jika server sibuk.
- **`errors`**: Untuk memanipulasi pesan error (misal membuat pesan error kustom).
- **`fmt`**: Singkatan dari *Format*. Digunakan untuk memformat tulisan atau menggabungkan string (seperti `fmt.Sprintf`).
- **`log`**: Untuk mencetak catatan log aktivitas server ke terminal.
- **`os`**: Singkatan dari *Operating System*. Digunakan untuk mengambil setelan dari sistem komputer (seperti file `.env` lewat `os.Getenv`).
- **`strconv`**: Singkatan dari *String Conversion*. Berisi fungsi untuk mengubah tipe data dari/ke string.
- **`strings`**: Kumpulan fungsi untuk mengolah string (misal mengecilkan huruf lewat `strings.ToLower`).
- **`time`**: Untuk mendapatkan waktu sekarang (`time.Now()`) yang diisi ke kolom `created_at` atau `updated_at`.

#### 📦 Paket Pihak Ketiga (Eksternal):
- **`backend/pb`**: Hasil kompilasi gRPC internal Anda sendiri agar Fiber bisa berkomunikasi dengan gRPC Server.
- **`github.com/gofiber/fiber/v2`**: Framework web untuk Golang (sangat mirip dengan Express.js milik Node.js).
- **`github.com/google/uuid`**: Generator kode unik otomatis (*UUID*) untuk ID Bahan dan Menu.
- **`github.com/jackc/pgx/v5`**: Pustaka (*driver*) untuk menghubungkan dan melakukan query SQL ke database PostgreSQL.
- **`github.com/joho/godotenv`**: Paket untuk membaca setelan database dari file `.env`.
- **`google.golang.org/grpc`**: Paket utama framework gRPC dari Google.

---

## 🛠️ Apa itu gRPC dan Kenapa Digunakan?

### 1. Analogi Perbandingan Sederhana
- **REST API (Fiber)**: Jembatan komunikasi antara **Browser (Frontend)** dan **Server API Backend**. (Menggunakan format teks JSON).
- **gRPC**: Jembatan komunikasi internal super cepat antara **Server dengan Server** (Server API ke Server Relasi Database). (Menggunakan transmisi biner yang sangat efisien).

### 2. Kenapa Digunakan di Sini?
Berdasarkan persyaratan tes coding, hubungan data antar-tabel (tabel relasi `tm_item_ingredient`) wajib dikelola secara terpisah menggunakan **gRPC**.
Oleh karena itu, backend Anda dipecah menjadi 2 server mandiri:
1. **Fiber Server (Port 3000)**: Server utama yang melayani request dari website (frontend).
2. **gRPC Server (Port 50051)**: Server khusus yang hanya bertugas melayani query relasi Item-Ingredient.

### 3. Alur Kerja Nyata
Misalnya, saat website meminta daftar Menu Makanan (Item):
1. **Browser (Frontend)** memanggil Fiber Server: *"Tolong ambilkan daftar Item."*
2. **Fiber Server (Port 3000)** mengambil data dasar Item dari database (Nama dan Harga).
3. Karena informasi Bahan (*Ingredient*) berada di bawah naungan gRPC, Fiber Server menelpon gRPC Server: *"Bro gRPC (Port 50051), tolong carikan list ID Bahan untuk Item ini."*
4. **gRPC Server** mencari data relasi di tabel `tm_item_ingredient` di database, lalu mengirimkan jawabannya ke Fiber Server.
5. **Fiber Server** menyatukan info Item + Bahan tersebut, lalu mengirimkannya kembali ke Browser Anda sebagai JSON.

---

## 📝 Panduan Menambah Tabel / Kolom Baru di Golang (Raw SQL)

Di Node.js/Express, ORM bisa memetakan kolom baru secara otomatis. Namun, karena project Golang ini menggunakan query manual (**Raw SQL**) demi kecepatan performa, Anda wajib memperbarui **3 bagian** di backend jika ada kolom baru di database.

### 💡 Contoh Kasus:
Misalnya Anda ingin menambahkan kolom baru bernama **`description`** (Tipe data text/string) di tabel `tm_ingredient`.

#### Langkah 1: Tambahkan di dalam `type Ingredient struct`
Masukkan variabel baru beserta tag JSON di struct `Ingredient` di file `cmd/api/main.go`:
```go
type Ingredient struct {
	UUID        uuid.UUID  `json:"uuid"`
	Name        string     `json:"name"`
	CauseAlergy bool       `json:"cause_alergy"`
	Type        int        `json:"type"`
	Status      int        `json:"status"`
	Description string     `json:"description"` // <-- TAMBAHKAN KOLOM BARU DI SINI
	CreatedAt   *time.Time `json:"created_at"`
	UpdatedAt   *time.Time `json:"updated_at"`
	DeletedAt   *time.Time `json:"deleted_at,omitempty"`
}
```

#### Langkah 2: Perbarui Query SQL (`SELECT`)
Cari baris query SQL terkait, lalu tambahkan kolom baru tersebut ke daftar kolom yang di-select:
```go
// Sebelum: SELECT uuid, name, cause_alergy...
// Sesudah:
query := `SELECT uuid, name, cause_alergy, type, status, description, created_at, updated_at, deleted_at FROM tm_ingredient WHERE deleted_at IS NULL`
```

#### Langkah 3: Perbarui Bagian `Scan` Data
Tambahkan alamat variabel struct baru Anda (`&ing.Description`) di fungsi `Scan` agar datanya bisa dimasukkan dari database ke program:
```go
// Sebelum: err := rows.Scan(&ing.UUID, &ing.Name, ...)
// Sesudah:
err := rows.Scan(&ing.UUID, &ing.Name, &ing.CauseAlergy, &ing.Type, &ing.Status, &ing.Description, &ing.CreatedAt, &ing.UpdatedAt, &ing.DeletedAt)
```

---

## 🔄 Pemetaan Konsep: Express.js vs Golang Fiber

Bagi Anda yang terbiasa menggunakan Express.js, berikut adalah pemetaan padanan konsepnya di Golang Fiber:

| Konsep di Express.js | Padanan di Golang Fiber (di `cmd/api/main.go`) | Keterangan |
| :--- | :--- | :--- |
| **Model** (Mongoose / Sequelize) | **Struct**, contoh:<br>`type Ingredient struct { ... }` | Mendefinisikan kolom database dan tag format JSON. |
| **Router** (`app.get(...)`) | **Fiber Router**, contoh:<br>`api.Get("/ingredients", getIngredients)` | Mendaftarkan path URL ke fungsi penangan (*handler*). |
| **Controller** / **Handler** (`(req, res) => { ... }`) | **Handler Function**, contoh:<br>`func getIngredients(c *fiber.Ctx) error` | Mengambil input parameter, berinteraksi dengan DB, dan merespon JSON. |
| **`req.query`** (Query Params) | **`c.Query("nama_param")`** | Mengambil query parameter dari URL. |
| **`req.params`** (URL Params) | **`c.Params("nama_param")`** | Mengambil parameter dinamis dari path URL. |
| **`req.body`** (Request Body) | **`c.BodyParser(&dest)`** | Membaca data JSON yang dikirimkan di body request. |
| **`res.json(data)`** (Send JSON) | **`return c.JSON(data)`** | Mengirimkan respon berformat JSON ke browser. |

---

## 📁 Struktur Folder dan Kegunaan File

### 📂 Bagian Backend (`/backend`)
Sangat ringkas dan mudah dipahami:

- **`proto/relation.proto`**: Tempat mendefinisikan kontrak data gRPC.
- **`pb/`**: Folder hasil kompilasi file proto.
- **`cmd/grpc/main.go`**: Seluruh server gRPC dan query database relasi dikumpulkan di file tunggal ini.
- **`cmd/api/main.go`**: Seluruh server REST API Fiber, validasi keunikan nama, dan query database CRUD diletakkan di file tunggal ini.
- **`.env`**: File konfigurasi database PostgreSQL dan port server.

---

### 📂 Bagian Frontend (`/frontend`)
Menggunakan struktur Vue 3 standar yang sangat ringkas:

- **`src/presentation/views/`** (Tampilan Utama):
  - `IngredientsView.vue`: Halaman bahan makanan.
  - `ItemsView.vue`: Halaman menu item.
- **`src/App.vue`**: Layout utama web (sidebar).
- **`src/main.js`**: Pintu masuk utama Vue.
- **`src/style.css`**: Pengaturan tema warna gelap (*dark mode*) dan TailwindCSS.

---

## 🚀 Cara Menjalankan Project

### Langkah 1: Setup Database
1. Pastikan PostgreSQL di Laragon Anda menyala.
2. Buat database baru bernama `testdb` (sesuai isi file `.env`).
3. Import file [tablelink-test.sql](file:///d:/Project%20APP/TES/tablelink-test.sql) ke dalam database `testdb` tersebut.

### Langkah 2: Jalankan gRPC Server (Backend)
1. Buka terminal baru, masuk ke folder `/backend`.
2. Jalankan perintah:
   ```bash
   go run cmd/grpc/main.go
   ```
3. Server gRPC akan berjalan di port `50051`.

### Langkah 3: Jalankan HTTP REST Server (Backend)
1. Buka terminal baru lagi, masuk ke folder `/backend`.
2. Jalankan perintah:
   ```bash
   go run cmd/api/main.go
   ```
3. Server REST API akan berjalan di port `3000`.

### Langkah 4: Jalankan Website Vue 3 (Frontend)
1. Buka terminal baru, masuk ke folder `/frontend`.
2. Install modul pendukung:
   ```bash
   npm install
   ```
3. Jalankan server website:
   ```bash
   npm run dev
   ```
4. Buka tautan `http://localhost:5173/` di browser Anda.
