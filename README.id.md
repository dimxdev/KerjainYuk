[English](README.md) | **Bahasa Indonesia**

# KerjainYuk

KerjainYuk adalah aplikasi pengelola tugas ringan yang berjalan di peramban. Aplikasi ini ditujukan bagi mahasiswa, pelajar, dan pekerja yang ingin mencatat tugas dengan cepat dan tidak melewatkan tenggatnya. Tugas aktif diurutkan otomatis berdasarkan tenggat terdekat, sehingga yang paling mendesak selalu berada di atas.

Tidak ada backend dan tidak ada akun: seluruh data disimpan di `localStorage` peramban. Antarmuka berbahasa Indonesia. Aplikasi ini juga berupa PWA yang dapat dipasang.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/kerjainyuk-1.webp" width="100%" alt="KerjainYuk" />
</p>
<p align="center">
  <img src="docs/screenshots/kerjainyuk-2.webp" width="49%" alt="KerjainYuk" />
  <img src="docs/screenshots/kerjainyuk-3.webp" width="49%" alt="KerjainYuk" />
</p>

## Fitur

- Dasbor tugas aktif yang diurutkan menurut tenggat terdekat, dengan hitung mundur dan lencana status (terlewat, kurang dari 24 jam, kurang dari 3 hari, normal).
- Menambah tugas dengan judul, kategori, dan tenggat. Jam bersifat opsional dan bawaannya 23:59.
- Mengubah, menghapus, dan menandai tugas selesai.
- Status "terlewat" otomatis: setiap kali aplikasi dibuka, tugas yang melewati tenggat dipindahkan ke riwayat sebagai terlewat.
- Halaman riwayat yang memuat tugas selesai dan terlewat.
- Kategori kustom yang dapat ditambah, diubah namanya, dan dihapus (kategori bawaan: Kuliah dan Keseharian). Setiap kategori mendapat warna sendiri.
- Statistik singkat: jumlah tugas aktif, selesai, dan terlewat.
- Satu kalimat motivasi acak di dasbor.
- Tema terang dan gelap yang diingat antarkunjungan.
- Ekspor dan impor seluruh data sebagai berkas JSON, serta aksi "hapus semua data" dengan konfirmasi.
- Tata letak responsif dengan bilah navigasi bawah pada layar kecil.
- PWA dengan cache luring dan pemberitahuan pembaruan, serta daftar "yang baru" untuk setiap versi.

## Teknologi

- React 19 dan TypeScript
- Tailwind CSS 4
- React Router DOM 7
- React Context dan custom hook untuk state (tanpa pustaka state)
- `localStorage` untuk penyimpanan (kunci berawalan `kerjainyuk:`)
- Vite 8 dengan vite-plugin-pwa
- ESLint

## Struktur proyek

```
src/
  components/   task, category, motivation, statistics, settings, shared
  contexts/     TasksContext, CategoriesContext, ThemeContext
  hooks/        useTasks, useCategories, useTheme, useMotivation
  pages/        Dashboard, AddTask, EditTask, Categories, History, Settings
  router/       konfigurasi rute
  services/     localStorageService
  types/        tipe TypeScript (Task, HistoryTask, Category, AppData)
  utils/        deadline, formatter, categoryColor, exportImport, motivation
  data/         changelog (versi aplikasi dan daftar yang baru)
```

## Memulai

Prasyarat: Node.js dan npm.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # pemeriksaan tipe dan build produksi
npm run preview   # pratinjau hasil build
npm run lint      # ESLint
```

Tidak ada pengujian otomatis.

## Konteks

Proyek pribadi, sekaligus dibuat sebagai karya portofolio frontend.
