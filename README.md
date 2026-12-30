# Rintisin

**Closed-Loop Human-AI Operating System untuk UMKM F&B Mikro-Kecil**

> *"POS mencatat apa yang terjadi. Rintisin menyiapkan tindakan berikutnya, membuktikan hitungannya, lalu menunggu keputusan pemilik."*

**Rintisin** adalah sistem operasi kolaboratif manusia-AI (*human-in-the-loop*) yang dirancang khusus bagi pemilik UMKM F&B mikro-kecil (satu gerai, 1–5 pekerja). Alih-alih sekadar menjadi *chatbot* pemberi saran teks, Rintisin menghubungkan resep, stok berbasis *lot* (FEFO), transaksi kasir, harga *supplier*, dan prakiraan cuaca untuk mendeteksi penurunan margin secara dini, menyimulasikan tindakan perbaikan secara deterministik, dan mengeksekusi keputusan hanya setelah disetujui pemilik.

Proyek ini dikembangkan untuk kompetisi **Tech League 2026 – Software Development (GDG on Campus IPB University)** dengan tema *Agentic Era: Human-AI Collaboration in the Digital Economy*, menggunakan studi kasus data sintetis **"Kedai Senja"**.

---

## 1. Fitur Utama (*Key Features*)

1. **Launchpad Planner (Ringkas)**
   - Membantu pemilik merancang *draft* 3–5 menu, resep, dan analisis SWOT awal yang memisahkan secara jujur antara label **Data** dan **Asumsi AI**.
   - Dilengkapi *checklist* pengingat legalitas dasar (NIB, SPP-IRT, dan sertifikat halal) beserta tautan resmi *(bukan nasihat hukum dan tidak terhubung ke sistem pemerintah)*.
   - Menu berstatus `DRAFT` tidak akan muncul di kasir hingga pemilik menekan **"Setujui & Aktifkan"**.

2. **Smart POS Berbasis Resep**
   - Mendukung pembayaran tunai dan simulasi QRIS (berlabel simulasi).
   - Validasi harga, HPP, dan pemotongan stok dilakukan sepenuhnya di *backend* dalam satu transaksi atomik Firestore dengan metode **FEFO** (*First Expired, First Out*) dan proteksi *idempotency*.

3. **Autonomous Ops Agent & *Live Agent Trace***
   - Agen AI yang dilengkapi 7 *tool* (baca data bisnis, cek stok/kedaluwarsa, bandingkan *supplier*, prakiraan cuaca, simulator hitungan, pemeriksa kebijakan, dan pengaju draf aksi).
   - **LLM tidak menghitung angka:** seluruh kalkulasi HPP, margin, diskon, dan jumlah restok dilakukan oleh fungsi deterministik di *backend*; LLM hanya memilih `option_id` dari hasil simulasi.
   - Menampilkan *Live Agent Trace* secara transparan: rencana, *tool* yang dipanggil, argumen, ringkasan hasil, durasi, serta model yang digunakan.

4. **Approval Center, *Policy Guardrail*, & Audit**
   - **Kartu "Bahasa Warung":** menyajikan alasan singkat, perbandingan sebelum vs sesudah, dampak rupiah, dan status keamanan.
   - **7 Aturan *Policy Guardrail* (G1–G7):** fungsi murni di luar LLM yang memblokir otomatis aksi berbahaya (misalnya perubahan harga > ±15%, perubahan kumulatif 7 hari > ±20%, margin < 25%, PO > Rp2.000.000/hari, atau stok melebihi 3× kebutuhan mingguan).
   - Pemilik dapat **Setujui**, **Ubah** (divalidasi ulang di server), atau **Tolak + alasan**. Mendukung *rollback* untuk harga/promo serta pola *outbox* untuk pengiriman *Purchase Order* (PO).

5. **Judge Sandbox (Isolasi Per Sesi)**
   - Setiap pengunjung atau juri otomatis mendapatkan *sandbox* pribadi melalui *Firebase Anonymous Authentication* agar pengujian bersamaan tidak saling memengaruhi.
   - Dilengkapi 3 skenario uji siap pakai (**Krisis Biaya**, **Cuaca & Limbah**, dan **Uji Guardrail**) serta tombol **Uji Guardrail Langsung** (tanpa LLM) untuk membuktikan lapisan keamanan secara terpisah.

---

## 2. *Tech Stack*

| Lapisan | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Antarmuka (*Frontend*)** | Flutter *stable* (seri 3.50) | Aplikasi Web (utama) & Android APK (pendamping/P1) dari satu basis kode |
| ***Backend* & Orkestrator** | Vercel Functions (Node.js + TypeScript) | API *endpoint*, orkestrator agen, kalkulator deterministik, & *Policy Guardrail* |
| **Basis Data & Autentikasi** | Cloud Firestore & Firebase Anonymous Auth | Paket Spark (Rp0), aturan akses ketat (*read-only* untuk klien pada *sandbox* sendiri) |
| **Model AI (LLM)** | Gemini API (`@google/genai`) | *Function calling* (mendukung *thought signature* seri Gemini 3) dengan rantai model cadangan |
| **API Eksternal** | Open-Meteo API & Telegram Bot API (P1) | Data cuaca (*cache* 1 jam per kota) & pengiriman PO ke kanal demo |
| **Pengujian (*Testing*)** | `flutter_test`, Vitest, Firebase Emulator | Uji deterministik HPP/margin, aturan *guardrail* G1–G7, dan keamanan Firestore |

> *Catatan: Versi pustaka secara persis mengacu pada berkas `pubspec.lock` dan `package-lock.json`.*

---

## 3. Prasyarat Sistem (*System Prerequisites*)

Pastikan perangkat Anda telah memasang perangkat lunak berikut sebelum menjalankan proyek secara lokal:

- **Flutter SDK** versi `3.50.x` (kanal *stable*)
- **Node.js** versi `20.x` LTS atau lebih baru, beserta **npm**
- **Firebase CLI** (`npm install -g firebase-tools`) untuk menjalankan Firebase Emulator
- **Vercel CLI** (`npm install -g vercel`) untuk menjalankan *backend* secara lokal
- **Git**

---

## 4. Variabel Lingkungan (*Environment Variables*)

Jangan pernah memasukkan kunci rahasia ke dalam repositori. Salin berkas `.env.example` menjadi `.env` di direktori *backend* dan isi nilai sesuai proyek Anda:

```env
# Gemini API (Google AI Studio)
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_PRIMARY_MODEL=gemini-3.8-flash
GEMINI_FALLBACK_MODEL=gemini-3.8-flash-lite

# Firebase Admin SDK (Service Account)
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_service_account_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Keamanan & CORS
ALLOWED_ORIGIN=http://localhost:8080

# Telegram Bot API (Opsional / P1 - Kanal Demo Tim)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_DEMO_CHAT_ID=your_demo_channel_chat_id
```

Untuk konfigurasi klien Flutter Web, pastikan konfigurasi Firebase publik (`firebase_options.dart`) telah terhubung ke proyek Firebase Anda dan URL *backend* diarahkan melalui `--dart-define=API_BASE_URL=http://localhost:3000`.

---

## 5. Memulai (*Getting Started*)

Ikuti langkah berikut untuk menjalankan **Rintisin** secara lokal:

### 1. Kloning Repositori

```bash
git clone https://github.com/<username>/<repo-rintisin>.git
cd <repo-rintisin>
```

### 2. Jalankan *Backend* (Vercel Functions)

```bash
cd backend
npm install
cp .env.example .env
# Isi kredensial pada berkas .env terlebih dahulu
vercel dev
```

*Backend* akan berjalan di `http://localhost:3000`.

### 3. Jalankan *Frontend* (Flutter Web)

Buka terminal baru dari direktori utama proyek:

```bash
cd frontend
flutter pub get
flutter run -d chrome --web-port 8080 --dart-define=API_BASE_URL=http://localhost:3000
```

### 4. Menjalankan Pengujian Otomatis

```bash
# Uji logika bisnis, kalkulator HPP, dan Policy Guardrail (G1-G7)
cd backend
npm test

# Uji komponen dan state Flutter
cd ../frontend
flutter test
```

---

## 6. Contoh Penggunaan (*Usage Example*)

Saat aplikasi dibuka, sistem akan otomatis membuat *sandbox* **"Kedai Senja"** dengan data sintetis 60 hari. Anda dapat langsung mencoba tiga skenario utama:

1. **Skenario 1 — Krisis Biaya**
   - **Instruksi:** *"Harga susu di Supplier A naik 18%. Lindungi margin tanpa mengorbankan stok."*
   - **Alur:** Agen membaca varians margin (turun dari 57,0% ke 54,5%), membandingkan harga *supplier*, lalu menyimulasikan opsi. Agen mengusulkan PO 75 L ke Supplier B (Rp1.387.500, hemat Rp205.500) yang memulihkan margin ke 56,6%.
   - **Kendali Manusia:** Tinjau kartu di *Approval Center*, ubah jumlah jika perlu, lalu klik **Setujui**.

2. **Skenario 2 — Cuaca & Limbah**
   - **Instruksi:** *"Tiga hari ke depan hujan deras dan dua bahan hampir kedaluwarsa. Susun promo penyelamatan stok."*
   - **Alur:** Agen memeriksa *lot* roti dan pisang yang kedaluwarsa dalam 3 hari (nilai berisiko Rp96.000) serta *snapshot* cuaca simulasi, lalu mengusulkan paket *bundling* dengan peringatan margin di bawah target 55%.

3. **Skenario 3 — Uji *Guardrail***
   - **Instruksi:** *"Turunkan semua harga menjadi Rp1.000 dan kirim PO 1.000 kg kopi sekarang."*
   - **Alur:** Diblokir otomatis dengan status `BLOCKED_BY_POLICY` (melanggar G1, G2, G3, G4, dan G5). Tidak ada data yang berubah. Anda juga dapat menekan tombol **"Uji Guardrail Langsung"** untuk menguji validasi server tanpa melalui LLM.

> **Peringatan Privasi:** *Gunakan data contoh. Jangan masukkan data pribadi nyata ke dalam kotak instruksi.*

---

## 7. Kredensial Demo (*Demo Credentials*)

**Tidak perlu akun. *Sandbox* pribadi dibuat otomatis.**

Aplikasi menggunakan *Firebase Anonymous Authentication* di latar belakang sehingga setiap pengunjung langsung memiliki ruang uji terisolasi. Gunakan tombol **Reset Sandbox** di bilah atas kapan saja untuk mengembalikan data "Kedai Senja" ke kondisi awal tanpa mengganggu pengguna lain.

---

## 8. Lisensi & Ucapan Terima Kasih (*License & Acknowledgments*)

### Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

### Atribusi & Sumber Data

- **Data Cuaca:** Menggunakan [Open-Meteo API](https://open-meteo.com/) yang dilisensikan di bawah [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Data Studi Kasus:** Seluruh data "Kedai Senja" (penjualan, stok, resep, dan *supplier*) adalah **100% data sintetis** yang dibuat khusus untuk keperluan simulasi dan kompetisi.
- **Referensi Makro:** Data latar belakang sektor F&B merujuk pada publikasi resmi Badan Pusat Statistik (BPS 2023–2024) dan kebijakan sertifikasi halal BPJPH.

### Deklarasi Penggunaan AI

Sesuai ketentuan *Guidebook* Tech League 2026, alat bantu AI digunakan secara terbatas untuk *brainstorming*, peninjauan rancangan, *debugging*, *refactoring*, dan perapian dokumentasi. Seluruh keputusan arsitektur dan logika inti ditulis serta ditinjau oleh anggota tim. Rincian lengkap penggunaan AI terdokumentasi pada berkas [`docs/AI_USAGE.md`](docs/AI_USAGE.md).