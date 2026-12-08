# 02 · Game Design Document (GDD)

**Pemilik:** ChatGPT Website (Perancang) · **Penyetuju:** Pemilik proyek
**Versi:** 3.78 · **Terakhir diubah:** 2026-12-08

> Dokumen ini mencatat arah desain yang telah dikonfirmasi. Detail yang belum diputuskan ditandai **BELUM DIPUTUSKAN** atau **ASUMSI** dan tidak boleh dianggap sebagai aturan implementasi.

### Arah sistem kondisi tanaman (D-104, D-108)
- Tanaman tidak dapat mati akibat status, cuaca, musim, atau kondisi lingkungan. Status Dead dan seluruh jalur kematian tanaman dihapus.
- Status Normal dan Rest dipertahankan.
- Klasifikasi Sun, Hot, Cool, Air, dan Water tetap digunakan, tetapi hanya memberi efek positif/negatif pada tanaman.
- Status kondisi Flooded dihapus. Mutation Flooded pada buah tetap berlaku.
- Frosted digabungkan ke jalur Frozen dan dihapus sebagai status terpisah; nama status dingin final belum diputuskan.
- Status Layu telah berganti nama menjadi **Wilted** (D-105); efek dan pemicu Wilted masih menunggu pembahasan. Frozen dan Uprooted masih memerlukan nama baru.
- **Overheat** telah ditetapkan melalui D-106: pertumbuhan 0,50×, produksi buah 0,50×, ukuran buah baru 0,75×; pemicu Heat-sensitive 5 menit dan Extremely Heat-sensitive 3 menit paparan Heatwave berturut-turut; timer direset saat paparan terputus atau Heatwave berakhir; recovery 30 menit dalam cuaca sejuk/hujan atau instan dengan Cooling Balm. Stacking menggunakan penalti terberat, bukan perkalian.
- **Overwater** (nama pengganti Overwatered) telah ditetapkan melalui D-107: pertumbuhan 0,75×, produksi buah 0,75×, ukuran buah baru 1,00×; pulih saat WaterLevel kembali ke rentang toleransi tanaman. Tidak ada timer kematian.
- Status dingin gabungan, Blocked, Scorched, dan Windblown masih memerlukan audit efek. Rincian efek, pemicu, durasi, pemulihan, dan UI status tersebut masih BELUM DIPUTUSKAN.

### Aturan status Overheat dan Overwater (D-106, D-107)
| Parameter | Overheat | Overwater |
|---|---:|---:|
| Modifier pertumbuhan | 0,50× | 0,75× |
| Modifier produksi buah | 0,50× | 0,75× |
| Modifier ukuran buah baru | 0,75× | 1,00× |
| Pemicu | Heatwave berturut-turut sesuai klasifikasi | WaterLevel melewati rentang toleransi tanaman |
| Pemulihan alami | 30 menit dalam cuaca sejuk atau hujan | WaterLevel kembali ke rentang toleransi tanaman |
| Pemulihan item | Cooling Balm, instan | Belum ditetapkan |
| Kematian tanaman | Tidak ada | Tidak ada |

- Overheat: Heat-sensitive membutuhkan 5 menit paparan Heatwave berturut-turut; Extremely Heat-sensitive membutuhkan 3 menit. Timer direset ke 0 ketika Heatwave berakhir atau tanaman keluar dari kondisi paparan yang memenuhi syarat. Paparan terputus tidak dijumlahkan.
- Modifier Heatwave dan Overheat pada atribut yang sama tidak dikalikan. Gunakan penalti terberat (modifier terendah).
- Overwater: gunakan rentang toleransi air per tanaman yang sudah ditetapkan pada sistem tanaman; D-107 tidak membuat ambang universal baru.
- Ukuran buah baru pada Overwater tidak menerima penalti atau bonus dari status ini (1,00×).
- Angka lama terkait peluang kematian, timer kematian, status Dead, dan pemulihan dengan syarat sebelum timer kematian berakhir tidak lagi aktif berdasarkan D-104/D-106/D-107.

## 1. Visi

- **Nama game / map:** Garden Life.
- **Identitas visi jangka panjang (D-023):** Cozy Garden Life Simulator.
- **Pitch:** Garden Life adalah game Roblox santai tentang membangun, merawat, dan mendekorasi kebun pribadi yang terus berkembang bersama teman. Pemain mengekspresikan gaya kebunnya, mengoleksi tanaman unik, merawat kebun, dan mengunjungi kebun pemain lain. Farming serta manajemen dan ekonomi ringan menjadi aktivitas pendukung, bukan satu-satunya tujuan.
- **Genre / pengalaman:** Cozy garden building, decorating, light farming, dan social co-op.
- **Pengalaman utama:** Kreativitas, relaksasi, rasa memiliki terhadap kebun sebagai ruang personal, koleksi, interaksi sosial, dan kepuasan melihat kebun berkembang sesuai gaya pemain.
- **Prioritas desain:** Dekorasi dan ekspresi personal > pengalaman sosial/co-op > koleksi dan perawatan kebun > farming santai > manajemen dan ekonomi ringan.
- **Arah scope:** Visi mencakup pengembangan jangka panjang, tetapi fitur dibagi ke First Release, Post-Release, dan Long-Term Vision. Persetujuan visi tidak otomatis menyetujui seluruh fitur sebagai scope rilis.
- **Game referensi yang disetujui untuk dipelajari:** Stardew Valley, Horizons (map Roblox; identitas/judul lengkap masih perlu dikonfirmasi), dan Grow a Garden. Referensi digunakan untuk mempelajari aspek pengalaman yang relevan, bukan untuk menyalin keseluruhan game.
- **Player Journey (D-024):** empat tahap pengalaman, yaitu First Visit, Early Garden, Growing Garden, dan Established Garden. Tahap ini bukan level atau gerbang waktu. Rincian pengalaman DRAFT berada di [PLAYER_JOURNEY.md](design/PLAYER_JOURNEY.md).

## 2. Target pemain

- **Target pengalaman utama:** **Creative Cozy Player**. Pemain yang ingin menciptakan dan mengembangkan kebun impiannya dalam suasana santai. Mereka menikmati kebebasan berkreasi, mengoleksi tanaman, dan merawat kebun tanpa tekanan. Bermain bersama teman adalah pengalaman tambahan yang menyenangkan, bukan kewajiban.
- **Perangkat:** Roblox; UI wajib nyaman untuk PC dan perangkat sentuh.
- **Mode:** Solo maupun multiplayer/co-op dalam plot yang sama.
- **Panjang sesi:** **Bebas/fleksibel**, mengikuti pendekatan sesi bebas seperti Grow a Garden. Pemain dapat bermain sebentar atau lama; tidak ada target durasi numerik yang ditetapkan. Core experience tetap harus menyenangkan dalam sesi singkat dan tidak menghukum pemain yang pergi.

## 3. Core loop

Loop konseptual utama:

1. Masuk ke kebun pribadi atau kebun bersama.
2. Mengenali plot kosong dan mulai membentuk kebun dengan objek yang tersedia.
3. Menata area dan menempatkan Farm/Build Tiles serta dekorasi.
4. Menanam dan merawat tanaman sebagai aktivitas santai.
5. Memanen atau memperoleh hasil aktivitas kebun.
6. Menjual hasil bila sistem jual telah ditetapkan untuk memperoleh Life Coin.
7. Menggunakan Life Coin untuk membuka ruang, membeli tile, tanaman, atau dekorasi.
8. Kembali menata kebun sesuai kreativitas pemain.

**Kondisi awal plot (D-008):** Saat pertama kali dimasuki, plot tidak memiliki dekorasi, bangunan, atau tanaman yang sudah ditempatkan.

**Starter Kit (D-009 dan D-010):** Pemain baru menerima Starter Kit gratis sebagai item inventori dan item tidak otomatis ditempatkan di plot. Komposisi kit telah ditetapkan: 1 Shovel permanen, 10 Watering Can, 1 Pupuk, 2 Farm Tile, 1 Trowel permanen, 10 Benih Wortel, 1 Kursi Kayu, dan 1 Lampu Taman. Shovel menghapus tanaman; Trowel memindahkan tanaman. Detail kapasitas/refill Watering Can, efek/penggunaan Pupuk, waktu pemberian, serta aturan pemberian ulang masih BELUM DIPUTUSKAN.

**Arrival & First Impression (D-026, D-027):** Pemain muncul langsung di plot dengan kontrol karakter dan kamera normal yang langsung aktif. Tidak ada cinematic, camera lock, atau NPC pemandu. Pesan sambutan “Selamat datang di kebunmu! Tempat kecil untuk menciptakan kebun impianmu.” tampil selama 3 detik tanpa memblokir kontrol, lalu menghilang otomatis. Setelah itu, penanda visual dan prompt Inventory tetap tersedia secara halus sampai pemain membuka Inventory. Penanda tidak mengikuti karakter dan tidak mengulang pulse terus-menerus. Jika Inventory dibuka sebelum pesan sambutan selesai, prompt tidak perlu muncul.

**Onboarding First Visit (D-025, D-032):** Pemain membuka Inventory sendiri melalui penanda visual dan prompt. Ketika terbuka, kelompok Tools, Farming, dan Decorations langsung terlihat; pengenalan dilakukan bertahap dengan highlight/tooltip tanpa mengunci navigasi. Pemain dapat melewati penjelasan dan menutup Inventory sendiri. Setelah itu panel pilihan aktivitas menawarkan Mulai Bertani, Mulai Mendekorasi, atau Skip Tutorial. Panel tidak muncul kembali secara otomatis setelah pilihan dibuat. Jika pemain memilih Skip Tutorial, onboarding langsung dianggap selesai/dilewati tanpa panduan jalur aktivitas, tetapi seluruh fitur gameplay tetap dapat digunakan normal. Jika memilih salah satu jalur, onboarding berakhir setelah satu tindakan kreatif berhasil. Pemain dapat memulai ulang tutorial secara manual melalui Pengaturan; tutorial dimulai dari pengenalan Inventory dan tidak mengulang pesan sambutan D-026 atau mereset progres gameplay. Detail alur dan pertanyaan terbuka dicatat di [PLAYER_JOURNEY.md](design/PLAYER_JOURNEY.md).

Loop di atas adalah rancangan konseptual; detail transaksi dan pertumbuhan tetap memerlukan spec.


### Kalender global & siklus tanaman (D-085)
- **1 hari in-game = 6 jam nyata**, dengan batas hari pada 00:00, 06:00, 12:00, dan 18:00 UTC.
- Kalender dan musim dihitung dari waktu global UTC, bukan uptime server. Semua server memiliki hari dan musim yang sama; kalender tetap maju ketika server kosong.
- Urutan musim: Spring → Summer → Autumn → Winter. Setiap musim berlangsung 30 hari in-game = 180 jam nyata = 7 hari 12 jam. Satu tahun (120 hari in-game) berlangsung 30 hari nyata.
- Cuaca tetap **shared per server** (D-061); kalender musim global tidak menyamakan cuaca antar-server.
- Epoch kalender global ditetapkan sebagai konfigurasi tetap sebelum launch. Hari 1 dimulai pada Spring; Soft Transition tiap musim tetap mengikuti keputusan musim yang sudah ada.
- Setiap siklus tanaman, termasuk regrow, memiliki progres 0-100%. Batch buah spawn pada 50% progres dan matang pada 100%. Mutation alami mulai eligible saat spawn dan berhenti saat panen/penghapusan (D-084).
- Jumlah instance buah dalam batch dihitung dan dikunci saat spawn berdasarkan Base Yield dan modifier jumlah yang berlaku saat itu. Modifier yang berubah setelah spawn tidak mengubah jumlah batch. Penalti yang secara eksplisit diterapkan saat panen, seperti Scorched, tetap berlaku sebagai aturan terpisah.
- Pembulatan jumlah mengikuti D-074. Epoch kalender dan audit ekonomi tanaman masih belum final. Model harga Mutation Spring menggunakan Mutation Value aditif sesuai D-101; Mutation Value Foggy adalah +3,5 (D-102), sedangkan Charged adalah +6,0 (D-103).

### Musim & cuaca: Spring (D-028, D-030, D-031, D-034, D-035, D-047, D-048, D-086, D-087, D-088, D-089, D-090)
- Identitas visual Spring adalah **Fresh Nature** dengan pola cuaca **Balanced**. Roster konsepnya: Sunny, Cloudy, Drizzle, Rainy, Windy, Misty, dan Thunderstorm.
- **Sunny** menjadi cuaca awal Spring dan cuaca dasar yang sering muncul. Efek gameplay dan Mutation: tidak ada. Durasi Sunny adalah 40 tick / 20 menit (D-048).
- **Cloudy** dapat menjadi transisi menuju Drizzle, Rainy, atau Thunderstorm. Saat episode dimulai, WaterLevel tanaman yang terkena efek bertambah 0,25 satu kali.
- Selama Cloudy, tanaman dengan kebutuhan sinar matahari tinggi tumbuh pada multiplier 0,85×. Jika tanaman tersebut sedang tumbuh saat Cloudy dimulai, modifier diterapkan pada sisa pertumbuhan tanpa menghapus progres yang sudah diperoleh. Cloudy tidak menghasilkan Mutation
- **Drizzle** adalah gerimis lembut dan menenangkan. Selama episode berlangsung, WaterLevel tanaman yang terkena efek bertambah 0,05 setiap tick. Drizzle diklasifikasikan sebagai cuaca basah dan dapat menghasilkan Mutation Wet pada setiap buah eligible dengan peluang baseline 2,5% per tick (D-086, D-094). Seluruh tanaman tumbuh pada multiplier 0,85×. Drizzle tidak memberikan bonus pertumbuhan WaterLevel tetap dibatasi maksimum 5,00 sesuai D-018.
- **Rainy** memiliki hujan sedang hingga deras, tetapi tetap tenang, sejuk, dan sedikit sendu. WaterLevel tanaman yang terkena efek bertambah 0,075 setiap tick. Rainy diklasifikasikan sebagai cuaca basah dan menghasilkan Mutation Wet pada buah eligible (peluang baseline 2,5% per tick). Buah yang sudah memiliki Wet sebelum tick berjalan dapat berevolusi menjadi Flooded dengan peluang baseline 1,0% per tick selama Rainy dan Thunderstorm (D-128; baseline dan urutan evaluasi D-094). Urutan evaluasi: roll Wet untuk buah tanpa Wet/Flooded; roll Flooded hanya untuk buah yang sudah berstatus Wet sebelum tick; Wet yang baru diperoleh tidak berevolusi pada tick yang sama. Evolusi berhasil menggantikan Wet, sehingga Wet tidak lagi tercatat dan multiplier Wet tidak lagi berlaku (D-088). Seluruh tanaman tumbuh pada multiplier 0,80×. Rainy tidak memberikan bonus pertumbuhan.
- Flooded menggambarkan buah yang tergenang atau terlalu basah dan hanya dapat diperoleh melalui evolusi Wet → Flooded selama Rainy atau Thunderstorm. Peluang evolusi adalah 1,0% per buah per tick pada kedua cuaca. Drizzle tidak memberikan roll Flooded karena hanya gerimis ringan; Misty tidak memberikan roll Flooded karena bukan cuaca hujan (D-128). Jalur roll Flooded dari WaterLevel tinggi pada D-035 dihapus oleh D-087; WaterLevel tinggi tidak memberikan Mutation Flooded. Satu buah hanya dapat memperoleh Flooded satu kali (D-088).
- **Windy** adalah angin sepoi-sepoi. Selama episode berlangsung, WaterLevel tanaman yang terkena efek berkurang 0,005 setiap 2 tick (60 detik), dengan batas minimum 0,000. Kecepatan seluruh proses pertumbuhan tanaman dan pertumbuhan buah menjadi 1,5x dari kecepatan normal 1,0x. Bonus berlaku untuk semua tanaman tanpa pengecualian klasifikasi sinar matahari. Windy tidak menghasilkan Mutation (D-036).
- **Misty** menerapkan kenaikan WaterLevel +0,25 satu kali pada awal episode, mengikuti Cloudy. Misty diklasifikasikan sebagai cuaca basah dan dapat menghasilkan Wet sesuai D-086. Seluruh tanaman tumbuh pada multiplier 0,85×, mengikuti Shared Weather v1. Misty tidak memberikan bonus pertumbuhan. Setiap buah yang belum memiliki Hazy melakukan roll Mutation Hazy dengan peluang baseline 3,0% per tick (D-094). Hazy menggambarkan buah yang diselimuti haze/kabut tipis (D-092). Buah yang sudah memiliki Hazy dapat melakukan roll evolusi menuju Foggy dengan peluang baseline 1,0% per tick (D-094). **Foggy** menggambarkan buah yang tertutup kabut tebal (D-091). Karena roll evolusi Foggy baru dimulai setelah Hazy diperoleh, jumlah roll aktual dapat kurang dari jumlah tick episode. Jika evolusi berhasil, Foggy menggantikan Hazy dan Hazy tidak lagi tercatat pada buah, mengikuti aturan evolusi yang telah berlaku.
- **Thunderstorm** adalah cuaca basah dengan sambaran petir; buah eligible juga dapat memperoleh Wet sesuai D-086. Setiap plot melakukan roll sambaran **1% per tick** selama 20 tick / 10 menit; maksimal 5 kejadian per plot per episode. Titik sambaran acak di dalam plot memiliki area dampak lingkaran radius **8 studs**. Buah pada tanaman yang terkena sambaran menerima Shocked (100%) jika belum memilikinya. Sambaran yang sama tidak melakukan roll Charged. Buah yang sudah memiliki Shocked sebelum sambaran berikutnya melakukan roll Charged 15% per buah per sambaran; jika berhasil, Charged menggantikan Shocked. Buah yang sudah Charged mempertahankan Mutation tersebut secara permanen dan tidak melakukan roll ulang (D-127). **Shocked** menggambarkan dampak listrik langsung, sedangkan **Charged** menggambarkan energi listrik tersimpan (D-093); nilai Mutation mengikuti D-101/D-103. Tanaman tidak dapat mati akibat sambaran. Peluang hasil kondisi tanaman non-terminal, penalti Scorched, dan interaksi perlindungan petir belum ditetapkan ulang setelah D-104/D-108; angka 60%/25%/15% dan alur pembuangan, kompos, atau revive tidak aktif.
- Selama Thunderstorm, WaterLevel bertambah **0,075 per tick** dan seluruh tanaman tumbuh pada multiplier **0,80×**, sama seperti Rainy. Thunderstorm tidak mempercepat pertumbuhan
- **Scorched:** Status kondisi ini masih menjadi kandidat audit (D-104). Efek/penalti, pemicu, durasi, pemulihan, dan UI belum ditetapkan ulang. Aturan lama pengurangan yield 50% dan Scorch Balm tidak aktif sampai disetujui kembali. Scorched tidak dapat menyebabkan tanaman mati.
- **Storm Catcher** (nama baru Lightning Rod menurut D-050) memiliki area lingkaran radius **24 studs**, peluang redirect 50%, dan menahan maksimal 3 sambaran yang berhasil dialihkan. **Storm Shield** memiliki area lingkaran radius **20 studs**, maksimal 3 stack, dan durabilitas 3 sambaran per item. Karena hasil status tanaman kini non-terminal, efek Storm Shield terhadap peluang/penalti Scorched dan status lain harus diaudit ulang; pengurangan risiko 5 poin persentase yang lama tidak aktif sampai direvisi. Durabilitas berkurang 1 untuk tiap sambaran yang jatuh di area item.
- WaterLevel disimpan dengan presisi internal 0,001 (integer 0-5000), sedangkan UI menampilkan 2 angka desimal. Penambahan Rainy +0,075 tidak dibulatkan per tick; 20 tick menghasilkan total +1,500 sebelum clamp maksimum 5,000 (D-033).
- Setiap cuaca selain Sunny berlangsung selama 20 tick (600 detik/10 menit). Sunny berlangsung 40 tick / 20 menit. Satu tick berdurasi 30 detik (D-031, D-048).
- Urutan roll Wet/Flooded dan Hazy/Foggy serta peluang baseline per tick tetap mengikuti D-094. Model harga Mutation Spring telah digantikan oleh Mutation Value aditif pada D-101: Wet +1,5; Hazy +2,5; Flooded +2,5; Shocked +4,0; Charged +6,0. Mutation Value Foggy +3,5 (D-102). Nilai Charged +6,0 ditetapkan melalui D-103. Variant Factor tetap mengikuti D-022: Silver 1,5×, Gold 3,0×, Rainbow 4,0×, Seasonal/Cristal 5,0×. **Wet** memiliki rarity Common, tanpa efek gameplay, dan visual droplets statis berupa tetesan air bening kecil pada permukaan buah tanpa animasi (D-122). **Flooded** memiliki rarity Uncommon, tanpa efek gameplay, dan visual Water Coating berupa lapisan air bening transparan yang menutupi seluruh permukaan buah, dengan pantulan lebih kuat daripada Wet; lapisan bersifat statis tanpa animasi atau partikel (D-123). **Hazy** memiliki rarity Uncommon, tanpa efek gameplay, dan visual Thin Mist berupa kabut putih tipis transparan yang menyelimuti buah; bentuk, warna, dan tekstur asli tetap jelas, intensitasnya lebih ringan daripada Foggy, serta visual statis tanpa animasi atau partikel (D-124). **Foggy** memiliki rarity Rare, tanpa efek gameplay, dan visual Dense Mist berupa kabut putih/abu-abu tebal yang menyelimuti seluruh buah. Siluet buah tetap dapat dikenali, sedangkan warna dan tekstur asli tampak samar; intensitasnya jauh lebih pekat daripada Thin Mist Hazy dan tidak menyerupai lapisan air Wet/Flooded. Visual Foggy statis tanpa animasi atau partikel (D-125). Shocked memiliki rarity Epic, tanpa efek gameplay, dan visual Yellow Electric Arcs berupa beberapa garis kilatan listrik kecil bercabang berwarna kuning yang menempel pada permukaan buah; bentuk buah tetap mudah dikenali dan kilatan bersifat statis tanpa animasi, kedipan, atau partikel (D-126). Identitas visual Mutation Spring lainnya serta penerapan modifier cuaca pada tanaman yang baru ditanam ketika episode sedang berjalan masih BELUM DIPUTUSKAN.
- Siklus cuaca Spring (D-048): bobot **ASUMSI** Sunny 34, Cloudy 16, Drizzle 14, Windy 12, Rainy 10, Misty 8, Thunderstorm 6. Cuaca yang selesai tidak berulang langsung. Thunderstorm hanya mengikuti Cloudy/Rainy dan maksimal 2 episode per hari in-game; Misty hanya mengikuti Cloudy/Drizzle/Rainy; Windy tidak mengikuti Windy; setelah Thunderstorm berlaku Sunny/Cloudy 50/50.
- Satu server berbagi satu cuaca. Saat plot kosong, visual serta kalender cuaca server tetap berjalan, tetapi WaterLevel, pertumbuhan, dan Mutation tanaman di plot itu freeze (D-047, D-048).
- Spring masuk target First Release bersama tiga musim lain; seluruh detail efek, ekonomi, dan roster tiga musim lain tetap memerlukan keputusan tersendiri.


### Eksplorasi Summer: Golden Summer, Countryside Summer, dan Fresh Summer (D-041, D-042, D-043, D-044)
- Identitas visual dan suasana Summer menggunakan konsep **Golden Summer**: cerah dan hangat.
- Arah lingkungan Summer adalah **Countryside Summer**: lanskap pedesaan musim panas dengan hamparan rumput, padang bunga, kebun buah, pagar kayu, dan suasana lanskap yang disinari matahari hangat.
- Palet warna utama menggunakan **Fresh Summer**: hijau segar, biru langit, kuning cerah, dan putih, dengan aksen emas dari Golden Summer.
- Palet Fresh Summer menjaga lanskap Countryside Summer tetap terasa hijau, subur, cerah, dan hidup, bukan kering atau didominasi warna cokelat.
- Pembagian warna per elemen (D-044):
  - Rumput dan padang: variasi hijau segar, hijau muda, dan hijau tua.
  - Langit: biru cerah; awan: putih.
  - Bunga dan padang bunga: kuning cerah, putih, dan krem dengan variasi alami.
  - Kebun buah: dedaunan hijau dan warna buah cerah sesuai jenis buah.
  - Pagar dan properti kayu: cokelat muda, beige, dan krem; bukan kayu gelap/lapuk sebagai karakter dominan.
  - Jalan setapak: beige dan warna tanah hangat sebagai warna netral pendamping.
  - Aksen emas digunakan terbatas pada pantulan cahaya dan detail atmosfer; bukan warna dominan lingkungan.
- Golden Summer menetapkan karakter cahaya dan suasana; Countryside Summer menetapkan arah lanskap; Fresh Summer menetapkan arah palet; D-044 menetapkan pembagian warna konseptual per elemen.
- Kode warna, proporsi warna, pencahayaan spesifik, jenis bunga/pohon/vegetasi, aset lingkungan, dan tata letak masih BELUM DIPUTUSKAN.
- **Tornado Summer (D-045):** Penghitung Tornado berlaku untuk satu server, dengan batas minimal 1 dan maksimal 5 Tornado per musim Summer. Tornado baru eligible mulai progres musim 50%. Sistem memeriksa peluang pada progres 50%, 60%, 70%, 80%, dan 85%; empat kesempatan pertama masing-masing memiliki peluang 10% untuk memulai rantai. Pada kesempatan kelima, peluang tetap 10% jika server sudah mengalami setidaknya satu Tornado. Jika belum ada Tornado sama sekali, rantai dijamin dimulai. Rantai harus berurutan Heatwave → Summer Shower → Muggy → Tornado. Jika cuaca lain menyela sebelum Muggy selesai pada kesempatan biasa, rantai dibatalkan dan kesempatan tidak dikembalikan. Jika kesempatan kelima menjadi jaminan minimum, rangkaian pemicu dilindungi dari interupsi cuaca lain. Satu rantai hanya menghasilkan satu Tornado; setelah Tornado kelima dimulai, pemicu dinonaktifkan sampai Summer berikutnya. Penghitung direset pada awal Summer baru.
- **Heatwave (D-046):** WaterLevel seluruh tanaman di seluruh plot berkurang bertahap selama Heatwave, tidak boleh turun di bawah 0,000, dan penguapan berhenti ketika episode berakhir. Nilai pengurangan per tick masih BELUM DIPUTUSKAN dan harus mempertimbangkan toleransi air masing-masing tanaman.
- Klasifikasi panas tanaman terdiri dari Heat-loving, Heat-neutral, Heat-sensitive, dan Extremely Heat-sensitive. Heat-loving mendapat bonus pertumbuhan; Heat-neutral tidak mendapat bonus atau penalti; Heat-sensitive mengalami pertumbuhan lebih lambat, produksi buah lebih lama, dan ukuran buah lebih kecil. Extremely Heat-sensitive merupakan kelompok terpisah yang sangat rentan terhadap panas. Besaran seluruh modifier masih BELUM DIPUTUSKAN.
- **Overheat (D-106):** Heat-sensitive memperoleh status setelah 5 menit paparan Heatwave berturut-turut; Extremely Heat-sensitive setelah 3 menit. Timer direset jika paparan terputus atau Heatwave berakhir. Efeknya: pertumbuhan 0,50×, produksi buah 0,50×, ukuran buah baru 0,75×; pemulihan alami 30 menit dalam cuaca sejuk/hujan atau instan dengan Cooling Balm. Tanaman tidak mati.
- Overheat membutuhkan 30 menit waktu pemulihan dalam kondisi yang memungkinkan pemulihan, yaitu lingkungan/cuaca tidak lagi panas atau hujan. Status tidak langsung hilang saat Heatwave berakhir. Item Ice Cooler direncanakan dapat menghapus Overheat; detail item dibahas terpisah.
- Mutation **Sunburnt** dan **Blazing** merupakan Mutation berbeda dan dapat dimiliki bersamaan pada buah yang sama. Dengan asumsi 20 tick per episode (mengikuti durasi standar non-Sunny D-031), target peluang kumulatif setelah 20 roll independen adalah 45% untuk Sunburnt dan 10% untuk Blazing. Peluang per tick hasil hitung masing-masing **2,945%** dan **0,5254%** per buah. Mutation yang sama tidak dicatat dua kali pada buah yang sama sesuai D-022.
- Durasi Heatwave final, pengurangan WaterLevel per tick, efek status selain Overheat, multiplier/tampilan Mutation, dan aturan tanaman/buah yang muncul di tengah episode masih BELUM DIPUTUSKAN. Tidak ada peluang kematian.
- Roster lengkap, distribusi cuaca selain peluang pemicu Tornado, durasi Summer dan cuaca, serta efek gameplay Summer masih BELUM DIPUTUSKAN.
- Dampak Summer terhadap WaterLevel, pertumbuhan, buah, Mutation, kondisi tanaman, dan ekonomi masih BELUM DIPUTUSKAN.
- Empat musim termasuk target First Release sesuai D-047; implementasi tetap mengikuti dependensi Master Release Plan dan tidak ada spec yang otomatis menjadi READY


### Musim & cuaca Summer (D-041–D-046, D-051, D-053)
- Durasi Summer: 30 hari in-game dengan Soft Transition 3 hari (visual preview 20%).
- Roster cuaca normal: Sunny (bobot 40), Cloudy (20), Windy (15), Heatwave (10), Summer Shower (10), Muggy (5).
- Summer Shower dan Muggy dapat muncul secara normal tanpa memicu Tornado. Rantai Tornado (Heatwave → Summer Shower → Muggy → Tornado) tetap menjadi sistem pemicu terpisah.
- Durasi: Sunny 20 menit; lainnya 10 menit. Tidak ada pengulangan cuaca yang sama berturut-turut.

### Musim & cuaca Autumn (D-054 sebagaimana direvisi D-112, D-117, D-118, D-119)
- Durasi Autumn tetap **30 hari in-game**.
- Roster Autumn: Sunny, Cloudy, Windy, Rainy, Leaffall, Golden Hour, dan Rainbow. Drizzle, Misty, dan Frost tidak termasuk roster; Chill bukan Mutation Autumn.
- D-117 menyetujui bobot dan durasi episode Autumn berikut. Total bobot 100; setiap episode berlangsung 10 menit atau 20 tick (1 tick = 30 detik).

  | Cuaca | Bobot | Persentase | Durasi |
  |---|---:|---:|---:|
  | Sunny | 30 | 30% | 10 menit (20 tick) |
  | Cloudy | 20 | 20% | 10 menit (20 tick) |
  | Windy | 15 | 15% | 10 menit (20 tick) |
  | Rainy | 15 | 15% | 10 menit (20 tick) |
  | Leaffall | 10 | 10% | 10 menit (20 tick) |
  | Golden Hour | 7 | 7% | 10 menit (20 tick) |
  | Rainbow | 3 | 3% | 10 menit (20 tick) |
  | **Total** | **100** | **100%** | — |

- Bobot lama D-054 tidak berlaku. Scheduler Autumn memakai **Weighted Random independen pada setiap pemilihan episode** sesuai D-119. Ambil satu bilangan bulat acak seragam 1–100 dan petakan: 1–30 Sunny; 31–50 Cloudy; 51–65 Windy; 66–80 Rainy; 81–90 Leaffall; 91–97 Golden Hour; 98–100 Rainbow. Tidak ada filter atau reroll berdasarkan cuaca sebelumnya; cuaca yang sama boleh muncul berturut-turut. Bobot ini merupakan peluang pada setiap pemilihan, bukan kuota kemunculan dalam rentang episode tertentu.
- Saat Autumn dimulai, episode pertama selalu **Sunny** selama 10 menit (20 tick) sesuai D-120. Setelah episode pembuka selesai, pemilihan kembali ke Weighted Random independen D-119; Sunny tetap dapat terpilih lagi.
- D-119 dan D-120 menetapkan scheduler Autumn dan cuaca pembukanya. Berdasarkan D-121, Autumn tidak memiliki event cuaca khusus di luar tujuh cuaca reguler pada First Release; Leaffall dan Leaf Accumulation tetap menjadi bagian identitas musim. Aturan pemilihan cuaca pada transisi musim/Soft Transition masih BELUM DIPUTUSKAN. Jangan menganggap aturan Spring otomatis berlaku lintas musim.
- Tabel Mutation Autumn:

  | Cuaca | Mutation | Mekanisme | Peluang baseline |
  |---|---|---|---:|
  | Sunny | Tidak ada | - | - |
  | Cloudy | Tidak ada | - | - |
  | Windy | Tidak ada | - | - |
  | Rainy | Wet | Continuous Roll | 2,5%/tick |
  | Rainy | Flooded | Evolution Wet → Flooded | 2,5%/tick* |
  | Leaffall | Fall | Continuous Roll | 0,5%/tick |
  | Golden Hour | Shiny | Continuous Roll | 1,0%/tick |
  | Rainbow | Prismatic | Continuous Roll | 0,25%/tick |

- Peluang baseline dan Mutation Value mengikuti D-113: Wet +1,5; Flooded +2,5; Fall +3,5; Shiny +4,0; Prismatic +6,0. Roll dilakukan per buah eligible tiap tick. Greenhouse kebal terhadap Mutation bersumber cuaca; eligibilitas universal mengikuti D-084 dan keputusan terkait.
- Flooded hanya di-roll jika buah sudah memiliki Wet sebelum tick berjalan. Wet yang baru diperoleh pada tick berjalan tidak eligible untuk evolusi di tick yang sama; jika berhasil, Flooded menggantikan Wet.
- Dengan 20 roll independen, ilustrasi peluang mendapat setidaknya satu: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%. **Flooded 39,73% hanya ilustrasi** jika buah sudah memiliki Wet sebelum semua 20 evaluasi dan tetap eligible. Angka ini tidak memperhitungkan peluang episode cuaca terpilih. Bobot cuaca menentukan distribusi episode; peluang Mutation dihitung per tick saat cuaca sumber aktif.
- Rarity, efek, visual identity, dan eligibility mengikuti D-118:

  | Mutation | Rarity | Efek gameplay | Identitas visual |
  |---|---|---|---|
  | Fall | Epic | Tidak ada | Detail daun musim gugur warna tembaga dan amber pada buah |
  | Shiny | Uncommon | Tidak ada | Kilau keemasan hangat pada permukaan buah |
  | Prismatic | Legendary | Tidak ada | Spektrum warna bergerak pada buah; berbeda dari Variant Rainbow |

- Rarity tier tidak mengubah peluang roll, Mutation Value, atau rumus harga. Ketiga Mutation tidak memberi modifier gameplay tambahan; dampak ekonomi hanya berasal dari Mutation Value sesuai D-101.
- Fall, Shiny, dan Prismatic mengikuti eligibility universal D-084 tanpa syarat khusus jenis tanaman, ukuran buah, atau Mutation lain. Roll dimulai saat buah spawn dan berhenti saat dipanen/dihapus. Greenhouse tetap kebal terhadap Mutation bersumber cuaca.
- Prismatic adalah Mutation, bukan Variant Rainbow, dan tidak memakai Variant Factor Rainbow.
- Sistem Leaf Accumulation tetap: Leaffall menaruh daun di plot aktif; Garden Rake mengumpulkan daun ke satu titik; daun dapat diambil satu per satu atau dengan Leaf Basket sekali pakai; daun yang tidak dibersihkan selama 2 hari in-game memberi Blocked dan penalti pertumbuhan 50%.
- Penghapusan Frost dari Autumn tidak menghapus klasifikasi toleransi dingin global yang masih relevan untuk Winter (D-071).

### Rest dan kompos Autumn (D-056, D-063)
- Status berhenti tumbuh bernama Rest, bukan Dormant. Rest membekukan pertumbuhan sementara dan tidak menyebabkan kematian.
- Usulan D-063 (menunggu persetujuan): Greenhouse mencegah tanaman masuk Rest akibat ketidakcocokan musim, tetapi tidak menghapus Rest yang sudah aktif. Tanaman yang sudah Rest pulih melalui Season Pill atau ketika musim kembali cocok.
- Tier Ceiling kompos: daun/Common maksimal Basic; Uncommon/Rare maksimal Medium; Epic+ maksimal Super.
- Garden Rake mengumpulkan daun ke satu titik. Leaf Basket sekali pakai mengambil daun dalam radius ke inventory.

### Transisi musim, perlindungan tanaman, dan pupuk (D-047, D-049)
- Roster Summer: Sunny (40 tick/20 min), Cloudy, Windy, Heatwave, Summer Shower, Muggy, dan Tornado.
- Tornado adalah event khusus endpoint rantai Heatwave → Summer Shower → Muggy → Tornado (D-045). Setelah Tornado selesai, cuaca beralih ke Sunny/Cloudy 50/50. Heatwave biasa dapat muncul di luar rantai dengan frekuensi rendah.
- Summer Shower (+0,05 WaterLevel/tick, tumbuh 1,0×) memberi Mutation Verdant (Rare, 2%/tick), Wet (2,5%/tick), dan Flooded melalui evolusi Wet → Flooded (1%/tick). Summer Shower juga memulai pemulihan Overheat 30 menit. Peluang Wet 2,5%/tick mengikuti aturan universal cuaca basah yang dikonfirmasi pemilik.
- Muggy (WaterLevel 0,00, tumbuh 0,85×) memberi Mutation Lush (Uncommon, 1,5%) dan menjeda pemulihan Overheat.
- Tornado mendatangi plot aktif dengan radius 14 studs dan menurunkan WaterLevel -1,000 instan satu kali. Buah eligible yang belum memiliki Whirlwind maupun Tempest melakukan roll Whirlwind (Rare, 35% per buah per dampak); buah yang sudah memiliki Whirlwind melakukan roll evolusi Tempest (Epic, 8% per buah per dampak). Tempest menggantikan Whirlwind, sehingga keduanya tidak dihitung bersamaan. **ASUMSI urutan evaluasi:** Whirlwind harus sudah dimiliki sebelum dampak Tornado yang dievaluasi; Whirlwind yang baru diperoleh pada dampak yang sama belum dapat berevolusi sampai dampak berikutnya. Aturan agar buah Tempest tidak memperoleh kembali Whirlwind juga masih **ASUMSI**. Uprooted dan Windblown tetap kandidat status non-terminal; pemicu, penalti, pemulihan, dan UI perlu diaudit. Tornado tidak dapat membunuh tanaman.
- Heatwave menguapkan WaterLevel -0,01/tick dan modifier klasifikasi panas yang tercatat tetap mengikuti aturan non-terminal yang berlaku. Overheat mengikuti pemicu/efek D-106 (5 menit Heat-sensitive, 3 menit Extremely Heat-sensitive); tidak ada risiko kematian. Mutation Sunburnt/Blazing masih memerlukan audit multiplier dan penampilan.

### Transisi musim, perlindungan tanaman, dan pupuk (D-047, D-049)
- Satu musim berlangsung 30 hari in-game: 720 tick/hari, satu tick 30 detik, atau 6 jam real-time per hari dan 180 jam per musim.
- Soft Transition berlangsung hari 28-30. Tanaman yang tidak cocok dengan musim memasuki Rest pada hari pertama musim baru. Rest berlangsung 7 hari in-game aktif; timer hanya berjalan saat plot ditempati, dan pertumbuhan freeze.
- Setelah masa Rest: aturan kelompok Tolerant/Sensitive/Strict dan status **Wilted** masih memerlukan audit efek. Status Wilted mengikuti kebijakan D-108: konsekuensinya non-terminal; tanaman tidak mati karena tidak dirawat.
- Bloom Tea (nama baru Herbal Tea menurut D-050) merawat satu tanaman Layu akibat musim selama 30 menit online dan membutuhkan satu penyiraman, lalu tanaman kembali ke Rest selama 7 hari in-game aktif. Season Pill membuat satu tanaman kompatibel dengan musim aktif hingga musim berakhir; efek hilang saat tanaman dicabut/dibuang.
- Greenhouse First Release berkapasitas 18 tanaman, mencegah tanaman masuk Rest akibat ketidakcocokan musim dan melindungi dari Mutation cuaca, tetapi tidak menghapus Rest yang sudah aktif. Greenhouse tidak menghentikan kebutuhan air atau risiko Overwatered
- Pupuk First Release ditargetkan memiliki dua tier, tetapi efek, durasi, stacking, dan aturan pemakaian pada Rest/Wilted masih menunggu spec yang disetujui. Tidak ada status tanaman Dead.
- Pupuk tidak mengubah WaterLevel, Mutation, Variant, kualitas buah, atau kondisi tanaman. Batas 15 berlaku pada jumlah Mutation unik per buah, bukan pertumbuhan.

### Tools & perawatan tanaman

Tools yang telah dirancang dicatat dalam [FEAT-002 Tools & Perawatan Tanaman](design/FEAT-002_tools_perawatan_tanaman.md), status DRAFT. Aturan yang telah dikonfirmasi:
- Shovel dan Trowel adalah alat permanen. Shovel menghapus tanaman; Trowel memindahkan tanaman tanpa mereset progres pertumbuhannya.
- Watering Can adalah consumable. Satu penggunaan menyiram semua tanaman di dalam area berbentuk lingkaran.
- Efek penyiraman dapat bertambah melalui penggunaan berulang, tetapi dibatasi oleh nilai maksimum (D-011).
- Status **Overwater** mengikuti D-107: pertumbuhan 0,75×, produksi buah 0,75×, ukuran buah baru 1,00×; pulih saat WaterLevel kembali ke rentang toleransi tanaman. Tidak ada timer atau kematian. Kadar air dan bonus pertumbuhan tetap merupakan dua nilai terpisah.
- Soil Aerator adalah consumable dengan area lingkaran yang mempercepat pengeringan kadar air secara bertahap. Satu aktivasi membentuk zona 2,5 menit; setiap tick 30 detik mengurangi WaterLevel 0,50 pada tanaman di dalam radius. WaterLevel tetap 0,00–5,00 dengan presisi internal 0,001; UI menampilkan 2 desimal. Watering Can menambah 0,50 per penggunaan; Sprinkler menambah 0,15 per tick selama 10 menit. Status Overwater ditentukan oleh rentang toleransi tiap tanaman (D-107), pulih ketika kembali ke rentang tersebut, dan tidak memiliki timer kematian.
- Sprinkler adalah perangkat consumable yang ditempatkan pada plot. Area jangkauannya berbentuk lingkaran; selama durasi aktif, perangkat menyiram otomatis, mempercepat pertumbuhan, dan meningkatkan ukuran buah. Setelah durasi berakhir, perangkat dikonsumsi dan menghilang.
- Seed Extractor mengorbankan satu tanaman untuk menghasilkan benih.
- Harvest Basket menghabiskan satu penggunaan untuk mengambil seluruh buah siap panen pada satu tanaman. Panen manual satu per satu tetap tersedia.
- Plant Sprayer adalah alat permanen; cairan aplikasinya consumable dan digunakan pada satu tanaman untuk efek khusus seperti mutasi, ukuran, atau variasi.
- **Variant dan Mutation buah (D-022):** keduanya merupakan sistem terpisah, sama-sama mengubah tampilan dan meningkatkan harga jual, serta dapat dimiliki bersamaan pada satu buah. Satu buah hanya dapat memiliki satu Variant; Variant permanen, tidak dapat diganti/ditimpa, dan tampilan Variant selalu berada di atas tampilan Mutation. Variant Seasonal meningkatkan Rarity dan sangat langka serta memerlukan kondisi khusus. Nama Variant Winter diubah menjadi Cristal. Multiplier Variant: Seasonal/Cristal 5x, Silver 1,5x, Gold 3x, Rainbow 4x.
- **Eligibilitas Mutation per buah (D-084):** Buah mulai menerima roll Mutation alami saat spawn pada tanaman dan tetap eligible selama berada di tanaman, termasuk ketika belum matang. Setelah dipanen atau dihapus, buah berhenti menerima roll. Setiap batch panen baru membuat instance buah baru dengan riwayat Mutation terpisah. Aturan ini tidak mengubah efek Mutation langsung atau syarat khusus sumber tertentu; batas, evolusi, plot kosong, dan kekebalan Greenhouse yang sudah ditetapkan tetap berlaku. Titik spawn batch dan durasi eligible buah mengikuti D-085: spawn pada 50% progres siklus, matang pada 100%.
- Mutation dapat dimiliki dalam beberapa jenis pada satu buah. Jenis Mutation yang sama hanya dapat tercatat satu kali per buah. Mutation baru dapat menimpa tampilan Mutation sebelumnya, tetapi Mutation sebelumnya tetap tersimpan sebagai atribut dan nilai ekonominya tetap aktif. Mutation yang merupakan pasangan evolusi menggantikan Mutation asalnya (D-101). Mutation dapat diperoleh dari cuaca, musim, metode khusus, atau Plant Sprayer.
- **Mutation Value Summer (D-110):**

  | Mutation | Sumber | Peluang baseline | Mutation Value |
  |---|---|---:|---:|
  | Sunburnt | Heatwave | 2,945%/tick | +2,5 |
  | Blazing | Heatwave | 0,5254%/tick | +4,0 |
  | Verdant | Summer Shower | 2%/tick | +3,5 |
  | Wet | Summer Shower | 2,5%/tick | +1,5 |
  | Flooded | Summer Shower, evolusi Wet → Flooded | 1%/tick | +2,5 |
  | Lush | Muggy | 1,5%/tick | +2,5 |
  | Whirlwind | Tornado | 35% per buah per dampak | +4,0 |
  | Tempest | Tornado, evolusi Whirlwind → Tempest | 8% per buah per dampak | +6,0 |

  Tempest merupakan evolusi Whirlwind → Tempest berdasarkan D-111. Roll 8% dilakukan per buah per dampak Tornado hanya jika Whirlwind sudah dimiliki sebelum dampak yang sedang dievaluasi; Tempest menggantikan Whirlwind. Nilai mengikuti model aditif D-101. D-110 menetapkan nilai ekonomi, sedangkan D-111 menetapkan hubungan evolusi Tempest tanpa mengubah peluang baseline 35% Whirlwind dan 8% Tempest. Nilai Mutation Autumn ditetapkan melalui D-113; nilai Mutation Winter ditetapkan melalui D-116.

- **Mutation Winter (D-114, D-115):**

  | Cuaca | Mutation | Mekanisme | Peluang baseline | Rarity tier | Mutation Value |
  |---|---|---|---:|---|---:|
  | Snowfall | Snow | Continuous Roll | **2,5%/tick** | Common | **+1,5** |
  | Alpenglow | Rosy | Continuous Roll | **0,75%/tick** | Rare | **+3,5** |
  | Frost | Chill | Continuous Roll | **1,0%/tick** | Uncommon | **+2,5** |
  | Freezing Rain | Icicle | Continuous Roll | **0,5%/tick** | Epic | **+4,5** |
  | Blizzard | Glacial | Continuous Roll | **0,1%/tick** | Legendary | **+6,0** |

  Semua Mutation Winter menggunakan Continuous Roll per buah eligible setiap tick selama cuaca sumber aktif; 1 tick = 30 detik. Rarity tier adalah klasifikasi kelangkaan dan tidak mengubah peluang di luar angka pada tabel. Glacial merupakan Mutation mandiri, bukan evolusi Icicle. Peluang baseline dan rarity mengikuti D-115, sedangkan Mutation Value mengikuti D-116. Seluruh nilai bersifat aditif sesuai D-101. Visual identity, efek gameplay, bobot cuaca, dan durasi episode Winter masih BELUM DIPUTUSKAN.

- **Rumus harga buah (D-101):** `Base Price × Variant Factor × Total Mutation Value`. Total Mutation Value adalah jumlah Mutation Value dari semua Mutation yang tercatat. Jika tidak memiliki Mutation atau Variant, faktor terkait menggunakan nilai netral 1,0. Variant Factor (D-022): Silver 1,5×, Gold 3,0×, Rainbow 4,0×, Seasonal/Cristal 5,0×. Contoh: Base Price 100 dengan Variant Gold dan Mutation Wet + Hazy menghasilkan `100 × 3 × (1,5 + 2,5) = 1.200`.
- Flooded hanya diperoleh melalui evolusi Wet → Flooded selama Rainy. Jalur perolehan Flooded dari paparan WaterLevel tinggi pada D-035 telah dihapus oleh D-087. Satu buah hanya dapat memperoleh Flooded satu kali sepanjang siklus hidupnya (D-021, D-034, D-087, D-094).
- Pupuk dari Starter Kit direncanakan mempercepat pertumbuhan, tetapi aturan penggunaan dan efek numeriknya belum diputuskan.

Radius area, batas maksimum bonus pertumbuhan, rentang air ideal tiap tanaman, laju pengeringan alami saat cuaca panas/Summer, radius Soil Aerator dan Sprinkler, bonus ukuran buah, aturan akumulasi sisa paparan mutasi saat level air berubah, hasil Seed Extractor, dan efek cairan Plant Sprayer masih BELUM DIPUTUSKAN. Detail tersebut tidak boleh ditebak saat implementasi.
**Catatan:** Langkah jual, detail pertumbuhan tanaman, dan daftar sumber/penguras uang masih perlu dirancang. Jangan mengimplementasikan detail yang belum memiliki spec.

Pengalaman 5 menit pertama harus mengutamakan pemain bisa memahami plot, menempatkan atau memperoleh objek kebun, dan mulai mengekspresikan gaya kebunnya. Target waktu numerik **BELUM DIPUTUSKAN**.

## 4. Sistem utama

| Sistem | Ringkasan | Prioritas (M/S/C/W) | Spec |
|---|---|---|---|
| Plot & kepemilikan | 4 plot persisten per server; kepemilikan Original Owner dan Active Owner dibedakan | M | Belum dibuat |
| Kolaborasi plot | Pemilik mengundang pemain; kapasitas awal 2 dan dapat ditingkatkan menjadi 3 pemain | M | Belum dibuat |
| Dekorasi & pembangunan | Tile 4×4 sel (16×16 studs); tanaman pada Farm Tile, bangunan pada Build Tile, dekorasi bebas | M | FEAT-001 (DRAFT v1.6) |
| Ekspansi plot | Plot berkembang melalui 4 stage ukuran yang telah ditetapkan | M | Belum dibuat |
| Tanaman & farming | Aktivitas menanam, merawat, dan memanen secara santai | S | Belum dibuat |
| Tools & perawatan tanaman | Watering Can, Sprinkler, Soil Aerator, Shovel, Trowel, Seed Extractor, Harvest Basket, Plant Sprayer, dan Pupuk | S | FEAT-002 (DRAFT) |
| Panen & penjualan | Hasil kebun berpotensi menjadi sumber Life Coin | S | Belum dibuat |
| Inventori & gudang | Inventori pribadi dan konsep gudang bersama pernah dibahas; aturan final belum ditetapkan | S | Belum dibuat |
| Shared Savings / Bank | Tabungan milik plot untuk pembelian bersama, dengan kontrol pengeluaran | S | Belum dibuat |
| Toko | Pembelian tile, tanaman, dan dekorasi | S | Belum dibuat |
| Greenhouse | Konsep greenhouse dengan kapasitas 18 tanaman pernah dibahas | C | Belum dibuat |
| Pupuk | Starter Kit memberi 1 Pupuk; efek numerik dan aturan penggunaan belum ditetapkan. Konsep 5 tier belum disetujui | S | Belum dibuat |
| Musim & cuaca | 4 musim dan efek cuaca pernah dibahas; dampak gameplay belum ditetapkan | C | Belum dibuat |
| Progres & upgrade | Upgrade kapasitas, stage plot, dan akses fitur | S | Belum dibuat |
| Sosial | Kunjungan dan kerja sama di kebun | S | Belum dibuat |

Prioritas di atas adalah rekomendasi awal untuk konsep, bukan persetujuan scope implementasi. Vertical Slice perlu ditetapkan setelah detail core loop disepakati.

## 5. Ekonomi

- **Mata uang utama:** Life Coin.
- **Identitas visual:** Koin emas dengan ikon daun.
- **Saldo awal pribadi:** 1.000 Life Coin.
- **Nama tampilan mata uang:** Life Coin, divisualisasikan sebagai koin emas dengan ikon daun.
- **Shared Savings:** saldo terpisah yang dimiliki plot, bukan saldo pribadi anggota.
- **Biaya akses anggota baru ke Shared Savings:** 5.000 Life Coin sebagai biaya administrasi; Original Owner harus menyetujui akses anggota baru.
- **Source potensial:** penjualan hasil kebun. Nilai dan mekanisme penjualan **BELUM DIPUTUSKAN**.
- **Sink potensial:** pembelian Farm/Build Tiles, dekorasi, tanaman, ekspansi, dan upgrade. Harga **BELUM DIPUTUSKAN**.
- **Biaya pembuatan rekening/bank:** **BELUM DIPUTUSKAN**. Jangan menyamakan biaya ini dengan biaya akses anggota baru.
- **Spending Limit:** batas pengeluaran mingguan dari Shared Savings berlaku untuk seluruh pembelian yang memakai saldo bersama. Original Owner dapat mengubah batas atau menghapusnya (Unlimited).
- Semua harga, pendapatan, dan batas waktu ekonomi wajib ditentukan dalam tabel spec sebelum implementasi.

## 6. Dunia / Map

### Plot server
- Satu server menyediakan 4 plot persisten.
- Sesuai D-008, plot pemain dimulai kosong: tidak ada dekorasi, bangunan, atau tanaman yang sudah ditempatkan ketika pemain pertama kali masuk.
- Sesuai D-009 dan D-010, pemain baru menerima Starter Kit gratis sebagai item inventori: 1 Shovel permanen, 10 Watering Can, 1 Pupuk, 2 Farm Tile, 1 Trowel permanen, 10 Benih Wortel, 1 Kursi Kayu, dan 1 Lampu Taman. Item tidak otomatis ditempatkan; kondisi plot kosong tidak berarti inventori kosong.
- Plot tetap terikat pada Original Owner, termasuk ketika pemilik sedang offline.
- Pemain yang diundang dapat berpindah dari plot miliknya sendiri ke plot pengundang; plot asalnya menjadi tersedia bagi pemain lain.
- Original Owner adalah pemilik permanen plot.
- Active Owner adalah pemegang kendali aktif saat sesi berlangsung. Jika Active Owner terputus, kendali berpindah ke anggota yang memenuhi aturan transfer; ketika Original Owner kembali, kendali kembali kepadanya. Urutan pemilihan pengganti **BELUM DIPUTUSKAN**.
- Hak Build multiplayer mengikuti D-006: Original Owner dan Active Owner memiliki hak pengelolaan penuh; anggota hanya dapat memasang objek dari inventori sendiri serta memindahkan/menyimpan objek miliknya sendiri. Anggota tidak dapat mengubah objek milik pemain lain atau mengelola hak anggota.

### Stage dan ekspansi
| Stage | Ukuran plot |
|---|---:|
| 1 | 80 × 80 |
| 2 | 160 × 160 |
| 3 | 240 × 240 |
| 4 | 320 × 320 |

- Setiap upgrade stage menambah area: +40 ke kiri, +40 ke kanan, +80 ke belakang, dan +0 ke depan.
- Objek yang sudah ditempatkan tetap pada posisi tetap saat plot diperluas.
- Harga, syarat unlock, dan batas waktu upgrade **BELUM DIPUTUSKAN**.

### Struktur pondasi dan scenery plot (D-096)
- Keempat plot menggunakan **template pondasi yang identik**. Kesamaan ini mencakup ukuran dan bentuk pondasi, kontur serta elevasi lahan yang dapat dibangun, batas Build, entrance, titik spawn, posisi elemen lingkungan permanen, dan struktur ekspansi.
- Variasi visual ant plot hanya boleh diterapkan pada **scenery kosmetik di luar batas Build**. Contoh: siluet bukit/tebing latar, pepohonan latar, air terjun atau aliran air dekoratif di kejauhan, dan vegetasi latar.
- Scenery luar batas Build bersifat statis dan tidak dapat ditempatkan, dipindahkan, dihapus, atau diedit oleh pemain.
- Scenery tidak memiliki collision atau interaksi yang memengaruhi penempatan objek, navigasi, farming, pertumbuhan, cuaca, Mutation, atau ekonomi. Implementasi visual wajib menjaga area Build dan jalur pemain tetap bebas dari konflik collision.
- Perbedaan scenery tidak boleh memberikan keuntungan atau kerugian gameplay apa pun. Semua plot harus setara secara fungsional.
- Layout dan koordinat objek pemain disimpan relatif terhadap template plot yang sama. Perpindahan plot atau pergantian sesi tidak boleh menggeser, menghapus, atau mengubah objek pemain.
- Variasi scenery adalah kosmetik saja; tidak mengubah pondasi, batas Build, kontur/elevasi area yang dapat dibangun, entrance, spawn, atau transformasi ekspansi.
- Detail jumlah variasi scenery, tema visual tiap plot, dan asetnya **BELUM DIPUTUSKAN**.

### Tile, dekorasi, bangunan, dan tanaman
- Farm Tile dan Build Tile masing-masing menempati footprint **4×4 sel grid**. Satu sel berukuran 4×4 studs, sehingga footprint satu tile adalah **16×16 studs** dan menggunakan **grid placement** (D-099).
- Kapasitas tile mengikuti luas geometris plot dengan footprint setiap tile **16×16 studs**. Kapasitas maksimum gabungan Farm Tile dan Build Tile untuk setiap stage ditetapkan sebagai berikut (D-099, D-100):

| Stage | Ukuran plot | Susunan posisi tile | Kapasitas maksimum gabungan |
|---|---:|---:|---:|
| 1 | 80×80 studs | 5×5 | 25 |
| 2 | 160×160 studs | 10×10 | 100 |
| 3 | 240×240 studs | 15×15 | 225 |
| 4 | 320×320 studs | 20×20 | 400 |

- Kapasitas adalah jumlah gabungan Farm Tile dan Build Tile, bukan kapasitas terpisah untuk masing-masing jenis. Pemain bebas menentukan komposisi keduanya.
- Tidak ada batas jumlah tile tambahan yang lebih rendah dari kapasitas geometris tersebut. Batas aktual tetap mengikuti ukuran plot, posisi grid yang valid, dan aturan Hybrid Collision.
- Kapasitas merupakan maksimum, bukan target yang wajib dipenuhi pemain.
- Farm/Build Tile harus dibeli dan masuk inventori terlebih dahulu sebelum ditempatkan.
- **Tanaman:** menggunakan free placement dan wajib ditempatkan di area Farm Tile. Tanaman tidak mengikuti grid tile; posisinya bebas selama berada di area Farm Tile yang sesuai.
- **Bangunan:** menggunakan free placement dan wajib ditempatkan di area Build Tile. Bangunan tidak mengikuti grid tile; posisinya bebas selama berada di area Build Tile yang sesuai.
- **Dekorasi:** menggunakan free placement dan dapat ditempatkan di mana saja di dalam area plot, tanpa membutuhkan Farm Tile maupun Build Tile.
- Satu Farm Tile dapat menampung banyak tanaman dan satu Build Tile dapat menampung banyak bangunan. Tile merupakan area penempatan berdasarkan kategori, bukan slot untuk satu objek.
- Pemain dapat mengaktifkan atau menonaktifkan **Snap to Grid** sebagai bantuan opsional untuk penempatan objek free placement.
- Rotasi objek menggunakan interval **90°** sebagai aturan awal.
- Persyaratan berada di area tile yang sesuai adalah validasi kategori penempatan dan terpisah dari aturan tabrakan. Aturan tabrakan menggunakan **Hybrid Collision**: tile tidak boleh overlap dengan tile lain tetapi tidak memblokir objek di atasnya; bangunan/objek Solid tidak boleh overlap dengan Solid atau Detail; tanaman/dekorasi Detail boleh overlap dengan Detail lain tetapi tidak dengan Solid.
- Setiap asset yang dapat ditempatkan wajib memiliki profil tabrakan dan bounding volume.
- Batas area penempatan, batas jumlah objek, pemindahan, penyimpanan, serta perilaku objek saat ekspansi plot masih memerlukan detail lanjutan.


### Roster tanaman reguler (D-064)
Roster tanaman reguler saat ini terdiri dari 21 tanaman setelah Starfruit ditambahkan ke Legendary melalui D-081. D-064 adalah keputusan roster awal 20 tanaman; tabel ini mencerminkan roster terkini dan bukan mengubah catatan historis D-064.

| Tier | Tanaman | Jumlah |
|---|---|---:|
| Common | Carrot, Daisy, Strawberry, Lettuce | 4 |
| Uncommon | Tulip, Blueberry, Bell Pepper, Mint | 4 |
| Rare | Sunflower, Watermelon, Lavender, Peony | 4 |
| Epic | Orchid, Dragonfruit, Firefly Mushroom | 3 |
| Legendary | Wisteria, Sakura, Starfruit | 3 |
| Mystic | Starflower, Aurora Rose, Stardust Willow | 3 |
| **Total** | **21 tanaman** | **21** |

- Tanaman event berada di luar roster reguler.
- D-064 menetapkan roster awal 20 tanaman; D-081 menambahkan Starfruit sehingga roster reguler kini berjumlah 21.
- Harga bibit individual boleh berbeda antar tanaman dalam tier yang sama. Balancing ekonomi aktif dicatat pada D-065, D-076, D-077/D-080, D-079/D-080, D-082, dan D-083 sesuai tier.
- Parameter perolehan, season affinity, kebutuhan air/panas/dingin, serta detail visual final masih BELUM DIPUTUSKAN.

#### Efek gameplay klasifikasi Matahari (D-069)

| Kategori | Efek Terang (Sunny) | Efek Teduh (Cloudy/Misty) |
|---|---|---|
| **Sun love** | Tumbuh 1,15×, chance buah besar | Tumbuh 0,85× |
| **Normal** | Tumbuh 1,0× | Tumbuh 1,0× |
| **Sun sensitive** | Tumbuh 0,85×, hasil/ukuran 0,85×; Status Sunbleached setelah 10m | Tumbuh 1,10× (saat Cloudy/Misty) |

**Sunbleached:** Pertumbuhan 0,65×, hasil/ukuran 0,70×. Pulih setelah 10m teduh/hujan atau Greenhouse.

#### Audit integrasi Common dan koreksi D-071 (D-074)

- **Rest** hanya akibat musim tidak cocok. Aturan status dingin gabungan yang sementara bernama Frozen, efeknya, dan item Heater masih memerlukan audit. Status dingin tidak membunuh tanaman; nama final Frozen belum ditetapkan.
- Water love: Overwatered di atas 120% WaterLevel max. Strawberry: 4.800; Lettuce: 3.600. Carrot/Daisy mengikuti threshold normal (1.000/2.000).
- Urutan: Growth = Base × Weather × Environmental; Size = Base × Sun × Heat × Cold × Air × Bloom (cap 2,0×); Yield = Base × Heat × Air × Overwatered. Ukuran dan jumlah instance batch dikunci saat spawn; modifier jumlah dievaluasi pada spawn (D-085), sedangkan penalti yang secara eksplisit berlaku saat panen diterapkan saat panen. Yield dibulatkan ke bawah, minimum 1.

#### Efek gameplay klasifikasi Udara (D-073)

| Kategori | Ruang Kosong (2 studs) | Area Sempit (ada objek) |
|---|---|---|
| **Air love** | Jumlah buah 1,15×, ukuran 1,10× | Jumlah buah 0,80×, ukuran tidak berubah |
| **Normal** | Tidak terpengaruh | Tidak terpengaruh |

Objek yang memengaruhi: tanaman lain dan bangunan. Dekorasi tidak dihitung.
Berlaku fase semi-dewasa sampai dewasa. Ukuran dan jumlah instance batch dikunci saat spawn; modifier jumlah dievaluasi pada titik spawn (D-085).
Di Greenhouse efek Air love dimatikan total.

#### Efek gameplay klasifikasi Air (D-072)

| Kategori | Saat WaterLevel Ideal | Saat Overwatered |
|---|---|---|
| **Water love** | Tumbuh 1,25× | +20% threshold, Tumbuh 0,50× |
| **Normal** | Tumbuh 1,0× | Tumbuh 0,50× |
| **Water sensitive** | Tumbuh 1,0× | Tumbuh 0,50×, ukuran 0,80× |

Status Overwater: pertumbuhan dan produksi buah 0,75×; ukuran buah baru 1,00×; pulih ketika WaterLevel kembali ke rentang toleransi tanaman (D-107). Tidak ada kematian.

#### Efek gameplay klasifikasi Dingin (D-071)

| Kategori | Efek Kondisi Dingin (Frost/Blizzard/Winter) | Risiko Rest/Beku |
|---|---|---|
| **Cold love** | Tumbuh 1,25×, ukuran/yield 1,10× | Kebal |
| **Normal** | Tumbuh 1,0×, ukuran/yield 1,0× | Normal |
| **Cold sensitive** | Tumbuh 0,50×, ukuran 0,75× | Efek status dingin non-terminal masih diaudit; tidak menyebabkan kematian |

Status Rest dipicu paparan dingin. Pulih via Season Pill, Greenhouse, atau musim cocok.

#### Efek gameplay klasifikasi Panas (D-070)

| Kategori | Efek Kondisi Panas (Heatwave/Aura Heat) | Risiko Overheat |
|---|---|---|
| **Heat love** | Tumbuh 1,25×, ukuran/yield 1,10× | Kebal |
| **Normal** | Tumbuh 1,0×, ukuran/yield 1,0× | Normal |
| **Heat sensitive** | Tumbuh 0,75×, ukuran 0,90× | Overheat setelah 5 menit Heatwave berturut-turut (D-106); tidak menyebabkan kematian |
| **Extremely heat sensitive** | Tumbuh 0,50×, ukuran 0,75× | Overheat setelah 3 menit Heatwave berturut-turut (D-106); tidak menyebabkan kematian |

Status Overheat khusus dari Heatwave. Variant Heat memberi Heatstrike, bukan Overheat.

#### Klasifikasi lingkungan tanaman Common (D-068)

Setiap tanaman memiliki klasifikasi Matahari, Panas, Dingin, Air, dan Udara. Efek gameplay tiap klasifikasi masih dibahas terpisah.

| Tanaman | Matahari | Panas | Dingin | Air | Udara | WaterLevel max |
|---|---|---|---|---|---|---:|
| Carrot | Normal | Heat sensitive | Cold love | Water normal | Air normal | 1.000 |
| Daisy | Sun love | Heat normal | Cold normal | Water normal | Air normal | 2.000 |
| Strawberry | Normal | Heat normal | Cold love | Water love | Air normal | 4.000 |
| Lettuce | Sun sensitive | Heat sensitive | Cold love | Water love | Air love | 3.000 |

Jika WaterLevel melampaui toleransi tanaman, statusnya menjadi Overwatered. Pemulihan mengikuti D-013.

#### Balancing awal tanaman Common (D-065)
Balancing ini disetujui untuk konsep, bukan spec implementasi.

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil per panen | Harga jual |
|---|---:|---:|---:|---:|
| Carrot | Single Harvest | 100 LC | 1 menit | 1 carrot | 150 LC |
| Daisy | Single Harvest | 150 LC | 3 menit | 1 bunga | 200 LC |
| Strawberry | Repeat Harvest | 300 LC | 4 menit | 6 buah | 45 LC/buah |
| Lettuce | Single Harvest | 120 LC | 2 menit | 1 kepala | 200 LC |

- Strawberry memiliki 10 panen total, termasuk panen pertama dan 9 panen ulang. Regrow 3 menit; waktu hingga panen ke-10 adalah 31 menit.
- Opsi 8 buah Strawberry per panen belum dipilih; nilai baseline saat ini 6 buah.
- Simulasi total pendapatan / modal bibit / keuntungan: Carrot 150 / 100 / 50 LC; Daisy 200 / 150 / 50 LC; Strawberry 2.700 / 300 / 2.400 LC; Lettuce 200 / 120 / 80 LC.
- Simulasi belum memasukkan biaya perawatan, Mutation, Variant, atau bonus cuaca.

#### Balancing tanaman Uncommon (D-076)

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil/Panen | Total panen | Regrow | Jual/Buah |
|---|---|---:|---:|---:|---:|---:|---:|
| Tulip | Single | 500 LC | 8 min | 1 bunga | 1 | - | 800 LC |
| Blueberry | Multi | 800 LC | 10 min | 8 buah | 10 | 6 min | 130 LC |
| Bell Pepper | Multi | 1.500 LC | 12 min | 6 buah | 8 | 8 min | 280 LC |
| Mint | Single | 400 LC | 6 min | 6 daun | 1 | - | 300 LC |

#### Balancing tanaman Epic (D-079/D-080, diperbarui D-109)

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil/Panen | Total panen | Regrow | Jual/Buah |
|---|---|---:|---:|---:|---:|---:|---:|
| Orchid | Multi | 4.500 LC | 25 menit | 1 bunga | 10 | 15 menit | 4.500 LC/bunga |
| Dragonfruit | Multi | 6.000 LC | 30 menit | 6 buah | 10 | 12 menit (ASUMSI) | 900 LC/buah |
| Firefly Mushroom | Multi | 3.200 LC | 20 menit | 3 buah | 8 | 12 menit | 2.000 LC/buah |

#### Balancing tanaman Rare (D-080, diperbarui D-109)

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil/Panen | Total panen | Regrow | Jual/Buah |
|---|---|---:|---:|---:|---:|---:|---:|
| Sunflower | Single | 2.500 LC | 15 menit | 1 bunga | 1 | - | 3.500 LC/bunga |
| Watermelon | Multi | 3.000 LC | 18 menit | 3 buah | 10 | 10 menit | 800 LC/buah |
| Lavender | Multi | 2.000 LC | 12 menit | 5 bunga | 6 | 8 menit | 400 LC/daun |
| Peony | Multi | 3.500 LC | 20 menit | 3 bunga | 8 | 12 menit | 1.800 LC/bunga |

#### Balancing tanaman Mystic (D-083, diperbarui D-109)

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil/Panen | Total panen | Regrow | Jual/Buah |
|---|---|---:|---:|---:|---:|---:|---:|
| Starflower | Multi | 250.000 LC | 90 min | 1 bunga | 12 | 25 min | 40.000 LC |
| Aurora Rose | Multi | 300.000 LC | 100 min | 1 bunga | 12 | 30 min | 52.000 LC |
| Stardust Willow | Multi | 350.000 LC | 120 min | 6 bunga | 6 | 20 min | 750 LC |

#### Balancing tanaman Legendary (D-082, diperbarui D-109)

| Tanaman | Pola panen | Bibit | Tumbuh awal | Hasil/Panen | Total panen | Regrow | Jual/Buah |
|---|---|---:|---:|---:|---:|---:|---:|
| Wisteria | Multi | 10.000 LC | 45 menit | 6 bunga | 8 | 15 menit | 1.000 LC/bunga |
| Sakura | Multi | 5.000 LC | 60 menit | 10 bunga | 8 | 20 menit | 250 LC/bunga |
| Starfruit | Multi | 8.000 LC | 40 menit | 8 buah | 10 | 12 menit | 1.000 LC/buah |

Catatan D-109: Mint tetap Single Harvest; kuantitas hasilnya diperbarui menjadi 6 daun per panen.

#### Catatan historis balancing Uncommon D-066

Tabel dan simulasi D-066 telah digantikan oleh balancing terbaru D-076. D-066 tetap tercatat sebagai riwayat keputusan di `DECISIONS.md`, tetapi tidak digunakan sebagai parameter ekonomi aktif. Gunakan tabel **Balancing tanaman Uncommon (D-076)** di atas.

## 7. UI / UX

Prinsip:
- Santai, bersih, mudah dipahami, dan tidak membebani pemain dengan angka.
- Kontrol penempatan objek harus nyaman untuk mouse dan layar sentuh.
- Informasi ekonomi ditampilkan seperlunya; dekorasi dan kebun menjadi fokus visual.

UI yang dibutuhkan secara konseptual:
- HUD Life Coin.
- Menu build/dekorasi dan inventori tile.
- Mode penempatan, rotasi, konfirmasi, dan pemindahan objek.
- Panel anggota plot dan undangan.
- Panel Shared Savings dan Spending Limit.
- Panel stage/ekspansi plot.
- UI farming: tanaman, status pertumbuhan, alat penyiraman, dan panen (detail **BELUM DIPUTUSKAN**).
- Menu informasi tanaman (D-029) untuk memeriksa kondisi tanaman. Daftar informasi, susunan panel, cara membuka, dan interaksi final masih **BELUM DIPUTUSKAN**.

## 8. Monetisasi

- Strategi monetisasi: **BELUM DIPUTUSKAN**.
- Batas desain: pemain gratis tetap dapat menikmati dekorasi dan progres utama. Monetisasi tidak boleh membuat aktivitas inti terasa wajib membayar.

## 9. Cakupan per fase

- **Discovery (Fase 0):** visi santai-dekoratif telah dikonfirmasi; lengkapi referensi, target pemain, dan batas pengalaman.
- **Konsep & GDD (Fase 1):** tetapkan core loop, aturan penempatan/dekorasi, farming minimum, dan ekonomi dasar.
- **Vertical Slice (Fase 2):** usulkan satu loop kecil yang mendukung identitas dekorasi-first. Rincian fitur dan FEAT akan ditetapkan setelah Fase 1.
- **Produksi (Fase 3+):** greenhouse, pupuk, musim, cuaca, bank lanjutan, dan sistem sosial yang lebih luas hanya masuk setelah prioritas dan scope disetujui.

## 10. Glosarium

| Istilah | Arti | Nama di kode |
|---|---|---|
| Plot | Area kebun milik satu Original Owner | `Plot` |
| Original Owner | Pemilik permanen plot | `OriginalOwner` |
| Active Owner | Anggota yang memegang kendali aktif plot saat sesi | `ActiveOwner` |
| Farm Tile | Area pertanian berukuran 16×16 studs (4×4 sel grid) | `FarmTile` |
| Build Tile | Area pembangunan berukuran 16×16 studs (4×4 sel grid) | `BuildTile` |
| Decoration | Objek dekorasi yang tidak membutuhkan tile | `Decoration` |
| Life Coin | Mata uang utama pemain | `LifeCoin` |
| Shared Savings | Saldo bersama yang dimiliki plot | `SharedSavings` |
| Spending Limit | Batas pengeluaran mingguan dari Shared Savings | `SpendingLimit` |
| Watering Can | Alat penyiraman tanaman | `WateringCan` |
| Crop | Jenis tanaman | `Crop` |
| Harvest | Hasil panen | `Harvest` |

## 11. Risiko & pertanyaan terbuka

1. Bagaimana batas area penempatan, validasi tabrakan, batas jumlah objek, dan aturan pemindahan/penyimpanan objek?
2. Apa yang terjadi pada dekorasi/tile jika stage plot berubah atau objek berada di luar area aktif?
3. Siapa yang menjadi Active Owner jika Original Owner offline dan beberapa anggota memiliki hak yang sama?
4. Bagaimana undangan, keluar plot, kick, dan pergantian anggota memengaruhi inventori serta Shared Savings?
5. Apakah saldo Shared Savings dapat diisi semua anggota atau hanya peran tertentu?
6. Apakah pembelian dapat memilih saldo pribadi atau Shared Savings setiap transaksi?
7. Apa aktivitas farming minimum yang tetap menyenangkan tanpa menggeser fokus utama dekorasi?
8. Apa jenis tanaman, waktu tumbuh, hasil panen, harga bibit, dan harga jual?
9. Apakah greenhouse, pupuk, musim, dan cuaca diperlukan untuk rilis awal atau ditunda?
10. Apa referensi game, target perangkat, strategi monetisasi, dan target panjang sesi?
11. Berapa kapasitas/konsumsi/refill Watering Can dan bagaimana 10 unit kit dihitung?
12. Berapa besar percepatan Pupuk, berapa kali dapat digunakan, dan apakah efeknya menumpuk?
13. Kapan Starter Kit diberikan dan apakah ada kebijakan pemberian ulang setelah reset akun?

### D-075 · Klasifikasi lingkungan tanaman Uncommon
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Roster: Tulip, Blueberry, Bell Pepper, Mint.
- Klasifikasi:
  - **Tulip:** Matahari Sun love; Panas Heat normal; Dingin Cold love; Air Water normal; Udara Air normal; WaterLevel maksimum 2.000.
  - **Blueberry:** Matahari Normal; Panas Heat sensitive; Dingin Cold love; Air Water love; Udara Air love; WaterLevel maksimum 4.000.
  - **Bell Pepper:** Matahari Sun love; Panas Heat love; Dingin Cold sensitive; Air Water normal; Udara Air normal; WaterLevel maksimum 3.000.
  - **Mint:** Matahari Normal; Panas Heat sensitive; Dingin Cold love; Air Water normal; Udara Air love; WaterLevel maksimum 2.000.
- Efek gameplay mengikuti kategori yang telah ditetapkan di D-069 sampai D-073.
- D-075 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.
