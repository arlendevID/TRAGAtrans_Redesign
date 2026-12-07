# TRAGAtrans Web — Travel & Car Rental Website

Website profil dan katalog layanan resmi untuk **TRAGAtrans Jogja**, penyedia jasa penyewaan mobil, paket wisata (*private trip*), antar jemput bandara, dan perjalanan dinas di Daerah Istimewa Yogyakarta. Proyek ini berfokus pada penyajian informasi armada, rute wisata, dan alur pemesanan melalui antarmuka web modern yang responsif di perangkat desktop maupun seluler.

- **Live Demo:** [https://tragatrans.vercel.app/](https://tragatrans.vercel.app/)
- **Repository:** [https://github.com/arlendevID/TRAGAtrans_Redesign](https://github.com/arlendevID/TRAGAtrans_Redesign)

---

## Project Overview

Calon pelanggan layanan transportasi dan wisata membutuhkan akses cepat untuk membandingkan jenis kendaraan, tarif harian, pilihan destinasi wisata, serta cara menghubungi admin tanpa proses formulir yang berbelit. **TRAGAtrans Web** dirancang sebagai *single-page showcase* terstruktur yang merangkum seluruh katalog armada, paket perjalanan, tahapan pemesanan, hingga pengarahan langsung ke WhatsApp Admin dengan format pesan yang sudah terisi otomatis sesuai layanan yang dipilih.

---

## Project Preview

| Tampilan Desktop | Tampilan Mobile |
| :---: | :---: |
| <img src="https://arlen-portfolio.vercel.app/images/projects/tragatrans/desktop-hero.png" alt="Pratinjau desktop website TRAGAtrans" width="560" /> | <img src="https://arlen-portfolio.vercel.app/images/projects/tragatrans/mobile-hero.png" alt="Pratinjau mobile website TRAGAtrans" width="210" /> |

---

## Features

- **Katalog Armada Sewa Mobil (`FleetShowcase`):** Menampilkan daftar unit kendaraan mulai dari *City Car* (Agya, Brio), *MPV/SUV* (Avanza, Xpander, Innova Reborn, Fortuner, Pajero, Alphard), hingga kendaraan rombongan (HiAce Commuter, HiAce Premio, Medium Bus, Big Bus) lengkap dengan informasi harga sewa harian.
- **Paket Wisata Yogyakarta & Sekitarnya (`PrivateTripStack`):** Menyajikan pilihan paket *Private Trip* terkurasi seperti *Dieng Sunrise & Nature Tour*, *Jogja Hidden Nature Tour*, *Jogja Family Fun Tour*, *Jogja Romantic Escape*, *Jogja Green View*, dan *Gunungkidul Beach Tour* beserta daftar destinasi tiap paket.
- **Layanan Bandara & Perjalanan Dinas (`ServiceShowcase`):** Informasi khusus layanan antar jemput Yogyakarta International Airport (YIA) serta transportasi perjalanan dinas instansi/perusahaan beserta rincian fasilitas dan ketentuan layanan.
- **Alur Pemesanan 4 Langkah (`BookingTimeline`):** Visualisasi tahapan pemesanan mulai dari pemilihan layanan, konsultasi ketersediaan dengan admin, konfirmasi pembayaran DP, hingga jadwal keberangkatan.
- **Integrasi Pemesanan WhatsApp Terstruktur:** Pemilih kontak Admin 1 & Admin 2 (`WhatsAppAdminPicker`) yang terhubung dengan pembuat tautan `wa.me` berformat khusus untuk konsultasi umum, sewa mobil, *private trip*, antar jemput bandara, dan perjalanan dinas.
- **Desain Responsif & Dukungan Tema (`Light / Dark Mode`):** Tata letak adaptif untuk layar mobile, tablet, dan desktop disertai pengalih tema terang dan gelap.

---

## Technology Stack

- **Frontend Library:** React 19
- **Build Tool:** Vite 8
- **Styling:** Tailwind CSS 4 (`@tailwindcss/vite`)
- **Animation & Interaction:** Motion (Framer Motion) & GSAP
- **Code Quality:** ESLint
- **Deployment:** Vercel

---

## My Contribution

Proyek ini dikembangkan oleh **Arlen Prima Dinova** selama berperan sebagai **IT Crew di TRAGAtrans Jogja** (Mei 2026 – Agustus 2026):

- Mengembangkan website perusahaan untuk memperkenalkan layanan penyewaan mobil dan paket wisata TRAGAtrans di Yogyakarta kepada calon pelanggan.
- Merancang dan mengimplementasikan antarmuka pengguna yang responsif di berbagai ukuran layar menggunakan **React.js** dan **Tailwind CSS**.
- Menyusun struktur komponen modular (`src/components/layout`, `src/components/sections`, `src/components/ui`) dan memisahkan data katalog layanan (`src/data/`) agar informasi armada serta paket wisata mudah diperbarui.
- Mengintegrasikan alur konversi pemesanan langsung ke WhatsApp Admin menggunakan template pesan dinamis serta mendukung kegiatan periklanan digital perusahaan.

---

## Installation

Pastikan perangkat Anda telah terpasang **Node.js** (disarankan versi 20 LTS atau lebih baru) dan **npm**.

1. Kloning repository ini:
   ```bash
   git clone https://github.com/arlendevID/TRAGAtrans_Redesign.git
   ```
2. Masuk ke direktori proyek:
   ```bash
   cd TRAGAtrans_Redesign
   ```
3. Pasang seluruh dependensi:
   ```bash
   npm install
   ```

---

## Development

Jalankan server pengembangan Vite secara lokal dengan *Hot Module Replacement* (HMR):

```bash
npm run dev
```

Aplikasi akan berjalan secara default pada `http://localhost:5173/`.

Untuk memeriksa kualitas kode dengan ESLint:

```bash
npm run lint
```

---

## Production Build

Bangun bundel statis yang teroptimasi untuk produksi ke dalam direktori `dist/`:

```bash
npm run build
```

Untuk meninjau hasil build produksi secara lokal sebelum melakukan deployment:

```bash
npm run preview
```

---

## Live Demo

Website produksi dapat diakses langsung melalui tautan berikut:  
**[https://tragatrans.vercel.app/](https://tragatrans.vercel.app/)**

---

## Pengembang

**Arlen Prima Dinova**  
- GitHub: [@arlendevID](https://github.com/arlendevID)  
- Portfolio: [https://arlen-portfolio.vercel.app/](https://arlen-portfolio.vercel.app/)
