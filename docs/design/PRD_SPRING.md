# PRD: Musim Spring (Kandidat First Release Garden Life)
> **Status:** DRAFT — belum disetujui sebagai scope First Release atau instruksi implementasi. Efek penalti status tanaman yang belum diputuskan harus menunggu keputusan pemilik (D-104/D-108).


## 1. Tujuan
Spring memperkenalkan cuaca, WaterLevel, Mutation cuaca, dan perlindungan petir dengan identitas visual **Fresh Nature** serta pola cuaca **Balanced**.

## 2. Kalender
- Durasi: 30 hari in-game.
- Soft Transition: hari 28-30, preview visual Summer sebesar 20%; efek gameplay Summer baru aktif pada hari pertama Summer.
- Satu server menggunakan satu cuaca bersama untuk semua plot.
- Saat plot kosong, kalender dan visual cuaca tetap berjalan; WaterLevel, pertumbuhan, dan Mutation tanaman pada plot tersebut freeze.
- 1 tick = 30 detik. Sunny berlangsung 40 tick (20 menit); cuaca non-Sunny berlangsung 20 tick (10 menit).

## 3. Roster dan distribusi cuaca
| Cuaca | Bobot | Durasi | Efek utama |
|---|---:|---|---|
| Sunny | 34 | 20 menit | Netral, tanpa Mutation |
| Cloudy | 16 | 10 menit | +0,25 WaterLevel sekali; tanaman Sun-loving 0,85× |
| Drizzle | 14 | 10 menit | +0,05 WaterLevel/tick; pertumbuhan 0,85×; Wet |
| Windy | 12 | 10 menit | -0,005 WaterLevel tiap 2 tick; pertumbuhan 1,5× |
| Rainy | 10 | 10 menit | +0,075 WaterLevel/tick; pertumbuhan 0,80×; Wet dan evolusi Flooded |
| Misty | 8 | 10 menit | +0,25 WaterLevel sekali; pertumbuhan 0,85×; Wet, Hazy/Foggy |
| Thunderstorm | 6 | 10 menit | Wet, petir, Shocked/Charged; dampak status tanaman non-terminal menunggu audit D-104/D-108 |

- Bobot adalah tabel balancing D-048 dan berjumlah 100.
- Cuaca yang baru selesai tidak boleh langsung berulang.
- Thunderstorm hanya dapat mengikuti Cloudy atau Rainy, maksimal 2 episode per hari in-game.
- Misty hanya dapat mengikuti Cloudy, Drizzle, atau Rainy.
- Windy tidak dapat mengikuti Windy.
- Setelah Thunderstorm, cuaca berikutnya Sunny atau Cloudy dengan peluang 50/50.

## 4. Shared Weather & Mutation
- Cloudy, Drizzle, Rainy, Windy, dan Misty mengikuti angka final pada dokumen Shared Weather Specification (D-061).
- Wet dapat diperoleh dari semua cuaca basah, dan hanya dari cuaca (D-086). Sumber basah Spring: Drizzle, Rainy, Misty, dan Thunderstorm. Aktivitas pemain, alat penyiraman, dan WaterLevel tinggi tidak menghasilkan Wet. Peluang baseline Wet disetujui 2,5% per tick pada buah eligible (D-094).
- Cuaca Misty dapat menghasilkan Mutation Hazy dengan peluang baseline 3,0% per tick (D-094), yang menggambarkan buah diselimuti haze/kabut tipis (D-092). Hazy dapat berevolusi menjadi Foggy dengan peluang baseline 1,0% per tick (D-094); Foggy menggambarkan buah yang tertutup kabut tebal (D-091). Evolusi menggantikan Hazy, bukan menumpuk dengannya. Mutation Value: Hazy +2,5; Foggy +3,5 (D-101/D-102).
- Rainy dan Thunderstorm: evaluasi roll Wet dan evolusi Flooded pada tick yang sama dipisahkan. Roll Flooded hanya dilakukan pada buah yang sudah memiliki Wet sebelum tick berjalan; Wet yang baru didapat tidak berevolusi pada tick yang sama. Peluang evolusi Flooded adalah 1,0% per buah per tick pada Rainy dan Thunderstorm (D-128; urutan evaluasi D-094). Flooded menggantikan Wet; Wet tidak lagi tercatat setelah evolusi berhasil (D-088). Mutation Value: Wet +1,5; Flooded +2,5 (D-101/D-102).
- Flooded tidak berevolusi selama Drizzle karena hanya gerimis ringan, dan tidak berevolusi selama Misty karena Misty bukan cuaca hujan. Jalur Flooded dari WaterLevel tinggi tetap dihapus (D-087/D-128).
- WaterLevel disimpan dengan presisi 0,001, rentang 0,000-5,000.
- Mutation cuaca hanya roll pada plot yang ditempati. Greenhouse tidak menerima Mutation cuaca.
- Maksimal 15 Mutation unik per buah.
- **Wet (D-122):** rarity Common, tanpa efek gameplay, visual droplets statis berupa tetesan air bening kecil pada permukaan buah. Tidak ada animasi gerakan/mengalir atau partikel tambahan; pantulan cahaya lembut hanya detail visual statis. Sumber, peluang, dan Mutation Value tetap mengikuti D-086, D-094, dan D-101.\n- **Flooded (D-123):** rarity Uncommon, tanpa efek gameplay, visual Water Coating berupa lapisan air bening transparan yang menutupi seluruh permukaan buah. Warna dan tekstur asli buah tetap terlihat; pantulan basah lebih kuat daripada Wet. Lapisan statis tanpa animasi, gerakan mengalir, tetesan jatuh, ripple, atau partikel tambahan. Sumber, peluang, eligibility, evolusi, dan Mutation Value tetap mengikuti D-084, D-087, D-088, D-094, dan D-101.
- **Hazy (D-124):** rarity Uncommon, tanpa efek gameplay, visual Thin Mist berupa kabut putih tipis transparan yang menyelimuti buah. Bentuk, warna, dan tekstur asli buah tetap terlihat jelas; intensitas visual lebih ringan daripada Foggy. Visual statis tanpa animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan. Sumber Misty, peluang 3,0% per buah per tick, eligibility, evolusi Hazy → Foggy dengan peluang 1,0% per buah per tick, dan Mutation Value +2,5 tetap mengikuti D-084, D-092, D-094, dan D-101/D-102.
- **Foggy (D-125):** rarity Rare, tanpa efek gameplay, visual Dense Mist berupa kabut putih/abu-abu tebal yang menyelimuti seluruh buah. Siluet buah tetap dapat dikenali, sedangkan warna dan tekstur asli tampak samar; kabut jauh lebih pekat daripada Thin Mist Hazy dan tidak menyerupai lapisan air Wet/Flooded. Visual statis tanpa animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan. Sumber evolusi, peluang 1,0% per buah per tick, eligibility, penggantian Hazy saat evolusi berhasil, dan Mutation Value +3,5 tetap mengikuti D-084, D-091, D-094, dan D-102.
- **Shocked (D-126):** rarity Epic, tanpa efek gameplay, visual Yellow Electric Arcs berupa beberapa garis kilatan listrik kecil bercabang berwarna kuning pada permukaan buah. Bentuk buah tetap mudah dikenali. Kilatan statis tanpa animasi, kedipan, atau partikel. Sumber dan pemberian Shocked 100% pada sambaran pertama selama buah belum memiliki Shocked mengikuti D-127; eligibility mengikuti D-084 dan Mutation Value +4,0 mengikuti D-101. Aturan evolusi Shocked → Charged mengikuti D-127: roll 15% hanya pada sambaran lanjutan terhadap buah yang sudah memiliki Shocked; Charged permanen setelah berhasil.

## 5. Thunderstorm dan perlindungan petir
- Setiap plot melakukan roll sambaran 1% per tick; maksimal 5 sambaran per plot per episode.
- Titik sambaran acak dalam plot, radius dampak 8 studs.
- Buah pada tanaman terdampak yang belum memiliki Shocked mendapat Shocked 100%. Sambaran pertama yang memberikan Shocked tidak melakukan roll Charged. Jika buah yang sudah memiliki Shocked sebelum sambaran berikutnya kembali terkena petir, buah melakukan roll Charged 15% per buah per sambaran. Jika berhasil, Charged menggantikan Shocked; jika gagal, buah tetap Shocked dan dapat mencoba lagi pada sambaran berikutnya. Buah yang sudah Charged mempertahankan Charged secara permanen dan tidak melakukan roll ulang (D-127). Shocked menggambarkan dampak listrik langsung, sedangkan Charged menggambarkan energi listrik tersimpan (D-093). Mutation Value: Shocked +4,0 (D-101) dan Charged +6,0 (D-103).
- Tanaman tidak dapat mati akibat sambaran petir (D-104/D-108). Peluang hasil status non-terminal dan penalti tiap status belum ditetapkan ulang; distribusi 60%/25%/15% lama tidak aktif.
- WaterLevel bertambah +0,075/tick dan pertumbuhan tanaman menggunakan multiplier 0,80× selama Thunderstorm.
- **Storm Catcher** (nama final Lightning Rod) radius 24 studs, peluang redirect 50%, maksimal 3 redirect berhasil per item.
- **Storm Shield** (nama final Thunderstorm Relief) radius 20 studs, maksimal 3 item aktif, durabilitas 3 sambaran per item. Efek pengurangan peluang Scorched dan kematian sebesar 5 poin persentase tidak aktif; efek perlindungan terhadap penalti status non-terminal perlu ditetapkan ulang.
- Scorched masih menunggu audit sebagai status non-terminal (D-104). Efek/penalti, pemicu, pemulihan, dan Scorch Balm belum ditetapkan ulang; tidak ada alur cabut karena tanaman mati, kompos tanaman mati, atau revive Robux.

## 6. Ekonomi dan item
- Harga benih mengikuti D-052: Common 100, Uncommon 500, Rare 2.500, Epic 10.000, Legendary 50.000, Mystic 250.000 Life Coin.
- Toko Spring First Release terbatas Common, Uncommon, dan Rare.
- Mutation Value Spring sesuai D-101, D-102, dan D-103: Wet +1,5; Flooded +2,5; Hazy +2,5; Foggy +3,5; Shocked +4,0; Charged +6,0. Rumus harga buah: `Base Price × Variant Factor × Total Mutation Value`. Jika tidak ada Variant atau Mutation, faktor terkait bernilai 1,0. Variant Factor tetap mengikuti D-022: Silver 1,5×, Gold 3,0×, Rainbow 4,0×, Seasonal/Cristal 5,0×.
- Harga Storm Catcher, Storm Shield, dan Scorch Balm belum final.
- Season Pill mengikuti aturan lintas musim: 80% harga jual buah dewasa.

## 7. Kriteria penerimaan
1. Spring berlangsung 30 hari in-game dan transisi hari 28-30 hanya mengubah visual.
2. Cuaca mengikuti bobot, durasi, dan batas transisi pada tabel.
3. Shared Weather mengikuti klasifikasi sumber Wet D-086; peluang Wet final menunggu balancing Mutation.
4. Thunderstorm mematuhi roll sambaran, radius, batas, Mutation Wet/Shocked/Charged, evolusi Shocked → Charged, dan hasil kondisi tanaman.
5. Storm Catcher, Storm Shield, dan Scorch Balm mengikuti aturan perlindungan yang ditetapkan.
6. Plot kosong tidak menerima efek tanaman atau roll Mutation catch-up.
7. Tidak ada spec yang dinaikkan menjadi READY.

## Status dan batas implementasi
- Tidak ada tanaman mati atau dihapus akibat status, cuaca, musim, atau kondisi lingkungan (D-104/D-108).
- Status Overheat dan Overwater memakai aturan aktif D-106/D-107. Status lain yang belum memiliki penalti non-terminal terdefinisi tidak boleh diimplementasikan dengan menebak angka atau memakai aturan lama.
- Status PRD ini tetap DRAFT sampai pemilik menyetujui scope dan semua kriteria/parameter yang diperlukan.