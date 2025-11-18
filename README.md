## Aplikasi Pencarian Kode BPS (XAMPP / PHP + SQLite)

### Fitur
- 4 Search bar fleksibel untuk Provinsi, Kabupaten/Kota, Kecamatan, dan Desa
- Pencarian otomatis dengan autocomplete saat mengetik
- Search di level manapun tanpa harus mengisi level sebelumnya
- Filter otomatis jika level atas sudah dipilih
- Impor otomatis CSV ke SQLite saat pertama dijalankan
- UI modern (Tailwind + Alpine.js) dan pagination

### Struktur
- `public/index.php`: Halaman utama
- `public/api/search.php`: Endpoint pencarian (JSON)
- `public/api/options.php`: Endpoint untuk autocomplete dropdown
- `lib/bootstrap.php`, `lib/db.php`: Koneksi DB dan impor CSV
- `master_provinsi_kabkot_kecamatan_desa.csv`: Sumber data
- `data/kode_bps.sqlite`: Database hasil impor (dibuat otomatis)

### Cara Menjalankan (XAMPP Windows)
1. Copy folder `kode_bps` ke dalam `htdocs` XAMPP, contoh: `C:\xampp\htdocs\kode_bps`
2. Pastikan file CSV ada di dalam folder ini: `kode_bps/master_provinsi_kabkot_kecamatan_desa.csv`
3. Jalankan Apache di XAMPP
4. Buka browser ke `http://localhost/kode_bps/public/`

Pertama kali dibuka, aplikasi akan otomatis mengimpor data CSV ke SQLite. Proses ini bisa memakan waktu 5-20 detik tergantung spesifikasi mesin. Selanjutnya pencarian akan cepat.

### Catatan
- Search bar fleksibel: Bisa search di level manapun tanpa harus mengisi level sebelumnya (misal: search kecamatan langsung menampilkan semua kecamatan)
- Autocomplete: Mulai ketik untuk mencari dan memilih dari daftar
- Filter otomatis: Jika mengisi level atas, hasil di level bawah akan otomatis terfilter
- Hasil pencarian menyesuaikan dengan level yang dipilih
- Jika CSV diperbarui (timestamp berubah), impor ulang akan dilakukan otomatis saat halaman diakses


