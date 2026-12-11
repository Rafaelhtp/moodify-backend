# moodify-backend

**moodify-backend** adalah REST API untuk **Moodify**, aplikasi jurnal mood harian. Pengguna dapat mencatat mood dan tingkat energi setiap hari, melampirkan gambar, melihat statistik mingguan, dan mendapatkan rekomendasi lagu sesuai mood.

- **Frontend:** [github.com/Rafaelhtp/moodify-frontend](https://github.com/Rafaelhtp/moodify-frontend)
- **Live API URL:** `https://<nama-service>.onrender.com` / `https://<nama-service>.up.railway.app` _(isi setelah deployment ke Render/Railway)_

## 1. Tech Stack

| Bagian | Teknologi |
| :--- | :--- |
| Runtime | Node.js 22+ |
| Framework Web | Express.js 4 |
| Database | Turso / libSQL melalui `@libsql/client` |
| Autentikasi | JWT (`jsonwebtoken`, berlaku 7 hari) dan `bcryptjs` untuk hash password |
| Validasi & Upload | `express-validator`, `multer` v2 (JPG/PNG/WEBP, maks. 2 MB), `uuid` |
| Testing | Vitest + coverage V8 |

## 2. Arsitektur

```
Client (moodify-frontend)
        │  HTTP/JSON, Authorization: Bearer <JWT>
        ▼
src/server.js      → memuat .env, validasi JWT_SECRET, menunggu DB siap, menjalankan server
src/app.js         → konfigurasi Express: header keamanan, CORS, body parser, static /uploads,
                     registrasi route, handler 404, error handler global
src/middleware.js  → authMiddleware (verifikasi JWT), uploadSingle (multer), validate,
                     asyncHandler, errorHandler
src/routes/        → auth.js, moods.js, entries.js, songs.js, stats.js
src/db.js          → client @libsql/client; menjalankan schema.sql lalu seed.js saat start
        │
        ▼
Turso / libSQL (tabel: users, moods, entries, songs)
```

Catatan desain:

- **Async penuh**: seluruh query memakai `await db.execute(...)` dari `@libsql/client`, dibungkus `asyncHandler` sehingga error diteruskan ke `errorHandler`.
- **Skema & seed otomatis**: `schema.sql` dan data demo (mood, lagu, akun demo) dibuat saat server pertama kali terhubung ke database.
- **Isolasi data**: entri jurnal dan statistik selalu difilter berdasarkan `user_id` dari token JWT, sehingga pengguna hanya dapat mengakses datanya sendiri.
- **Format respons seragam**: `{ success, data, message, errors }`.

## 3. Konfigurasi `.env`

Salin template lalu isi nilainya:

```bash
cp .env.example .env      # macOS / Linux
copy .env.example .env    # Windows
```

| Variabel | Wajib | Keterangan |
| :--- | :---: | :--- |
| `JWT_SECRET` | **Ya** | Secret untuk menandatangani dan memverifikasi token JWT. **Server tidak akan berjalan jika kosong.** |
| `TURSO_DATABASE_URL` | **Ya** | URL database, mis. `libsql://nama-db-org.turso.io` |
| `TURSO_AUTH_TOKEN` | Ya (Turso cloud) | Token autentikasi Turso |
| `PORT` | Tidak | Port server (default `5000`) |
| `NODE_ENV` | Tidak | `development` / `production` |
| `CLIENT_URL` | Tidak | Origin frontend yang diizinkan CORS, boleh lebih dari satu dipisah koma, mis. `http://localhost:5173,https://moodify-frontend.vercel.app` (default `http://localhost:5173`) |
| `UPLOAD_DIR` | Tidak | Folder penyimpanan gambar (default `./uploads`) |

> [!IMPORTANT]
> **`JWT_SECRET` wajib diisi.** Tidak ada secret default. Jika `JWT_SECRET` tidak ada atau hanya berisi spasi, server menampilkan pesan `[FATAL]` dan berhenti dengan exit code `1`. Gunakan string acak yang panjang dan berbeda untuk setiap environment:
>
> ```bash
> node -e "console.log(require('node:crypto').randomBytes(64).toString('hex'))"
> ```
>
> Jangan commit file `.env` (sudah ada di `.gitignore`). Saat deploy, atur `JWT_SECRET` melalui environment variable di dashboard Render/Railway.

## 4. Menjalankan Backend

```bash
npm install
npm start        # produksi
npm run dev      # development (auto-reload dengan node --watch)
```

Server berjalan di `http://localhost:5000`. Cek kesehatan server: `GET /api/health`.

### Akun Demo

| Field | Nilai |
| :--- | :--- |
| Email | `demo@moodify.com` |
| Password | `demo12345` |

## 5. Dokumentasi Endpoint API

Base URL: `http://localhost:5000/api`. Endpoint bertanda **Ya** membutuhkan header `Authorization: Bearer <token>`. Token didapat dari `register` atau `login`.

| No | Kategori | Method | Endpoint | Autentikasi (JWT) | Deskripsi |
| :---: | :--- | :---: | :--- | :---: | :--- |
| 1 | Auth | `POST` | `/api/auth/register` | Tidak | Mendaftarkan pengguna baru (`name`, `email`, `password` min. 8 karakter) dan mengembalikan token JWT |
| 2 | Auth | `POST` | `/api/auth/login` | Tidak | Login dengan `email` dan `password`, mengembalikan token JWT dan data pengguna |
| 3 | Auth | `GET` | `/api/auth/me` | Ya | Mengambil profil pengguna yang sedang login |
| 4 | Moods | `GET` | `/api/moods` | Tidak | Mengambil seluruh daftar mood |
| 5 | Moods | `POST` | `/api/moods` | Ya | Membuat mood baru (`name`, `emoji`, `color`) |
| 6 | Moods | `PUT` | `/api/moods/:id` | Ya | Memperbarui mood berdasarkan ID |
| 7 | Moods | `DELETE` | `/api/moods/:id` | Ya | Menghapus mood; ditolak (`409`) jika masih dipakai oleh entri jurnal |
| 8 | Entries | `GET` | `/api/entries` | Ya | Daftar entri jurnal milik pengguna dengan filter `mood_id`, `from`, `to`, `q` dan paginasi `page`, `limit` (maks. 100) |
| 9 | Entries | `GET` | `/api/entries/:id` | Ya | Detail satu entri jurnal milik pengguna |
| 10 | Entries | `POST` | `/api/entries` | Ya | Membuat entri (`multipart/form-data`: `entry_date` YYYY-MM-DD, `mood_id`, `energy_level` 1–5, `note`, file `image` opsional) |
| 11 | Entries | `PUT` | `/api/entries/:id` | Ya | Memperbarui entri, termasuk mengganti `image` (opsional) |
| 12 | Entries | `DELETE` | `/api/entries/:id` | Ya | Menghapus entri beserta file gambarnya |
| 13 | Songs | `GET` | `/api/songs` | Tidak | Daftar lagu dengan filter `mood_id` dan pencarian `q` |
| 14 | Songs | `GET` | `/api/songs/random` | Tidak | Satu rekomendasi lagu acak, dapat difilter `mood_id` |
| 15 | Songs | `GET` | `/api/songs/:id` | Tidak | Detail satu lagu |
| 16 | Songs | `POST` | `/api/songs` | Ya | Menambah lagu (`multipart/form-data`: `title`, `artist`, `mood_id`, `link` http/https opsional, file `cover` opsional) |
| 17 | Songs | `PUT` | `/api/songs/:id` | Ya | Memperbarui lagu, termasuk mengganti `cover` (opsional) |
| 18 | Songs | `DELETE` | `/api/songs/:id` | Ya | Menghapus lagu beserta file cover-nya |
| 19 | Stats | `GET` | `/api/stats/weekly` | Ya | Statistik 7 hari terakhir: total entri, rata-rata energi, distribusi mood, dan ringkasan harian |

Endpoint pendukung di luar 19 endpoint utama: `GET /api/health` (cek status server) dan `GET /uploads/<file>` (akses gambar yang diunggah).

## 6. Pengujian Otomatis

Test suite berada di `tests/api.test.js` dan menguji seluruh endpoint secara end-to-end memakai database libSQL in-memory (`file::memory:`), sehingga **tidak membutuhkan koneksi Turso maupun file `.env`**. `JWT_SECRET` untuk test dibuat acak setiap kali test dijalankan.

```bash
npm test         # menjalankan: vitest run --coverage
```

Hasil eksekusi terakhir (11 Desember 2026, Node.js v26.3.0, Vitest v3.2.7):

| Metrik | Hasil |
| :--- | :--- |
| Test file | 1 passed (1) |
| Total test | **14 passed (14)**, 0 failed |
| Durasi | ± 6,7 detik |
| Coverage (statements / branches / functions / lines) | 95,02% / 91,58% / 96,42% / 95,02% |

`src/server.js` (entry point) tidak tercakup coverage karena test memuat `src/app.js` secara langsung. Validasi `JWT_SECRET` saat startup sudah diverifikasi manual: tanpa secret atau dengan secret berisi spasi, server berhenti dengan exit code `1`.

## 7. Deployment (Render / Railway)

1. Hubungkan repositori ini ke Render (Web Service) atau Railway.
2. Build command: `npm install`. Start command: `npm start`.
3. Atur environment variable: `JWT_SECRET`, `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, `CLIENT_URL` (URL frontend hasil deploy), dan `NODE_ENV=production`.
4. Setelah deploy berhasil, isi **Live API URL** di bagian atas README ini.

> Catatan: penyimpanan file di Render/Railway bersifat sementara (ephemeral), sehingga gambar yang diunggah dapat hilang saat service di-restart atau di-deploy ulang.
