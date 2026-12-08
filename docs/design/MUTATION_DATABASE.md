# Mutation Database · Fondasi Universal

**Status dokumen:** DRAFT  
**Cakupan:** Aturan universal Mutation untuk Spring, Summer, Autumn, dan Winter  
**Terakhir diperiksa:** 2026-12-08

> Dokumen ini mengonsolidasikan aturan Mutation yang sudah tercatat di GDD dan DECISIONS. Dokumen ini adalah referensi terpusat, bukan keputusan baru dan bukan pengganti DECISIONS. Jika terdapat konflik, keputusan terbaru yang disetujui di `docs/DECISIONS.md` menjadi acuan; bagian yang belum diputuskan tidak boleh ditebak.

---

## 1. Tujuan

Mutation Database menjadi tempat rujukan tunggal untuk membaca struktur dan aturan Mutation lintas musim. Database memisahkan:

1. aturan universal yang berlaku untuk semua musim;
2. aturan per Mutation, seperti sumber, peluang, evolusi, dan nilai ekonomi;
3. informasi yang masih berupa baseline, asumsi, atau belum diputuskan.

Dokumen ini menyelesaikan fondasi universal terlebih dahulu. Roster lengkap dan balancing setiap musim akan diisi serta diaudit pada tahap berikutnya.

## 2. Aturan universal Mutation

| ID | Aturan | Ketentuan aktif | Sumber / status |
|---|---|---|---|
| MDB-U01 | Batas Mutation | Satu buah dapat memiliki maksimal **15 Mutation unik**. | GDD dan PRD musim; aturan aktif yang tercatat |
| MDB-U02 | Keunikan Mutation | Satu jenis Mutation hanya dapat tercatat satu kali pada buah yang sama. Perolehan ulang Mutation yang sudah dimiliki tidak membuat duplikat atau stack tambahan. | D-022 |
| MDB-U03 | Kepemilikan per buah | Mutation melekat pada **instance buah**, bukan pada tanaman atau seluruh batch. Setiap buah dalam batch memiliki daftar Mutation masing-masing. | D-084 |
| MDB-U04 | Awal eligibilitas alami | Buah mulai eligible untuk roll Mutation alami ketika instance buah spawn pada tanaman. Tidak ada roll alami sebelum buah spawn. | D-084, diperjelas D-085 |
| MDB-U05 | Masa eligibilitas alami | Buah tetap eligible selama masih berada pada tanaman, termasuk ketika buah masih tumbuh dan belum matang/siap dipanen. | D-084 |
| MDB-U06 | Akhir eligibilitas alami | Setelah buah dipanen atau dihapus dari tanaman, buah berhenti menerima roll Mutation alami. Mutation yang sudah dimiliki tetap melekat pada buah hasil panen. | D-084 |
| MDB-U07 | Batch baru | Setiap batch menghasilkan instance buah baru. Buah batch baru memulai eligibilitas dan riwayat Mutation sendiri; tidak mewarisi Mutation dari batch sebelumnya. | D-084 |
| MDB-U08 | Evolusi | Evolusi Mutation menggantikan Mutation asal. Setelah evolusi berhasil, Mutation asal dihapus dari daftar buah dan nilai ekonominya tidak lagi dihitung. | D-088, D-101, D-102, D-103 |
| MDB-U09 | Variant terpisah | Variant dan Mutation merupakan dua sistem atribut yang terpisah. Satu buah dapat memiliki Variant dan Mutation sekaligus. Variant tidak dihitung ke batas 15 Mutation. | D-022 |
| MDB-U10 | Batas Variant | Satu buah hanya dapat memiliki satu Variant. Variant yang telah diperoleh bersifat permanen dan tidak dapat ditimpa atau ditumpuk dengan Variant lain. | D-022 |
| MDB-U11 | Kekebalan Greenhouse | Buah/tanaman di Greenhouse tidak menerima Mutation yang bersumber dari cuaca. Aturan ini tidak otomatis berarti Greenhouse kebal terhadap semua metode pemberian Mutation non-cuaca. | D-084; PRD musim |
| MDB-U12 | Plot kosong | Saat plot tidak ditempati, efek tanaman dan roll Mutation alami pada tanaman di plot tersebut freeze. Tidak ada roll susulan/catch-up ketika plot kembali ditempati. | D-084 dan aturan plot aktif pada D-094/PRD |
| MDB-U13 | Sumber Mutation | Mutation dapat berasal dari cuaca, musim, metode khusus, atau item seperti Plant Sprayer jika mekanismenya ditetapkan untuk Mutation tersebut. Sumber dan syarat harus dicatat per Mutation. | D-022 |
| MDB-U14 | Pemisahan ekonomi | Aturan perolehan Mutation tidak menentukan nilai ekonominya. Mutation Value dan rumus harga mengikuti keputusan ekonomi yang berlaku, bukan diturunkan otomatis dari peluang. | D-101–D-103 untuk model Spring |

### Catatan batas dan kasus yang belum diputuskan

Aturan universal di atas tidak menetapkan perilaku berikut. Jangan mengisi dengan asumsi saat implementasi:

- Apakah buah yang sudah memiliki 15 Mutation dapat menerima Mutation baru melalui perolehan biasa.
- Apakah evolusi tetap boleh terjadi ketika buah sudah mencapai batas 15 Mutation. Secara struktur evolusi menggantikan Mutation asal, tetapi perilaku validasi saat batas tercapai belum dinyatakan eksplisit.
- Apa yang terjadi jika hasil evolusi adalah Mutation yang sudah dimiliki buah.
- Apa yang terjadi jika Mutation asal evolusi tidak lagi ada pada buah saat trigger dievaluasi.
- Apakah metode pemberian Mutation non-cuaca tertentu dapat bekerja di Greenhouse.
- Apakah ada pengecualian batas 15 Mutation untuk pemberian langsung atau event khusus.

Khusus evolusi yang menggantikan satu Mutation asal, jumlah slot secara konseptual tidak bertambah. Namun, penanganan kasus batas dan duplikasi target tetap perlu ditetapkan sebelum menjadi aturan implementasi.

## 3. Jenis mekanisme perolehan Mutation

Setiap entri Mutation wajib mencatat mekanisme perolehannya. Istilah berikut menjelaskan **kapan dan bagaimana evaluasi dilakukan**, bukan tingkat rarity atau nilai ekonominya.

| Jenis | Definisi | Waktu evaluasi | Hasil |
|---|---|---|---|
| `Continuous Roll` | Peluang acak diperiksa berulang selama kondisi sumber aktif dan buah masih eligible. | Setiap tick atau interval yang dinyatakan secara eksplisit pada entri Mutation. | Mutation diberikan jika roll berhasil dan seluruh syarat terpenuhi. |
| `Event Trigger` | Peluang acak diperiksa sebagai respons terhadap satu kejadian tertentu. | Satu kali untuk setiap kejadian yang memenuhi syarat, bukan otomatis setiap tick. | Mutation diberikan jika roll event berhasil dan syarat terpenuhi. |
| `Guaranteed Grant` | Mutation diberikan tanpa roll acak ketika kondisi pemicu terpenuhi. | Pada saat kondisi atau kejadian yang ditetapkan terjadi. | Mutation diberikan dengan peluang 100%; bukan peluang berulang. |
| `Evolution` | Mutation yang sudah dimiliki buah berubah menjadi Mutation tujuan dan Mutation asal dihapus. | Mengikuti trigger yang ditetapkan untuk evolusi tersebut; dapat berupa evaluasi per tick atau per event. | Mutation tujuan menggantikan Mutation asal, bukan menambah satu Mutation baru. |

### 3.1 Dua dimensi yang wajib dibedakan

Agar data tidak ambigu, setiap entri harus membedakan:

- **Acquisition Type:** salah satu dari empat jenis pada tabel di atas.
- **Evaluation Cadence / Trigger:** kapan pemeriksaan dilakukan, misalnya setiap tick Rainy, sekali ketika petir mengenai tanaman, atau langsung ketika kondisi khusus terpenuhi.

Untuk `Evolution`, jenis perolehan menjelaskan operasi perubahan atribut. Cadence tetap harus ditulis secara terpisah. Contohnya, evolusi Wet → Flooded adalah `Evolution` dengan evaluasi `Continuous Roll` setiap tick Rainy, dan hanya berlaku jika buah sudah memiliki Wet sebelum tick berjalan.

### 3.2 Aturan pencatatan peluang

1. Peluang harus selalu menyertakan satuan evaluasi: per buah per tick, per buah per event, atau 100% saat trigger.
2. Peluang per tick tidak boleh ditulis seolah-olah setara dengan peluang per event.
3. Peluang kumulatif harus menyebut jumlah evaluasi dan asumsi independensi roll.
4. Jika suatu Mutation diberikan secara pasti, catat sebagai `Guaranteed Grant` dengan chance 100% saat trigger, bukan sebagai peluang 100% per tick.
5. Jika angka atau cadence belum ditetapkan, tulis **BELUM DIPUTUSKAN**. Jangan mengonversi angka dari PRD lama tanpa memeriksa keputusan yang lebih baru.

## 4. Urutan evaluasi dan validasi umum

Urutan berikut adalah kerangka pencatatan, bukan pseudocode implementasi final:

1. Pastikan sumber cuaca/event/metode khusus sedang berlaku.
2. Pastikan buah memenuhi syarat sumber dan masih eligible jika mekanismenya alami.
3. Periksa apakah buah sudah memiliki Mutation yang sama.
4. Jika mekanismenya evolusi, pastikan Mutation asal tersedia pada buah.
5. Evaluasi peluang sesuai cadence yang ditetapkan.
6. Jika berhasil, tambahkan Mutation baru atau ganti Mutation asal sesuai jenis mekanismenya.
7. Terapkan batas Mutation dan aturan khusus yang telah ditetapkan untuk entri tersebut.

Urutan khusus yang sudah diputuskan harus tetap diikuti. Contohnya, pada Rainy, status Wet diperiksa pada awal tick. Buah yang sudah memiliki Wet sebelum tick melakukan roll evolusi Flooded; buah yang baru mendapatkan Wet pada tick tersebut tidak boleh langsung melakukan roll Flooded pada tick yang sama (D-094).

Dokumen ini tidak membuat aturan prioritas global baru untuk semua kombinasi Mutation. Urutan khusus per cuaca/event tetap dicatat pada entri masing-masing dan mengikuti keputusan terkait.

## 5. Pemisahan Mutation dan Variant

| Aspek | Mutation | Variant |
|---|---|---|
| Dapat dimiliki bersamaan | Beberapa jenis, maksimal 15 unik | Maksimal satu |
| Duplikasi jenis yang sama | Tidak diperbolehkan | Tidak diperbolehkan |
| Hubungan antaratribut | Dapat memiliki aturan evolusi | Tidak berevolusi kecuali ada keputusan khusus |
| Persistensi pada buah | Tetap melekat setelah dipanen | Tetap melekat setelah diperoleh |
| Batas Mutation 15 | Dihitung | Tidak dihitung |
| Ekonomi | Mengikuti sistem Mutation Value yang berlaku | Mengikuti Variant Factor |

Variant Factor yang tercatat pada D-022: Silver **1,5×**, Gold **3,0×**, Rainbow **4,0×**, dan Seasonal/Cristal **5,0×**. Nilai ini dicatat sebagai referensi Variant dan tidak mengubah aturan perolehan Mutation.

## 6. Format data wajib untuk setiap Mutation

Setiap entri Mutation pada bagian roster musim wajib memiliki kolom berikut. Kolom yang belum memiliki keputusan harus ditulis **BELUM DIPUTUSKAN**, bukan dikosongkan atau diisi perkiraan.

| Kolom | Isi yang wajib dicatat |
|---|---|
| Mutation ID | ID unik dan stabil untuk entri Mutation |
| Name | Nama resmi Mutation |
| Season | Spring, Summer, Autumn, Winter, atau lintas musim |
| Source | Cuaca, event, musim, item, atau metode khusus |
| Acquisition Type | Continuous Roll, Event Trigger, Guaranteed Grant, atau Evolution |
| Evaluation Cadence / Trigger | Per tick, per event, atau kondisi langsung yang memicu |
| Eligibility | Syarat buah/tanaman/plot yang dapat menerima Mutation |
| Chance | Nilai peluang beserta satuan evaluasinya |
| Evolution From / To | Mutation asal dan tujuan jika merupakan evolusi |
| Mutation Operation | Add atau Replace |
| Mutation Value | Nilai ekonomi sesuai model harga yang berlaku |
| Visual Identity | Identitas tampilan Mutation |
| Gameplay Effect | Efek gameplay jika ada; jika tidak ada keputusan, tandai belum diputuskan |
| Restrictions | Batasan, kekebalan, pengecualian, dan interaksi khusus |
| Decision Reference | Referensi D-xxx dan dokumen sumber |
| Data Status | Status kepastian informasi pada entri |

## 7. Sumber aturan dan prioritas dokumen

Urutan acuan saat menyelaraskan informasi:

1. **DECISIONS.md:** sumber keputusan yang disetujui; keputusan baru dapat memperbarui atau menggantikan keputusan lama secara eksplisit.
2. **GDD:** ringkasan aturan aktif dan hubungan antarsistem.
3. **Mutation Database:** indeks terpusat yang merangkum aturan universal dan data per Mutation dengan referensi sumber.
4. **PRD per musim:** rincian kandidat kebutuhan musim; harus diselaraskan dengan keputusan yang lebih baru.
5. **Shared Weather Spec:** referensi mekanik cuaca bersama; angka atau nama yang bertentangan dengan keputusan lebih baru harus direkonsiliasi.

Mutation Database tidak boleh mengubah status keputusan. Informasi yang hanya tercantum di PRD sebagai asumsi tetap harus ditandai sebagai asumsi sampai disetujui.

## 8. Referensi keputusan fondasi

- **D-022:** pemisahan Variant dan Mutation, satu jenis Mutation tidak dapat diduplikasi, dan Variant permanen.
- **D-084:** eligibilitas Mutation per instance buah, awal/akhir roll alami, batch baru, plot kosong, Greenhouse, dan pengecualian pemberian langsung.
- **D-085:** buah spawn pada 50% progres siklus dan matang pada 100%.
- **D-086–D-094:** sumber Mutation Spring, evolusi, identitas, serta cadence dan peluang baseline Spring.
- **D-101–D-103:** Mutation Value aditif, evolusi menggantikan asal, dan nilai ekonomi Spring terbaru.
- **D-110:** Mutation Value Summer.

---

## 9. Roster Mutation Spring · Draft Pemilik (2026-12-06)

> **Status: DRAFT untuk pencatatan dan audit.** Tabel ini merekam baseline yang diberikan pemilik pada sesi 2026-12-06. Bagian yang berbeda dari D-087/D-094 ditandai sebagai usulan perubahan dan belum menggantikan keputusan lama sampai dicatat melalui keputusan baru. Jangan menganggap dokumen ini sebagai persetujuan implementasi.

| Cuaca | Mutation | Mekanisme perolehan | Peluang baseline | Mutation Value | Syarat / operasi |
|---|---|---|---:|---:|---|
| Sunny | Tidak ada | - | - | - | - |
| Cloudy | Tidak ada | - | - | - | - |
| Windy | Tidak ada | - | - | - | - |
| Drizzle | Wet | Continuous Roll | 2,5%/tick | +1,5 | Tambahkan Wet jika buah belum memilikinya |
| Rainy | Wet | Continuous Roll | 2,5%/tick | +1,5 | Tambahkan Wet jika buah belum memilikinya |
| Rainy | Flooded | Evolution | 1%/tick | +2,5 | Wet → Flooded; Flooded menggantikan Wet (D-128) |
| Misty | Wet | Continuous Roll | 2,5%/tick | +1,5 | Tambahkan Wet jika buah belum memilikinya |
| Misty | Hazy | Continuous Roll | 3%/tick | +2,5 | Tambahkan Hazy jika buah belum memilikinya |
| Misty | Foggy | Evolution | 1%/tick | +3,5 | Hazy → Foggy; Foggy menggantikan Hazy |
| Thunderstorm | Wet | Continuous Roll | 2,5%/tick | +1,5 | Tambahkan Wet jika buah belum memilikinya |
| Thunderstorm | Flooded | Evolution | 1%/tick | +2,5 | Wet → Flooded; Flooded menggantikan Wet (D-128) |
| Thunderstorm | Shocked | Guaranteed Grant | 100% saat terkena sambaran pertama jika belum memiliki Shocked | +4,0 | Sambaran lanjutan pada buah ber-Shocked mengevaluasi Charged, bukan memberi Shocked duplikat (D-127) |
| Thunderstorm | Charged | Evolution | 15% per buah per sambaran lanjutan | +6,0 | Hanya roll jika buah sudah memiliki Shocked sebelum sambaran; Charged menggantikan Shocked dan permanen (D-127) |

### 9.1 Identitas Mutation Wet · D-122

| Field | Nilai |
|---|---|
| Rarity | Common |
| Visual Identity | Droplets: tetesan air bening kecil menempel pada permukaan buah |
| Visual Motion | Statis; tidak bergerak atau mengalir |
| Animation / Particles | Tidak ada animasi atau partikel tambahan |
| Gameplay Effect | None; tidak mengubah atribut gameplay |
| Mutation Value | +1,5 (D-101) |
| Chance | 2,5% per buah per tick pada cuaca basah Spring (D-094) |
| Source | Drizzle, Rainy, Misty, Thunderstorm (D-086) |
| Eligibility | Mengikuti aturan universal D-084 |
| Evolution | Wet → Flooded; Flooded menggantikan Wet (D-088/D-090) |

Pantulan cahaya lembut boleh dipakai sebagai detail visual statis pada droplet. Ukuran dan penempatan droplet per model buah merupakan detail art implementation dan tidak mengubah identitas visual yang disetujui. Rarity Common tidak mengubah peluang roll, Mutation Value, atau rumus harga jual.

### 9.2 Identitas Mutation Flooded · D-123

| Field | Nilai |
|---|---|
| Rarity | Uncommon |
| Visual Identity | Water Coating: lapisan air bening/transparan menutupi seluruh permukaan buah |
| Visual Treatment | Warna dan tekstur asli buah tetap terlihat; pantulan basah lebih kuat daripada Wet |
| Visual Motion | Statis; tidak mengalir atau bergerak |
| Animation / Particles | Tidak ada animasi, tetesan jatuh, ripple, atau partikel tambahan |
| Gameplay Effect | None; tidak mengubah atribut gameplay |
| Mutation Value | +2,5 (D-101) |
| Chance | 1,0% per buah per tick selama Rainy dan Thunderstorm, hanya jika buah sudah memiliki Wet sebelum tick berjalan (D-094/D-128) |
| Source | Evolusi Wet → Flooded selama Rainy dan Thunderstorm; bukan Drizzle atau Misty (D-128) |
| Eligibility | Mengikuti aturan universal D-084; syarat evolusi Wet mengikuti D-094 |
| Evolution | Wet → Flooded; Flooded menggantikan Wet (D-088/D-090) |

Lapisan harus cukup transparan agar warna dan tekstur asli buah tetap terbaca. Hindari tampilan berlendir, busuk, atau seperti material gel. Rarity Uncommon tidak mengubah peluang roll, Mutation Value, atau rumus harga jual. Detail material, intensitas refleksi, dan optimasi per model buah merupakan pekerjaan art/technical implementation.

### 9.3 Identitas Mutation Hazy · D-124

| Field | Nilai |
|---|---|
| Rarity | Uncommon |
| Visual Identity | Thin Mist: kabut putih tipis transparan menyelimuti buah |
| Visual Treatment | Bentuk, warna, dan tekstur asli buah tetap terlihat jelas; intensitas lebih ringan daripada Foggy; bukan lapisan air atau droplets |
| Visual Motion | Statis |
| Animation / Particles | Tidak ada animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan |
| Gameplay Effect | None; tidak mengubah atribut gameplay |
| Mutation Value | +2,5 (D-101) |
| Chance | 3,0% per buah per tick selama Misty (D-094) |
| Source | Misty (D-092/D-094) |
| Eligibility | Mengikuti aturan universal D-084 |
| Evolution | Hazy → Foggy dengan peluang 1,0% per buah per tick; Foggy menggantikan Hazy (D-094/D-102) |

Rarity Uncommon tidak mengubah peluang roll, Mutation Value, atau rumus harga jual. Keputusan D-124 hanya menetapkan identitas Hazy dan tidak mengubah sumber, eligibility, cadence, peluang, atau aturan evolusi. Detail material, transparansi, intensitas visual per model buah, dan optimasi merupakan pekerjaan art/technical implementation.

### 9.4 Identitas Mutation Foggy · D-125

| Field | Nilai |
|---|---|
| Rarity | Rare |
| Visual Identity | Dense Mist: kabut putih/abu-abu tebal menyelimuti seluruh buah |
| Visual Treatment | Siluet/bentuk dasar buah tetap dapat dikenali; warna dan tekstur asli tampak samar; jauh lebih pekat daripada Thin Mist Hazy; bukan lapisan air atau droplets |
| Visual Motion | Statis |
| Animation / Particles | Tidak ada animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan |
| Gameplay Effect | None; tidak mengubah atribut gameplay |
| Mutation Value | +3,5 (D-102) |
| Chance | 1,0% per buah per tick untuk evolusi Hazy → Foggy selama Misty (D-094) |
| Source | Evolusi Hazy selama Misty (D-091/D-092/D-094) |
| Eligibility | Mengikuti aturan universal D-084 |
| Evolution | Hazy → Foggy; Foggy menggantikan Hazy (D-094/D-102) |

Rarity Rare tidak mengubah peluang roll, Mutation Value, atau rumus harga jual. Dense Mist harus jelas lebih pekat daripada Thin Mist Hazy, tetapi bentuk dasar buah tetap dikenali. Hindari droplets, water coating, atau pantulan basah. Detail material, transparansi, intensitas visual per model buah, dan optimasi merupakan pekerjaan art/technical implementation.

### 9.5 Identitas Mutation Shocked · D-126

| Field | Nilai |
|---|---|
| Rarity | Epic |
| Visual Identity | Yellow Electric Arcs: beberapa garis kilatan listrik kecil bercabang berwarna kuning menempel pada permukaan buah |
| Visual Treatment | Kilatan berukuran kecil dan tersebar; bentuk dasar buah tetap mudah dikenali; warna utama kuning terang, bagian pusat boleh mendekati putih |
| Visual Motion | Statis |
| Animation / Particles | Tidak ada animasi gerakan, kedipan, partikel, atau efek listrik tambahan |
| Gameplay Effect | None; tidak mengubah atribut gameplay |
| Mutation Value | +4,0 (D-101) |
| Chance | Guaranteed Grant 100% pada sambaran pertama jika buah belum memiliki Shocked (D-127) |
| Source | Sambaran petir Thunderstorm (D-093/D-094) |
| Eligibility | Mengikuti aturan universal D-084; pemberian langsung saat terkena sambaran mengikuti pengecualian grant langsung |
| Evolution | Shocked → Charged; 15% per buah per sambaran lanjutan jika Shocked sudah dimiliki sebelum sambaran; Charged permanen setelah berhasil (D-127) |

Rarity Epic tidak mengubah peluang pemberian, Mutation Value, atau rumus harga jual. Visual harus terbaca sebagai dampak listrik langsung, bukan energi yang tersimpan seperti Charged. Detail material, ketebalan garis, penempatan per model buah, intensitas warna, dan optimasi merupakan pekerjaan art/technical implementation.

### 9.6 Catatan interpretasi dan aturan yang telah direkonsiliasi

1. **Flooded mengikuti D-128:** evolusi Wet → Flooded berlangsung selama Rainy dan Thunderstorm dengan peluang 1,0% per buah per tick pada masing-masing cuaca. Drizzle tidak memenuhi intensitas hujan yang disyaratkan; Misty bukan cuaca hujan. D-128 memperluas batas cuaca evolusi dari D-094. Penghapusan jalur Flooded dari WaterLevel tinggi pada D-087 tetap berlaku.
2. Urutan evaluasi D-094 tetap berlaku: buah harus sudah memiliki Wet sebelum tick berjalan. Wet yang baru diperoleh pada tick berjalan tidak langsung eligible untuk evolusi Flooded pada tick yang sama. Jika berhasil, Flooded menggantikan Wet.
3. **Charged mengikuti D-127:** buah harus sudah memiliki Shocked sebelum sambaran petir yang sedang dievaluasi. Sambaran pertama yang memberikan Shocked tidak melakukan roll Charged. Pada setiap sambaran lanjutan yang mengenai buah ber-Shocked, dilakukan roll Charged 15% per buah per sambaran. Jika gagal, buah tetap Shocked dan dapat mencoba lagi pada sambaran berikutnya. Jika berhasil, Charged menggantikan Shocked dan menjadi permanen; sambaran berikutnya tidak mengubah atau me-roll ulang Charged. Aturan ini menggantikan timing roll lama pada D-094/D-101.
4. Pada evolusi per tick, buah harus sudah memiliki Mutation asal sebelum evaluasi tick berjalan. Buah yang baru memperoleh Mutation asal pada tick yang sama tidak langsung berevolusi pada tick tersebut, mengikuti pola urutan evaluasi D-094.
5. Mutation Value mengikuti angka Spring yang sudah tercatat pada D-101–D-103. Tabel ini tidak mengubah rumus harga jual.
6. Roster ini mengonsolidasikan keputusan yang disetujui; D-128 menjadi acuan sumber evolusi Flooded.

## 10. Roster Mutation Summer · Nilai Disetujui (2026-12-06)

> **Status: nilai ekonomi disetujui melalui D-110.** Peluang baseline di bawah merekam tabel audit Summer yang disepakati dalam sesi ini. Bagian ini tidak menetapkan efek gameplay visual atau aturan tambahan di luar sumber, cadence, dan peluang yang tercantum.

| Cuaca | Mutation | Mekanisme perolehan | Peluang baseline | Mutation Value | Syarat / operasi |
|---|---|---|---:|---:|---|
| Sunny | Tidak ada | - | - | - | - |
| Cloudy | Tidak ada | - | - | - | - |
| Windy | Tidak ada | - | - | - | - |
| Heatwave | Sunburnt | Continuous Roll | 2,945%/tick | +2,5 | Roll per buah selama Heatwave |
| Heatwave | Blazing | Continuous Roll | 0,5254%/tick | +4,0 | Roll per buah selama Heatwave |
| Summer Shower | Verdant | Continuous Roll | 2%/tick | +3,5 | Roll per buah selama Summer Shower |
| Summer Shower | Wet | Continuous Roll | 2,5%/tick | +1,5 | Mutation universal dari cuaca basah |
| Summer Shower | Flooded | Evolution | 1%/tick | +2,5 | Wet → Flooded; Flooded menggantikan Wet |
| Muggy | Lush | Continuous Roll | 1,5%/tick | +2,5 | Roll per buah selama Muggy |
| Tornado | Whirlwind | Event Trigger | 35% per buah per dampak | +4,0 | Satu roll saat buah eligible terkena dampak Tornado jika belum memiliki Whirlwind maupun Tempest |
| Tornado | Tempest | Evolution | 8% per buah per dampak Tornado | +6,0 | Whirlwind → Tempest; ASUMSI: Whirlwind sudah dimiliki sebelum dampak yang dievaluasi; Tempest menggantikan Whirlwind |

### 10.1 Catatan balancing dan interpretasi

1. Peluang per tick berlaku untuk setiap buah yang eligible selama cuaca sumber aktif. Peluang Tornado adalah peluang per buah per dampak, bukan per tick.
2. Peluang baseline Heatwave Sunburnt dan Blazing dipertahankan pada angka yang menghasilkan sekitar 45% dan 10% peluang kumulatif dalam 20 evaluasi independen.
3. Wet menggunakan peluang universal cuaca basah 2,5%/tick.
4. Flooded dicatat sebagai evolusi Wet → Flooded pada Summer Shower dengan baseline 1%/tick. Nilai Flooded menggantikan nilai Wet setelah evolusi berhasil, mengikuti prinsip evolusi D-101.
5. Mutation Value mengikuti D-110. Nilai bersifat aditif; jika satu buah memiliki lebih dari satu Mutation non-evolusi, seluruh nilainya dijumlahkan.
6. Peluang dan nilai pada tabel tidak otomatis menetapkan efek gameplay, visual identity, atau perubahan ekonomi harga jual dasar tanaman.
7. Roll Whirlwind dihitung sekali pada dampak Tornado yang mengenai buah eligible. **ASUMSI operasional yang perlu dikonfirmasi:** roll evolusi Tempest 8% hanya dilakukan pada dampak Tornado ketika buah sudah memiliki Whirlwind sebelum dampak tersebut; Whirlwind yang baru diperoleh pada dampak yang sama belum langsung berevolusi. Tempest menggantikan Whirlwind, bukan menambah Mutation kedua. **ASUMSI:** buah yang sudah memiliki Tempest tidak dapat memperoleh kembali Whirlwind. Peluang kumulatif lintas beberapa Tornado bergantung pada berapa kali buah yang sama terkena dampak.

## 11. Roster Mutation Autumn · Revisi D-112

 > **Status:** roster mengikuti D-112; peluang dan Mutation Value mengikuti D-113; bobot serta durasi episode mengikuti D-117; rarity, visual identity, efek gameplay, dan eligibility mengikuti D-118; scheduler Weighted Random independen Autumn mengikuti D-119.

| Cuaca | Mutation | Mekanisme perolehan | Peluang baseline | Mutation Value | Status / syarat |
|---|---|---|---:|---:|---|
| Sunny | Tidak ada | - | - | - | - |
| Cloudy | Tidak ada | - | - | - | - |
| Windy | Tidak ada | - | - | - | - |
| Rainy | Wet | Continuous Roll | 2,5%/tick | +1,5 | Wet universal; per buah eligible |
| Rainy | Flooded | Evolution | 2,5%/tick | +2,5 | Wet → Flooded; buah harus sudah memiliki Wet sebelum tick; Flooded menggantikan Wet |
| Leaffall | Fall | Continuous Roll | 0,5%/tick | +3,5 | Epic; tanpa efek gameplay; detail daun tembaga/amber; eligibility D-084 |
| Golden Hour | Shiny | Continuous Roll | 1,0%/tick | +4,0 | Uncommon; tanpa efek gameplay; kilau keemasan hangat; eligibility D-084 |
| Rainbow | Prismatic | Continuous Roll | 0,25%/tick | +6,0 | Legendary; tanpa efek gameplay; spektrum bergerak; Mutation, bukan Variant Rainbow; eligibility D-084 |

### 11.1 Penghapusan dan batas cakupan
- Drizzle, Misty, dan Frost bukan bagian roster Autumn berdasarkan D-112. Drizzle/Misty tetap dapat menjadi Shared Weather untuk musim lain.
- Chill tidak lagi menjadi Mutation Autumn. Jangan menghapus definisi atau kemungkinan sumber lintas musim sebelum audit Winter.
- Frost hari 25–27, Frost 10% per pemilihan cuaca, dan episode Frost 10 menit tidak berlaku pada Autumn.
- Klasifikasi toleransi dingin global tetap dipertahankan untuk Winter sesuai D-071.
- Bobot lama D-054 tidak berlaku. Bobot dan durasi episode Autumn ditetapkan melalui D-117; semua cuaca berdurasi 10 menit (20 tick). Scheduler Weighted Random independen, rentang pemetaan 1–100, dan izin pengulangan cuaca berturut-turut ditetapkan melalui D-119. Cuaca awal, event, dan transisi musim belum ditetapkan.
- Peluang baseline dan Mutation Value Autumn mengikuti D-113. Ilustrasi 20 roll independen: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%. Flooded 39,73% hanya jika buah sudah memiliki Wet sebelum semua 20 evaluasi dan tetap eligible. Angka ini tidak mencakup peluang episode cuaca terpilih.
- Fall, Shiny, dan Prismatic tidak memberikan efek gameplay tambahan. Rarity serta visual identity mengikuti D-118: Fall Epic dengan detail daun tembaga/amber; Shiny Uncommon dengan kilau keemasan hangat; Prismatic Legendary dengan spektrum warna bergerak.
- Ketiganya mengikuti eligibility universal D-084 tanpa syarat khusus. Roll alami dimulai saat buah spawn dan berhenti saat buah dipanen/dihapus; Greenhouse tetap kebal terhadap Mutation cuaca.
- Rarity tier tidak mengubah peluang roll, Mutation Value, atau rumus harga jual.
- Prismatic adalah Mutation, bukan Variant Rainbow, dan tidak menggunakan Variant Factor Rainbow.
- Urutan evaluasi Wet/Flooded mengikuti D-094: Wet yang baru diperoleh pada tick berjalan tidak langsung eligible untuk evolusi Flooded pada tick yang sama.


## 12. Roster Mutation Winter · Parameter D-114–D-116

> **Status: peluang, rarity, dan Mutation Value disetujui melalui D-115 dan D-116.** Semua Mutation pada tabel menggunakan Continuous Roll setiap tick selama cuaca sumber aktif.

| Cuaca | Mutation | Mekanisme perolehan | Peluang baseline | Mutation Value | Status / syarat |
|---|---|---|---:|---:|---|
| Snowfall | Snow | Continuous Roll | **2,5%/tick** | **+1,5** | Common; per buah eligible setiap tick |
| Alpenglow | Rosy | Continuous Roll | **0,75%/tick** | **+3,5** | Rare; per buah eligible setiap tick |
| Frost | Chill | Continuous Roll | **1,0%/tick** | **+2,5** | Uncommon; per buah eligible setiap tick |
| Freezing Rain | Icicle | Continuous Roll | **0,5%/tick** | **+4,5** | Epic; per buah eligible setiap tick |
| Blizzard | Glacial | Continuous Roll | **0,1%/tick** | **+6,0** | Legendary; Mutation mandiri, bukan evolusi Icicle |

### 12.1 Aturan dan batas parameter Winter
- Setiap roll dilakukan per buah eligible pada setiap tick selama cuaca sumber aktif. Fondasi durasi tick adalah 30 detik.
- Glacial memiliki baseline 0,1% per buah per tick selama Blizzard. Dengan 20 evaluasi independen, peluang kumulatifnya sekitar 1,98% untuk buah yang belum memiliki Glacial.
- Snow, Rosy, Chill, Icicle, dan Glacial adalah Mutation terpisah. D-114 tidak menetapkan jalur evolusi di antara kelimanya.
- Peluang baseline dan rarity tier Winter ditetapkan melalui D-115: Snow 2,5%/tick (Common), Rosy 0,75%/tick (Rare), Chill 1,0%/tick (Uncommon), Icicle 0,5%/tick (Epic), dan Glacial 0,1%/tick (Legendary).
- Mutation Value Winter ditetapkan melalui D-116: Snow +1,5; Chill +2,5; Rosy +3,5; Icicle +4,5; Glacial +6,0. Nilai bersifat aditif sesuai D-101.
- Visual identity dan efek gameplay seluruh Mutation Winter masih belum ditetapkan.
- Jika satu buah memiliki kelima Mutation Winter sekaligus, total Mutation Value Winter adalah +18,0 sebelum Variant Factor. Dampak akumulasi lintas musim terhadap inflasi Life Coin masih perlu diaudit.
- Roster cuaca Winter yang lebih luas, bobot pemilihan cuaca, dan durasi episode tetap mengikuti dokumen musim yang perlu diaudit; D-114 tidak menetapkan ulang parameter tersebut.
- Aturan universal tetap berlaku: buah harus eligible, Greenhouse kebal terhadap Mutation yang bersumber dari cuaca, dan buah yang sudah memiliki jenis Mutation yang sama tidak menerima duplikat.

## 13. Status pekerjaan database

| Bagian | Status |
|---|---|
| Cakupan database empat musim | DRAFT: struktur lintas musim |
| Aturan universal | Dikonsolidasikan dari keputusan dan GDD |
| Jenis mekanisme perolehan | Didefinisikan untuk pencatatan; belum menjadi keputusan implementasi baru |
| Roster lengkap per musim | Spring dan Summer memiliki tabel roster; Autumn mengikuti D-112/D-113; Winter memiliki cadence dan peluang Glacial yang dicatat melalui D-114, sementara peluang lainnya dan nilai ekonomi masih terbuka |
| Peluang Summer | Baseline roster dicatat; audit integrasi lanjutan masih diperlukan |
| Peluang Autumn dan Winter | Autumn: baseline seluruh Mutation roster dicatat melalui D-113; Winter: cadence seluruh roster dan Glacial 0,1%/tick dicatat melalui D-114 |
| Mutation Value Summer | Disetujui melalui D-110 |
| Mutation Value Autumn dan Winter | Autumn ditetapkan melalui D-113; Winter ditetapkan melalui D-116 |
| Efek gameplay seluruh Mutation | Belum diaudit |
| Rekonsiliasi PRD dan Shared Weather Spec | Pekerjaan lanjutan |

**Batas pekerjaan dokumen ini:** bagian Summer mencatat baseline roster dan Mutation Value yang disetujui melalui D-110. Dokumen ini belum menetapkan efek gameplay, visual identity, atau aturan pengecualian baru. Peluang dan Mutation Value Autumn telah ditetapkan melalui D-113; rarity, visual identity, efek gameplay, dan eligibility Fall/Shiny/Prismatic ditetapkan melalui D-118. Winter: cadence Continuous Roll dan peluang Glacial 0,1%/tick ditetapkan melalui D-114; peluang baseline dan rarity ditetapkan melalui D-115; Mutation Value ditetapkan melalui D-116. Visual, efek, serta bobot/durasi cuaca masih memerlukan audit.


### 11.2 Distribusi cuaca dan peluang ilustratif (D-117)
| Cuaca | Bobot | Persentase | Durasi |
|---|---:|---:|---:|
| Sunny | 30 | 30% | 10 menit / 20 tick |
| Cloudy | 20 | 20% | 10 menit / 20 tick |
| Windy | 15 | 15% | 10 menit / 20 tick |
| Rainy | 15 | 15% | 10 menit / 20 tick |
| Leaffall | 10 | 10% | 10 menit / 20 tick |
| Golden Hour | 7 | 7% | 10 menit / 20 tick |
| Rainbow | 3 | 3% | 10 menit / 20 tick |
| **Total** | **100** | **100%** | — |

- Satu tick adalah 30 detik. Bobot dan durasi mengikuti D-117. Scheduler Autumn menggunakan Weighted Random independen setiap episode sesuai D-119; cuaca yang sama boleh muncul berturut-turut. Aturan ini tidak otomatis berlaku untuk musim lain.
- Peluang kumulatif ilustratif setelah 20 roll independen memakai rumus 1 - (1-p)^20: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%.
- Flooded 39,73% hanya ilustrasi bersyarat ketika buah sudah memiliki Wet sebelum seluruh evaluasi dan tetap eligible selama semua 20 tick. Jika syarat tidak terpenuhi, peluangnya berbeda. Jangan mengalikan peluang roll tersebut dengan bobot cuaca atau menyebutnya peluang universal.
- D-117 tidak mengubah peluang baseline, Mutation Value, atau mekanisme evolusi yang ditetapkan D-113.