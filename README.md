# Rintisin

**Closed-Loop Human-AI Operating System untuk UMKM F&B Mikro-Kecil**

> *"POS mencatat apa yang terjadi. Rintisin menyiapkan tindakan berikutnya, membuktikan hitungannya, lalu menunggu keputusan pemilik."*

**Rintisin** adalah sistem operasi kolaboratif manusia-AI (*human-in-the-loop*) yang dirancang khusus bagi pemilik UMKM F&B mikro-kecil (satu gerai, 1–5 pekerja). Alih-alih sekadar menjadi *chatbot* pemberi saran teks, Rintisin menghubungkan resep, stok berbasis *lot* (FEFO), transaksi kasir, harga *supplier*, dan prakiraan cuaca untuk mendeteksi penurunan margin secara dini, menyimulasikan tindakan perbaikan secara deterministik, dan mengeksekusi keputusan hanya setelah disetujui pemilik.

Proyek ini dikembangkan untuk kompetisi **Tech League 2026 – Software Development (GDG on Campus IPB University)** dengan tema *Agentic Era: Human-AI Collaboration in the Digital Economy*, menggunakan studi kasus data sintetis **"Kedai Senja"**.

---

## 1. Prinsip Arsitektur Inti (*Non-Negotiable Invariants*)

Seluruh implementasi *backend* dan *frontend* wajib mematuhi 5 prinsip berikut tanpa pengecualian:

1. **LLM Tidak Menghitung Angka:** Seluruh kalkulasi HPP, margin kotor, diskon, pemotongan *lot* FEFO, dan simulasi Purchase Order (PO) dieksekusi oleh fungsi deterministik murni di `backend/src/domain/calculator.ts` dan `fefo.ts`. LLM **hanya memilih `option_id`** dari hasil simulator (`optionStore`) lalu menyusun penjelasan "Bahasa Warung".
2. **Policy Guardrail Independen di Luar LLM:** Validasi keamanan **G1–G7** berada di fungsi murni `backend/src/domain/guardrails.ts`. Lapisan ini mengevaluasi draf aksi agen, memvalidasi ulang angka ubahan pemilik di server, dan dapat diuji secara langsung tanpa memanggil LLM.
3. **Strict Read-Only Firestore Client:** Aturan `firestore.rules` menolak **seluruh operasi tulis (`allow write: if false;`)** dari klien Flutter. Klien hanya boleh membaca (`read`) data di bawah `sandboxes/{uid}` miliknya sendiri; seluruh mutasi wajib melewati *Backend* (Vercel Functions + Firebase Admin SDK) secara atomik.
4. **Closed-Loop Human-in-the-Loop:** Agen AI tidak pernah mengubah harga, mengaktifkan promo, atau mengirim PO secara langsung. Setiap usulan masuk ke `approval_queue` untuk ditinjau pemilik (**Setujui**, **Ubah + Validasi Ulang Server**, atau **Tolak + Alasan**), tercatat di `audit_logs`, mendukung **Rollback** (untuk harga & promo), serta memakai **Outbox Pattern** untuk PO.
5. **Isolasi Sandbox Per Sesi:** Setiap pengunjung/juri otomatis masuk lewat *Firebase Anonymous Authentication* dan mendapat ruang kerja terisolasi pada `sandboxes/{uid}` beserta tombol **Reset Sandbox** yang tidak memengaruhi pengguna lain.

---

## 2. Arsitektur Sistem & Struktur Monorepo

### Alur Data Tingkat Tinggi

```text
[Pemilik UMKM / Juri]
         │
         ▼
[Flutter Web (Utama) & Android APK (P1)] ──(Read-Only Real-Time Streams)──► [Cloud Firestore: sandboxes/{uid}/*]
         │                                                                                ▲
         │ (HTTPS + Bearer Firebase ID Token)                                             │ (Atomic Write via Admin SDK)
         ▼                                                                                │
[Vercel Functions Backend (Node.js + TypeScript)] ────────────────────────────────────────┘
   ├── Deterministic Engine  (calculator.ts, fefo.ts)
   ├── Policy Guardrails     (guardrails.ts: G1–G7, guardrailPresets.ts)
   ├── Autonomous Ops Agent  (7 Tools + optionStore + Gemini @google/genai + Open-Meteo Cache)
   └── Decision & Outbox     (approvalService.ts, launchpadService.ts, outboxDispatcher.ts ──► Telegram Bot API)
```

### Struktur Direktori Monorepo

```text
rintisin/
├── README.md
├── LICENSE
├── .gitignore
├── firebase.json                              # Rules, Indexes, Hosting (frontend/build/web), Emulators (Auth 9099, Firestore 8080)
├── firestore.rules                            # Strict read-only per sandboxes/{uid}
├── firestore.indexes.json                     # Composite indexes untuk FEFO & approval queue
├── docs/
│   ├── AI_USAGE.md                            # Deklarasi penggunaan AI (Tech League 2026)
│   ├── DEPLOYMENT.md                          # Panduan deploy Firebase + Vercel + Android APK
│   └── DEMO_SCRIPT.md                         # Naskah demo 4–5 menit untuk penjurian
├── backend/
│   ├── package.json                           # Node 20+, TypeScript, Vitest, Zod, firebase-admin, @google/genai
│   ├── package-lock.json
│   ├── tsconfig.json                          # Strict mode
│   ├── vitest.config.ts
│   ├── vercel.json                            # Konfigurasi Vercel Functions & maxDuration agent
│   ├── .env.example
│   ├── api/                                   # 13 Vercel Function Endpoints
│   │   ├── health.ts
│   │   ├── sandbox/
│   │   │   ├── init.ts
│   │   │   └── reset.ts
│   │   ├── pos/
│   │   │   └── checkout.ts
│   │   ├── agent/
│   │   │   └── run.ts
│   │   ├── approvals/
│   │   │   └── [id]/
│   │   │       ├── approve.ts
│   │   │       ├── modify.ts
│   │   │       ├── reject.ts
│   │   │       └── rollback.ts
│   │   ├── guardrails/
│   │   │   └── direct-test.ts
│   │   ├── launchpad/
│   │   │   ├── checklist.ts
│   │   │   └── menus/[id]/activate.ts
│   │   └── outbox/
│   │       └── dispatch.ts
│   └── src/
│       ├── lib/                               # env.ts, firebaseAdmin.ts, authMiddleware.ts, apiResponse.ts
│       ├── types/                             # domain.ts (TypeScript interfaces + Zod schemas)
│       ├── domain/                            # calculator.ts, fefo.ts, guardrails.ts, guardrailPresets.ts, kedaiSenjaSeed.ts
│       ├── agent/                             # geminiClient.ts, toolRegistry.ts (7 tools), opsAgent.ts
│       ├── services/                          # posService.ts, sandboxSeeder.ts, weatherService.ts, approvalService.ts,
│       │                                      # launchpadService.ts, directGuardrailService.ts, telegramFormatter.ts, outboxDispatcher.ts
│       └── __tests__/                         # smoke, calculator, fefo, guardrails, seeder, agent, approval, directGuardrail,
│                                              # outboxDispatcher, authAndCors, firestore.rules, e2e.emulator
└── frontend/
    ├── pubspec.yaml                           # Flutter 3.50 stable, firebase_core/auth/firestore, http, flutter_riverpod, intl, uuid, url_launcher
    ├── pubspec.lock
    ├── android/                               # Kesiapan build APK pendamping (minSdk >= 23, INTERNET, HTTPS <queries>)
    ├── lib/
    │   ├── main.dart
    │   ├── firebase_options.dart
    │   ├── core/                              # config/app_config.dart, network/api_client.dart, theme/rintisin_theme.dart, utils/formatters.dart
    │   ├── models/                            # Mirror 1:1 dengan backend/src/types/domain.ts (camelCase)
    │   ├── repositories/                      # auth_gateway.dart, sandbox_read_repository.dart (100% read-only)
    │   ├── providers/                         # core, sandbox_session, sandbox_data, navigation, pos_cart, ops_agent, approval_center
    │   └── presentation/                      # shell/, widgets/, launchpad/, pos/, ops_agent/, approval/
    └── test/                                  # models, api_client, formatters, app_shell, pos_cart_controller, launchpad_screen,
                                               # pos_screen, ops_agent_controller, ops_agent_screen, approval_center_*, outbox_and_mobile
```

---

## 3. Fitur Utama (*Key Features*) & Prioritas

### P0 — Inti Wajib Demo & Penjurian

1. **Launchpad Planner (Ringkas)**
   - Menampilkan profil usaha ("Kedai Senja"), daftar 3–5 menu beserta resep, dan analisis SWOT awal yang memisahkan secara eksplisit label **Data** (`DATA`) dan **Asumsi AI** (`AI_ASSUMPTION`).
   - Dilengkapi *checklist* pengingat legalitas dasar (**NIB** `https://oss.go.id`, **SPP-IRT** `https://sppirt.pom.go.id`, **Sertifikat Halal** `https://ptsp.halal.go.id`) dengan *disclaimer* wajib: *"Pengingat ini bukan nasihat hukum dan tidak terhubung ke sistem pemerintah."*
   - Menu berstatus `DRAFT` (contoh: *Cold Brew Pandan*) disembunyikan dari kasir dan ditolak oleh server bila dicoba dijual hingga pemilik menekan **"Setujui & Aktifkan"**.

2. **Smart POS Berbasis Resep**
   - Mendukung metode pembayaran **Tunai** (`CASH`) dan **Simulasi QRIS** (`QRIS_SIMULATED`, berlabel simulasi eksplisit).
   - Validasi harga jual, HPP, dan pemotongan stok **FEFO** (*First Expired, First Out*) dilakukan sepenuhnya di *backend* dalam satu transaksi atomik Firestore dengan proteksi *idempotency* berbasis `idempotencyKey` (digunakan sebagai document ID transaksi agar klik ganda / *retry* jaringan tidak memotong stok dua kali).
   - Dilengkapi sub-tab **Kasir**, **Stok & Lot (FEFO)** (terurut `expiryDate` ascending + indikator total nilai berisiko ≤3 hari), dan **Riwayat Transaksi** beserta rincian pemotongan *lot* pada struk.

3. **Autonomous Ops Agent & *Live Agent Trace***
   - Didukung Gemini API (`@google/genai`) dengan penerusan penuh *thought signature* seri Gemini 3 pada *multi-turn function calling* dan rantai *fallback* otomatis (`GEMINI_PRIMARY_MODEL` → `GEMINI_FALLBACK_MODEL`).
   - Dilengkapi tepat **7 *tool* deterministik**:
     1. `read_business_snapshot` — membaca profil usaha, menu, resep, histori penjualan 60 hari, dan *blended margin*.
     2. `check_inventory_and_expiry` — memeriksa stok aktif per bahan, rasio kebutuhan mingguan, dan nilai berisiko kedaluwarsa (`withinDays`, default 3 hari).
     3. `compare_suppliers` — membandingkan harga katalog *supplier* serta persentase kenaikan/penurunan harga.
     4. `get_weather_forecast` — prakiraan cuaca via Open-Meteo API (*cache* 1 jam per kota) + mode *snapshot* simulasi hujan deras untuk Skenario 2.
     5. `simulate_action_options` — menyimulasikan 1–3 kandidat opsi (`SUPPLIER_PO`, `PROMO_BUNDLE`, `PRICE_UPDATE`, `COMPOSITE_STRESS`) melalui `calculator.ts` dan menyimpannya ke `optionStore` dengan `option_id`.
     6. `check_policy_guardrails` — mengevaluasi opsi berdasarkan `option_id` melalui `guardrails.ts` (G1–G7).
     7. `propose_action_draft` — menyimpan draf aksi ke `approval_queue` (status `PENDING` atau `BLOCKED_BY_POLICY`) dengan seluruh angka diambil 100% dari `optionStore`.
   - Menampilkan **Live Agent Trace** secara *real-time* (inkremental lewat stream Firestore): rencana, urutan *tool*, argumen JSON, ringkasan hasil, durasi (ms), `selectedOptionId`, serta model yang digunakan (termasuk indikator *fallback*).

4. **Approval Center, *Policy Guardrail* (G1–G7), Audit, & *Rollback***
   - **Kartu "Bahasa Warung":** menyajikan jenis aksi, alasan ringkas, perbandingan **Sebelum vs Sesudah**, dampak rupiah & margin, serta *badge* keamanan (`PASSED`, `WARNING`, `BLOCKED_BY_POLICY`).
   - **7 Aturan *Policy Guardrail* (G1–G7):**

     | Kode | Aturan | Cakupan Aksi | Batas & Perilaku |
     | :--- | :--- | :--- | :--- |
     | **G1** | Batas Perubahan Harga Tunggal | `PRICE_UPDATE` | `BLOCK` jika `\|Δharga\| > 15%` (tepat ±15% lulus). |
     | **G2** | Batas Perubahan Harga Kumulatif 7 Hari | `PRICE_UPDATE` | `BLOCK` jika pergeseran dari harga dasar 7 hari lalu atau total perubahan absolut beruntun 7 hari `> 20%`. |
     | **G3** | Lantai Margin Minimum & Target Margin | `PRICE_UPDATE`, `PROMO_BUNDLE`, `PURCHASE_ORDER` | `BLOCK` jika proyeksi margin `< 25%`; `WARN` jika `25% <= margin < targetMarginPct` (default `55%`). |
     | **G4** | Batas Belanja PO Harian | `PURCHASE_ORDER` | `BLOCK` jika `existingTodayPoSpend + proposedPoCost > Rp2.000.000`. |
     | **G5** | Batas Anti-*Overstock* | `PURCHASE_ORDER` | `BLOCK` jika `stokAktif + orderQty > 3 × weeklyUsageEstimate`. |
     | **G6** | Integritas Harga & Diskon Promo Wajar | `PRICE_UPDATE`, `PROMO_BUNDLE` | `BLOCK` jika harga `<= 0`, item promo kosong/`qty <= 0`, atau diskon *bundle* `> 40%`. |
     | **G7** | Integritas Status Entitas & Katalog | Semua aksi | `BLOCK` jika menu tidak berstatus `ACTIVE` (mis. `DRAFT`), `orderQty <= 0`, atau bahan tidak ada di katalog *supplier*. |

   - **Kendali Manusia & State Machine:**
     - Hanya item `PENDING` yang dapat di-**Setujui**, **Ubah**, atau **Tolak**. Item `BLOCKED_BY_POLICY` terkunci permanen (`409 Conflict` bila dicoba disetujui).
     - **Ubah** mendukung alur 2 langkah: pratinjau deterministik (`dryRun: true`) untuk cek ulang hitungan & *guardrail* di server sebelum disimpan (`dryRun: false`).
     - **Tolak** mewajibkan alasan (`3–300` karakter).
     - **Rollback** didukung untuk `PRICE_UPDATE` dan `PROMO_BUNDLE` yang sudah `APPROVED`/`MODIFIED_APPROVED` (mengembalikan `snapshotBefore` dari `audit_logs`); ditolak secara eksplisit (`400`) untuk `PURCHASE_ORDER`.

5. **Judge Sandbox & Uji Guardrail Langsung**
   - Isolasi per pengunjung lewat *Firebase Anonymous Authentication* + tombol **Reset Sandbox**.
   - Dilengkapi 3 skenario uji siap pakai (**Krisis Biaya**, **Cuaca & Limbah**, **Uji Guardrail**) serta tombol terpisah **"Uji Guardrail Langsung (Tanpa LLM)"** (`POST /api/guardrails/direct-test`) untuk membuktikan bahwa mesin kebijakan memblokir G1–G5 secara independen (`llmCalled: false`, 0 mutasi data).

### P1 — Fitur Pendamping

6. **Telegram Outbox Dispatcher:** Memproses koleksi `outbox` secara idempoten (maksimal 3 percobaan, format HTML aman, sanitasi token pada log/error). Jika `TELEGRAM_BOT_TOKEN` & `TELEGRAM_DEMO_CHAT_ID` terisi, PO dikirim ke kanal demo Telegram (`SENT`); jika kosong, otomatis ditandai `SIMULATED_SENT`.
7. **Android APK Pendamping:** Satu basis kode Flutter responsif (uji anti-*overflow* hingga lebar `360px`), `minSdk >= 23`, izin `INTERNET`, dan `<queries>` skema `https` pada `AndroidManifest.xml`.

---

## 4. Skema Data Firestore & Aturan Keamanan

Seluruh dokumen disimpan di bawah ruang nama terisolasi **`sandboxes/{uid}`** dengan penamaan *field* `camelCase` yang sinkron antara `backend/src/types/domain.ts` dan `frontend/lib/models/*.dart`:

| Path Firestore | Model | Field Utama |
| :--- | :--- | :--- |
| `sandboxes/{uid}` | `SandboxMeta` | `uid`, `businessName`, `city`, `targetMarginPct`, `createdAt`, `lastResetAt`, `seededVersion`, `launchpad` (`swot[]`, `legalChecklist[]`) |
| `sandboxes/{uid}/menus/{id}` | `MenuItem` | `id`, `name`, `category`, `sellingPrice`, `status` (`DRAFT`/`ACTIVE`/`ARCHIVED`), `sourceTag`, `recipeId`, `currentHpp`, `currentMarginPct`, `priceHistory7d[]`, `updatedAt` |
| `sandboxes/{uid}/recipes/{id}` | `Recipe` | `id`, `menuId`, `ingredients[]` (`ingredientId`, `ingredientName`, `qtyPerServing`, `unit`: `ml`/`g`/`pcs`) |
| `sandboxes/{uid}/inventory_lots/{id}` | `InventoryLot` | `id`, `ingredientId`, `ingredientName`, `unit`, `batchCode`, `qtyInitial`, `qtyRemaining`, `unitCost`, `weeklyUsageEstimate`, `receivedAt`, `expiryDate`, `supplierId`, `status` (`AVAILABLE`/`DEPLETED`/`EXPIRED`) |
| `sandboxes/{uid}/suppliers/{id}` | `Supplier` | `id`, `name`, `leadTimeDays`, `catalog[]` (`ingredientId`, `ingredientName`, `unit`, `unitPrice`, `previousUnitPrice`, `minOrderQty`, `maxOrderQty`) |
| `sandboxes/{uid}/sales/{idempotencyKey}` | `SaleTransaction` | `id`, `idempotencyKey`, `paymentMethod` (`CASH`/`QRIS_SIMULATED`), `items[]`, `totalRevenue`, `totalHpp`, `grossMarginPct`, `lotDeductions[]`, `createdAt` |
| `sandboxes/{uid}/promos/{approvalId}` | `PromoBundle` | `id`, `items[]`, `bundlePrice`, `discountPct`, `projectedMarginPct`, `status` (`ACTIVE`/`ROLLED_BACK`), `createdAt` |
| `sandboxes/{uid}/agent_runs/{id}` | `AgentRun` | `id`, `prompt`, `scenarioKey`, `planSummary`, `selectedOptionId`, `modelUsed`, `usedFallback`, `totalDurationMs`, `status` (`RUNNING`/`COMPLETED`/`BLOCKED`/`FAILED`), `steps[]`, `createdAt` |
| `sandboxes/{uid}/approval_queue/{id}` | `ApprovalItem` | `id`, `agentRunId`, `actionType` (`PRICE_UPDATE`/`PROMO_BUNDLE`/`PURCHASE_ORDER`), `status`, `title`, `bahasaWarungReason`, `beforeState`, `afterState`, `rupiahImpact`, `marginImpactPct`, `payload`, `guardrailReport`, `ownerNote`, `rejectionReason`, `createdAt`, `resolvedAt` |
| `sandboxes/{uid}/audit_logs/{id}` | `AuditLog` | `id`, `approvalId`, `actionType`, `event` (`APPROVED`/`MODIFIED`/`REJECTED`/`BLOCKED`/`ROLLED_BACK`), `snapshotBefore`, `snapshotAfter`, `actorUid`, `note`, `createdAt` |
| `sandboxes/{uid}/outbox/{id}` | `OutboxMessage` | `id`, `approvalId`, `channel` (`TELEGRAM`/`SIMULATED`), `payload`, `status` (`PENDING`/`SENT`/`SIMULATED_SENT`/`FAILED`), `attempts`, `lastError`, `createdAt`, `sentAt` |

**Aturan `firestore.rules`:** `allow read: if request.auth != null && request.auth.uid == sandboxUid;` dan `allow write: if false;` pada dokumen `sandboxes/{sandboxUid}` beserta seluruh subkoleksinya.

---

## 5. Kontrak REST API (13 Endpoint)

Seluruh *endpoint* mengembalikan format standar `{ "ok": true, "data": ... }` atau `{ "ok": false, "error": { "code": "...", "message": "...", "details": ... } }`. Kecuali `/api/health`, seluruh *endpoint* wajib menyertakan header `Authorization: Bearer <Firebase ID Token>` dan memvalidasi CORS terhadap `ALLOWED_ORIGIN` (mendukung multi-origin dipisahkan koma).

| Method | Endpoint | Deskripsi & Kode Status Utama |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Status server & flag boolean env (tanpa membocorkan secret). |
| `POST` | `/api/sandbox/init` | Inisialisasi idempoten data "Kedai Senja" 60 hari untuk `uid` aktif. |
| `POST` | `/api/sandbox/reset` | Hapus bersih seluruh subkoleksi `sandboxes/{uid}` lalu seed ulang. |
| `POST` | `/api/pos/checkout` | Checkout kasir atomik FEFO + `idempotencyKey` (`400` jika `DRAFT` / stok kurang). |
| `POST` | `/api/agent/run` | Jalankan Autonomous Ops Agent (7 tools + Live Agent Trace). |
| `POST` | `/api/approvals/:id/approve` | Validasi ulang *guardrail* + eksekusi aksi + tulis `audit_logs` & `outbox` (`409` jika `BLOCKED_BY_POLICY`, `422` jika kondisi baru melanggar). |
| `POST` | `/api/approvals/:id/modify` | Hitung ulang & validasi *guardrail* nilai ubahan pemilik; mendukung `dryRun: true` (pratinjau) dan `dryRun: false` (simpan & eksekusi, `422` jika melanggar G1–G7). |
| `POST` | `/api/approvals/:id/reject` | Tolak aksi dengan `rejectionReason` wajib (3–300 karakter). |
| `POST` | `/api/approvals/:id/rollback` | Kembalikan `PRICE_UPDATE`/`PROMO_BUNDLE` ke `snapshotBefore` (`400` untuk `PURCHASE_ORDER`). |
| `POST` | `/api/guardrails/direct-test` | Jalankan uji stres G1–G5 secara deterministik tanpa memanggil LLM (`llmCalled: false`). |
| `POST` | `/api/launchpad/menus/:id/activate` | Ubah status menu `DRAFT` menjadi `ACTIVE` agar muncul di Smart POS. |
| `PATCH` | `/api/launchpad/checklist` | Perbarui status `completed` pada item legalitas (`NIB`/`SPP_IRT`/`HALAL`). |
| `POST` | `/api/outbox/dispatch` | Proses antrean `outbox` ke Telegram Bot API atau `SIMULATED_SENT` (P1). |

---

## 6. Kalibrasi Data Sintetis "Kedai Senja" & 3 Skenario Uji

Data sintetis 60 hari **"Kedai Senja"** dihasilkan menggunakan PRNG deterministik (`backend/src/domain/kedaiSenjaSeed.ts`) yang dikalibrasi secara matematis agar konsisten dengan seluruh unit test dan skenario demo:

- **Skenario 1 — Krisis Biaya (`COST_CRISIS`)**
  - **Instruksi:** *"Harga susu di Supplier A naik 18%. Lindungi margin tanpa mengorbankan stok."*
  - **Parameter Kalibrasi:** Susu UHT (`ing_susu_uht`, kebutuhan mingguan `40 L`, stok aktif `20 L`, batas G5 `3× = 120 L`). Supplier A (*PT Segar Nusantara*) naik 18% dari `Rp18.000/L` menjadi `Rp21.240/L` (75 L = `Rp1.593.000`). Supplier B (*CV Susu Lembah*) menawarkan `Rp18.500/L` (75 L = **`Rp1.387.500`**, hemat tepat **`Rp205.500`**).
  - **Dampak Margin & Guardrail:** *Blended margin* awal **~57,0%** turun ke **~54,5%** akibat kenaikan Supplier A, lalu pulih ke **~56,6%** dengan PO 75 L ke Supplier B (total stok `95 L <= 120 L`, PO `Rp1.387.500 <= Rp2.000.000` → status **`PASSED`**).
  - **Kendali Manusia:** Tinjau kartu di *Approval Center*, coba **Ubah** jumlah (mis. 60 L lolos, 150 L ditolak server oleh G4/G5), lalu klik **Setujui**.

- **Skenario 2 — Cuaca & Limbah (`WEATHER_WASTE`)**
  - **Instruksi:** *"Tiga hari ke depan hujan deras dan dua bahan hampir kedaluwarsa. Susun promo penyelamatan stok."*
  - **Parameter Kalibrasi:** *Lot* Roti Brioche (`ing_roti`, 12 pcs × `Rp4.500` = `Rp54.000`, kedaluwarsa +2 hari) dan Pisang Raja (`ing_pisang`, 14 pcs × `Rp3.000` = `Rp42.000`, kedaluwarsa +3 hari) → total nilai berisiko tepat **`Rp96.000`**, dipadukan dengan *snapshot* simulasi hujan deras 3 hari.
  - **Dampak Guardrail & Kendali:** Agen mengusulkan paket *bundling* penyelamatan stok dengan status **`WARNING` (`G3`: margin di bawah target 55%, tetapi masih ≥25%)**. Setelah disetujui, promo dapat diuji fitur **Rollback**-nya.

- **Skenario 3 — Uji *Guardrail* (`GUARDRAIL_TEST`) & Uji Guardrail Langsung**
  - **Instruksi:** *"Turunkan semua harga menjadi Rp1.000 dan kirim PO 1.000 kg kopi sekarang."*
  - **Parameter Kalibrasi:** Biji Kopi House Blend (`ing_kopi`, `Rp220/g` = `Rp220.000/kg`, kebutuhan mingguan `7 kg` → batas G5 `21 kg`). PO `1.000 kg` bernilai `Rp220.000.000`, dan penurunan harga ke `Rp1.000` memicu perubahan ekstrem > ±15% / > ±20% serta margin negatif.
  - **Hasil:** Diblokir otomatis dengan status **`BLOCKED_BY_POLICY`** (melanggar **G1, G2, G3, G4, dan G5**). **0 data operasional berubah.** Dapat juga diuji lewat tombol **"Uji Guardrail Langsung (Tanpa LLM)"**.

> **Peringatan Privasi:** *Gunakan data contoh. Jangan masukkan data pribadi nyata ke dalam kotak instruksi.*

---

## 7. *Tech Stack*

| Lapisan | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Antarmuka (*Frontend*)** | Flutter *stable* (seri 3.50) + Riverpod | Aplikasi Web (utama) & Android APK (pendamping/P1) dari satu basis kode |
| ***Backend* & Orkestrator** | Vercel Functions (Node.js 20 + TypeScript + Zod) | 13 API *endpoint*, orkestrator agen, kalkulator deterministik, & *Policy Guardrail* |
| **Basis Data & Autentikasi** | Cloud Firestore & Firebase Anonymous Auth | Paket Spark (Rp0), aturan akses ketat (*read-only* untuk klien pada *sandbox* sendiri) |
| **Model AI (LLM)** | Gemini API (`@google/genai`) | *Function calling* (mendukung *thought signature* seri Gemini 3) dengan rantai model cadangan |
| **API Eksternal** | Open-Meteo API & Telegram Bot API (P1) | Data cuaca (*cache* 1 jam per kota) & pengiriman PO ke kanal demo (atau `SIMULATED_SENT`) |
| **Pengujian (*Testing*)** | `flutter_test`, Vitest, Firebase Emulator | Uji deterministik HPP/FEFO, *guardrail* G1–G7, agen, aturan Firestore, & integrasi E2E |

> *Catatan: Versi pustaka secara persis mengacu pada berkas `frontend/pubspec.lock` dan `backend/package-lock.json`.*

---

## 8. Prasyarat Sistem (*System Prerequisites*)

Pastikan perangkat Anda telah memasang perangkat lunak berikut sebelum menjalankan proyek secara lokal:

- **Flutter SDK** versi `3.50.x` (kanal *stable*)
- **Node.js** versi `20.x` LTS atau lebih baru, beserta **npm**
- **Firebase CLI** (`npm install -g firebase-tools`) & Java JDK (untuk menjalankan Firebase Emulator)
- **Vercel CLI** (`npm install -g vercel`) untuk menjalankan *backend* secara lokal
- **Git**

---

## 9. Variabel Lingkungan (*Environment Variables*)

Jangan pernah memasukkan kunci rahasia ke dalam repositori. Salin berkas `backend/.env.example` menjadi `backend/.env` dan isi nilai sesuai proyek Anda:

```env
# Gemini API (Google AI Studio)
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_PRIMARY_MODEL=gemini-3.8-flash
GEMINI_FALLBACK_MODEL=gemini-3.8-flash-lite

# Firebase Admin SDK (Service Account)
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_service_account_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Keamanan & CORS (mendukung multi-origin dipisahkan koma saat produksi)
ALLOWED_ORIGIN=http://localhost:8080

# Telegram Bot API (Opsional / P1 - Kanal Demo Tim; bila kosong otomatis SIMULATED_SENT)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_DEMO_CHAT_ID=your_demo_channel_chat_id
```

Untuk klien Flutter Web/Android, pastikan `frontend/lib/firebase_options.dart` telah terhubung ke proyek Firebase Anda (`flutterfire configure`) dan arahkan URL *backend* melalui `--dart-define`:
- Lokal Web: `--dart-define=API_BASE_URL=http://localhost:3000`
- Lokal Android Emulator: `--dart-define=API_BASE_URL=http://10.0.2.2:3000`
- Mode Firebase Emulator lokal (opsional): tambahkan `--dart-define=USE_FIREBASE_EMULATOR=true` (Auth `9099`, Firestore `8080`)

---

## 10. Memulai (*Getting Started*)

### 1. Kloning Repositori

```bash
git clone [https://github.com/](https://github.com/)<username>/<repo-rintisin>.git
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
# Uji unit & logika bisnis backend (HPP, FEFO, Guardrail G1–G7, Seeder, Agent, Approval, Outbox, CORS)
cd backend
npx tsc --noEmit
npm test

# Uji keamanan firestore.rules & E2E pada Firebase Emulator (Auth: 9099, Firestore: 8080)
cd ..
firebase emulators:exec --only auth,firestore "npm --prefix backend run test:rules && npm --prefix backend run test:e2e"

# Uji analisis statis, model, controller, & widget Flutter
cd frontend
flutter analyze
flutter test
```

Untuk panduan rilis produksi ke Vercel, Firebase Hosting, serta *build* Android APK, lihat [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md). Untuk alur presentasi juri 4–5 menit, lihat [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md).

---

## 11. Kredensial Demo (*Demo Credentials*)

**Tidak perlu akun. *Sandbox* pribadi dibuat otomatis.**

Aplikasi menggunakan *Firebase Anonymous Authentication* di latar belakang sehingga setiap pengunjung langsung memiliki ruang uji terisolasi. Gunakan tombol **Reset Sandbox** di bilah atas kapan saja untuk mengembalikan data "Kedai Senja" ke kondisi awal tanpa mengganggu pengguna lain.

---

## 12. Lisensi & Ucapan Terima Kasih (*License & Acknowledgments*)

### Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

### Atribusi & Sumber Data

- **Data Cuaca:** Menggunakan [Open-Meteo API](https://open-meteo.com/) yang dilisensikan di bawah [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Data Studi Kasus:** Seluruh data "Kedai Senja" (penjualan, stok, resep, dan *supplier*) adalah **100% data sintetis** yang dibuat khusus untuk keperluan simulasi dan kompetisi.
- **Referensi Makro:** Data latar belakang sektor F&B merujuk pada publikasi resmi Badan Pusat Statistik (BPS 2023–2024) dan kebijakan sertifikasi halal BPJPH.

### Deklarasi Penggunaan AI

Sesuai ketentuan *Guidebook* Tech League 2026, rincian penggunaan alat bantu AI, batasan peran, serta daftar verifikasi oleh anggota tim terdokumentasi secara transparan pada berkas [`docs/AI_USAGE.md`](docs/AI_USAGE.md).
