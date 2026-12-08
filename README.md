# Garden Life

**Garden Life** adalah **Cozy Garden Life Simulator** di Roblox. Pemain membangun, merawat, dan mendekorasi kebun pribadi yang terus berkembang, mengoleksi tanaman unik, serta mengunjungi kebun teman. Kreativitas dan ekspresi personal menjadi pusat pengalaman; farming, progres, dan ekonomi ringan menjadi aktivitas pendukung, bukan tujuan tunggal.

> **Prinsip sumber kebenaran:** keputusan desain yang sudah disetujui harus tercatat di repo. Ide yang belum disetujui atau belum memiliki aturan lengkap harus ditandai sebagai usulan, asumsi, atau belum diputuskan.

## Identitas game

| Elemen | Rancangan |
|---|---|
| Nama game / map | **Garden Life** |
| Platform | Roblox |
| Genre / pengalaman | Cozy Garden Life Simulator: garden building, decorating, light farming, social co-op |
| Fokus utama | Kebun pribadi sebagai ruang personal yang terus berkembang; dekorasi, ekspresi, koleksi tanaman, dan perawatan santai |
| Prioritas pengalaman | Dekorasi & ekspresi personal > sosial/co-op > koleksi dan perawatan kebun > farming santai > manajemen dan ekonomi ringan |
| Mode bermain | Solo dan multiplayer dalam plot bersama |
| Mata uang | **Life Coin** |
| Identitas mata uang | Koin emas dengan ikon daun |
| Saldo awal pribadi | **1.000 Life Coin** |
| Item awal | Starter Kit gratis: perlengkapan farming dan dua dekorasi (D-009, D-010) |

## Target pemain & referensi pengalaman

- **Target pengalaman utama:** Creative Cozy Player, yaitu pemain yang ingin menciptakan dan mengembangkan kebun impiannya dalam suasana santai. Mereka menikmati kebebasan berkreasi, mengoleksi tanaman, dan merawat kebun tanpa tekanan. Bermain bersama teman adalah pengalaman tambahan yang menyenangkan, bukan kewajiban.
- **Game referensi yang disetujui untuk dipelajari:** Stardew Valley, Horizons (map Roblox, identitas/judul lengkap perlu dikonfirmasi), dan Grow a Garden. Persetujuan ini menetapkan daftar referensi, bukan keputusan untuk menyalin seluruh sistemnya.
- **Durasi sesi:** Bebas/fleksibel, mengikuti pendekatan sesi bebas seperti Grow a Garden. Tidak ada target durasi numerik yang ditetapkan.

## Pilar desain

1. **Kreativitas tanpa tekanan.** Pemain bebas menyusun kebun dan mengekspresikan gaya masing-masing.
2. **Kebun sebagai ruang personal.** Plot tetap terikat pada Original Owner dan progres layout disimpan.
3. **Kolaborasi yang aman.** Teman dapat membantu membangun, dengan hak yang dibedakan berdasarkan peran dan kepemilikan objek.
4. **Farming sebagai pendukung.** Menanam, merawat, dan memanen memberi aktivitas serta potensi sumber Life Coin, tetapi tidak mengambil alih fokus dekorasi.
5. **Ekonomi ringan.** Life Coin digunakan untuk membeli tile, dekorasi, tanaman, ekspansi, dan upgrade setelah harga serta sumber pendapatan ditetapkan dalam spec.

## Fondasi dunia dan plot

- Satu server menyediakan **4 plot persisten**.
- Setiap plot memiliki **Original Owner** (pemilik permanen) dan **Active Owner** (pemegang kendali aktif).
- Kapasitas awal plot adalah **2 pemain**, dapat ditingkatkan hingga **3 pemain**.
- Pemain yang menerima undangan berpindah dari plot asalnya ke plot pengundang; plot asalnya menjadi tersedia kembali.
- Jika Active Owner terputus, kendali berpindah ke anggota lain. Saat Original Owner kembali, kendali kembali kepadanya. Urutan pemilihan pengganti masih belum diputuskan.
- Ukuran plot:
  
  | Stage | Ukuran |
  |---|---:|
  | 1 | 80 × 80 studs |
  | 2 | 160 × 160 studs |
  | 3 | 240 × 240 studs |
  | 4 | 320 × 320 studs |

- Setiap upgrade stage memperluas area **40 studs ke kiri, 40 studs ke kanan, 80 studs ke belakang, dan 0 studs ke depan**. Objek yang sudah ditempatkan tidak bergeser.
- **Struktur pondasi, batas Build, kontur/elevasi lahan, entrance, spawn point, dan posisi elemen lingkungan permanen harus identik pada seluruh plot.**
- Variasi ant plot hanya boleh berupa scenery kosmetik di luar batas Build. Scenery tidak dapat ditempatkan, dipindahkan, dihapus, atau diubah pemain dan tidak memberi keuntungan gameplay, farming, maupun ekonomi (D-096).

## Fondasi Build Mode

- Farm Tile dan Build Tile ditempatkan dengan grid.
- Satu sel grid berukuran **4 × 4 studs**.
- Satu Farm Tile atau Build Tile memiliki footprint **4 × 4 sel grid**, sehingga ukurannya **16 × 16 studs**.
- Kapasitas gabungan Farm Tile dan Build Tile mengikuti luas plot, dengan ukuran tile tetap 16×16 studs di semua Stage (D-099, D-100): Stage 1 **25** posisi (5×5), Stage 2 **100** (10×10), Stage 3 **225** (15×15), dan Stage 4 **400** (20×20). Kapasitas merupakan batas maksimum gabungan, bukan kewajiban untuk mengisi semuanya.
- Tanaman menggunakan free placement tetapi wajib ditempatkan di area Farm Tile. Bangunan menggunakan free placement tetapi wajib ditempatkan di area Build Tile. Satu tile dapat menampung banyak objek sesuai kategorinya.
- Dekorasi menggunakan free placement dan dapat ditempatkan di seluruh area plot tanpa membutuhkan tile.
- Snap to Grid tersedia sebagai opsi untuk objek free placement.
- Rotasi menggunakan interval **90°**.
- Sistem tabrakan memakai Hybrid Collision:
  - GroundTile tidak boleh overlap dengan GroundTile lain dan tidak memblokir objek di atasnya.
  - Solid tidak boleh overlap dengan Solid atau Detail.
  - Detail boleh overlap dengan Detail lain, tetapi tidak boleh overlap dengan Solid.
- Hak Build:
  - Original Owner dan Active Owner dapat Place, Move, dan Store seluruh objek di plot.
  - Anggota dapat Place dari inventori sendiri dan hanya Move/Store objek miliknya sendiri.
  - Anggota tidak dapat mengelola hak anggota plot.

## Ekonomi dan Shared Savings

- Life Coin pribadi terpisah dari **Shared Savings**, yaitu saldo bersama milik plot.
- Anggota yang sudah berada di plot saat Shared Savings dibuat mendapat akses otomatis.
- Anggota yang bergabung setelah Shared Savings dibuat membayar biaya administrasi **5.000 Life Coin** dan memerlukan persetujuan Original Owner.
- Spending Limit berlaku mingguan untuk pembelian yang menggunakan Shared Savings. Original Owner dapat mengubah atau menghapus batas tersebut (Unlimited).
- Biaya pembuatan Shared Savings, sumber pendapatan, harga item, dan aturan transaksi lainnya masih belum diputuskan. Biaya akses 5.000 Life Coin bukan biaya pembuatan Shared Savings.

## Batas scope yang perlu dijaga

Greenhouse (kapasitas 18 tanaman), 4 musim, siklus cuaca, dan dua tier pupuk ditargetkan masuk First Release melalui keputusan desain. Detail implementasi, ekonomi, dan spec fitur tetap belum otomatis siap dikerjakan. 5 tier pupuk, Watering Can 100 ml, dan gudang bersama tetap konsep terbuka. Scope Vertical Slice masih perlu ditentukan.

## Status proyek

- Fase: **1 Konsep & GDD**.
- Gameplay: belum ada implementasi.
- GDD: v3.78 (2026-12-08).
- Build Mode: `FEAT-001`, status `DRAFT`.
- Tools & Perawatan Tanaman: `FEAT-002`, status `DRAFT` (v15).
- Log keputusan: D-001 sampai D-128. Sumber evolusi Wet → Flooded selama Rainy dan Thunderstorm, masing-masing 1,0% per buah per tick; Drizzle dan Misty tidak memberikan evolusi Flooded (D-128). Evolusi Shocked → Charged hanya dapat terjadi pada sambaran petir lanjutan terhadap buah yang sudah memiliki Shocked; Charged permanen setelah berhasil (D-127). Rarity Common, tanpa efek gameplay, dan visual droplets statis tanpa animasi untuk Mutation Wet dicatat melalui D-122. Rarity Uncommon, tanpa efek gameplay, dan visual Water Coating transparan statis yang menutupi seluruh permukaan buah untuk Mutation Flooded dicatat melalui D-123. Rarity Uncommon, tanpa efek gameplay, dan visual Thin Mist statis berupa kabut putih tipis transparan untuk Mutation Hazy dicatat melalui D-124. Rarity Rare, visual Dense Mist statis, dan efek Cosmetic-only Foggy dicatat melalui D-125. Rarity Epic, efek Cosmetic-only, dan visual Yellow Electric Arcs statis untuk Mutation Shocked dicatat melalui D-126. Revisi roster Autumn dan penghapusan Frost/Drizzle/Misty dari Autumn dicatat melalui D-112; peluang baseline dan Mutation Value Autumn untuk Wet, Flooded, Fall, Shiny, dan Prismatic ditetapkan melalui D-113; cadence Continuous Roll Winter dan peluang Glacial 0,1%/tick ditetapkan melalui D-114; peluang baseline dan rarity tier Snow, Rosy, Chill, Icicle, serta Glacial ditetapkan melalui D-115; Mutation Value Winter ditetapkan melalui D-116; bobot dan durasi episode Autumn ditetapkan melalui D-117; rarity, visual identity, efek gameplay, dan eligibility Fall/Shiny/Prismatic ditetapkan melalui D-118; scheduler Weighted Random independen Autumn ditetapkan melalui D-119 dan Sunny ditetapkan sebagai cuaca pembuka Autumn melalui D-120; Autumn tidak memiliki event cuaca khusus pada First Release melalui D-121. Visual identity, efek gameplay, bobot, dan durasi cuaca Winter masih belum diputuskan. Mutation Value Summer ditetapkan melalui D-110 dan evolusi Tempest dari Whirlwind melalui D-111. Koreksi hasil per panen Mint, Lavender, Peony, Firefly Mushroom, Wisteria, Sakura, dan Stardust Willow dicatat pada D-109. Balancing ekonomi tanaman terbaru: Common D-065, Uncommon D-076, Rare D-077/D-080, Epic D-079/D-080, Legendary D-082, Mystic D-083. Kalender global dan siklus spawn buah dicatat pada D-085; sumber Mutation Wet, penghapusan jalur Flooded dari WaterLevel tinggi, dan aturan evolusi Wet yang digantikan Flooded dicatat pada D-086/D-087/D-088; identitas Foggy sebagai buah tertutup kabut tebal dicatat pada D-091 dan nama Mutation Hazy untuk cuaca Misty dicatat pada D-092; identitas Shocked sebagai dampak listrik langsung dan Charged sebagai energi tersimpan dicatat pada D-093; aturan urutan evaluasi roll Wet/Flooded dan Hazy/Foggy serta peluang baseline per tick dicatat pada D-094; model Mutation Value aditif, rumus harga jual, dan evolusi Mutation beserta nilai Spring final dicatat pada D-101/D-102/D-103; Mutation Value Summer dicatat pada D-110; arah sistem kondisi tanaman tanpa kematian dicatat pada D-104, nama status Wilted dicatat pada D-105, efek/pemicu Overheat dicatat pada D-106, efek/pemulihan Overwater dicatat pada D-107, dan kebijakan penalti non-terminal untuk status merugikan dicatat pada D-108; titik epoch kalender ditetapkan sebelum launch. Roster reguler kini 21 tanaman setelah Starfruit ditambahkan melalui D-081. D-066 adalah riwayat provisional Uncommon dan telah digantikan D-076.
- Tidak ada spec yang berstatus `READY`; hanya pemilik yang dapat menyetujui status tersebut.

## Dokumen utama

| Dokumen | Fungsi |
|---|---|
| [Roadmap](docs/ROADMAP.md) | Peta fase proyek, master system checklist, dependensi, risiko, dan scope yang masih terbuka |
| [GDD](docs/02_GAME_DESIGN_DOCUMENT.md) | Visi, core loop, sistem, ekonomi, dunia, dan scope |
| [Player Journey](docs/design/PLAYER_JOURNEY.md) | Perjalanan pengalaman pemain dari First Visit hingga Established Garden |
| [DECISIONS](docs/DECISIONS.md) | Log keputusan yang disetujui; hanya ditambah, tidak menghapus |
| [HANDOFF](docs/HANDOFF.md) | Status kerja dan serah-terima antaragen |
| [Concept Backlog](docs/design/CONCEPT_BACKLOG.md) | Ide terdahulu, status, dan pertanyaan desain |
| [PRD Spring](docs/design/PRD_SPRING.md) | Draft kebutuhan produk Spring untuk First Release; belum disetujui |
| [FEAT-001 Build Mode](docs/design/FEAT-001_build_mode.md) | Spec Build Mode dan Hybrid Placement |
| [Workflow](docs/00_WORKFLOW.md) | Alur persetujuan, implementasi, dan verifikasi |
| [Design Analysis System](docs/01_DESIGN_ANALYSIS_SYSTEM.md) | Kerangka analisis desain dan ekonomi |
| [Feature Spec Template](docs/design/_TEMPLATE_FEATURE_SPEC.md) | Format standar spec fitur |

## Pembagian peran

| Peran | Penanggung jawab | Tugas |
|---|---|---|
| Pemilik / Producer | Pemilik proyek | Menentukan arah, menyetujui keputusan dan spec, menguji game |
| Game Designer | ChatGPT Website | GDD, keputusan desain yang diusulkan, spec, balancing, analisis |
| Repository Workflow | ChatGPT Work | Analisis repo, pekerjaan lintas file dan dokumentasi sesuai izin; bukan Engineer Roblox |
| Engineer | Codex | Implementasi Luau, debugging, refactoring, code review, pengujian teknis, dan laporan hambatan |
| Orchestrator | Hermes | Koordinasi agen dan sinkronisasi pengetahuan sesuai izin |

**Aturan kerja:** ChatGPT Website hanya menyetel spec ke `DRAFT`. Pemilik mengubahnya ke `READY` setelah menyetujui. Codex mengimplementasikan spec yang `READY` dan tidak menebak aturan yang belum diputuskan. D-095 menggantikan penetapan Claude sebagai Engineer pada D-001.

## Struktur repo

Struktur kerja dokumentasi dan perencanaan yang dituju:

```
Garden Life/
├── .gitignore
├── .env.example
├── README.md
├── AGENTS.md
├── Game prompt.md
├── Design docs/
│   └── README.md
├── Art prompts/
│   └── README.md
├── Audio plan/
│   └── README.md
├── Budgets/
│   └── README.md
├── Milestones/
│   └── README.md
└── Changelog/
    └── README.md
```

Direktori teknis dan dokumentasi lama (`default.project.json`, `docs/`, `src/`, `assets/`, `maps/`, `tests/`, `tools/`) dipertahankan selama migrasi bertahap agar konfigurasi Roblox/Rojo dan tautan dokumen yang ada tidak rusak. `docs/` masih menjadi lokasi dokumen desain kanonis pada tahap ini.

Struktur lama:

```
Garden-Life/
├── README.md
├── default.project.json
├── docs/
│   ├── ai/
│   ├── 00_WORKFLOW.md
│   ├── 01_DESIGN_ANALYSIS_SYSTEM.md
│   ├── 02_GAME_DESIGN_DOCUMENT.md
│   ├── 03_TECH_ARCHITECTURE.md
│   ├── 04_ASSET_PIPELINE.md
│   ├── DECISIONS.md
│   ├── HANDOFF.md
│   ├── design/
│   └── specs/
├── src/
│   ├── server/
│   ├── client/
│   └── shared/
├── assets/
├── maps/
├── tests/
└── tools/
```

## Tools

- Luau untuk implementasi Roblox.
- Git/GitHub untuk version control dan dokumentasi bersama.
