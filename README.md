# Workout-Tracker-Tugas-Kelompok-RPL

Aplikasi pencatatan kebugaran (*Progressive Web App*) yang dirancang untuk membebaskan beban kognitif pengguna melalui pencatatan instan dan manajemen waktu istirahat otomatis yang dinamis.

## Instalasi Workout Tracker

### Prasyarat
Pastikan perangkat sudah terinstal:
- **Node.js** (versi LTS) & **npm** — [Unduh Node.js](https://nodejs.org/)
- **Git** — [Unduh Git](https://git-scm.com/)
- Code Editor (disarankan **Visual Studio Code**)

### Cara 1: Clone & Jalankan Langsung (Direkomendasikan)

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/](https://github.com/)<username-github>/Workout-Tracker-Tugas-Kelompok-RPL.git
   ```

2. **Masuk ke folder proyek:**
   ```bash
   cd Workout-Tracker-Tugas-Kelompok-RPL
   ```

3. **Instal seluruh dependensi:**
   Perintah ini otomatis menginstal React, Vite, Tailwind CSS, `lucide-react`, dan paket lain yang terdaftar di `package.json`.
   ```bash
   npm install
   ```

   > Jika terjadi error paket belum terpasang saat menjalankan aplikasi, instal paket utama secara manual:
   > ```bash
   > npm install tailwindcss @tailwindcss/vite lucide-react
   > ```

4. **Jalankan server pengembangan (development):**
   ```bash
   npm run dev
   ```

5. **Buka aplikasi di browser:**
   Kunjungi URL lokal yang muncul di terminal (biasanya `http://localhost:5173`).

### Cara 2: Setup Proyek dari Awal (Manual)

Gunakan langkah ini jika kamu ingin menyiapkan kerangka React JS (tanpa TypeScript), Tailwind CSS v4, dan `lucide-react` secara manual dari nol:

1. **Inisialisasi proyek React menggunakan Vite:**
   ```bash
   npm create vite@latest workout-tracker -- --template react
   cd workout-tracker
   npm install
   ```

2. **Instal Tailwind CSS v4 beserta plugin Vite:**
   ```bash
   npm install tailwindcss @tailwindcss/vite
   ```

3. **Instal pustaka ikon `lucide-react`:**
   ```bash
   npm install lucide-react
   ```

4. **Daftarkan plugin Tailwind di `vite.config.js`:**
   ```javascript
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'
   import tailwindcss from '@tailwindcss/vite'

   export default defineConfig({
     plugins: [
       react(),
       tailwindcss(),
     ],
   })
   ```

5. **Impor Tailwind CSS v4 di `src/index.css`:**
   Hapus isi bawaan `src/index.css`, lalu ganti dengan:
   ```css
   @import "tailwindcss";
   ```

6. **Salin folder `src/`** dari repositori ini ke dalam proyekmu, lalu jalankan:
   ```bash
   npm run dev
   ```

### Perintah Tambahan (Production Build)
- Build aplikasi untuk produksi:
  ```bash
  npm run build
  ```
- Pratinjau hasil build produksi secara lokal:
  ```bash
  npm run preview
  ```

> **Catatan:** Data latihan pada versi frontend disimpan secara lokal menggunakan `localStorage` sehingga aplikasi tetap dapat diuji tanpa perlu menjalankan server backend.

---

## Dokumentasi Rekayasa Perangkat Lunak
Seluruh rancangan sistem mengacu pada dokumen Spesifikasi Kebutuhan Perangkat Lunak (SRS) format Karl E. Wiegers.

- **SRS Workout Tracker R7U.pdf**
- **Demo Front End:** [https://workouttrack-flax.vercel.app](https://workouttrack-flax.vercel.app)
- **Use-Case Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **Activity Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=wphwWem6zCR-5-3TY6mO&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **Sequence Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=BDUC9B4Ka45RGMvuJBSI&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **State Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=Ss9P4KM2mU-TYMSNOm5J&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **Class Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=idYWPQMBtuiGAbN6In8x&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **Object Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=JmrnkE4_oKIYCmquLA2O&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **Deployment Diagram:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=KPH2BXt1J_WY6GSadNXU&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)
- **UI/UX:** [Lihat Desain Figma](https://www.figma.com/design/bLD93lcf4aAWGGwjs1GyIw/Workout-Tracker?node-id=0-1&t=J1UMHtXI62J4fwxR-1)
- **Konstruksi & Implementasi:** [Lihat Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workout%20Tracker%20UML.drawio&page-id=roCdxzGdSqcH_iKZ1kxr&dark=0#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1S8-kwnaQ87zqc-WnmriI1eAlsApcZrdT%26export%3Ddownload)

## Anggota Kelompok 1
- **Akmal Mahesa** - *202343501641*
- **Ifal Maulana** - *202343501627*
- **Zahra Aulia Salsabila** - *202343501621*

## Fitur Utama
- **One-Tap Logging:** Antarmuka tombol penyelesaian berukuran besar untuk menyimpan rekam jejak repetisi dan beban secara instan.
- **Auto-Rest Timer:** Logika asinkronus yang langsung menghitung mundur waktu istirahat dan memicu *haptic feedback* sesaat setelah set diselesaikan.
- **Exercise Swap:** Navigasi penukaran urutan gerakan secara dinamis dengan rekomendasi substitusi kelompok otot yang sama.
- **Dashboard Analytics:** Visualisasi metrik *Progressive Overload* dan riwayat *Personal Record* (PR) pengguna.

## Arsitektur & Teknologi
Sistem ini menggunakan arsitektur *Decoupled* (pemisahan Frontend dan Backend) yang dieksekusi secara efisien menggunakan ekosistem JavaScript:
- **Frontend:** React (Vite) dengan Tailwind CSS v4 dan ikon Lucide React.
- **Backend:** Node.js (Express).
- **Storage:** Sinkronisasi *Cloud Database* eksternal dengan retensi *Web Storage API* (`localStorage`) untuk akses *offline*.
