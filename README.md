# ngurirGosena — Catatan Kurir & Closingan

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-5B21B6?style=for-the-badge&logo=githubpages&logoColor=white)](https://deafebrianoyuvica.github.io/ngurirGosena/)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline%20First-7C3AED?style=for-the-badge)](https://deafebrianoyuvica.github.io/ngurirGosena/)
[![Tech](https://img.shields.io/badge/Built%20with-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-4C1D95?style=for-the-badge)](https://github.com/deafebrianoyuvica/ngurirGosena)

Aplikasi web progresif (**PWA**) *offline-first* untuk membantu kurir *delivery* serba bisa (makanan, ojek, belanja pasar, dan titip ambil pesanan) mencatat harga dinamis, memproses pesan WhatsApp pelanggan, melacak pembayaran **Cash / Transfer**, hingga menghitung rekap **closingan & potongan admin 8%** secara otomatis langsung dari HP.

**Coba Aplikasi:** [deafebrianoyuvica.github.io/ngurirGosena](https://deafebrianoyuvica.github.io/ngurirGosena/)

---

## Latar Belakang Masalah

Dalam pekerjaan kurir harian di lapangan, pencatatan lewat chat WhatsApp dan kalkulator bawaan HP sering memicu kendala:
- **Harga belanja dinamis** yang berubah-ubah setiap order, sering disertai penggabungan beberapa barang dalam satu nota dan *fee* opsional di dalam kurung.
- **Banyak orderan bersamaan**, sehingga catatan antar penerima rawan tertukar atau tercampur.
- **Pencocokan uang Cash vs Transfer (TF)** saat *closingan* malam memakan waktu, terutama untuk memisahkan uang talangan belanja dan pendapatan ongkir/*fee*.
- **Keterbatasan sinyal & perangkat**, sehingga dibutuhkan aplikasi yang ringan, tetap jalan tanpa kuota, dan tidak bergantung pada server berbayar.

**ngurirGosena** dibuat langsung dari kebutuhan operasional harian tersebut agar alur kerja dari terima chat hingga *closingan* berjalan cepat, rapi, dan minim salah hitung.

---

## Fitur Utama

### 1. Order & Nota Gabungan + Multi-Penerima
- **Slot Multi-Penerima (`#1`, `#2`, dst.):** Tangani dua atau lebih pesanan secara paralel tanpa menimpa catatan satu sama lain, lengkap dengan **Total Gabungan** dan kirim semua ke *closingan*.
- **Sinkronisasi Dua Arah:** Berpindah mulus antara mode **`Grup & Item`** (editor visual) dan **`Teks Nota Cepat`** (hitung otomatis secara *real-time*, termasuk harga desimal seperti `46.5k`).
- **Drag & Drop (`⋮⋮`) & Pindah Cepat (`⇄`):** Geser item untuk menggabung atau memisah barang antar grup harga langsung lewat layar sentuh HP, atau pindahkan item lintas grup dan lintas penerima.
- **Aturan Fee Fleksibel:** Mendukung nominal *fee* dalam kurung (contoh: `30k (2k)`) dengan opsi perhitungan *Sudah Termasuk Harga* atau *Ditambah di Luar Harga*.
- **Salin Struk WA Otomatis:** Menghasilkan teks rincian belanja, status pembayaran `[CASH]` / `[TRANSFER (TF)]`, dan total tagihan siap kirim ke pelanggan.

### 2. Smart WhatsApp Parser (`Tempel WA`)
Mengubah teks mentah dari WhatsApp menjadi daftar belanja terstruktur dalam sekali tempel. Mendukung 4 pola pesan umum:
- Daftar belanja dengan harga dan *fee* dalam kurung (mis. `- 2kg beras 30k (2k)`).
- Nota barang dengan nominal desimal dan ongkir (mis. `46.5k`, `ongkir 15k`).
- Pesanan lintas lapak/tempat (judul lapak otomatis ditempel ke item, misalnya `kopi susu (warung A)`).
- Chat pelanggan panjang dalam satu paragraf (memecah item, nominal, catatan lokasi, serta mendeteksi kata kunci `TF` / `cash`).

### 3. Rekap Closingan & Potongan Admin 8%
- **Hitung Otomatis Closingan:** Menjumlahkan seluruh entri ongkir & *fee* harian dan menghitung potongan admin **8%** (`Total - 8%`), plus input cepat manual untuk order satuan seperti ojek atau ambil paket.
- **Kartu Khusus `Total Transferan (TF)`:** Menghitung total uang masuk ke rekening/e-wallet tanpa risiko hitung ganda meski satu order terdiri dari beberapa baris *fee* dan ongkir. Memisahkan **Ongkir & Fee (TF)** dari **Talangan Barang (TF)**.
- **Daftar Cek Mutasi M-Banking:** Memudahkan verifikasi transaksi transfer satu per satu saat *closingan* malam.
- **Lihat Detail Nota & Riwayat (`🧾 Nota` / `📋 Riwayat`):** Membuka kembali rincian belanja dari baris ongkir/*fee* terdahulu, menyalin ulang struk WA, mengubah status Cash/TF yang langsung tersinkronisasi, atau memuat ulang pesanan ke editor.
- **Dua Format Salin WA Closingan:** Format ringkas standar admin dan format lengkap dengan rekap Cash & TF.

### 4. Offline-First, Privasi & Portabilitas Data
- **Zero Backend & Privasi Penuh:** Seluruh catatan disimpan lokal di browser perangkat masing-masing menggunakan **`localStorage`**. Kode sumber publik di repository ini bersih dari data contoh maupun data pribadi.
- **Backup & Restore (`.json`):** Ekspor dan impor cadangan data lengkap dengan **pratinjau *restore*** sebelum menimpa data lama—memudahkan pindah HP atau pencadangan rutin.
- **Siap Dipasang di Layar Utama (PWA):** Dilengkapi `manifest.json` dan *Service Worker* (`sw.js`) agar aplikasi tetap dapat dibuka cepat meski tanpa koneksi internet.

---

## Teknologi & Arsitektur

Aplikasi sengaja dirancang tanpa *framework* maupun dependensi eksternal agar tetap sangat ringan dan responsif di smartphone spesifikasi rendah:

| Komponen | Teknologi |
| :--- | :--- |
| **Antarmuka & Logika** | HTML5, CSS3 (*mobile-first*, tema ungu kontras tinggi), Vanilla JavaScript (ES6+) |
| **Penyimpanan Lokal** | Web Storage API (`localStorage`) + Backup/Restore JSON |
| **Kapabilitas Offline** | Progressive Web App (`manifest.json` + Service Worker `sw.js`) |
| **Hosting** | GitHub Pages |

```text
ngurirGosena/
├── index.html      # Aplikasi utama (UI, parser WA, drag & drop, kalkulasi, modal)
├── manifest.json   # Konfigurasi PWA (nama, ikon, theme color)
├── sw.js           # Service Worker untuk caching offline (v4)
└── README.md       # Dokumentasi proyek
```

---

## Cara Menggunakan & Memasang di HP

1. Buka [deafebrianoyuvica.github.io/ngurirGosena](https://deafebrianoyuvica.github.io/ngurirGosena/) menggunakan **Google Chrome** di HP.
2. Pilih menu titik tiga (**`⋮`**) → **Tambahkan ke layar utama (*Add to Home screen*)**, atau gunakan tombol **Install Aplikasi ke Layar Utama** di dalam tab **`Data`** (bila didukung browser).
3. Mulai catat order melalui **`Order & Nota`**, atau tempel pesan langsung lewat **`Tempel WA`**.
4. Akhiri hari melalui tab **`Closingan & 8%`** untuk memeriksa mutasi TF, potongan admin 8%, lalu salin rekap WA.
5. Gunakan fitur **Export Backup (`.json`)** di tab **`Data`** secara berkala untuk menyimpan cadangan pribadi di perangkat atau pindah HP.

> **Catatan Privasi:** Karena aplikasi berjalan 100% di sisi klien (*client-side*), orang lain yang membuka tautan aplikasi ini **tidak dapat melihat** catatan orderan di HP kamu. Simpan file hasil *Export Backup* (`.json`) hanya secara pribadi dan jangan mengunggahnya ke repository publik.

---

## Pembuat

**Dea Febriano Yuvica**  
Kurir delivery independen & lulusan Rekayasa Perangkat Lunak — Banyuwangi, Jawa Timur  
GitHub: [@deafebrianoyuvica](https://github.com/deafebrianoyuvica)
