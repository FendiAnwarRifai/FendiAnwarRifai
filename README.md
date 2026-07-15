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

## 🛠️ Apa itu gRPC dan Kenapa Digunakan?

Bagi Anda yang masih bingung mengenai fungsi gRPC di project ini, berikut penjelasannya:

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

## 🔄 Pemetaan Konsep: Express.js vs Golang Fiber

Bagi Anda yang terbiasa menggunakan Express.js, berikut adalah pemetaan padanan konsepnya di Golang Fiber:

| Konsep di Express.js | Padanan di Golang Fiber (di `cmd/api/main.go`) | Keterangan |
| :--- | :--- | :--- |
| **Model** (Mongoose / Sequelize) | **Struct**, contoh:<br>`type Ingredient struct { ... }` | Mendefinisikan kolom database dan tag format JSON. |
| **Router** (`app.get(...)`) | **Fiber Router**, contoh:<br>`api.Get("/ingredients", fetchIngredients)` | Mendaftarkan path URL ke fungsi penangan (*handler*). |
| **Controller** / **Handler** (`(req, res) => { ... }`) | **Handler Function**, contoh:<br>`func fetchIngredients(c *fiber.Ctx) error` | Mengambil input parameter, berinteraksi dengan DB, dan merespon JSON. |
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
