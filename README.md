# City's Weather Check — Integrasi Aplikasi Enterprise

**Informasi Mata Kuliah & Penyusun:**
- **Mata Kuliah:** Integrasi Aplikasi Enterprise
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`

---

## Ringkasan Proyek

Aplikasi web sederhana berbasis **HTML**, **Bootstrap 5**, **CSS**, dan **JavaScript** yang mengintegrasikan layanan API eksternal **OpenWeatherMap** (`https://api.openweathermap.org/data/2.5/weather`) untuk menampilkan informasi cuaca terkini berdasarkan nama kota atau negara yang dimasukkan pengguna.

## Struktur Berkas

- `index.html` — Antarmuka halaman utama, form pencarian kota/negara, dan kontainer `.result` untuk menampilkan hasil cuaca.
- `script.js` — Menangani *event* klik tombol dan tombol `Enter`, melakukan *request* HTTP menggunakan `fetch()` ke API OpenWeatherMap, serta merender data cuaca ke dalam DOM.
- `style.css` — Mengatur tata letak latar belakang (`img/sky.jpg`) dan gaya tampilan badge `.temp`.

## Fitur Utama

- Pencarian data cuaca berdasarkan nama kota atau negara melalui klik tombol **Search** atau menekan **Enter**.
- Integrasi data *real-time* dari OpenWeatherMap API (`units=metric`), meliputi:
  - Nama kota dan kode negara (`response.name`, `response.sys.country`)
  - Suhu saat ini dan deskripsi cuaca (`response.main.temp`, `response.weather[0].description`)
  - Rentang suhu minimum dan maksimum (`response.main.temp_min` s.d. `response.main.temp_max`)
  - Kecepatan angin (`response.wind.speed` dalam `m/s`)
  - Persentase tutupan awan (`response.clouds.all` dalam `%`)
  - Koordinat geografis lintang dan bujur (`response.coord.lat`, `response.coord.lon`)

## Cara Menjalankan

1. Pastikan folder proyek memiliki berkas `index.html`, `script.js`, `style.css`, serta aset gambar latar di `img/sky.jpg`.
2. Buka `index.html` langsung di peramban web atau jalankan melalui *local server* (misalnya VS Code Live Server).
3. Masukkan nama kota atau negara pada kolom pencarian, lalu klik **Search** atau tekan **Enter**.

## Catatan Integrasi & Pengembangan Lanjutan

- **Penanganan Error HTTP / Kota Tidak Ditemukan:** Saat ini `script.js` langsung mengakses properti `response.sys.country` dan `response.main.temp` tanpa memeriksa status respons atau `response.cod`. Penambahan validasi status respons disarankan agar aplikasi tetap informatif saat nama kota tidak ditemukan atau koneksi gagal.
- **Keamanan API Key:** API key OpenWeatherMap pada `script.js` ditulis langsung di sisi klien; untuk lingkungan produksi atau repositori publik, pertimbangkan pengelolaan kunci API yang lebih aman sesuai kebijakan layanan.