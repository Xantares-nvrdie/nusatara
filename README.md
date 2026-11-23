# NusaTara (Nusantara Setara)

**Platform Pembelajaran dan Sistem Ujian Inklusif Berbasis Multimodal Artificial Intelligence untuk Siswa Disabilitas Sensorik di Daerah 3T**

Disusun untuk Kompetisi **Web Development IT RUSH 2026** — Himpunan Mahasiswa Teknik Informatika (HIMATIF) Universitas Bengkulu  
**Subtema:** Pendidikan, Tata Kelola, dan Teknologi Inklusif

### Tim Pengembang — PemudaRajinIbadah (Ilmu Komputer, Universitas Pendidikan Indonesia)
1. **Bintang Fajar Putra Pamungkas** (`2405073`)
2. **Iqbal Rizky Maulana** (`2408622`)
3. **Harri Supriadi** (`2405547`)
4. **Muhammad Rangga Nur Praditha** (`2400297`)

---

## 1. Ringkasan Produk & Latar Belakang

Sekolah Penyelenggara Pendidikan Inklusif (SPPI) dan Sekolah Luar Biasa (SLB) di daerah **3T (Tertinggal, Terdepan, Terluar)** menghadapi tantangan ganda:
1. **Modalitas Sensorik yang Bertolak Belakang dalam Satu Kelas:** Guru kesulitan memodifikasi satu bahan ajar reguler menjadi naskah audio deskriptif untuk **siswa tunanetra** sekaligus ringkasan visual berpeta konsep serta kamus istilah lugas untuk **siswa tunarungu** (yang menggunakan bahasa isyarat sebagai bahasa pertama/L1 dan bahasa tulis formal sebagai bahasa kedua/L2).
2. **Keterbatasan Gawai (*Device Scarcity*) & Jaringan Tidak Stabil:** Mayoritas siswa di daerah 3T tidak memiliki gawai pribadi sehingga pembelajaran digital bertumpu pada **skema berbagi perangkat (*device-sharing*)** menggunakan satu atau dua gawai milik sekolah/guru secara bergantian di tengah koneksi internet yang putus-putus.

**NusaTara** menyelesaikan permasalahan tersebut melalui dua inovasi arsitektur utama:
* **Paradigma *One Source, Dual Sensory Modalities*:** Guru cukup mengunggah satu dokumen ajar (teks, TXT, atau PDF). Mesin AI multimodal mengonversi materi tersebut secara otomatis menjadi **Naskah Audio Deskriptif** (ramah *Text-to-Speech* bagi siswa tunanetra), **Ringkasan Visual, Peta Konsep Hierarkis, & Glosarium Bahasa Lugas** (bagi siswa tunarungu), serta **Draf Paket Soal Pilihan Ganda** dengan prinsip *Human-in-the-Loop* (guru meninjau dan menyunting seluruh draf sebelum diterbitkan).
* **Paradigma *Device-Sharing Architecture* & *Triple-Layer Resilience*:** Siswa tidak perlu membuat akun email pribadi. Akses ujian menggunakan **4-Digit PIN Sesi Ujian** dinamis, dilengkapi **Ujian Suara Mandiri (*Hands-Free Voice Exam*)** dengan konfirmasi auditori, **Mode Cadangan Ketuk & Geser (*Offline Tap & Gesture Fallback*)** saat mikrofon gagal atau internet terputus, serta **Antrean Lokal Nir-Duplikasi (*Offline Outbox* dengan UUID `attemptId`)**.

---

## 2. Akun Demo & PIN Ujian (Panduan Pengujian Dewan Juri)

Sesuai ketentuan **Guidebook IT RUSH 2026 Bab V Poin 6**, berikut adalah akun demo guru dan kode PIN ujian aktif yang dapat langsung digunakan oleh Dewan Juri pada *live website* maupun lingkungan lokal setelah menjalankan `bun run db:seed`:

### A. Akun Portal Guru (`/masuk` atau `/guru`)

| Nama Guru | Email Login | Password | Modul Ajar Tersedia | PIN Ujian Aktif |
| :--- | :--- | :--- | :--- | :--- |
| **Sari Wulandari** | `guru@nusatara.id` | `password123` | Fotosintesis, Siklus Air | `1234`, `2345` |
| **Yohanes Kambu** | `guru2@nusatara.id` | `password123` | Pecahan Sederhana, Keragaman Budaya Indonesia | `3456`, `4567` |

### B. Akses Langsung Portal Siswa (Tanpa Login Email)
* **Portal Siswa Tunanetra:** `/tunanetra`
  * **Ujian Suara & Mode Ketuk (PIN):** `/tunanetra/ujian` — Masukkan nama siswa bebas dan salah satu PIN di atas (`1234`, `2345`, `3456`, atau `4567`).
  * **Latihan Suara Mandiri (Tanpa PIN):** `/tunanetra/latihan`
  * **Cek Nilai Mandiri dengan Pembaca Suara:** `/tunanetra/nilai`
* **Portal Siswa Tunarungu:** `/tunarungu`
  * **Kartu Materi Visual:** `/tunarungu/kartu`
  * **Peta Konsep Hierarkis:** `/tunarungu/peta-konsep`
  * **Kamus Istilah (Glosarium):** `/tunarungu/istilah`
  * **Ujian Visual (PIN):** `/tunarungu/ujian` — Gunakan PIN `1234`, `2345`, `3456`, atau `4567`.
* **Dokumentasi Interaktif API (OpenAPI / Swagger):** `/api/labs`

---

## 3. Fitur Utama per Portal

### Modul A — Portal Guru (`/guru`)
* **Konverter Modul Ajar Multimodal (`/guru/modul/baru`):** Unggah dokumen PDF/TXT (hingga 4 MB) atau tempel teks materi. Menghasilkan draf naskah audio deskriptif, ringkasan visual, peta konsep, glosarium, dan soal pilihan ganda.
* **Kurasi Penuh oleh Guru (*Human-in-the-Loop*):** Guru dapat menyunting naskah audio, mengubah poin ringkasan, memodifikasi cabang peta konsep, mengedit glosarium, serta menambah/menghapus butir soal dan kunci jawaban sebelum disimpan (`/guru/modul/[id]/ubah`).
* **Manajemen Sesi Ujian & Siklus PIN 4-Digit (`/guru/ujian`):** Menerbitkan sesi ujian dengan PIN 4 digit unik di antara ujian aktif (*PostgreSQL Partial Unique Index*). Ketika ujian ditutup, PIN dapat didaur ulang untuk sesi berikutnya.
* **Rekapitulasi Nilai & Analitik (`/guru/nilai`):** Memantau pengumpulan jawaban siswa, skor otomatis, dan rata-rata kelas.

### Modul B — Portal Siswa Tunanetra (`/tunanetra`)
* **Pemutar Materi Audio Deskriptif:** Membacakan narasi penjelasan konsep visual/tabel menggunakan *Web Speech Synthesis* Bahasa Indonesia dengan kontrol kecepatan (`0.8x`, `1.0x`, `1.2x`) dan navigasi ramah *keyboard* / layar sentuh.
* **Ujian Berbasis Suara Penuh (*Hands-Free Voice Exam*):**
  * Layar otomatis beralih ke **Mode Kontras Tinggi Hitam-Kuning (`#000000` / `#FFE600`, rasio kontras > 15:1 standar WCAG AAA)**.
  * Mendukung perintah suara Bahasa Indonesia (`"Jawab A/B/C/D"`, `"Ulangi soal"`, `"Lanjut"`, `"Kembali"`, `"Selesai ujian"`) serta pintasan *keyboard* (`A`, `B`, `C`, `D`, `Spasi`/`R` untuk ulangi, `V` untuk mode suara, `T` untuk mode ketuk).
* **Mode Cadangan Ketuk & Geser (*Offline Tap & Gesture Fallback*):**
  * Aktif otomatis ketika koneksi internet terputus / pengenalan suara gagal, atau diaktifkan manual dengan menekan tombol `T` / menahan layar selama 2 detik.
  * **Ketukan 1 Jari:** Ketuk `1x` = **A**, `2x` = **B**, `3x` = **C**, `4x` = **D** di seluruh permukaan layar, diikuti jeda 1,2 detik untuk konfirmasi suara (*ketuk `1x` = yakin, ketuk `2x` = pilih ulang*).
  * **Gestur Multi-Jari:** Ketuk **2 jari** = ulangi pembacaan soal; **geser kiri/kanan** = navigasi antarsoal.
* **Idempotent Submission (`attemptId` UUID):** Setiap percobaan ujian menghasilkan UUID `attemptId` unik sehingga pengiriman ulang saat sinyal kembali tidak menimbulkan duplikasi nilai di server (`HTTP 201` saat pertama tersimpan, `HTTP 200` saat *replay*), lalu membersihkan memori sesi agar perangkat siap dipakai siswa berikutnya.

### Modul C — Portal Siswa Tunarungu (`/tunarungu`)
* **Penyederhanaan Sintaksis (*Visual Scaffolding*):** Memecah teks panjang menjadi ringkasan inti dan kartu poin berkalimat aktif pendek (< 15 kata) untuk mencegah *cognitive overload*.
* **Peta Konsep Visual (*Graphic Organizer*):** Memvisualisasikan hubungan konsep utama, sub-konsep, dan rincian secara hierarkis tanpa bergantung pada audio.
* **Kamus Istilah / Glosarium Kontekstual:** Menerjemahkan kosakata ilmiah atau istilah sulit ke dalam bahasa sehari-hari yang lugas dengan fitur pencarian instan.

---

## 4. Pengungkapan Library, Aset Open-Source, Layanan API & AI Coding Assistant

Sesuai ketentuan **Guidebook Web Development IT RUSH 2026 Bab V Poin 5** (*"Penggunaan template, library, aset open-source, dan AI coding assistant diperbolehkan. Seluruh penggunaannya wajib dicantumkan di proposal dan README repository"*), berikut adalah daftar lengkap seluruh teknologi, pustaka *open-source*, aset, layanan eksternal, dan asisten AI yang digunakan dalam repositori ini:

### A. Kerangka Kerja, Pustaka (*Libraries*), dan *Runtime*

| No | Nama Paket / Library | Versi | Lisensi | Fungsi & Peran dalam NusaTara |
| :---: | :--- | :---: | :---: | :--- |
| 1 | **Next.js (App Router)** (`next`) | `16.4.6` | MIT | Kerangka kerja *full-stack* React untuk perutean halaman portal, *Server-Side Rendering*, dan *mounting* API backend pada satu *origin*. |
| 2 | **React & React DOM** (`react`, `react-dom`) | `19.2.4` | MIT | Pustaka antarmuka pengguna deklaratif berbasis komponen untuk Portal Guru, Tunanetra, dan Tunarungu. |
| 3 | **TypeScript** (`typescript`) | `^5.0.0` | Apache-2.0 | Bahasa pemrograman bertipe statis ketat (*end-to-end type safety*) di sisi frontend dan backend. |
| 4 | **Elysia.js** (`elysia`) | `^1.4.19` | MIT | Kerangka kerja backend berkinerja tinggi yang di-*mount* pada rute `/api` untuk menangani logika bisnis, validasi skema, dan pengelolaan sesi ujian. |
| 5 | **Elysia OpenAPI** (`@elysiajs/openapi`) | `^1.4.11` | MIT | Pembangkit spesifikasi OpenAPI v3 dan dokumentasi API interaktif secara otomatis pada rute `/api/labs`. |
| 6 | **TypeBox** (`@sinclair/typebox`) | `^0.34.52` | MIT | Mesin skema JSON dan validasi tipe *runtime* untuk setiap *request/response* API Elysia serta validasi keluaran JSON terstruktur dari model AI. |
| 7 | **Google Gen AI SDK** (`@google/genai`) | `^3.3.0` | Apache-2.0 | SDK resmi Google untuk berkomunikasi dengan model **Google Gemini** (`gemini-3.8-flash` / fallback `gemini-3.5-flash-lite`) dalam ekstraksi dokumen dan konversi materi multimodal. |
| 8 | **Better Auth** (`better-auth`) | `1.7.7` | MIT | Sistem autentikasi guru berbasis sesi aman (*HTTP-only cookie session*), dukungan Google OAuth opsional, manajemen peran (`admin`/`user`), dan integrasi Drizzle ORM. |
| 9 | **Drizzle ORM & Drizzle Kit** (`drizzle-orm`, `drizzle-kit`) | `^0.41.0` / `^0.31.4` | Apache-2.0 | *Object-Relational Mapping* (ORM) TypeScript ringan dan *migration toolkit* untuk basis data PostgreSQL. |
| 10 | **node-postgres** (`pg`, `@types/pg`) | `^8.16.3` | MIT | *Driver* dan *connection pooler* PostgreSQL untuk komunikasi basis data. |
| 11 | **Tailwind CSS v4** (`tailwindcss`, `@tailwindcss/postcss`) | `^4.3.3` | MIT | Kerangka kerja *utility-first CSS* untuk tata letak responsif dan tema kontras tinggi (*High-Contrast Black-Yellow Mode*). |
| 12 | **shadcn/ui & Base UI** (`shadcn`, `@base-ui/react`) | `^4.11.0` / `^1.5.0` | MIT | Primitif komponen antarmuka aksesibel berstandar ARIA yang dikustomisasi sesuai sistem desain NusaTara. |
| 13 | **Utilitas Styling** (`clsx`, `tailwind-merge`, `class-variance-authority`, `tw-animate-css`) | `^2.1.1` / `^3.7.0` / `^0.7.1` / `^1.4.0` | MIT | Penggabungan kelas CSS dinamis tanpa konflik dan utilitas varian komponen. |
| 14 | **GSAP** (`gsap`, `@gsap/react`) & **Framer Motion** (`framer-motion`) | `^3.15.1` / `^2.1.2` / `^13.4.4` | Standard / MIT | Transisi antarmuka yang menghormati preferensi aksesibilitas `prefers-reduced-motion: reduce`. |
| 15 | **Lucide React** (`lucide-react`) | `^1.47.0` | ISC | Pustaka ikon vektor SVG yang ringan dan konsisten untuk penanda visual antarmuka. |
| 16 | **Unpdf** (`unpdf`) | `^2.2.1` | MIT | Ekstraksi teks dari dokumen PDF yang diunggah guru di sisi server tanpa dependensi biner *native*. |
| 17 | **Vercel Analytics** (`@vercel/analytics`) | `1.6.1` | MIT | Pemantauan performa halaman web di lingkungan produksi. |
| 18 | **Biome** (`@biomejs/biome`) | `2.2.0` | MIT / Apache-2.0 | *Linter* dan *code formatter* cepat untuk menjaga konsistensi serta kualitas *source code*. |
| 19 | **Bun** | `1.1+` | MIT | Manajer paket dan *runtime* cepat untuk menjalankan skrip *database seeding* (`bun run db:seed`) serta pengembangan lokal. |

### B. Layanan API Kecerdasan Buatan & Standar Web (*Web APIs*)
1. **Google Gemini API (`gemini-3.8-flash` & fallback `gemini-3.5-flash-lite`) + OpenAI-Compatible AI Gateway (`SumoPod AI Gateway`):** Digunakan pada endpoint `POST /api/modules/convert` dengan *Structured JSON Schema* dan pembatas tag `<materi>` (mitigasi *prompt injection*) untuk mengonversi bahan ajar guru menjadi naskah audio tunanetra, ringkasan visual tunarungu, peta konsep, glosarium, dan draf soal ujian.
2. **Native Browser Web Speech API (`window.speechSynthesis` & `window.SpeechRecognition` / `webkitSpeechRecognition`):** Digunakan di sisi klien tanpa biaya tambahan untuk pembacaan materi/soal (*Text-to-Speech* `id-ID`) dan pengenalan perintah suara siswa tunanetra (*Speech-to-Text* `id-ID`).
3. **Native Browser Web Audio API (`AudioContext`):** Menghasilkan umpan balik sinyal suara (*beep tone* 880 Hz) saat mikrofon siap mendengarkan atau saat ketukan jari siswa tunanetra terdeteksi.
4. **PostgreSQL (Neon Serverless PostgreSQL):** Basis data relasional awan untuk menyimpan modul, ujian, indeks PIN aktif, dan pengumpulan nilai siswa.

### C. Aset Open-Source, Tipografi & Desain
1. **Tipografi (Google Fonts — *SIL Open Font License 1.1*):**
   * **Lexend**: Digunakan sebagai font bacaan utama karena dirancang secara ilmiah untuk menurunkan beban kognitif visual dan meningkatkan kelancaran membaca.
   * **Plus Jakarta Sans**: Digunakan untuk hierarki judul (*headings*) dengan keterbacaan tinggi.
   * **Geist Mono**: Digunakan untuk tampilan angka **4-Digit PIN Ujian** agar setiap digit terbedakan secara jelas.
2. **Aset Visual & Ikon (`public/`):**
   * Ikon vektor bersumber dari **Lucide Icons** (`lucide-react`, Lisensi ISC) dan logo SVG kustom NusaTara (`BrandMark`).
   * Ilustrasi kartu portal pada `public/images/` (`portal-guru.png`, `portal-tunanetra.png`, `portal-tunarungu.png`).
   * Tidak menggunakan *template* halaman berbayar; seluruh tata letak halaman, komponen portal, dan mode kontras tinggi dirancang khusus untuk kebutuhan aksesibilitas NusaTara.

### D. Pengungkapan Penggunaan AI Coding Assistant
* **Kiro (AI Coding Assistant):** Digunakan oleh **Tim PemudaRajinIbadah** selama proses pengembangan sebagai asisten produktivitas untuk:
  1. Percepatan penulisan *boilerplate* TypeScript dan definisi skema validasi *TypeBox*.
  2. *Refactoring* tata letak komponen UI responsif Tailwind CSS dan audit aksesibilitas ARIA/WCAG.
  3. Pengecekan kualitas sintaksis kode serta perapian dokumentasi teknis.
* **Pernyataan Orisinalitas:** Seluruh perancangan arsitektur sistem (*One Source Dual Modalities* & *Device-Sharing Loop*), logika bisnis backend, rekayasa *system prompt* konversi materi inklusif, algoritma *Tap & Gesture Fallback* (F-04b), mekanisme *idempotent submission* (`attemptId`), serta skema basis data dirancang, diimplementasikan, dan diuji secara mandiri oleh **Tim PemudaRajinIbadah**.

---

## 5. Spesifikasi Endpoint API (`/api`)

Seluruh endpoint backend dibangun dengan **Elysia.js** pada rute `/api` dan terdokumentasi secara interaktif melalui OpenAPI di **`/api/labs`**.

| Method | Endpoint | Akses | Deskripsi Fungsional |
| :---: | :--- | :---: | :--- |
| `GET` | `/api/health` | Publik | Pemeriksaan status kesehatan server (`{ status: "ok" }`). |
| `ALL` | `/api/auth/*` | Publik | Endpoint autentikasi sesi guru & OAuth yang dikelola oleh **Better Auth**. |
| `GET` | `/api/profile` | Guru | Mengambil profil akun guru yang sedang masuk. |
| `PATCH` | `/api/profile` | Guru | Memperbarui nama atau profil akun guru. |
| `POST` | `/api/modules/convert` | Guru | Mengonversi materi (teks / PDF / TXT maks. 4 MB) via AI menjadi naskah audio tunanetra, ringkasan visual tunarungu, peta konsep, glosarium, dan draf soal ujian (belum disimpan ke DB). |
| `POST` | `/api/modules` | Guru | Menyimpan modul hasil konversi yang telah ditinjau guru ke basis data. |
| `GET` | `/api/modules` | Publik | Mengambil daftar modul publik dengan fitur pencarian & paginasi (`?q=&page=&pageSize=`). |
| `GET` | `/api/modules/mine` | Guru | Mengambil daftar modul yang dibuat oleh guru yang sedang masuk. |
| `GET` | `/api/modules/concept-maps` | Publik | Mengambil kumpulan peta konsep dari modul terbaru untuk Portal Tunarungu. |
| `GET` | `/api/modules/glossary` | Publik | Mengambil daftar istilah glosarium dari seluruh modul yang diurutkan A–Z. |
| `GET` | `/api/modules/:id` | Publik | Mengambil detail lengkap satu modul ajar (teks asli, naskah audio, ringkasan visual). |
| `PATCH` | `/api/modules/:id` | Guru | Menyunting modul ajar yang sudah tersimpan (khusus guru pemilik modul). |
| `POST` | `/api/exams` | Guru | Membuat sesi ujian baru dan menghasilkan **4-digit PIN unik** di antara ujian aktif. |
| `GET` | `/api/exams` | Guru | Mengambil daftar ujian milik guru beserta statistik jumlah pengumpulan & rata-rata nilai. |
| `PATCH` | `/api/exams/:id` | Guru | Membuka atau menutup sesi ujian (`{ isActive }`). Ujian yang ditutup menolak pengumpulan baru dan membebaskan PIN-nya. |
| `GET` | `/api/exams/:pin` | Publik | Memvalidasi PIN ujian 4 digit dan mengambil daftar soal pilihan ganda **tanpa kunci jawaban** untuk portal siswa. |
| `POST` | `/api/exams/:pin/submit` | Publik | Mengirim jawaban siswa beserta `attemptId` (UUID) dan menghitung skor di server. Idempoten: mengembalikan `201` pada pengiriman pertama dan `200` untuk `attemptId` yang sama. |
| `GET` | `/api/exams/:pin/results` | Publik | Mencari riwayat nilai ujian siswa berdasarkan PIN dan nama lengkap (`?name=`) untuk halaman Cek Nilai Mandiri. |
| `GET` | `/api/submissions` | Guru | Mengambil daftar pengumpulan nilai siswa pada ujian milik guru (`?examId=`). |
| `GET` | `/api/practice` | Publik | Mengambil soal latihan acak beserta kunci jawaban dan pembahasan untuk fitur Latihan Suara Mandiri (`/tunanetra/latihan`). |

---

## 6. Arsitektur & Struktur Direktori

Aplikasi dibangun dengan arsitektur **Modular Monolith** menggunakan Next.js App Router dan Elysia.js dalam satu server dan satu *origin* (port `3000`):

```text
NusaTara/
├── public/                             # Aset statis, ikon, dan ilustrasi kartu portal
├── docs/                               # Dokumentasi tambahan & naskah demonstrasi
├── src/
│   ├── app/
│   │   ├── api/[[...slugs]]/route.ts   # Entrypoint Elysia.js di /api & OpenAPI di /api/labs
│   │   ├── guru/                       # Portal Guru (dashboard, konversi AI, edit modul, ujian, nilai, profil)
│   │   ├── tunanetra/                  # Portal Siswa Tunanetra (modul audio, latihan suara, ujian suara PIN, cek nilai)
│   │   ├── tunarungu/                  # Portal Siswa Tunarungu (kartu materi, peta konsep, kamus istilah, ujian visual)
│   │   ├── masuk/ & daftar/            # Halaman autentikasi guru
│   │   ├── globals.css                 # Sistem desain Tailwind CSS v4 & tema kontras tinggi (.hc)
│   │   ├── layout.tsx                  # Root layout, konfigurasi font Lexend / Plus Jakarta Sans / Geist Mono
│   │   └── page.tsx                    # Halaman beranda (3 kartu portal akses instan & pencarian modul)
│   ├── backend/
│   │   ├── modules/
│   │   │   ├── learning-modules/       # Konversi AI (converter.ts), CRUD modul, peta konsep, & glosarium
│   │   │   ├── exams/                  # Pembuatan PIN 4-digit, validasi PIN, & penilaian ujian idempoten
│   │   │   ├── submissions/            # Rekapitulasi nilai siswa untuk guru
│   │   │   ├── practice/               # Generator kuis latihan suara mandiri
│   │   │   └── profile/                # Manajemen profil guru
│   │   └── utils/
│   │       ├── better-auth/            # Middleware sesi { auth } / { adminOnly }
│   │       ├── gemini.ts               # Klien AI multimodal (Gemini API + AI Gateway fallback & validasi TypeBox)
│   │       ├── openai-compatible.ts    # Adaptor OpenAI-compatible structured output
│   │       ├── error.ts                # Penanganan error global terstandar ({ message })
│   │       └── model.ts                # Skema TypeBox bersama (soal, ringkasan visual, paginasi)
│   ├── components/                     # Komponen UI modular (guru/, student/, module/, home/, site/, auth/, ui/)
│   ├── db/
│   │   ├── index.ts                    # Koneksi Drizzle ORM + PostgreSQL Pool
│   │   ├── seed.ts & seed-data.ts      # Seeder akun guru demo, modul, ujian PIN, dan nilai awal
│   │   └── schema/                     # Skema tabel PostgreSQL (auth.ts, learning-modules.ts, exams.ts, practice.ts)
│   ├── lib/                            # State store, Web Speech API (speech.ts, use-voice-mode.ts, voice-commands.ts)
│   └── auth.ts                         # Konfigurasi server Better Auth
├── drizzle.config.ts                   # Konfigurasi Drizzle Kit
├── biome.json                          # Konfigurasi linter & formatter Biome
└── package.json                        # Daftar dependensi & skrip proyek
```

---

## 7. Panduan Instalasi & Menjalankan Secara Lokal

### Prasyarat
* **Node.js 22+** (dibutuhkan oleh `@google/genai` dan ekstraksi PDF `unpdf`)
* **Bun 1.1+** (disarankan untuk instalasi paket dan menjalankan seeder)
* **PostgreSQL** (lokal atau layanan *serverless* seperti Neon / Supabase)
* **API Key Google Gemini** (dari [Google AI Studio](https://aistudio.google.com/apikey)) atau AI Gateway kompatibel

### Langkah Instalasi

1. **Kloning repositori dan pasang dependensi:**
   ```bash
   git clone <url-repository-nusatara>
   cd NusaTara
   bun install
   ```

2. **Salin dan konfigurasi variabel lingkungan (`.env`):**
   ```bash
   cp .env.example .env
   ```
   Isi variabel utama di dalam file `.env`:
   * `DATABASE_URL` & `DIRECT_URL`: Connection string PostgreSQL Anda.
   * `BETTER_AUTH_SECRET`: String acak minimal 32 karakter untuk enkripsi sesi.
   * `BETTER_AUTH_URL` & `NEXT_PUBLIC_APP_URL`: `http://localhost:3000` (atau domain produksi).
   * `GEMINI_API_KEY`: Kunci API Google Gemini untuk fitur konversi materi AI (atau `AI_GATEWAY_API_KEY` jika menggunakan gateway utama).

3. **Sinkronisasi skema tabel ke basis data PostgreSQL:**
   ```bash
   bun run db:push
   ```

4. **Isi data awal / akun demo untuk pengujian (`opsional namun disarankan`):**
   ```bash
   bun run db:seed
   ```

5. **Jalankan server pengembangan:**
   ```bash
   bun run dev
   ```
   Buka **[http://localhost:3000](http://localhost:3000)** di peramban (disarankan **Google Chrome** untuk dukungan penuh *Web Speech Recognition* Bahasa Indonesia). Dokumentasi OpenAPI dapat diakses di **[http://localhost:3000/api/labs](http://localhost:3000/api/labs)**.

### Daftar Skrip (`package.json`)

| Perintah | Fungsi |
| :--- | :--- |
| `bun run dev` | Menjalankan server pengembangan Next.js + Elysia.js di port `3000`. |
| `bun run build` | Mem-build aplikasi untuk lingkungan produksi. |
| `bun run start` | Menjalankan hasil build produksi. |
| `bun run lint` | Memeriksa kualitas kode dan tipe dengan Biome. |
| `bun run format` | Memformat kode otomatis menggunakan Biome. |
| `bun run db:push` | Mendorong skema Drizzle ORM langsung ke basis data PostgreSQL. |
| `bun run db:seed` | Mengisi ulang data akun guru demo, 4 modul ajar inklusif, sesi ujian PIN, dan contoh nilai. |
| `bun run db:studio` | Membuka antarmuka visual Drizzle Studio untuk memeriksa isi basis data. |
