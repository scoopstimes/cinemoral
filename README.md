<div align="center">

# 🎬 Cinemoral

### Platform Streaming Sinematik Modern & Perpustakaan Media

**Proyek Komunitas oleh JANUAR ADHI N**

* Aplikasi streaming media super cepat, serverless, dan tanpa database yang dibangun menggunakan Next.js 15 App Router, React 19, TypeScript, dan Tailwind CSS v4.*

<br/>

[![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=for-the-badge\&logo=nextdotjs\&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript%205-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%20v4-38B2AC?style=for-the-badge\&logo=tailwind-css\&logoColor=white)](https://tailwindcss.com/)
[![TMDB API](https://img.shields.io/badge/TMDB%20API-v3%20%26%20v4-01B4E4?style=for-the-badge\&logo=themoviedatabase\&logoColor=white)](https://www.themoviedb.org/)
[![Zero-DB](https://img.shields.io/badge/Database-Zero--DB%20%2F%20Serverless-22c55e?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
[![License: MIT](https://img.shields.io/badge/License-MIT-F22E2E?style=for-the-badge)](LICENSE)

<br/>

[**Laporkan Bug**](https://github.com/your-username/cinemoral/issues) • [**Ajukan Fitur**](https://github.com/your-username/cinemoral/issues)

</div>

---

## 📖 Daftar Isi

* [✨ Gambaran Umum & Keunggulan](#-gambaran-umum--keunggulan)
* [⚡ Fitur Utama](#-fitur-utama)
* [🏗️ Arsitektur Sistem & Cara Kerja](#️-arsitektur-sistem--cara-kerja)
* [🔑 Cara Mendapatkan & Mengatur TMDB API Key](#-cara-mendapatkan--mengatur-tmdb-api-key)
* [⚙️ Referensi Environment Variables](#️-referensi-environment-variables)
* [🚀 Memulai Pengembangan Lokal](#-memulai-pengembangan-lokal)
* [🌐 Deployment Sekali Klik](#-deployment-sekali-klik)
* [🎮 Streaming Player & Shortcut Keyboard](#-streaming-player--shortcut-keyboard)
* [📂 Struktur Direktori Proyek](#-struktur-direktori-proyek)
* [🔌 Referensi API Route Handler](#-referensi-api-route-handler)
* [🤝 Kontribusi & Lisensi](#-kontribusi--lisensi)

---

## ✨ Gambaran Umum & Keunggulan

**Cinemoral** adalah platform streaming dan eksplorasi media open-source yang dirancang dengan arsitektur terinspirasi dari **Emby/Netflix**, tetapi dikembangkan kembali agar dapat berjalan **100% serverless dan tanpa perawatan server/database**.

### Mengapa Tanpa Database (Zero-DB)?

Platform streaming tradisional biasanya membutuhkan konfigurasi database relasional atau dokumen seperti PostgreSQL, MySQL, MongoDB, Firebase, Supabase, atau Redis, termasuk migrasi database dan pengelolaan koneksi.

**Cinemoral menghilangkan kebutuhan database backend sepenuhnya:**

1. **Metadata Dinamis dari Sumber Eksternal**
   Katalog media, detail film, pemeran, rekomendasi, dan pencarian diambil secara dinamis dari **The Movie Database (TMDB) API**, dengan dukungan edge caching atau katalog demo bawaan.

2. **Penyimpanan Data di Sisi Klien**
   Favorit, riwayat tontonan, posisi terakhir menonton, dan preferensi pengguna disimpan langsung di browser menggunakan React 19 `useSyncExternalStore` bersama `localStorage`.

3. **Tanpa Biaya VPS**
   Cinemoral dapat di-host secara gratis menggunakan platform seperti Vercel, Netlify, atau Cloud Run tanpa biaya hosting database.

---

## ⚡ Fitur Utama

* 🍿 **Antarmuka Sinematik Bertema Gelap**

  * Permukaan warna obsidian (`#050505`)
  * Aksen crimson (`#F22E2E`)
  * Efek glass overlay yang halus
  * Tipografi responsif

* 🎯 **Mesin Penyedia Media yang Dapat Diganti**

  * **Demo Open Provider**

    * Siap digunakan tanpa konfigurasi
    * Menyediakan film dan serial open-source legal dalam kualitas 4K/1080p
    * Menggunakan konten dari Blender Foundation dan NASA
  * **TMDB Live Provider**

    * Integrasi langsung dengan TMDB
    * Mendukung jutaan film dan serial TV
    * Informasi season, episode, pemeran, serta trailer resmi

* 📺 **Hierarki Media Lengkap**

  * **Film**

    * Poster HD
    * Backdrop
    * Rating
    * Tahun rilis
    * Durasi
    * Daftar pemeran
    * Kredit sutradara
    * Rekomendasi
  * **Serial TV**

    * Pemilih beberapa season
    * Daftar episode
    * Tanggal tayang
    * Sinopsis
    * Resolusi streaming per episode

* ▶️ **Video Player HTML5 Sinematik**

  * Melanjutkan video tepat dari detik terakhir
  * Sinkronisasi progres otomatis setiap 3 detik
  * Subtitle multi-track menggunakan WebVTT
  * Mendukung Bahasa Inggris, Bahasa Indonesia, dan bahasa lainnya
  * Kontrol kecepatan:

    * 0.75x
    * 1x
    * 1.25x
    * 1.5x
    * 2x
  * Pilihan kualitas:

    * 1080p Full HD
    * 720p HD
  * Tombol episode berikutnya/sebelumnya

* ⏱️ **Lanjutkan Menonton**

  * Bar progres secara real-time
  * Persentase tontonan
  * Sisa waktu tontonan

* ❤️ **Bookmark & Favorit**

  * Tambahkan film/serial ke daftar favorit dengan satu klik
  * Watchlist tersinkronisasi di seluruh halaman

* 🔍 **Pencarian Live**

  * Pencarian dengan debounce
  * Berdasarkan judul, genre, atau kata kunci
  * Mendukung film dan serial

* 📱 **100% Responsif**

  * Dioptimalkan untuk desktop, tablet, dan smartphone
  * Navigasi bawah khusus untuk perangkat mobile

---

## 🏗️ Arsitektur Sistem & Cara Kerja

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                             BROWSER / CLIENT                             │
│  ┌─────────────────────────┐   ┌──────────────────────────────────────┐  │
│  │   Next.js React 19 UI   │   │     Zero-DB Local Persistence        │  │
│  │  (Tailwind v4 / Motion) │◄──┤  (Watch Progress, Favorites, State)  │  │
│  └────────────┬────────────┘   └──────────────────────────────────────┘  │
└───────────────┼──────────────────────────────────────────────────────────┘
                │ HTTP Requests / Server Components
┌───────────────▼──────────────────────────────────────────────────────────┐
│                   NEXT.JS APP ROUTER (SERVER / EDGE)                     │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Pluggable Media Provider Interface (`lib/api/provider.ts`)        │  │
│  └──────────────────┬───────────────────────────────┬─────────────────┘  │
│                     │                               │                    │
│      [ MEDIA_API_KEY Configured ]       [ No API Key / Demo Mode ]       │
│                     ▼                               ▼                    │
│  ┌─────────────────────────────────────┐  ┌───────────────────────────┐  │
│  │     TMDB Provider (Live API)        │  │    Open Demo Provider     │  │
│  │  - Supports TMDB v3 & v4 Bearer     │  │  - Blender 4K/1080p Films │  │
│  │  - Edge caching (1 hour ISR)        │  │  - NASA Cosmos Series     │  │
│  │  - Millions of Movies & TV Shows    │  │  - Full Offline-Safe VTT  │  │
│  └─────────────────────────────────────┘  └───────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🔑 Cara Mendapatkan & Mengatur TMDB API Key

Mengatur TMDB API Key **gratis** dan dapat dilakukan dalam beberapa menit.

### Langkah 1: Buat Akun TMDB

1. Kunjungi [The Movie Database (TMDB)](https://www.themoviedb.org/signup).
2. Buat akun gratis.
3. Verifikasi alamat email.

### Langkah 2: Buat API Key

1. Login ke TMDB.
2. Buka **Settings → API Settings**.
3. Klik **Create** atau **Request an API Key**.
4. Pilih **Developer**.
5. Setujui ketentuan penggunaan.
6. Masukkan informasi aplikasi, misalnya:

```text
Nama Aplikasi: Cinemoral
Deskripsi: Personal media streaming and catalog app
```

### Langkah 3: Salin API Key

TMDB menyediakan dua jenis kredensial:

* **API Key v3**

  * Biasanya berupa string alfanumerik.
* **API Read Access Token v4**

  * Berupa token JWT yang biasanya diawali dengan `eyJ...`.

**Cinemoral mendukung kedua format tersebut.**

### Langkah 4: Masukkan API Key

Buat file `.env.local` di direktori utama proyek:

```env
MEDIA_API_KEY=your_tmdb_api_key_here
MEDIA_API_PROVIDER=tmdb
```

Restart server development dan Cinemoral akan mulai menggunakan katalog TMDB.

---

## ⚙️ Referensi Environment Variables

| Nama Variabel         |     Wajib    | Nilai Default                  | Deskripsi                                                                                |
| :-------------------- | :----------: | :----------------------------- | :--------------------------------------------------------------------------------------- |
| `MEDIA_API_KEY`       | **Opsional** | `""`                           | TMDB API Key v3 atau Read Access Token v4. Jika kosong, Cinemoral menggunakan Demo Mode. |
| `TMDB_API_KEY`        | **Opsional** | `""`                           | Alias untuk `MEDIA_API_KEY`.                                                             |
| `MEDIA_API_PROVIDER`  | **Opsional** | `'demo'`                       | Gunakan `'tmdb'` untuk katalog TMDB atau `'demo'` untuk media open-source.               |
| `MEDIA_API_URL`       | **Opsional** | `https://api.themoviedb.org/3` | URL dasar TMDB API, mirror, atau proxy khusus.                                           |
| `NEXT_PUBLIC_APP_URL` | **Opsional** | `http://localhost:3000`        | URL utama aplikasi untuk metadata OpenGraph.                                             |

---

## 🚀 Memulai Pengembangan Lokal

### Persyaratan

* **Node.js:** `v18.18.0` atau lebih baru (`v20+` direkomendasikan)
* **Package Manager:** `npm`, `pnpm`, `yarn`, atau `bun`

### 1. Clone Repository

```bash
git clone https://github.com/scoopstimes/cinemoral
cd cinemoral
```

### 2. Install Dependencies

```bash
npm install

# atau
pnpm install

# atau
yarn install

# atau
bun install
```

### 3. Atur Environment Variables

```bash
cp .env.example .env.local
```

Kemudian, jika diperlukan, tambahkan `MEDIA_API_KEY` sesuai petunjuk di atas.

### 4. Jalankan Development Server

```bash
npm run dev
```

Buka browser dan akses:

```text
http://localhost:3000
```

---

## 🌐 Deployment Sekali Klik

### Deploy ke Vercel — Direkomendasikan

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/cinemoral&env=MEDIA_API_KEY,MEDIA_API_PROVIDER)

1. Klik tombol deployment di atas atau import repository melalui Vercel Dashboard.
2. Pada bagian **Environment Variables**, tambahkan:

   * `MEDIA_API_KEY`: API Key TMDB milikmu
   * `MEDIA_API_PROVIDER`: `tmdb`
3. Klik **Deploy**.

---

### Deploy dengan Docker

```bash
# Membuat Docker image
docker build -t cinemoral .

# Menjalankan container
docker run -p 3000:3000 -e MEDIA_API_KEY=your_key_here cinemoral
```

---

## 🎮 Streaming Player & Shortcut Keyboard

Video player Cinemoral menyediakan berbagai kontrol keyboard pada desktop.

|             Shortcut            | Fungsi                            |
| :-----------------------------: | :-------------------------------- |
| <kbd>Space</kbd> / <kbd>K</kbd> | Putar / Jeda                      |
|           <kbd>F</kbd>          | Aktifkan / nonaktifkan fullscreen |
|           <kbd>M</kbd>          | Mute / unmute                     |
|           <kbd>→</kbd>          | Maju 10 detik                     |
|           <kbd>←</kbd>          | Mundur 10 detik                   |
|           <kbd>↑</kbd>          | Naikkan volume 10%                |
|           <kbd>↓</kbd>          | Turunkan volume 10%               |
|           <kbd>C</kbd>          | Aktifkan / nonaktifkan subtitle   |

---

## 📂 Struktur Direktori Proyek

```text
cinemoral/
├── app/
│   ├── api/                     # API Proxy & Route Handler sisi server
│   │   ├── genres/              # Endpoint daftar genre
│   │   ├── movies/              # Endpoint film populer & terbaru
│   │   ├── playback/[id]/       # Resolusi URL streaming & subtitle
│   │   ├── recent/              # Endpoint media terbaru
│   │   ├── recommendations/     # Endpoint rekomendasi media
│   │   ├── search/              # Endpoint pencarian dengan debounce
│   │   ├── series/              # Endpoint serial & daftar episode
│   │   ├── status/              # Pemeriksaan status provider
│   │   └── trending/            # Film & serial yang sedang trending
│   ├── favorites/               # Halaman daftar favorit sisi klien
│   ├── genre/[slug]/            # Filter katalog berdasarkan genre
│   ├── history/                 # Riwayat & progres tontonan
│   ├── movies/[id]/             # Detail film & pemeran
│   ├── series/[id]/             # Serial, season & pemilih episode
│   ├── search/                  # Halaman pencarian global
│   ├── watch/[id]/              # Halaman video streaming
│   ├── layout.tsx               # Layout utama & provider
│   └── page.tsx                 # Dashboard utama dengan Hero Carousel
├── components/
│   ├── hero/                    # HeroBanner dengan trailer video
│   ├── layout/                  # Navbar, Footer, MobileNav, ProviderModal
│   ├── media/                   # MediaCard, MediaRow, ContinueWatchingRow, EpisodeCard
│   ├── player/                  # HTML5 Video Player & subtitle WebVTT
│   └── ui/                      # Modal, Badge, Button, Skeleton Loader
├── lib/
│   ├── api/
│   │   ├── client.ts            # Helper pengambilan data server & client
│   │   ├── demo-provider.ts     # Katalog Creative Commons bawaan
│   │   ├── index.ts             # Media Provider Factory
│   │   ├── provider.ts          # Interface MediaProvider TypeScript
│   │   └── tmdb-provider.ts     # Engine integrasi TMDB API v3/v4
│   ├── config.ts                # Pengelola konfigurasi environment
│   ├── storage.ts               # Engine penyimpanan LocalStorage Zero-DB
│   └── utils.ts                 # Helper className & formatting
├── types/
│   ├── api.ts                   # Tipe response API
│   └── media.ts                 # Movie, TVShow, Season, Episode, PlaybackInfo
├── .env.example                 # Template environment variables
├── next.config.ts               # Konfigurasi image domain & standalone output
├── package.json                 # Daftar dependencies
└── README.md                    # Dokumentasi proyek
```

---

## 🔌 Referensi API Route Handler

Semua API route menggunakan format response JSON yang seragam:

```json
{
  "success": true,
  "data": { ... },
  "provider": "The Movie Database (TMDB)",
  "timestamp": "2026-08-27T09:42:00.000Z"
}
```

### Endpoint

| Endpoint                                    | Fungsi                                                    |
| :------------------------------------------ | :-------------------------------------------------------- |
| `GET /api/status`                           | Memeriksa status provider dan konfigurasi aktif.          |
| `GET /api/trending?type=all\|movie\|tv`     | Mengambil judul yang sedang trending.                     |
| `GET /api/movies?page=1`                    | Mengambil daftar film populer.                            |
| `GET /api/series?page=1`                    | Mengambil daftar serial TV populer.                       |
| `GET /api/search?q=avatar`                  | Mencari film dan serial berdasarkan kata kunci.           |
| `GET /api/playback/[id]?season=1&episode=1` | Mendapatkan URL streaming, sumber kualitas, dan subtitle. |
| `GET /api/genres`                           | Mengambil daftar genre film dan TV.                       |

---

## 🤝 Kontribusi

Kontribusi, laporan masalah, dan permintaan fitur sangat dipersilakan!

1. Fork repository.
2. Buat branch fitur:

```bash
git checkout -b feature/AmazingFeature
```

3. Commit perubahan:

```bash
git commit -m "Add some AmazingFeature"
```

4. Push branch:

```bash
git push origin feature/AmazingFeature
```

5. Buat Pull Request.

---

## 🛡️ Lisensi

Proyek ini didistribusikan di bawah **Lisensi MIT**.

Lihat file `LICENSE` untuk informasi selengkapnya.

> **Disclaimer:** Proyek ini dibuat untuk tujuan edukasi dan eksplorasi antarmuka streaming. Media demo yang digunakan berasal dari sumber open-source/Creative Commons yang disediakan oleh Blender Foundation dan NASA.

---

<div align="center">
  <sub>Dibuat oleh <strong>JANUAR ADHI N</strong> menggunakan Next.js 15 & Tailwind CSS v4</sub>
</div>
