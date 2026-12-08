# PRD: Musim Autumn (Garden Life - First Release)

**Status dokumen:** DRAFT · Arah roster direvisi melalui D-112  
**Terakhir diperbarui:** 2026-12-06

## 1. Tujuan
Autumn berlangsung 30 hari in-game. Identitas musim berfokus pada Cozy Harvest, pembersihan daun, pengolahan bahan organik, serta suasana hangat dan berwarna melalui Golden Hour dan Rainbow.

## 2. Kalender
- Durasi Autumn: **30 hari in-game**.
- Soft Transition hari 28–30: preview visual musim berikutnya 20%, tanpa efek gameplay musim depan (aturan kalender yang sudah ada).
- Tidak ada event Frost pada Autumn. Frost hari 25–27, peluang 10% per pemilihan cuaca, dan durasi 10 menit dihapus dari desain Autumn melalui D-112.
- Klasifikasi toleransi dingin tetap tersedia untuk sistem Winter sesuai D-071; klasifikasi tersebut tidak menjadi trigger cuaca Autumn.
- Status Frosted tidak digunakan sebagai status Autumn. Frosted telah digabungkan ke jalur Frozen sesuai D-104.

## 3. Roster cuaca Autumn
| Cuaca | Mutation | Peluang baseline Mutation | Bobot cuaca | Durasi episode |
|---|---|---:|---:|---:|
| Sunny | Tidak ada | - | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN |
| Cloudy | Tidak ada | - | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN |
| Windy | Tidak ada | - | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN |
| Rainy | Wet | 2,5%/tick | BELUM DIPUTUSKAN | 2,5%/tick |
| Rainy | Flooded | 2,5%/tick (Evolution) | BELUM DIPUTUSKAN | 2,5%/tick |
| Leaffall | Fall | **0,5%/tick** | BELUM DIPUTUSKAN | **+3,5** |
| Golden Hour | Shiny | **1,0%/tick** | BELUM DIPUTUSKAN | **+4,0** |
| Rainbow | Prismatic | **0,25%/tick** | BELUM DIPUTUSKAN | **+6,0** |

Aturan roster:
- Roster Autumn tidak mencakup Drizzle, Misty, atau Frost.
- Drizzle dan Misty tetap dapat digunakan sebagai definisi Shared Weather untuk musim lain. Keberadaannya di Shared Weather Spec tidak berarti keduanya muncul pada Autumn.
- Bobot lama D-054 (35/20/15/10/8/7/5) tidak berlaku karena roster berubah. Jangan menyalin bobot atau durasi lama ke roster baru.
- Cuaca tidak mengulang dirinya sendiri langsung hanya jika aturan tersebut tetap berlaku setelah audit scheduler; detail scheduler perlu diverifikasi terhadap sistem cuaca global.
- 1 tick = 30 detik, mengikuti sistem waktu yang sudah berlaku.
- Peluang Fall adalah 0,5% per buah eligible per tick. Peluang kumulatif tidak ditetapkan di dokumen ini karena durasi episode Leaffall belum ditentukan.

## 4. Mutation Autumn
| Mutation | Sumber | Peluang baseline | Rarity | Mutation Value | Status |
|---|---|---:|---|---:|---|
| Wet | Rainy | BELUM DIPUTUSKAN | Mengikuti audit global | +1,5 sesuai model universal yang sudah ditetapkan | Perlu rekonsiliasi peluang Autumn |
| Flooded | Rainy, evolusi Wet → Flooded | BELUM DIPUTUSKAN | Mengikuti audit global | +2,5 sesuai model universal yang sudah ditetapkan | Perlu rekonsiliasi peluang Autumn |
| Fall | Leaffall | 0,5%/tick | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN | Baseline peluang diberikan pemilik |
| Shiny | Golden Hour | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN | Parameter belum ditetapkan |
| Prismatic | Rainbow | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN | BELUM DIPUTUSKAN | Parameter belum ditetapkan |

Catatan:
- Wet +1,5 dan Flooded +2,5 mengikuti nilai universal yang sudah ditetapkan pada model Mutation Value; pencantuman nilai tidak menetapkan peluang Autumn.
- D-086 menetapkan Wet sebagai Mutation universal dari cuaca yang diklasifikasikan basah. Namun, tabel Autumn terbaru menandai peluang Wet Rainy sebagai belum ditetapkan. Angka Autumn harus direkonsiliasi sebelum implementasi; jangan menganggap peluang lama otomatis final.
- Peluang Flooded lama pada Shared Weather Spec tidak otomatis menjadi peluang Flooded Autumn. Aturan evolusi dan urutan evaluasi tetap harus mengikuti keputusan Mutation yang berlaku setelah rekonsiliasi.
- Fall dievaluasi per buah eligible selama Leaffall. Detail eligibility, evaluasi per tick, dan aturan plot aktif mengikuti fondasi universal Mutation.
- Shiny dan Prismatic belum memiliki aturan evaluasi, rarity, nilai, efek, maupun batas khusus.
- **Prismatic Mutation berbeda dari Variant Rainbow.** Prismatic dicatat sebagai Mutation dan tidak boleh memakai Variant Factor Rainbow. Visual dan ekonomi keduanya harus dibedakan sebelum balancing.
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
- Harga jual Mutation Autumn belum lengkap sampai seluruh Mutation Value dan aturan Prismatic/Rainbow diselesaikan.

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
4. Bobot cuaca dan durasi episode tetap ditandai BELUM DIPUTUSKAN sampai disetujui.
5. Fall menggunakan baseline 0,5% per buah eligible per tick dan Mutation Value +3,5.
6. Peluang baseline Autumn mengikuti D-113: Wet 2,5%/tick; Flooded 2,5%/tick sebagai evolusi bersyarat; Fall 0,5%/tick; Shiny 1,0%/tick; Prismatic 0,25%/tick.
7. Prismatic Mutation tidak diperlakukan sebagai Variant Rainbow.
8. Sistem Leaf Accumulation tetap konsisten dengan aturan yang dipertahankan.
9. Tidak ada mekanik tanaman mati, poin kompos tanaman mati, atau Revive Robux yang tersisa sebagai aturan aktif.
10. Tidak ada spec yang dinaikkan menjadi READY.
