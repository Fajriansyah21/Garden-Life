# ANALYSIS-001 · Distribusi Cuaca dan Mutation Autumn

Tanggal: 2026-12-08 · Pembuat: ChatGPT Website · Terkait: D-112, D-113, D-117, D-084, D-101, D-061

## Pertanyaan

Apakah roster, bobot 100 poin, episode 10 menit, dan peluang Mutation Autumn membentuk pengalaman Cozy Harvest yang konsisten, dapat dipahami, dan aman bagi ekonomi? Aturan scheduler global mana yang masih harus ditetapkan sebelum implementasi?

## Data / asumsi

### Fakta dan keputusan repository
- D-112 menetapkan roster Autumn: Sunny, Cloudy, Windy, Rainy, Leaffall, Golden Hour, Rainbow; Drizzle, Misty, Frost, dan Mutation Chill tidak termasuk roster Autumn.
- D-113 menetapkan peluang baseline dan Mutation Value: Wet 2,5%/tick (+1,5), Flooded 2,5%/tick (+2,5) sebagai evolusi Wet, Fall 0,5%/tick (+3,5), Shiny 1%/tick (+4), dan Prismatic 0,25%/tick (+6).
- D-117 menyetujui bobot 30/20/15/15/10/7/3 (total 100) dan durasi 10 menit per episode. Dengan satu tick 30 detik, durasi tersebut sama dengan 20 tick.
- D-084 menetapkan roll Mutation alami dihitung per instance buah yang spawn dan tetap eligible di tanaman. Greenhouse kebal Mutation yang bersumber dari cuaca. D-101 menetapkan harga memakai Base Price × Variant Factor × Total Mutation Value; jika tidak ada Mutation/Variant, faktor terkait netral 1,0.
- Kalender musim 30 hari dan Soft Transition hari 28–30 tercatat di GDD; D-048 menetapkan aturan no-repeat dan transisi untuk Spring.
- Tidak ditemukan keputusan yang menyatakan bahwa algoritme pemilihan, no-repeat, batas event, atau aturan transisi cuaca Spring otomatis berlaku untuk Autumn.

### Asumsi yang dipakai hanya untuk ilustrasi
- **ASUMSI ilustrasi:** satu buah eligible menerima 20 roll independen selama satu episode cuaca sumber yang sama. Peluang setidaknya satu roll berhasil dihitung dengan rumus 1 - (1-p)^20.
- Hasil ilustrasi: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%. Flooded 39,73% hanya jika Wet sudah dimiliki sebelum seluruh 20 evaluasi dan buah tetap eligible pada setiap evaluasi.
- Perhitungan ini tidak memasukkan peluang sebuah jenis cuaca terpilih, jumlah buah per plot, akumulasi Mutation dari musim lain, harga dasar tiap buah, atau perubahan harga/economy sink. Angka pemain, retensi, dan hasil playtest tidak tersedia di dokumen yang dibaca.

## Analisis

### 1. Tujuan dan target pemain
Bobot membuat Sunny cuaca Autumn paling sering muncul, sementara Leaffall/Golden Hour/Rainbow memberi variasi khas musim. Durasi episode yang sama menghindari durasi berbeda antarcuaca pada parameter yang disetujui. Ini mendukung sesi santai dan aktivitas kebun tanpa menyatakan target durasi sesi numerik.
**Target desain:** pemain yang menginginkan aktivitas kebun Cozy Harvest, dekorasi, pengumpulan daun, serta koleksi tanaman. Ini mengikuti identitas proyek; tidak ada segmentasi pemain khusus Autumn yang tercatat.

### 2. Mekanisme dan core loop
Bobot cuaca mengatur komposisi episode pada level scheduler. Mutation tetap roll per buah eligible per tick saat sumber cuaca aktif; bobot tidak boleh dipakai sebagai multiplier peluang Mutation. Selama satu episode penuh, ilustrasi peluang membantu membandingkan peluang per cuaca, tetapi bukan jaminan hasil per pemain. Flooded memerlukan Wet yang sudah ada sebelum tick berjalan dan menggantikan Wet saat evolusi berhasil.
Leaffall juga mendukung loop pembersihan daun/kompos yang telah tertulis di PRD; Shiny/Prismatic/Fall belum memiliki efek gameplay/visual final. Karena itu analisis tidak menganggapnya memberi kemampuan baru selain nilai harga sesuai D-101.

### 3. Dampak ekonomi
- **Sumber Life Coin:** buah yang dijual. Mutation dapat menaikkan harga melalui Total Mutation Value sesuai D-101; tidak ada sumber Life Coin baru yang ditambahkan D-117.
- **Potensi kenaikan harga:** nilai Autumn positif menambah Total Mutation Value pada buah. Perubahan nominal tidak bisa dihitung tanpa tanaman/base price dan kombinasi Variant/Mutation buah yang dijual.
- **Akumulasi lintas musim:** aturan universal memungkinkan beberapa Mutation non-evolusi berada bersama; akumulasi nilai dapat memperbesar harga jual buah, sementara Flooded menggantikan Wet. Dampak gabungan tidak dapat dihitung hanya dari bobot Autumn.
- **Potensi inflasi:** kenaikan hasil jual tanpa sink baru berpotensi mempercepat pertumbuhan Life Coin. PRD tidak menetapkan sink baru dari parameter ini. Risiko harus diuji terhadap semua sumber Mutation lintas musim dan sink ekonomi ketika harga final tersedia; belum ada bukti data inflasi aktual.
- Bobot cuaca mengubah lama tunggu/kemunculan episode jika scheduler memang menerapkannya sebagai distribusi, tetapi mekanisme global itu masih harus ditetapkan.

### 4. Risiko desain
1. **Risiko salah tafsir scheduler:** implementer dapat menyalin no-repeat atau transisi D-048 Spring secara global meski ruang lingkupnya tidak jelas.
2. **Risiko salah tafsir probabilitas:** peluang kumulatif bersyarat dapat dianggap sebagai jaminan tiap buah atau dikalikan dengan bobot cuaca.
3. **Risiko ekonomi:** Mutation menumpuk lintas musim dan dapat menaikkan nilai jual; sink dan batas ekonomi gabungan belum diaudit.
4. **Risiko kelengkapan desain:** Rarity, efek gameplay, visual identity, dan eligibility khusus Shiny/Prismatic belum ditetapkan.
5. **Risiko validasi:** 20 roll independen adalah asumsi perhitungan matematis, bukan hasil playtest atau konfirmasi implementasi scheduler.

### 5. Kompleksitas implementasi
**USULAN: M (sedang), perlu dikonfirmasi Codex saat spec implementasi disetujui.** Tabel bobot/durasi dan roll per-tick tampak terbatas, tetapi scheduler global, transisi kalender, event, penyimpanan episode, eligibilitas buah, serta pengecualian Greenhouse perlu disatukan dan diuji. Ini bukan estimasi biaya final.

### 6. Metrik keberhasilan yang dapat diuji
Tanpa mengarang target, logging/playtest dapat mengukur:
- jumlah episode per jenis cuaca Autumn dan proporsinya terhadap total episode;
- durasi aktual episode dalam tick;
- frekuensi pengulangan cuaca langsung dan transisi per batas musim/event;
- jumlah roll per Mutation per buah eligible serta tingkat perolehan per 20 tick sumber;
- persentase buah dengan beberapa Mutation dan distribusi harga jual sebelum/sesudah Mutation;
- Life Coin masuk dari penjualan buah dibanding pengeluaran/sink pada rentang playtest yang sama;
- perbedaan hasil antara buah eligible dan tanaman dalam Greenhouse.

Target angka metrik perlu ditetapkan setelah scheduler, ekonomi dasar, dan metode playtest disepakati.

## Usulan untuk hal yang belum diputuskan

Berikut opsi diskusi, bukan keputusan D-117 atau aturan implementasi:

| Topik | USULAN | Alasan desain dan ekonomi |
|---|---|---|
| Rarity Fall | **Epic** sebagai tier sementara | Baseline 0,5%/tick sama dengan titik referensi Icicle Epic pada D-115. Ini memberi pembanding konsisten; rarity tidak mengubah peluang baseline tanpa keputusan terpisah. |
| Rarity Shiny | **Uncommon** sebagai tier sementara | Baseline 1,0%/tick sejalan dengan referensi Chill Uncommon D-115. Nama Shiny tetap dapat memberi nilai visual tanpa mendorong klaim kelangkaan yang tidak didukung roll rate. |
| Rarity Prismatic | **Legendary** sebagai tier sementara | Baseline 0,25%/tick lebih langka dari referensi Epic 0,5%, namun lebih sering dari Glacial Legendary 0,1%. Tetapkan tier ini hanya jika pemilik menerima bahwa tier tidak mengubah peluang; alternatifnya, tunda rarity sampai evaluasi lintas musim. |
| Efek gameplay ketiganya | **Tidak menambah modifier gameplay pada rilis pertama**; gunakan visual dan Mutation Value D-113 saja | Menghindari sumber pendapatan/hasil tambahan di luar rumus D-101 dan menjaga efek cuaca serta ekonomi mudah diuji. Jika efek tambahan diinginkan, analisis source/sink dan stacking sebelum menyetujui angka. |
| Visual Fall | Warna daun tembaga/amber yang menempel pada buah, tanpa mengubah siluet/Variant | Menguatkan tema Leaffall dan mudah dibedakan dari status/Variant. |
| Visual Shiny | Kilau emas hangat yang halus dan stabil, terpisah dari Golden Hour sebagai sumber cuaca | Menandai Mutation tanpa menambah gameplay; mengurangi kebingungan antara cuaca dan atribut buah. |
| Visual Prismatic | Kilau spektrum yang bergerak pada permukaan buah; jangan memakai model/ikon Variant Rainbow | Menjaga Prismatic sebagai Mutation yang terpisah dan mencegah pemain mengira Variant Factor Rainbow berlaku. |
| Eligibility khusus | **Tidak menambah syarat khusus**: pakai eligibility universal D-084 dan kekebalan Greenhouse terhadap Mutation cuaca | Mengurangi pengecualian dan menjaga hasil roll dapat dijelaskan. Pemilik dapat menetapkan batas khusus bila ada konflik visual/ekonomi yang terbukti. |

Rarity dan visual di atas adalah usulan awal, bukan persetujuan. Secara khusus, Prismatic perlu dibahas karena jarak baseline 0,25% berada di antara contoh tier Epic dan Legendary pada D-115; jangan mengubah peluang atau nilai D-113 berdasarkan pemetaan ini.

## Kesimpulan & rekomendasi

**Rekomendasi:** catat bobot dan durasi Autumn sebagai parameter yang disetujui melalui D-117, lalu bahas scheduler global sebagai keputusan terpisah sebelum implementasi cuaca Autumn. Jangan menerapkan no-repeat, event limit, atau Soft Transition ke Autumn dengan inferensi dari D-048; jangan menetapkan rarity, efek, visual, atau eligibility khusus dari analisis ini.

Keputusan baru yang benar-benar dicatat adalah D-117. Semua hal lain di atas tetap analisis, asumsi ilustrasi, atau pertanyaan terbuka.

## Dampak ke spec / angka

- README, GDD, PRD Autumn, Mutation Database, dan Shared Weather Spec merujuk D-117 untuk bobot 30/20/15/15/10/7/3 serta durasi 10 menit/20 tick.
- Peluang baseline dan Mutation Value D-113 tidak berubah.
- PRD Autumn tetap DRAFT; tidak ada feature spec yang dinaikkan ke READY.
- Scheduler, rarity, efek, visual, eligibility khusus, dan validasi ekonomi gabungan masih membutuhkan keputusan/konfirmasi.
