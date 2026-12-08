# PRD: Musim Autumn (Garden Life - First Release)

**Status dokumen:** DRAFT · Parameter Autumn mengikuti D-112 sampai D-121  
**Terakhir diperbarui:** 2026-12-08

## 1. Tujuan
Autumn berlangsung 30 hari in-game. Identitas musim berfokus pada Cozy Harvest, pembersihan daun, pengolahan bahan organik, serta suasana hangat dan berwarna melalui Golden Hour dan Rainbow.

## 2. Kalender
- Durasi Autumn: **30 hari in-game**.
- Soft Transition hari 28–30: preview visual musim berikutnya 20%, tanpa efek gameplay musim depan (aturan kalender yang sudah ada).
- Tidak ada event Frost pada Autumn. Frost hari 25–27, peluang 10% per pemilihan cuaca, dan durasi 10 menit dihapus dari desain Autumn melalui D-112.
- Klasifikasi toleransi dingin tetap tersedia untuk sistem Winter sesuai D-071; klasifikasi tersebut tidak menjadi trigger cuaca Autumn.
- Status Frosted tidak digunakan sebagai status Autumn. Frosted telah digabungkan ke jalur Frozen sesuai D-104.

## 3. Roster cuaca Autumn
| Cuaca | Mutation | Peluang baseline Mutation | Bobot | Persentase | Durasi episode |
|---|---|---:|---:|---:|---|
| Sunny | Tidak ada | - | 30 | 30% | 10 menit (20 tick) |
| Cloudy | Tidak ada | - | 20 | 20% | 10 menit (20 tick) |
| Windy | Tidak ada | - | 15 | 15% | 10 menit (20 tick) |
| Rainy | Wet; Flooded bersyarat | 2,5%/tick masing-masing | 15 | 15% | 10 menit (20 tick) |
| Leaffall | Fall | 0,5%/tick | 10 | 10% | 10 menit (20 tick) |
| Golden Hour | Shiny | 1,0%/tick | 7 | 7% | 10 menit (20 tick) |
| Rainbow | Prismatic | 0,25%/tick | 3 | 3% | 10 menit (20 tick) |
| **Total** | — | — | **100** | **100%** | — |

Aturan roster:
- Roster Autumn tidak mencakup Drizzle, Misty, atau Frost.
- Drizzle dan Misty tetap dapat digunakan sebagai definisi Shared Weather untuk musim lain. Keberadaannya di Shared Weather Spec tidak berarti keduanya muncul pada Autumn.
- Bobot lama D-054 (35/20/15/10/8/7/5) tidak berlaku karena roster berubah. Bobot baru dan durasi seragam 10 menit disetujui melalui D-117.
- Scheduler Autumn menggunakan Weighted Random independen setiap episode sesuai D-119. Setiap kali episode selesai, ambil satu bilangan bulat acak seragam 1–100 dan petakan ke bobot D-117: 1–30 Sunny; 31–50 Cloudy; 51–65 Windy; 66–80 Rainy; 81–90 Leaffall; 91–97 Golden Hour; 98–100 Rainbow.
- Tidak ada filter atau reroll berdasarkan cuaca sebelumnya. Cuaca yang sama boleh muncul berturut-turut. Bobot merupakan peluang pada setiap pemilihan episode, bukan kuota atau urutan yang harus dipenuhi.
- Saat Autumn dimulai, episode pertama selalu **Sunny** selama 10 menit (20 tick) sesuai D-120. Setelah episode pembuka selesai, pemilihan kembali ke Weighted Random independen D-119; Sunny dapat terpilih lagi.
- D-119 dan D-120 mengatur scheduler Autumn dan cuaca pembukanya. Berdasarkan D-121, Autumn tidak memiliki event cuaca khusus di luar tujuh cuaca reguler pada First Release. Leaffall dan Leaf Accumulation tetap menjadi bagian identitas musim. Pemilihan cuaca pada transisi musim/Soft Transition masih belum ditetapkan. Scheduler musim lain tidak otomatis mengikuti aturan Autumn.
- 1 tick = 30 detik, mengikuti sistem waktu yang sudah berlaku.
- Setiap episode cuaca berdurasi 10 menit = 20 tick (1 tick = 30 detik). Peluang Mutation tetap di-roll per buah eligible per tick saat cuaca sumber aktif; bobot cuaca bukan multiplier peluang Mutation.

## 4. Mutation Autumn
| Mutation | Sumber | Peluang baseline | Rarity | Mutation Value | Status |
|---|---|---:|---|---:|---|
| Wet | Rainy | **2,5%/tick** | Mengikuti audit global | **+1,5** | Continuous Roll; per buah eligible |
| Flooded | Rainy, evolusi Wet → Flooded | **2,5%/tick** | Mengikuti audit global | **+2,5** | Evolution; Wet harus sudah dimiliki sebelum tick; menggantikan Wet |
| Fall | Leaffall | **0,5%/tick** | **Epic** | **+3,5** | Continuous Roll; tanpa efek gameplay; detail daun tembaga/amber; eligibility D-084 |
| Shiny | Golden Hour | **1,0%/tick** | **Uncommon** | **+4,0** | Continuous Roll; tanpa efek gameplay; kilau keemasan hangat; eligibility D-084 |
| Prismatic | Rainbow | **0,25%/tick** | **Legendary** | **+6,0** | Continuous Roll; tanpa efek gameplay; spektrum bergerak; Mutation, bukan Variant Rainbow; eligibility D-084 |

Catatan:
- Mutation Value Wet +1,5 dan Flooded +2,5 mengikuti nilai universal; peluang Autumn 2,5%/tick untuk keduanya ditetapkan secara eksplisit melalui D-113.
- Flooded adalah Evolution Wet → Flooded. Roll 2,5% hanya dilakukan jika buah sudah memiliki Wet sebelum tick berjalan; Wet yang baru diperoleh pada tick yang sama tidak langsung dapat berevolusi, mengikuti urutan D-094.
- Fall +3,5, Shiny +4,0, dan Prismatic +6,0 ditetapkan melalui D-113. Nilai bersifat aditif sesuai D-101.
- Fall, Shiny, dan Prismatic tidak memberikan efek gameplay tambahan. Rarity dan identitas visualnya mengikuti D-118. Rarity tidak mengubah peluang roll atau Mutation Value.
- Ketiga Mutation mengikuti eligibility universal D-084 tanpa syarat khusus jenis tanaman, ukuran buah, atau Mutation lain. Roll alami dimulai saat buah spawn dan berhenti saat dipanen/dihapus; Greenhouse tetap kebal terhadap Mutation cuaca.
- Ilustrasi jika satu buah eligible mengalami 20 roll independen pada cuaca sumber yang sama: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%. Flooded 39,73% hanya jika buah sudah memiliki Wet sebelum semua evaluasi dan tetap eligible. Ini bukan peluang universal dan tidak dikalikan dengan bobot cuaca.
- **Prismatic Mutation berbeda dari Variant Rainbow.** Prismatic dicatat sebagai Mutation dan tidak boleh memakai Variant Factor Rainbow. Visualnya memakai spektrum warna bergerak, tetapi tidak boleh menggunakan penyajian yang membuatnya disalahartikan sebagai Variant Rainbow. Audit ekonomi gabungan tetap diperlukan.
- Chill tidak termasuk roster Autumn. Tidak ada roll Chill pada Autumn.

## 5. Leaf Accumulation
- Leaffall menaruh 1–3 tumpukan daun per plot per episode. Setiap tumpukan berisi 10–20 Fallen Leaves (D-061); distribusi pemilihan jumlah belum final.
- Fallen Leaves hanya bertambah pada plot aktif. Plot kosong tidak menghasilkan tumpukan catch-up.
- Kapasitas inventory Fallen Leaves: 500.
- Garden Rake: menyapu daun ke satu titik, dapat dipakai berulang, dan tidak masuk inventory.
- Tangan: mengambil daun satu per satu dari titik tumpukan.
- Leaf Basket: sekali pakai, mengambil semua daun dalam radius lingkaran langsung ke inventory.
- Daun yang tidak dibersihkan selama 2 hari in-game memberi status Blocked pada tanaman di bawahnya dan mengurangi pertumbuhan 50%.
- Satu bahan organik hanya dapat dialokasikan ke Heater atau Leafy Compost Bin, tidak keduanya. UI wajib meminta konfirmasi tujuan bahan (D-061).
- Penghapusan Frost tidak mengubah sistem Leaf Accumulation, Garden Rake, atau Leaf Basket.

## 6. Leafy Compost Bin
- Fasilitas ditempatkan di plot seperti Greenhouse.
- 100 poin bahan = 1 pupuk. Sisa poin tersimpan di Bin.
- 1 daun = 5 poin; 20 daun = 1 pupuk.
- **Tanaman mati bukan sumber bahan Compost Bin.** Jalur kematian tanaman, nilai poin tanaman mati, proses pencabutan tanaman mati, dan Revive Robux sebelum dicabut tidak lagi berlaku berdasarkan D-104/D-108.
- Tier Ceiling: daun atau Common maksimal Basic; Uncommon/Rare maksimal Medium; Epic, Legendary, atau Mystic maksimal Super. Bahan tertinggi di batch menentukan batas (aturan yang sudah tercatat, perlu rekonsiliasi bila sumber bahan selain daun diaktifkan).
- Waktu proses: 30 menit real-time per batch, persistent saat offline.
- Antrean: maksimal 3 batch berurutan.
- UI menampilkan progres 0/100 dan tier hasil sebelum proses.
- Leaf Mold / pupuk hasil Bin mengikuti aturan pupuk D-049. Interaksi dengan status Rest dan Wilted harus mengikuti keputusan status terbaru; jangan memakai istilah status lama Layu atau Dead.

## 7. Aturan umum Mutation
- Roll hanya untuk buah eligible sesuai D-084 dan aturan evaluasi Mutation yang berlaku.
- Greenhouse tidak menerima Mutation yang bersumber dari cuaca.
- Maksimal 15 Mutation unik per buah; evolusi menggantikan Mutation asal.
- Mutation dan Variant merupakan atribut berbeda. Satu buah maksimal satu Variant; Variant tidak dihitung ke batas 15 Mutation.
- Mutation Value Autumn telah lengkap melalui D-113 dan Prismatic telah dibedakan dari Variant Rainbow melalui D-118. Audit ekonomi gabungan lintas musim tetap diperlukan sebelum ekonomi jual dianggap final.

## 8. Ekonomi
- Tier benih mengikuti D-052: Common 100 sampai Mystic 250.000.
- Toko Autumn terbatas Common, Uncommon, dan Rare masih **ASUMSI**, bukan keputusan final.
- Season Pill = 80% harga jual buah dewasa sesuai aturan yang sudah tercatat.
- Harga Garden Rake, Leaf Basket, dan Leafy Compost Bin belum ditetapkan.
- Tidak ada sumber Life Coin baru yang ditetapkan oleh revisi roster ini.

## 9. Kriteria penerimaan desain (untuk audit dokumen, bukan READY implementasi)
1. Autumn berlangsung 30 hari in-game.
2. Roster Autumn hanya Sunny, Cloudy, Windy, Rainy, Leaffall, Golden Hour, dan Rainbow.
3. Drizzle, Misty, Frost, dan Chill tidak muncul sebagai cuaca/Mutation Autumn.
4. Bobot dan durasi episode mengikuti D-117: bobot total 100 dan semua cuaca berlangsung 10 menit (20 tick).
5. Fall menggunakan baseline 0,5% per buah eligible per tick dan Mutation Value +3,5.
6. Peluang baseline Autumn mengikuti D-113: Wet 2,5%/tick; Flooded 2,5%/tick sebagai evolusi bersyarat; Fall 0,5%/tick; Shiny 1,0%/tick; Prismatic 0,25%/tick.
7. Prismatic Mutation tidak diperlakukan sebagai Variant Rainbow.
8. Rarity Fall Epic, Shiny Uncommon, dan Prismatic Legendary mengikuti D-118; rarity tidak mengubah peluang roll atau Mutation Value.
9. Ketiganya tidak memiliki efek gameplay tambahan dan memakai eligibility universal D-084.
10. Sistem Leaf Accumulation tetap konsisten dengan aturan yang dipertahankan.
11. Tidak ada mekanik tanaman mati, poin kompos tanaman mati, atau Revive Robux yang tersisa sebagai aturan aktif.
12. Tidak ada spec yang dinaikkan menjadi READY.
13. Scheduler Autumn mengikuti Weighted Random independen D-119; cuaca yang sama boleh muncul berturut-turut.
14. Autumn tidak memiliki event cuaca khusus pada First Release sesuai D-121; pemilihan cuaca pada transisi musim/Soft Transition tetap belum diputuskan.
