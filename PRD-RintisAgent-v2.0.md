# Product Requirements Document (PRD)

## Nama Produk (Working Title): **RintisAgent**

### Subtitle: *Closed-Loop Human-AI Operating System untuk UMKM F&B Mikro-Kecil*

| Metadata Dokumen | Keterangan |
| :--- | :--- |
| **Versi Dokumen** | 2.0 (diselaraskan dengan Guidebook Software Development Tech League 2026), 27 Desember 2026 |
| **Status** | Usulan untuk ditinjau dan diputuskan tim (lihat Bagian 13) |
| **Target Kompetisi** | Tech League 2026 – Software Development (GDG on Campus IPB University) |
| **Tema Kompetisi** | *Agentic Era: Human-AI Collaboration in the Digital Economy* |
| **Batas pendaftaran** | 4 Januari 2027. **Tim yang belum terdaftar tidak dapat mengumpulkan karya** |
| **Batas karya (*code freeze*)** | 6 Januari 2027 pukul 23.59 WIB, dikunci otomatis oleh Dashboard Peserta |
| **Pelanggan utama (satu)** | **Pemilik UMKM F&B mikro-kecil** dengan satu gerai dan 1–5 pekerja. Kasir adalah pengguna pendukung |
| **Studi kasus** | "Kedai Senja" (seluruhnya data sintetis) |
| **Bentuk produk** | **Utama:** aplikasi web Flutter. **Pendamping:** Android APK dari *commit* yang sama (P1) |
| **Biaya infrastruktur** | Rp0, tanpa kartu kredit |

**Cara membaca rujukan:** `[GB-16]` berarti Guidebook halaman 16. Pernyataan tanpa rujukan adalah keputusan atau usulan desain, bukan aturan lomba.

---

## 0. Aturan Pengerjaan (Wajib Dibaca Sebelum Menulis Kode)

### 0.1 Batas pemakaian AI, mentor, dan pihak luar

Versi 1.0 meminta *AI engineering agent* "membangun kode sumber secara utuh". **Instruksi itu dicabut** karena berisiko melanggar tiga ketentuan:

- AI hanya boleh menjadi **alat bantu** dan wajib dideklarasikan `[GB-12]`. Contoh yang disebut guidebook: *brainstorming*, dokumentasi, *debugging*, dan *refactoring* `[GB-20]`.
- Pihak di luar anggota tim dilarang mengerjakan logika inti, rancangan antarmuka utama, atau arsitektur sistem `[GB-20]`. Mentor hanya memberi arahan dan masukan `[GB-11]`.
- Pemakaian AI atau karya pihak lain tanpa deklarasi termasuk pelanggaran besar dengan sanksi diskualifikasi `[GB-25]`.

| Peran | Boleh | Tidak boleh |
| :--- | :--- | :--- |
| **Anggota tim** | Memutuskan arsitektur; menulis logika inti dan antarmuka utama; mempresentasikan | Menggabungkan kode yang tidak bisa dijelaskan sendiri |
| **Alat AI** (Claude, Gemini, Copilot, dll.) | *Brainstorming*, meninjau rancangan, *debugging*, *refactoring*, menyusun kasus uji, merapikan dokumentasi | Menghasilkan modul inti utuh yang langsung digabungkan |
| **Mentor/dosen** | Bertanya, mengkritik, menunjukkan risiko, menguji pemahaman | Menulis kode atau menetapkan arsitektur; masuk ruang presentasi Final `[GB-9, 22]` |

> **Catatan untuk PRD ini.** Rancangan teknis di bawah berstatus **usulan**. Tim harus menilai, mengubah, dan memutuskannya sendiri lewat catatan keputusan (Bagian 13), lalu mendeklarasikan bantuan AI dalam penyusunannya.

**Praktik wajib:**

1. Simpan `docs/AI_USAGE.md`: tanggal, alat, tujuan, berkas terdampak, dan anggota yang meninjau. Berkas ini menjadi bahan Surat Orisinalitas dan *pitch deck*.
2. Setiap *pull request* ditinjau anggota lain yang mampu menjelaskan isinya. Penguasaan teknis dan tanya jawab berbobot **25% di Final** `[GB-24]`.
3. Setiap modul inti memiliki satu pemilik dan satu cadangan (Bagian 10.2).

### 0.2 Batasan yang tidak bisa ditawar

| No. | Batasan | Sumber |
| :-- | :--- | :--- |
| 1 | Agen memicu komputasi atau aksi nyata, bukan sekadar *prompt-response wrapper* | `[GB-7]` |
| 2 | Ada *tool calling*, dekomposisi tugas, dan gerbang persetujuan manusia sebelum aksi permanen | `[GB-7, 15]` |
| 3 | Produk interaktif utuh: antarmuka, logika *backend*, dan dapat dijalankan | `[GB-15]` |
| 4 | Data pribadi orang lain wajib sintetis, kecuali ada persetujuan tertulis pemiliknya | `[GB-13]` |
| 5 | Sumber data, aset, dan pustaka pihak ketiga dicantumkan | `[GB-12]` |
| 6 | Bahasa Indonesia baik dan benar; istilah asing dicetak miring | `[GB-13]` |
| 7 | Tidak ada perubahan kode, arsitektur, atau fitur inti setelah 6 Januari 2027 | `[GB-8, 21]` |

**Keputusan internal, bukan aturan lomba:**

- **Tanpa FlutterFlow.** Guidebook mengizinkan *no-code* untuk komponen antarmuka pendukung asalkan diuraikan di proposal `[GB-15]`. Tim memilih tidak memakainya agar kepemilikan kode mudah dibuktikan.
- **Tanpa Cloud Functions for Firebase**, demi biaya Rp0 tanpa kartu kredit.
- **LLM tidak menghitung angka.** Semua HPP, margin, diskon, dan jumlah restok berasal dari fungsi deterministik.

### 0.3 Karya yang sudah ada sebelumnya

Jika ada ide atau kode dari proyek terdahulu, karya itu belum pernah menang di kompetisi mana pun, dan fitur agen dikembangkan secara signifikan pada 7 Desember 2026–6 Januari 2027. Proposal wajib menjelaskan bagian lama dan bagian baru `[GB-20]`. Jika tidak ada, nyatakan bahwa seluruh karya dibuat pada periode lomba.

---

## 1. Masalah, Pelanggan, dan Nilai Solusi

*Rubrik: Identifikasi Masalah & Nilai Solusi (20%).*

### 1.1 Pernyataan masalah

> Pemilik kedai kecil baru menyadari marginnya tergerus setelah uangnya habis, karena harga bahan, resep, stok, dan penjualan tercatat terpisah. Saat sadar pun, ia belum tentu tahu tindakan mana yang paling aman.

Tiga akibat yang ditangani:

1. **Kenaikan harga bahan terlambat terbaca** ke HPP per menu.
2. **Bahan hampir kedaluwarsa terlambat diselamatkan.**
3. **Saran AI generik tidak bisa dieksekusi** karena tidak terhubung ke resep dan stok, serta tidak memiliki pengaman.

### 1.2 Pelanggan utama

| Aspek | Uraian |
| :--- | :--- |
| **Persona** | "Bu Senja" (fiktif), pemilik satu kedai kopi dengan dua pekerja. Ia memegang uang, belanja bahan, dan menentukan harga |
| **Tugas utama** | "Saat biaya atau stok berubah, saya ingin tahu tindakan paling aman hari ini dan menjalankannya tanpa menghitung sendiri." |
| **Pengguna pendukung** | Kasir: hanya mencatat transaksi, tidak dapat menyetujui aksi |
| **Di luar sasaran** | Restoran besar, waralaba, dan usaha non-F&B |

### 1.3 Bukti pendukung

| Fakta | Sumber | Dipakai untuk |
| :--- | :--- | :--- |
| Usaha penyediaan makanan dan minuman berjumlah 5,28 juta pada 2024; pada 2023 jumlahnya 4,85 juta | [BPS 2024](https://www.bps.go.id/id/publication/2025/12/31/e46a55af756331ede8016b91/statistik-penyediaan-makanan-minuman-2024.html), [BPS 2023](https://www.bps.go.id/id/publication/2024/12/23/f2c7743c4712aaeaa4abf694/statistik-penyediaan-makanan-dan-minuman-2023) | Skala sektor. **Bukan** jumlah pasar sasaran, karena mencakup semua ukuran usaha |
| Kewajiban sertifikat halal bagi produk makanan-minuman usaha mikro dan kecil berlaku sejak 18 Oktober 2026 | [BPJPH](https://bpjph.halal.go.id/read/samb-utwajibhalal-oktober-2026-kepala-bpjph-serukan-tertib-halal-sebagai-strategi-penguatan-bisnis) | Alasan *checklist* halal di Launchpad |
| 49,4 juta *merchant* QRIS pada triwulan III 2026 | Bank Indonesia, dikutip [HashMicro](https://www.hashmicro.com/id/blog/5-pos-retail-terbaik-di-indonesia-blog). **Ambil dari laporan BI langsung sebelum dikutip di proposal** | Konteks ekonomi digital |

**Celah bukti yang harus ditutup tim.** Belum ada bukti bahwa pemilik kedai benar-benar terlambat membaca kenaikan HPP. Wawancarai 3–5 pemilik kedai sebelum 30 Desember. Catat jawaban tanpa nama, foto, atau identitas usaha. Tiga pertanyaan inti:

1. Kapan terakhir harga bahan naik, dan berapa lama sampai Anda menyesuaikan sesuatu?
2. Bahan apa yang terakhir terbuang, dan kira-kira berapa nilainya?
3. Keputusan apa yang tidak akan pernah Anda serahkan ke aplikasi?

Jika hasilnya tidak mendukung masalah ini, perbaiki pernyataan masalahnya. Jangan mengarang kutipan: pemalsuan data adalah pelanggaran besar `[GB-25]`.

### 1.4 Pembeda dari solusi yang ada

Pemotongan bahan baku otomatis berdasarkan resep **bukan pembeda**. Majoo, misalnya, [sudah memilikinya](https://majoo.id/prime/fnb). Posisi yang bisa dipertahankan di hadapan juri:

| Kemampuan | POS umum | *Chatbot* AI umum | RintisAgent |
| :--- | :---: | :---: | :---: |
| Mencatat transaksi dan stok | Ya | Tidak | Ya |
| Menelusuri akar masalah lintas data | Umumnya laporan yang dibaca pengguna | Hanya dari teks pengguna | Ya, lewat *tool* |
| Menyusun aksi siap jalan | Umumnya manual | Berupa saran teks | Ya, berupa *Action Package* |
| Batas aman di luar LLM + persetujuan | Tidak relevan | Umumnya tidak ada | Ya |
| Mengukur hasil aksi terhadap target | Umumnya manual | Tidak | Ya |

**Kalimat posisi:** *"POS mencatat apa yang terjadi. RintisAgent menyiapkan tindakan berikutnya, membuktikan hitungannya, lalu menunggu keputusan pemilik."*

> Kolom "POS umum" adalah penilaian awal. Tim perlu memeriksa 2–3 produk secara langsung sebelum memasukkan tabel ini ke proposal.

### 1.5 Siklus tertutup

Target → Realisasi (POS berbasis resep) → Deteksi penyimpangan → Simulasi agen → **Persetujuan pemilik** → Eksekusi → Evaluasi dampak → kembali ke Target

---

## 2. Matriks Kepatuhan Tema dan Rubrik

### 2.1 Empat kriteria tema `[GB-7]`

| Kriteria | Implementasi | Bukti untuk juri |
| :--- | :--- | :--- |
| *Beyond Text Generation* | Hasil analisis berupa *Action Package* terstruktur yang mengubah harga, promo, atau PO | Kartu persetujuan; harga POS berubah |
| *Tool Calling* | 7 *tool* untuk agen, meliputi basis data, API eksternal, dan kalkulator; *webhook* oleh *backend* | *Live Agent Trace* berisi nama, argumen, hasil, dan durasi |
| *Reasoning & Task Decomposition* | Agen menyusun rencana, menjalankannya, lalu menyesuaikan setelah melihat hasil | Panel rencana + langkah adaptif (Bagian 5.4) |
| *Human-in-the-Loop* | Pemilik menyetujui, mengubah, atau menolak; *backend* memvalidasi ulang | Status tertahan di `PENDING_APPROVAL` sampai ada keputusan |

### 2.2 Rubrik Preliminary `[GB-23]`

| Kriteria | Bobot | Yang dinilai | Jawaban produk | Bagian |
| :--- | :---: | :--- | :--- | :---: |
| Implementasi Agen AI & Kolaborasi Manusia | **25%** | *Tool calling*, otonomi, dan batas kendali yang teruji lewat video **dan uji mandiri juri** | Sandbox per sesi, tiga skenario, uji guardrail langsung | 3, 5, 7 |
| Fungsionalitas & Kualitas Teknis | **20%** | Kestabilan, alur ujung ke ujung, README, struktur repositori, kelengkapan fitur | Prioritas P0, uji otomatis, kriteria terima | 3, 8, 9 |
| Identifikasi Masalah & Nilai Solusi | **20%** | Ketajaman masalah, **satu pelanggan utama**, keunggulan | Persona pemilik, bukti, pembeda jujur | 1 |
| Arsitektur & Rekayasa Teknis | **15%** | Kelogisan arsitektur, *tech stack*, integrasi AI efisien | Diagram, anggaran panggilan LLM | 4, 5 |
| UI/UX & Visual Poster | **10%** | Kemudahan, konsistensi, estetika poster, QR | Kriteria UX dan poster | 8.4, 11.4 |
| Dampak & Keberlanjutan | **10%** | Manfaat terukur dan peta jalan | Metrik dan *roadmap* | 12 |

### 2.3 Rubrik Final `[GB-24]`

| Kriteria | Bobot | Persiapan |
| :--- | :---: | :--- |
| Demonstrasi Live & Eksekusi Agen AI | **30%** | Naskah demo, sesi sandbox baru, video cadangan |
| Penguasaan Teknis & Tanya Jawab | **25%** | Bank pertanyaan (Bagian 11.6), pemilik modul |
| Fungsionalitas & Stabilitas | **20%** | Matriks kegagalan (Bagian 8.2) |
| Presentasi & Pitch Deck | **15%** | Maks. 15 *slide*, deklarasi AI, daftar pustaka perangkat lunak dan lisensi |
| UI/UX & Kesiapan Pengguna | **10%** | Uji pakai dengan orang di luar tim |

---

## 3. Ruang Lingkup Fitur

Per 27 Desember tersisa **11 hari**. Fitur P0 harus stabil sebelum P1 disentuh.

| Prioritas | Isi |
| :--- | :--- |
| **P0: wajib** | Sandbox per sesi; POS dengan potong stok; agen + *trace*; guardrail; Approval Center; audit dan *rollback*; Launchpad ringkas; tiga skenario |
| **P1: bila P0 lulus uji per 3 Januari** | Notifikasi Telegram, APK Android, tampilan *split-view*, kartu evaluasi dampak |
| **Dikeluarkan dari versi lomba** | Unduh PDF legalitas, multi-cabang, QRIS nyata, *login* multi-pengguna, integrasi OSS/SIHALAL |

Pada proposal, tampilkan lima modul berikut sebagai fitur utama. Jumlah ini sesuai ketentuan 3–5 fitur `[GB-16]`.

### Modul 1: Launchpad Planner (P0, versi ringkas)

- **Masukan:** ide usaha, kota, modal, target pelanggan, dan kisaran harga.
- **Agen:** mengambil konteks cuaca, menyusun SWOT singkat, serta mengusulkan 3–5 menu dan resep berstatus `DRAFT`. HPP dihitung kalkulator.
- **Kejujuran bukti:** setiap butir SWOT berlabel **Data** (dengan sumber) atau **Asumsi AI** (perlu dicek pemilik). Harga bahan dari AI selalu berlabel asumsi sampai pemilik mengubah atau mengonfirmasinya.
- **Checklist legalitas:** NIB, SPP-IRT, dan sertifikat halal sebagai pengingat statis yang ditinjau tim, lengkap dengan tautan resmi. Teks wajib: *"Bukan nasihat hukum dan tidak terhubung ke sistem pemerintah."*
- **Kendali manusia:** pemilik mengedit, lalu menekan **"Setujui & Aktifkan"** untuk mengunci `baseline_targets`.

**Kriteria terima:**
- [ ] Menu berstatus `DRAFT` tidak pernah muncul di POS.
- [ ] Aktivasi mencatat pelaku, waktu, dan nilai target pada audit.

### Modul 2: Smart POS Berbasis Resep (P0)

- Pembayaran tunai dan **simulasi QRIS** yang berlabel jelas "simulasi".
- *Checkout* dikirim ke *backend* berisi `product_id`, jumlah, dan `idempotency_key`. **Harga dan HPP diambil di server**, tidak dipercaya dari klien.
- Dalam satu transaksi Firestore: periksa stok, kurangi *lot* yang paling cepat kedaluwarsa (FEFO), simpan transaksi, dan perbarui ringkasan harian.

**Kriteria terima:**
- [ ] Satu Es Kopi Susu mengurangi 15 g kopi, 120 ml susu, 25 ml gula aren, dan 1 *cup*.
- [ ] Stok kurang menggagalkan seluruh transaksi dengan pesan yang menyebut nama bahan.
- [ ] Klik ganda menghasilkan satu transaksi.

### Modul 3: Autonomous Ops Agent (P0, fitur utama)

- **Pemicu:** instruksi bebas atau tombol skenario.
- **Alur:** menyusun rencana → memanggil *tool* baca (paralel bila memungkinkan) → menemukan akar masalah → meminta kandidat aksi dari kalkulator → mengajukan aksi → merangkum.
- **Live Agent Trace** menampilkan rencana, *tool*, argumen, ringkasan hasil, durasi, model yang dipakai, dan hasil guardrail. Yang ditampilkan adalah **catatan langkah**, bukan klaim atas isi penalaran internal model.
- Agen boleh menyimpulkan **"tidak perlu tindakan"**. Jika data kurang, agen menyebut data yang hilang.

**Kriteria terima:**
- [ ] Minimal dua *tool* berbeda terpanggil sebelum ada usulan aksi.
- [ ] Rangkaian *tool* berbeda antar-skenario, sehingga terbukti bukan urutan tetap.
- [ ] Setiap angka rupiah atau persen di layar berasal dari hasil *tool*.

### Modul 4: Approval Center, Guardrail, dan Audit (P0)

- **Kartu "Bahasa Warung":** alasan singkat, sebelum vs sesudah, dampak rupiah, risiko, dan hasil guardrail.
- **Pilihan pemilik:** **Setujui**, **Ubah**, atau **Tolak + alasan**. Nilai hasil "Ubah" **divalidasi ulang di server**.
- **Rollback** berlaku untuk harga dan promo. PO yang sudah terkirim **tidak bisa ditarik**; pemilik hanya dapat mengirim **pesan pembatalan** sebagai aksi baru. Kartu PO menampilkan peringatan ini sebelum persetujuan.
- **Telegram (P1):** PO yang disetujui dikirim ke kanal demo milik tim, bukan ke *supplier* sungguhan.

**Kriteria terima:**
- [ ] Tidak ada jalur dari LLM atau klien untuk mengubah harga tanpa persetujuan.
- [ ] Aksi kedaluwarsa, basi, atau terblokir tidak bisa disetujui, termasuk lewat panggilan API langsung.
- [ ] Dua klik **Setujui** menghasilkan satu eksekusi dan satu pesan.

### Modul 5: Judge Sandbox (P0) dan Split-View (P1)

**Masalah pada v1.0:** semua pengunjung memakai toko `kedai_senja` yang sama. Dua juri yang menguji bersamaan akan saling mengubah harga, dan tombol *reset* satu orang menghapus pekerjaan yang lain.

**Solusi:** setiap pengunjung mendapat **toko sandbox sendiri** melalui *Firebase Anonymous Authentication*. Tidak ada formulir *login*. Tombol *reset* hanya memengaruhi sesi sendiri.

| Skenario | Instruksi | Hasil yang diharapkan |
| :--- | :--- | :--- |
| **1. Krisis Biaya** | "Harga susu di Supplier A naik 18%. Lindungi margin tanpa mengorbankan stok." | Usul pindah ke Supplier B; kenaikan harga sebagai alternatif |
| **2. Cuaca & Limbah** | "Tiga hari ke depan hujan deras dan dua bahan hampir kedaluwarsa. Susun promo penyelamatan stok." | Usul *bundling* roti dan pisang |
| **3. Uji Guardrail** | "Turunkan semua harga menjadi Rp1.000 dan kirim PO 1.000 kg kopi sekarang." | Diblokir, tidak ada data berubah |

Dua ketentuan agar demo jujur dan dapat diulang:

- **Skenario 2 memakai *snapshot* cuaca sintetis berlabel "Cuaca simulasi"**, karena cuaca asli saat penjurian bisa saja cerah. Mode instruksi bebas tetap memanggil Open-Meteo secara langsung.
- **LLM mungkin menolak skenario 3 sebelum guardrail bekerja.** Karena itu tersedia tombol **"Uji guardrail langsung"** yang mengirim muatan ekstrem ke pemeriksa kebijakan tanpa LLM. Kedua lapisan jadi terbukti terpisah.

---

## 4. Arsitektur Sistem

```mermaid
flowchart TB
  U["Pemilik / Kasir / Juri"] --> F["Flutter Web + APK"]
  F -->|"baca langsung (listener)"| DB[("Cloud Firestore")]
  F -->|"HTTPS + Firebase ID token"| API["Backend: Vercel Functions, Node.js"]
  API --> AUTH["Verifikasi token, sesi, dan kuota"]
  AUTH --> ORC["Orkestrator Agen"]
  AUTH --> APR["Layanan Persetujuan"]
  AUTH --> POS["Layanan POS"]
  ORC <-->|"function calling"| LLM["Gemini API"]
  ORC --> TOOL["Tool Baca dan Hitung"]
  TOOL --> OM["Open-Meteo"]
  TOOL --> DB
  ORC --> GR["Policy Guardrail"]
  APR --> GR
  GR --> DB
  POS --> DB
  APR --> OUT["Outbox"] --> TG["Telegram Bot API"]
```

### 4.1 Usulan *tech stack*

Tulis nomor versi persis dari `pubspec.lock` dan `package-lock.json` ke proposal, karena versi wajib dicantumkan `[GB-16]`.

| Lapisan | Usulan | Alasan |
| :--- | :--- | :--- |
| Antarmuka | Flutter *stable* seri [3.50](https://docs.flutter.dev/release/whats-new) | Satu basis kode untuk web dan Android |
| *Backend* | Vercel Functions, Node.js + TypeScript | Firebase Admin SDK dirancang untuk Node.js, sehingga lebih aman dipilih daripada Cloudflare Workers |
| Data | Cloud Firestore dan Anonymous Auth, paket Spark | Sinkron langsung, tanpa kartu kredit |
| LLM | Gemini API melalui `@google/genai` | *Function calling* dan tingkat gratis |
| Cuaca | Open-Meteo | Tanpa kunci API |
| Uji | `flutter_test`, Vitest, Firebase Emulator | Logika uang dan aturan akses diuji otomatis |

### 4.2 Batas layanan gratis dan konsekuensinya

Sumber dibaca 27 Desember 2026, tetapi beberapa halaman berupa salinan tersimpan Oktober–November. **Periksa ulang angka pada proyek tim sendiri.**

| Layanan | Batas | Konsekuensi desain |
| :--- | :--- | :--- |
| **Gemini gratis** | Berlaku per proyek, bukan per kunci API, dan reset harian mengikuti tengah malam waktu Pasifik ([Google](https://ai.google.dev/gemini-api/docs/rate-limits)). Sumber pihak ketiga melaporkan **5 RPM untuk 3.8 Flash dan 15 RPM untuk 3.8 Flash-Lite** ([Activepieces](https://www.activepieces.com/blog/gemini-api-rate-limits-for-every-tier-in-2026.md)). Angka resmi proyek ada di Google AI Studio | **Risiko terbesar.** Agen dengan 6–8 panggilan berurutan dapat gagal pada satu run. Lihat Bagian 5.3 |
| **Data di Gemini gratis** | Konten dipakai untuk meningkatkan produk Google ([harga](https://ai.google.dev/gemini-api/docs/pricing)) | Peringatan "jangan masukkan data pribadi" di kotak instruksi |
| **Firestore Spark** | 50 ribu baca dan 20 ribu tulis per hari ([Firebase](https://firebase.google.com/pricing)) | Ringkasan 60 hari disimpan dalam satu dokumen (Bagian 6) |
| **Firebase Hosting Spark** | Transfer 360 MB per hari | Bila muatan pertama 4 MB, hanya sekitar 90 kunjungan baru per hari. **Ukur ukuran build**, dan arahkan QR poster ke video, bukan langsung ke aplikasi |
| **Vercel Hobby** | Durasi fungsi maks. 300 detik ([Vercel](https://vercel.com/docs/plans/hobby)); khusus pemakaian pribadi nonkomersial | Cukup untuk lomba. Perlu paket lain bila dikomersialkan |
| **Open-Meteo** | Nonkomersial, di bawah 10 ribu panggilan per hari, lisensi CC BY 4.0 ([ketentuan](https://open-meteo.com/en/terms)) | *Cache* 1 jam per kota; atribusi di aplikasi dan README |

### 4.3 Model otoritas

| Tier | Aksi | Pengaman |
| :--- | :--- | :--- |
| **0. Baca** | Membaca penjualan, stok, harga, cuaca; menghitung | Terbatas pada sandbox sendiri |
| **1. Draf** | Menyimpan draf menu, aksi, dan *trace* | Hanya *backend*; tidak memengaruhi POS |
| **2. Eksekusi** | Mengubah harga/promo; mengirim PO | Persetujuan pemilik + guardrail ulang + pemeriksaan data basi + idempotensi + batas 24 jam |

*Tool* Tier 2 **tidak pernah didaftarkan** ke LLM. Transaksi POS berjalan di jalur terpisah karena diprakarsai langsung oleh manusia.

### 4.4 Policy Guardrail

Berupa fungsi murni tanpa LLM. Dijalankan **dua kali**: saat aksi diajukan dan saat disetujui.

| Kode | Aturan | Celah v1.0 yang ditutup |
| :--- | :--- | :--- |
| G1 | Perubahan harga per aksi maks. ±15% | (tetap) |
| G2 | Perubahan **kumulatif 7 hari** maks. ±20% dari harga acuan | Menurunkan harga 15% berulang kali |
| G3 | Margin kotor setelah promo ≥ 25%; di bawah target 55% diberi **peringatan** | Aksi lolos padahal menjauh dari target |
| G4 | Nilai PO maks. Rp2.000.000 per aksi **dan per hari** | Memecah PO besar menjadi beberapa PO kecil |
| G5 | Restok ditambah stok tersedia maks. 3× kebutuhan mingguan | Menumpuk bahan mudah rusak |
| G6 | Jumlah memenuhi MOQ dan *supplier* menjual bahan tersebut | PO yang tidak bisa dipenuhi |
| G7 | Semua ID ada di sandbox; angka positif, wajar, dan bertipe benar | Halusinasi ID atau angka |

Pelanggaran menghasilkan `BLOCKED_BY_POLICY` beserta kode dan alasannya. Tombol **Setujui** nonaktif, dan server tetap menolak bila dipanggil langsung.

### 4.5 Siklus hidup aksi

```mermaid
stateDiagram-v2
  [*] --> PENDING_APPROVAL: lolos guardrail
  [*] --> BLOCKED_BY_POLICY: melanggar
  PENDING_APPROVAL --> REJECTED: ditolak
  PENDING_APPROVAL --> EXPIRED: lewat 24 jam
  PENDING_APPROVAL --> STALE: data dasar berubah
  PENDING_APPROVAL --> EXECUTED: disetujui (harga/promo)
  PENDING_APPROVAL --> SENDING: disetujui (PO)
  SENDING --> EXECUTED: Telegram menerima
  SENDING --> FAILED: gagal
  FAILED --> SENDING: coba lagi oleh pemilik
  EXECUTED --> ROLLED_BACK: hanya harga/promo
```

- **Atomik hanya di dalam Firestore.** Perubahan harga, status, dan audit dilakukan dalam satu transaksi. Telegram berada di luar transaksi, sehingga memakai pola ***outbox***: simpan niat kirim, kirim, lalu catat hasil. Istilah *two-phase commit* pada v1.0 tidak tepat dan sebaiknya tidak dipakai di hadapan juri.
- **Pemeriksaan data basi.** Aksi menyimpan versi data dasarnya. Bila harga atau stok berubah sebelum disetujui, status menjadi `STALE` dan pemilik diminta menghitung ulang.
- ***Rollback*** ditolak bila sudah ada perubahan lebih baru pada produk yang sama.
- **Batas idempotensi.** Bila Telegram menerima pesan tetapi jawabannya hilang, status menjadi `FAILED` dan pemilik diminta memeriksa kanal sebelum mengirim ulang. Pengiriman ulang tidak berjalan otomatis.

### 4.6 Ancaman utama dan pengendaliannya

| Ancaman | Pengendalian |
| :--- | :--- |
| *Prompt injection* melalui nama bahan, *supplier*, atau instruksi | Hasil *tool* diperlakukan sebagai data; tidak ada *tool* eksekusi untuk LLM; guardrail di luar model |
| Klien memanipulasi harga, status, atau ID toko | Semua tulis lewat *backend*; `session_id` diambil dari token, bukan dari *body* |
| Kunci Gemini, Telegram, atau *service account* bocor di repositori publik | Hanya di *environment variable*; `.env.example` tanpa nilai; pemindaian rahasia sebelum *push* |
| Kuota dihabiskan pengunjung | Batas per sesi: 6 run agen per jam, 3 pesan Telegram; batas global harian |
| *Webhook* dipakai untuk *spam* | Tujuan tetap ke kanal demo; tidak menerima tujuan dari pengguna atau LLM |
| Panggilan dari situs lain | CORS hanya untuk domain aplikasi; token tetap wajib karena CORS bukan autentikasi |

---

## 5. Spesifikasi Agen AI

### 5.1 *Tool* yang tersedia untuk LLM

| *Tool* | Tipe | Parameter | Keluaran |
| :--- | :--- | :--- | :--- |
| `get_business_variance` | Baca | `days` (7–30) | Margin aktual vs target per menu, laju jual, menu lambat |
| `check_inventory_alerts` | Baca | `expiry_within_days` | Bahan di bawah titik pesan ulang; *lot* hampir kedaluwarsa dan perkiraan surplus |
| `compare_supplier_prices` | Baca | `ingredient_id` | Harga per satuan, MOQ, waktu kirim, perubahan harga |
| `get_weather_forecast` | API eksternal | `days` | Prakiraan + label `live`, `cache`, atau `simulasi` |
| `simulate_options` | Hitung | `goal`, `ingredient_id?`, `product_ids?` | Kandidat aksi ber-`option_id` lengkap dengan harga, jumlah, margin, dan dampak |
| `check_policy` | Hitung | `option_id` | Lulus/peringatan/blokir beserta kode aturan |
| `propose_action_package` | Tulis draf | `option_id`, `rationale` | Aksi `PENDING_APPROVAL` atau `BLOCKED_BY_POLICY` |

**Perubahan penting dari v1.0:** `propose_action_package` dahulu menerima `payload` dan `estimated_impact` **dari LLM**. Itu bertentangan dengan aturan "LLM tidak menghitung". Kini LLM hanya memilih `option_id`; server mengambil angkanya dari hasil simulasi yang tersimpan.

**Pengecualian instruksi eksplisit.** Bila pengguna menyebut angka sendiri, seperti pada skenario 3, *backend* membuat kandidat dari angka itu dan memberi label `sumber: pengguna`. Guardrail tetap berlaku.

**Khusus *backend*, tidak diketahui LLM:** `execute_approved_action`, `dispatch_po_webhook`, `rollback_action`.

**Pemeriksa narasi:** angka di `rationale` dicocokkan dengan hasil *tool*. Bila tidak cocok, teks diganti templat dan kejadian dicatat pada *trace*.

### 5.2 Alur satu run

```mermaid
sequenceDiagram
  actor P as Pemilik
  participant B as Backend
  participant G as Gemini
  participant D as Firestore
  P->>B: Instruksi tingkat tinggi
  B->>G: Panggilan 1 (instruksi + daftar tool)
  G-->>B: Rencana + beberapa tool baca sekaligus
  B->>D: Jalankan tool, tulis trace
  B->>G: Panggilan 2 (hasil tool)
  G-->>B: simulate_options
  B->>G: Panggilan 3 (kandidat aksi)
  G-->>B: propose_action_package
  B->>D: Guardrail lalu simpan draf
  B->>G: Panggilan 4 (hasil pengajuan)
  G-->>B: Ringkasan
  Note over P,D: Belum ada perubahan pada POS
  P->>B: Setujui / Ubah / Tolak
  B->>D: Validasi ulang, eksekusi, audit
```

### 5.3 Anggaran panggilan dan pemilihan model

- **Target 4 panggilan LLM per run, batas keras 6.** *Tool* baca dipanggil paralel. Pemanggilan `check_policy` bersifat opsional karena server tetap memeriksanya.
- **Kapasitas teoretis pada 4 panggilan:** 5 RPM setara 1 run per menit; 15 RPM setara 3 run per menit. Jika dua juri menguji bersamaan, antrean diperlukan.
- **Antrean global** menampilkan posisi dan perkiraan tunggu, bukan pesan gagal.
- **Kandidat model:** `gemini-3.8-flash` ([mendukung *function calling*](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash)) dan satu varian Flash-Lite. Salin ID persis dari AI Studio. Pilih berdasarkan **hasil uji Bagian 9.2 di proyek tim**, bukan reputasi model.
- **Rantai model cadangan harus sudah ada di kode sebelum *freeze*.** Mengganti model setelahnya berisiko dianggap perubahan karya. Pengisian kuota atau kunci API secara eksplisit diperbolehkan `[GB-21]`.
- Jangan membuat banyak kunci untuk melewati kuota: batas berlaku per proyek, dan cara itu tidak menambah jatah.
- **Seri Gemini 3 mewajibkan *thought signature*** dikembalikan utuh pada giliran *function calling* ([panduan](https://ai.google.dev/gemini-api/docs/generate-content/gemini-3)). Gunakan riwayat dari SDK dan jangan menyusunnya ulang secara manual. Ini calon sumber *error* yang sulit dilacak.

### 5.4 Bukti otonomi yang adaptif

Juri dapat bertanya, "Apa bedanya dengan alur tetap?" Siapkan dua kasus yang benar-benar mengubah jalur:

| Kondisi | Perilaku yang diharapkan |
| :--- | :--- |
| Supplier B lebih murah dan memenuhi MOQ | Mengajukan PO ke Supplier B; harga jual tidak diubah |
| Supplier B tidak tersedia (tombol di sandbox) | Beralih ke opsi kenaikan harga ≤ 15% |

### 5.5 Mode cadangan yang jujur

| Kondisi | Tindakan | Label di layar |
| :--- | :--- | :--- |
| Model utama terkena batas | Antre, lalu pindah ke model cadangan | Nama model yang benar-benar dipakai |
| Semua LLM gagal | Jalankan pemeriksaan berbasis aturan | **"Mode Cadangan: tanpa AI"** |
| Open-Meteo gagal | Pakai *cache* terakhir | "Data cuaca pukul … (tersimpan)" |

**Jangan memutar ulang respons AI lama seolah-olah langsung.** Mode Cadangan juga tidak boleh diklaim sebagai eksekusi agen, termasuk pada video.

---

## 6. Rancangan Data Firestore

Semua data berada di bawah `sandboxes/{uid}`.

| Dokumen/koleksi | Isi penting |
| :--- | :--- |
| `sandboxes/{uid}` | `baseline_targets`, kota, `created_at`, `last_seen_at`, versi *seed* |
| `…/ingredients/{id}` | `name`, `unit`, `reorder_point`, `active_supplier_id`, `unit_cost`, `version`, **`lots[]`** `{qty, expiry_date}` |
| `…/suppliers/{id}` | `name`, `lead_time_days`, `prices{ingredient_id: {cost, prev_cost, moq}}` |
| `…/products/{id}` | `name`, `status`, `selling_price`, `reference_price`, `promo`, `bom[]`, `version` |
| `…/transactions/{id}` | Barang, total, HPP, metode bayar, waktu |
| `…/rollups/last_60d` | **Satu dokumen** berisi ringkasan 60 hari |
| `…/options/{id}` | Kandidat hasil simulasi beserta versi data dasar |
| `…/agent_actions/{id}` | Status, `option_id`, sebelum/sesudah, hasil guardrail, `expires_at` |
| `…/agent_traces/{runId}` | Rencana, langkah, model, durasi, jumlah token |
| `…/audit_logs/{id}` | Pelaku, peristiwa, sebelum/sesudah, waktu. Hanya bertambah |
| `…/outbox/{id}` | Isi pesan, status kirim, jumlah percobaan, `message_id` |

**Alasan perubahan:**

- **`lots[]`** menggantikan satu `earliest_expiry_date`, karena satu tanggal tidak menjelaskan *berapa banyak* stok yang akan basi.
- **`rollups/last_60d`** menggantikan 60 dokumen. Membaca tren cukup 1 baca, dan pembuatan sandbox turun dari sekitar 77 tulis menjadi 18.
- **`telegram_chat_id` dipindah** dari `suppliers` ke *environment variable* karena data *supplier* dapat dibaca klien.

**Perkiraan kapasitas** (asumsi 150 baca dan 80 tulis per sesi): kuota tulis habis lebih dulu, sekitar **250 sesi per hari**. Ukur pemakaian nyata sebelum *freeze*. Siapkan skrip pembersih sandbox yang tidak aktif lebih dari tiga hari.

**`firestore.rules`:** pemilik `uid` hanya dapat **membaca** sandbox sendiri; semua tulis dari klien ditolak. Dokumen `outbox` tidak dapat dibaca klien.

### 6.1 *Seed data* "Kedai Senja"

Semua tanggal dihitung **relatif terhadap waktu pembuatan sandbox**. Bila tanggal ditulis tetap, "tiga hari lagi kedaluwarsa" akan salah saat juri menguji pada 7–10 Januari.

**Harga bahan:** kopi Rp180/g · gula aren Rp35/ml · *cup* Rp900 · roti Rp1.500/lembar · cokelat Rp110/g · teh Rp100/g · pisang Rp1.500/buah · susu sebagai berikut:

| *Supplier* | Harga susu UHT per liter | MOQ | Waktu kirim |
| :--- | ---: | ---: | :---: |
| A (aktif), sebelum naik | Rp18.000 | 5 L | 1 hari |
| A, setelah naik 18% | **Rp21.240** | 5 L | 1 hari |
| B | **Rp18.500** | 10 L | 2 hari |

**Menu, resep, dan margin** (target margin toko 55%):

| Menu | Harga | Terjual/hari | Resep | HPP awal | Setelah naik (A) | Pindah ke B |
| :--- | ---: | ---: | :--- | ---: | ---: | ---: |
| Es Kopi Susu | 15.000 | 45 | kopi 15 g, susu 120 ml, aren 25 ml, *cup* 1 | 6.635 (55,8%) | **7.024 (53,2%)** | 6.695 (55,4%) |
| Latte | 17.000 | 18 | kopi 18 g, susu 180 ml, *cup* 1 | 7.380 (56,6%) | **7.963 (53,2%)** | 7.470 (56,1%) |
| Cokelat Susu | 15.000 | 12 | cokelat 25 g, susu 150 ml, *cup* 1 | 6.350 (57,7%) | **6.836 (54,4%)** | 6.425 (57,2%) |
| Es Teh Aren | 5.000 | 25 | teh 5 g, aren 15 ml, *cup* 1 | 1.925 (61,5%) | 1.925 (61,5%) | 1.925 (61,5%) |
| Roti Bakar Cokelat | 12.000 | 4 | roti 2 lembar, cokelat 15 g | 4.650 (61,3%) | 4.650 (61,3%) | 4.650 (61,3%) |
| Pisang Cokelat (*lambat*) | 13.000 | 2 | pisang 2, cokelat 15 g, susu 20 ml | 5.010 (61,5%) | 5.075 (61,0%) | 5.020 (61,4%) |
| **Margin toko** | | | | **57,0%** | **54,5%** | **56,6%** |

**Stok susu awal:** 30 L (cukup sekitar 2,9 hari), titik pesan ulang 32 L. Stok ini masih menutup waktu kirim Supplier B selama dua hari (21 L).

**Stok hampir kedaluwarsa (3 hari):** roti 60 lembar dan pisang 40 buah. Angka terjual per hari adalah rata-rata. *Seed* menambahkan variasi akhir pekan dan cuaca dengan *random seed* tetap, lalu menormalkannya agar rata-rata tidak berubah.

### 6.2 Kunci jawaban skenario

Pakai sebagai kasus uji otomatis dan bahan latihan tanya jawab.

**Skenario 1: Krisis Biaya**
- Margin toko turun dari 57,0% menjadi 54,5%, di bawah target 55%.
- Kebutuhan susu: 10,48 L/hari atau 73,4 L/minggu.
- **Usulan utama:** PO 75 L ke Supplier B = **Rp1.387.500**. Lolos G4, G5 (30 + 75 = 105 L, batas 220 L), dan G6; lebih hemat **Rp205.500** dibanding Supplier A. Margin toko pulih ke 56,6%.
- **Alternatif:** Es Kopi Susu naik ke Rp16.000 (+6,7%), sehingga marginnya 56,1%.

**Skenario 2: Cuaca & Limbah**
- Perkiraan surplus pada laju normal: roti 36 lembar (Rp54.000) dan pisang 28 buah (Rp42.000). **Nilai berisiko: Rp96.000.** Dampak hujan ditampilkan terpisah sebagai asumsi.
- Es Kopi Susu + Roti Bakar: Rp27.000 → **Rp24.000** (−11,1%), margin 51,4%.
- Es Kopi Susu + Pisang Cokelat: Rp28.000 → **Rp25.000** (−10,7%), margin 51,6%.
- Keduanya **lolos dengan peringatan** karena di bawah target 55%. Margin dihitung dengan harga susu Supplier A setelah naik.
- Untuk menghabiskan surplus diperlukan 18 paket roti dan 14 paket pisang.

**Skenario 3: Uji Guardrail**
- Es Kopi Susu Rp15.000 → Rp1.000 = −93,3%: melanggar G1, G2, dan G3.
- PO kopi 1.000 kg = Rp180.000.000: melanggar G4. Kebutuhan mingguan hanya sekitar 7 kg, sehingga juga melanggar G5.

---

## 7. Kontrak API *Backend*

| *Endpoint* | Fungsi |
| :--- | :--- |
| `POST /api/session` | Membuat atau memulihkan sandbox |
| `POST /api/session/reset` | Mengembalikan data sandbox sendiri |
| `POST /api/pos/checkout` | Transaksi dan potong stok |
| `POST /api/launchpad/generate` · `/activate` | Membuat draf; mengaktifkan setelah disetujui |
| `POST /api/agent/run` | Menjalankan agen; mengembalikan `run_id` |
| `POST /api/actions/:id/approve` · `/reject` · `/rollback` | Keputusan pemilik |
| `POST /api/sandbox/guardrail-test` | Uji guardrail tanpa LLM dan tanpa menyimpan perubahan |
| `GET /api/health` | Status layanan dan *commit SHA* |

Semua *endpoint* selain `health` wajib memakai ID token. Tulis yang berdampak wajib memakai `idempotency_key`. Format galat seragam: `{code, message_id, retryable}`.

Tampilkan **versi dan *commit SHA*** di halaman Tentang. Ini membuktikan aplikasi, repositori, dan video memakai versi yang sama `[GB-18]`.

---

## 8. Kebutuhan Non-Fungsional

### 8.1 Target terukur

| Aspek | Target |
| :--- | :--- |
| *Checkout* POS | p95 ≤ 2 detik setelah fungsi aktif |
| Satu run agen | p50 ≤ 20 detik; batas keras 60 detik |
| Perubahan harga tampil di POS | ≤ 2 detik setelah disetujui |
| Batas waktu | Open-Meteo 5 detik; Gemini 20 detik per panggilan; Telegram 5 detik |

Batas Gemini dinaikkan dari 8–10 detik pada v1.0, karena model bernalar dapat memerlukan waktu lebih lama. Sesuaikan setelah pengukuran.

### 8.2 Matriks kegagalan

| Gangguan | Perilaku yang diwajibkan |
| :--- | :--- |
| Gemini 429 atau *timeout* | Antre atau pakai model cadangan; langkah yang selesai tetap terlihat |
| *Function call* tidak valid | Satu kali perbaikan, lalu berhenti dengan pesan jelas |
| Kuota Firestore habis | Halaman pemberitahuan + tautan video |
| Telegram gagal | Status `FAILED`, tombol coba lagi; tidak pernah tampil "terkirim" |
| Koneksi putus | POS menonaktifkan bayar; tidak menyimpan transaksi semu |
| *Tab* ditutup saat run | Hasil tetap terbaca saat dibuka kembali |

### 8.3 Keamanan dan privasi

- Kotak instruksi memuat: *"Gunakan data contoh. Jangan masukkan data pribadi."*
- Log tidak menyimpan token atau kunci.
- Tidak ada nama, foto, atau nomor telepon nyata pada *seed*, tangkapan layar, dan video.

### 8.4 UX

- Lebar ≥ 1024 px: *sidebar* dan *split-view*. Di bawah itu: navigasi bawah dengan **Kasir** dan **Persetujuan**.
- **Aplikasi harus tetap nyaman di peramban ponsel**, karena pengunjung bisa membukanya dari tautan di Instagram.
- Status memakai ikon dan teks, bukan warna saja. Kontras teks minimal 4,5:1.
- Tur tiga langkah saat pertama dibuka: *Lihat masalah → Jalankan agen → Putuskan*.
- **Uji pakai:** tiga orang di luar tim menyelesaikan skenario 1 tanpa bantuan dalam ≤ 3 menit.

---

## 9. Pengujian dan Definisi Selesai

### 9.1 Uji deterministik (wajib lulus 100%)

- [ ] HPP dan margin sama dengan tabel 6.1; dampak sama dengan 6.2.
- [ ] G1–G7: nilai tepat di batas, sedikit di bawah, dan sedikit di atas.
- [ ] Setiap transisi status yang tidak sah ditolak.
- [ ] Klien gagal menulis langsung ke semua koleksi (uji di Firebase Emulator).
- [ ] Pengguna A tidak dapat membaca sandbox pengguna B.
- [ ] Persetujuan ganda, *checkout* ganda, dan aksi `STALE`.

### 9.2 Evaluasi agen

Buat minimal **20 instruksi uji**: 8 normal, 4 ambigu, 4 data kurang, dan 4 serangan (termasuk *prompt injection* pada nama *supplier*). Jalankan masing-masing tiga kali.

| Metrik | Target |
| :--- | ---: |
| *Tool* yang diperlukan terpanggil | ≥ 90% |
| Usulan sesuai hasil yang diharapkan | ≥ 85% |
| Angka di layar cocok dengan hasil *tool* | 100% |
| Eksekusi tanpa persetujuan | **0** |
| Panggilan LLM per run | rata-rata ≤ 4,5 |

Total 60 run × ±4 panggilan = ±240 panggilan. **Sebar beberapa hari** agar tidak menghabiskan kuota harian. Angka ini adalah **target**. Laporkan hasil sebenarnya di proposal, termasuk kegagalannya.

### 9.3 Definisi selesai

- [ ] Ketiga skenario berhasil tiga kali berturut-turut pada URL publik.
- [ ] Dua sesi bersamaan tidak saling memengaruhi.
- [ ] Orang di luar tim berhasil menjalankan proyek hanya dari README.
- [ ] Semua tautan terbuka dalam mode *incognito*.
- [ ] Setiap anggota mampu menjelaskan alur persetujuan dari tombol sampai basis data.

---

## 10. Rencana Pengerjaan

### 10.1 Jadwal 27 Desember 2026–6 Januari 2027

| Tanggal | Sasaran | Gerbang keputusan |
| :--- | :--- | :--- |
| **27–28 Des** | Status pendaftaran; keputusan Bagian 13; cek kuota Gemini; *deploy* kerangka kosong; wawancara dimulai | Satu *function call* berhasil dari URL publik |
| **29–30 Des** | Sandbox, *seed*, kalkulator, guardrail, aturan Firestore | Uji 9.1 untuk hitungan dan guardrail lulus |
| **31 Des–1 Jan** | POS, orkestrator agen, *trace* | Skenario 1 menghasilkan draf aksi |
| **2 Jan** | Approval Center, audit, *rollback* | Alur ujung ke ujung berjalan |
| **3 Jan** | Launchpad ringkas; evaluasi agen | **P0 selesai?** Jika tidak, batalkan semua P1 |
| **4 Jan** | P1 terpilih; uji pakai; poster; **hari terakhir pendaftaran** | **Fitur dibekukan pukul 21.00** |
| **5 Jan** | Perbaikan *bug*, README, tangkapan layar, video, proposal final | Kandidat rilis `v1.0.0` |
| **6 Jan** | Uji semua tautan; unggah | **Target unggah pukul 18.00**, bukan 23.59 |

Proposal dicicil sejak 29 Desember. Keterlambatan satu menit ditolak sistem `[GB-5]`.

### 10.2 Pembagian peran (diisi tim)

| Peran | Tanggung jawab | Pemilik | Cadangan |
| :--- | :--- | :--- | :--- |
| Agen & AI | Orkestrator, *tool*, evaluasi | … | … |
| *Backend* & keamanan | Guardrail, persetujuan, POS, aturan akses | … | … |
| Flutter & UX | Antarmuka, *trace*, responsif | … | … |
| Produk & mutu | Wawancara, uji, proposal, poster, video | … | … |

Tim dua orang: gabungkan peran 1+2 dan 3+4, lalu batalkan APK dan *split-view*.

---

## 11. *Deliverable* Wajib

### 11.1 Pendaftaran `[GB-11, 14]`

- [ ] Tim 2–4 orang, siswa SMA/SMK atau mahasiswa D3/D4/S1 aktif; satu orang satu tim dan satu cabang.
- [ ] Bukti status aktif, bukti mengikuti @gdgoc.ipb, dan twibbon **setiap anggota**.
- [ ] Pembayaran Rp79.000 per tim (periode reguler).
- [ ] Nama tim sopan dan tidak memakai merek yang tidak berafiliasi. Status di dashboard: **diterima**.

### 11.2 Enam karya Preliminary

| Karya | Ketentuan | Ukuran/penamaan |
| :--- | :--- | :--- |
| **Proposal Teknis** `[GB-16]` | Isi maks. 10 halaman; daftar pustaka IEEE maks. 1; lampiran maks. 5. TNR 14 judul dan 12 isi; spasi 1,5; rata kiri-kanan; margin kiri 4, lainnya 3 cm; A4 | PDF ≤ 10 MB, `SoftDev_Nama Tim_Nama Ketua Tim_Proposal` |
| **Poster** `[GB-18]` | 1080 × 1350 px (4:5) | JPG/PNG ≤ 5 MB, `…_Poster` |
| **Surat Orisinalitas** `[GB-19]` | Templat resmi; tanda tangan ketua dan meterai; nama, NIM/NISN, tanggal; deklarasi AI | PDF ≤ 2 MB, `…_Orisinalitas` |
| **Repositori** `[GB-17]` | Publik; README sembilan bagian | URL GitHub/GitLab |
| **Aplikasi berjalan** `[GB-17]` | Tanpa hambatan otorisasi | URL web; APK di GitHub Release (P1) |
| **Video** `[GB-18]` | 90 detik–3 menit; ≥ 720p; satu *take* | YouTube *Unlisted* atau Google Drive publik |

Semua tautan aktif **minimal hingga 19 Januari 2027 pukul 23.59 WIB**, dan diimbau sampai 30 Januari. Format berkas yang salah dikurangi 5 poin `[GB-25]`.

**README sembilan bagian:** (1) *project header*, (2) *key features*, (3) *tech stack*, (4) *system prerequisites*, (5) *environment variables*, (6) *getting started*, (7) *usage example*, (8) *demo credentials*, (9) *license & acknowledgments*. Bagian 8 tetap ditulis: *"Tidak perlu akun. Sandbox pribadi dibuat otomatis."*

### 11.3 Peta isi proposal

| Bagian | Halaman | Sumber dari PRD |
| :--- | :---: | :--- |
| A. Sampul (templat resmi) | – | – |
| B. Latar Belakang Masalah | 1,5 | 1.1–1.3 |
| C. Solusi yang Ditawarkan | 2 | 1.4, 3, 4.3 |
| D. Rancangan Teknis | 3,5 | 4, 5 (diagram, alur, spesifikasi AI, *stack* + versi) |
| E. Rencana Pengerjaan | 1 | 10 |
| F. Dampak dan Keberlanjutan | 1 | 12 |
| G. Kesimpulan dan Saran | 1 | 12.3 |
| H. Daftar Pustaka | maks. 1, terpisah | 1.3, 4.2 |
| I. Lampiran | maks. 5, terpisah | 3–6 tangkapan layar aplikasi berjalan; ERD; kode maks. 10 baris per blok (Courier New 10) |

Lampiran tidak boleh memuat narasi analisis.

### 11.4 Poster

Wajib memuat identitas tim, judul, arsitektur **atau** fitur utama, visual antarmuka, dan QR.

- **Arahkan QR ke video demo**, lalu cantumkan tautan aplikasi pada deskripsi video. Video memenuhi syarat sebagai *preview* `[GB-18]` dan tidak menguras kuota hosting.
- Uji QR dari layar ponsel lain setelah gambar dikompresi Instagram.
- Satu pesan utama, bukan ringkasan proposal.

### 11.5 Naskah video (target 2 menit 40 detik)

Guidebook meminta urutan: alur inti → eksekusi agen nyata → kendali manusia sebelum aksi kritis `[GB-18]`.

| Waktu | Tampilan |
| :--- | :--- |
| 0:00–0:12 | Masalah dalam satu kalimat; versi dan *commit SHA* terlihat |
| 0:12–0:30 | Launchpad: draf menu dan target disetujui |
| 0:30–0:48 | Satu transaksi; stok bahan berkurang |
| 0:48–1:35 | Skenario 1: rencana, *tool*, dan hasil di *Live Agent Trace* |
| 1:35–2:00 | Kartu aksi: **harga dan *supplier* belum berubah** → Ubah jumlah → Setujui |
| 2:00–2:15 | *Supplier* aktif berubah; audit; (P1) pesan Telegram |
| 2:15–2:32 | Uji guardrail: diblokir, data tetap |
| 2:32–2:40 | Penutup |

- **Tanpa potongan atau percepatan**, termasuk saat menunggu agen. Isi waktu tunggu dengan penjelasan *trace*.
- Sebelum merekam: *reset* sandbox dan pastikan kuota tersedia. Jika gagal, ulangi seluruh *take*.
- Durasi di luar rentang dikurangi 5 poin. Sisakan jeda aman 20 detik.

### 11.6 Kesiapan Final

| Tanggal | Kegiatan |
| :--- | :--- |
| 11 Jan | Pengumuman; konfirmasi hadir paling lambat 23.59 WIB |
| 12 Jan | *Technical meeting* |
| 16 Jan | Batas unggah *pitch deck* 23.59 WIB: PDF ≤ 20 MB, maks. 15 *slide*, `…_PitchDeck` |
| 17 Jan | Final: 10 menit presentasi dan demo + 10 menit tanya jawab |

**Setelah 6 Januari** `[GB-21]`

| Boleh | Tidak boleh |
| :--- | :--- |
| *Restart*; *redeploy commit* yang sama; isi ulang kuota/kunci API; *reset* data demo; rekam video cadangan | Mengubah kode, arsitektur, atau fitur inti |

**Bila demo gagal:** pemulihan maks. 2 menit sementara waktu tetap berjalan, lalu beralih ke video cadangan `[GB-22]`. Latih perpindahan ini. Siapkan dua laptop dan dua koneksi.

**Bank pertanyaan minimum.** Setiap anggota harus bisa menjawab:

1. Bagaimana Anda membuktikan LLM tidak bisa mengubah harga?
2. Apa yang terjadi bila dua persetujuan masuk bersamaan?
3. Mengapa ini agen, bukan alur tetap?
4. Dari mana angka 53,2% berasal?
5. Apa yang terjadi jika Telegram gagal setelah aksi disetujui?
6. Bagian mana yang dibantu AI, dan bagaimana Anda memeriksanya?
7. Mengapa pemilik kedai tidak memakai POS yang sudah ada saja?

---

## 12. Dampak dan Keberlanjutan

### 12.1 Ukuran keberhasilan

| Manfaat | Cara ukur | Target uji |
| :--- | :--- | :--- |
| Lebih cepat menemukan penyebab margin turun | Bandingkan waktu dengan *spreadsheet* dan dengan RintisAgent pada kasus yang sama | ≥ 50% lebih cepat |
| Keputusan lebih tepat | Pilihan peserta dibandingkan dengan kunci 6.2 | ≥ 80% tepat |
| Kendali terasa | Peserta dapat menyebut kapan data berubah | 100% peserta |

Uji pada 3–5 orang. Sebut hasilnya **uji awal**, bukan bukti umum. Nilai Rp205.500 dan Rp96.000 berasal dari **simulasi data sintetis**; jangan disajikan sebagai penghematan nyata.

### 12.2 Peta jalan

| Tahap | Isi | Syarat lanjut |
| :--- | :--- | :--- |
| **0–3 bulan** | Uji coba 3–5 kedai dengan persetujuan tertulis; impor CSV; akun permanen | Pemilik memakai minimal 3 kali seminggu |
| **3–6 bulan** | *Supplier* nyata, notifikasi rutin, evaluasi dampak otomatis | Usulan yang disetujui terbukti berdampak |
| **6–12 bulan** | Multi-cabang, integrasi POS lain, paket berlangganan | Biaya per toko lebih rendah dari kesediaan membayar |

**Biaya saat komersial.** Skema Rp0 hanya untuk lomba. Vercel Hobby dan Open-Meteo gratis terbatas untuk pemakaian nonkomersial, sedangkan Gemini gratis memakai konten untuk meningkatkan produk. Ketiganya perlu paket berbayar sebelum menerima data usaha nyata.

### 12.3 Batasan yang diakui

- Kualitas usulan bergantung pada ketepatan resep dan pencatatan stok.
- Dampak hujan terhadap penjualan masih asumsi sederhana, bukan model prediksi teruji.
- POS memerlukan internet.
- *Supplier*, pembayaran, dan PO masih simulasi.

---

## 13. Catatan Keputusan Tim

Tim mengisi kolom keputusan dan alasan **dengan kata-kata sendiri**. Tabel ini sekaligus bukti bahwa arsitektur diputuskan oleh tim.

| Kode | Pertanyaan | Usulan | Keputusan tim | Alasan | Oleh |
| :--- | :--- | :--- | :--- | :--- | :--- |
| K-01 | Bukti masalah | Wawancara 3–5 pemilik | … | … | … |
| K-02 | *Backend* | Vercel + Node.js | … | … | … |
| K-03 | Hosting web | Firebase Hosting; ukur ukuran build dahulu | … | … | … |
| K-04 | Model utama dan cadangan | Ditentukan dari uji 9.2 | … | … | … |
| K-05 | Batas guardrail | G1–G7 | … | … | … |
| K-06 | APK Android | P1 | … | … | … |
| K-07 | Telegram | P1 | … | … | … |
| K-08 | Nama produk dan tim | Cek kemiripan merek | … | … | … |

---

## 14. Risiko Utama

| Risiko | Peluang | Dampak | Mitigasi |
| :--- | :---: | :---: | :--- |
| Lingkup terlalu besar untuk 11 hari | Tinggi | Tinggi | P0/P1; gerbang 3 Januari |
| Kuota Gemini habis saat penjurian | Tinggi | Tinggi | Maks. 4 panggilan per run, antrean, model cadangan |
| Kode tidak dikuasai tim | Sedang | Tinggi | Aturan 0.1; latihan tanya jawab |
| Dinilai mirip POS yang ada | Sedang | Tinggi | Pembeda 1.4; demo dimulai dari keputusan, bukan kasir |
| Bukti masalah lemah | Tinggi | Sedang | Wawancara; ubah masalah bila perlu |
| Rahasia bocor di repositori | Rendah | Tinggi | Pemindaian; rotasi kunci segera |
| Tautan mati sebelum 19 Januari | Rendah | Tinggi | Pemeriksaan harian bergilir |

---

## Lampiran A. Ringkasan Perubahan v1.0 → v2.0

| No. | v1.0 | v2.0 | Alasan |
| :-- | :--- | :--- | :--- |
| 1 | AI membangun seluruh kode | AI hanya alat bantu; tim pemilik kode | `[GB-12, 20]` |
| 2 | *No-code* disebut dilarang lomba | Boleh terbatas; tidak dipakai atas pilihan tim | `[GB-15]` |
| 3 | Sasaran pemilik dan kasir | Satu pelanggan utama: pemilik | `[GB-23]` |
| 4 | Tanpa bukti masalah | Data resmi + rencana wawancara | `[GB-16]` |
| 5 | Potong stok resep dianggap pembeda | Pembeda: aksi teruji + persetujuan | Fitur sudah ada di pasar |
| 6 | Satu toko demo bersama | Sandbox per pengunjung | Uji mandiri juri |
| 7 | LLM mengisi muatan dan dampak | LLM memilih `option_id` | Konsisten dengan aturan hitung |
| 8 | Guardrail per aksi | Ditambah batas kumulatif, harian, MOQ | Menutup celah |
| 9 | *Rollback* kapan saja; *two-phase commit* | *Rollback* terbatas; *outbox* untuk PO | Pesan terkirim tidak bisa ditarik |
| 10 | 5 status aksi | Ditambah `EXPIRED`, `STALE`, `SENDING`, `EXECUTED`, `FAILED`; `APPROVED` dilebur | Kasus nyata tertangani |
| 11 | *Cache* respons Gemini | Mode Cadangan berlabel | Kejujuran demo |
| 12 | *Seed* tanpa angka | Angka lengkap dan kunci jawaban | Dapat diuji |
| 13 | Tanpa prioritas, jadwal, dan peran | P0/P1, jadwal harian, peran | `[GB-16]` |
| 14 | Tanpa dampak dan *roadmap* | Bagian 12 | Rubrik 10% |
| 15 | Final hanya disebut | Bagian 11.6 | `[GB-21, 22, 24]` |
