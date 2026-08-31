# Dashboard Pemantauan Media PSN — Panduan Tanpa Ngoding

## Pilihan A: langsung dipakai di komputer

1. Unduh `dashboard-psn-standalone.html`.
2. Klik dua kali file tersebut. Dashboard akan terbuka di browser.
3. Klik **Unduh template**, isi CSV-nya di Excel atau Google Sheets.
4. Klik **Impor CSV** dan pilih file yang sudah diisi.

Data impor disimpan di browser pada perangkat tersebut. Cara ini cocok untuk kerja internal, tetapi perubahanmu belum terlihat oleh orang lain.

## Pilihan B: dipublikasikan gratis dengan GitHub Pages

1. Ganti nama `dashboard-psn-standalone.html` menjadi `index.html`.
2. Siapkan data CSV menggunakan template, lalu beri nama `data.csv`.
3. Masuk ke GitHub dan buat repository baru, misalnya `monitor-psn`.
4. Pilih **Add file → Upload files**, lalu unggah `index.html` dan `data.csv`.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**.
7. Pilih branch **main**, folder **/(root)**, lalu **Save**.
8. Setelah beberapa menit, alamatnya akan berbentuk `https://namapengguna.github.io/monitor-psn/`.

Untuk memperbarui dashboard publik, cukup ganti `data.csv` di repository. Jangan mengubah nama kolom pada baris pertama.

## Logika datanya

- Satu baris CSV mewakili satu artikel media.
- Artikel yang membahas peristiwa yang sama harus memakai `id_kasus` yang sama.
- `tanggal_terbit` dan `tanggal_kejadian` memakai format `YYYY-MM-DD`.
- Nilai yang disarankan untuk `status_verifikasi`: `Berita awal`, `Perlu verifikasi`, atau `Terverifikasi`.
- Nilai yang disarankan untuk `tingkat_urgensi`: `Rendah`, `Sedang`, `Tinggi`, atau `Kritis`.
- Jangan menghitung jumlah pemberitaan sebagai jumlah pelanggaran. Dashboard sengaja menampilkan keduanya secara terpisah.

## Tiga file dalam paket

- `index.html` — dashboard.
- `data.csv` — data yang dibaca dashboard publik.
- `template-data-pemantauan-psn.csv` — contoh struktur data.
