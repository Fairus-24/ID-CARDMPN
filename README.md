# ID Card Generator — Mahapala Narotama (MPN)

Aplikasi web ringan untuk membuat dan mencetak **ID Card / Kartu Tanda Anggota** Mahapala Narotama (MPN) sisi depan dan belakang secara cepat langsung di browser.

## Fitur Utama

- **Template Depan & Belakang**: Mendukung pratinjau kartu menggunakan `template_front.jpg` dan `template_back.jpg`.
- **Data Terstruktur**: Memuat data anggota dari file `data.json`.
- **Tanpa Build Tool**: Dibangun dengan HTML, CSS, dan Vanilla JavaScript sehingga dapat dijalankan langsung di browser atau local server.

## Struktur File

- `index.html` — Halaman utama generator ID Card
- `styles.css` — Styling tata letak kartu dan tampilan cetak
- `script.js` — Logika pengisian data dan pratinjau kartu
- `data.json` — Daftar data anggota
- `template_front.jpg` / `template_back.jpg` — Desain template kartu

## Cara Menjalankan

```bash
git clone https://github.com/Fairus-24/ID-CARDMPN.git
cd ID-CARDMPN
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000` di browser Anda.

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
