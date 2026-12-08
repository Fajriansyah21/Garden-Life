# PRD: Musim Winter (Garden Life - First Release)

## 1. Tujuan
Musim Winter berlangsung 30 hari in-game (180 jam real-time). Fokus: Silent Snow, kebekuan, perlindungan tanaman, dan efisiensi bahan bakar.

## 2. Kalender & Musim
- Durasi: 30 hari in-game.
- Transisi: Soft Transition hari 28–30 (preview visual 20% Spring).
- Status Tanaman: Tanaman tidak tahan dingin masuk fase Rest saat suhu/musim tidak cocok.

## 3. Roster Cuaca Winter
| Cuaca | Bobot | Durasi | Efek Utama |
|---|---:|---|---|
| Sunny | 35 | 20 menit | Baseline sejuk, cerah |
| Overcast | 20 | 10 menit | Mendung dingin |
| Snowfall | 15 | 10 menit | Salju tenang |
| Heavy Snow | 10 | 10 menit | Salju menumpuk di plot |
| Frost | 10 | 10 menit | Mulai hari 25-30, status Frosted |
| Freezing Rain | 6 | 10 menit | Hujan es |
| Blizzard | 4 | 10 menit | Badai salju (event khusus) |

- Blizzard adalah event server-wide (14 studs, risiko Uprooted/Frozen).
- Cuaca tidak mengulang dirinya sendiri secara langsung.

## 4. Mekanik Salju & Frozen
- Heavy Snow & Blizzard menaruh tumpukan salju di plot aktif.
- Salju >2 hari = status **Frozen** (pertumbuhan 0×; freeze total, bukan mati).
- **Snow Shovel**: membersihkan salju dalam radius 8 studs, hasilkan **Snow Block**.
- **Snow Block**: dekorasi, rumah salju, bola salju, atau dilelehkan jadi air.

## 5. Blizzard (Event Ekstrem)
- Event mendatangi plot aktif satu per satu (radius 14 studs).
- Plot kosong & Greenhouse kebal.
- Tanaman dalam radius: Uprooted (muda, 30%), Frozen (menengah/dewasa, 50%).
- Mutation Glacial mengikuti Continuous Roll 0,1% per buah eligible per tick selama Blizzard (D-114). Mutation lama bernama Blizzard pada tabel sebelumnya tidak termasuk roster Mutation Winter yang sedang dibahas dan perlu direkonsiliasi dalam audit PRD.
- Uprooted menyimpan progres/Mutation/Variant, ditanam ulang pakai Trowel.

## 6. Heater & Bahan Bakar
- Fasilitas plot, maksimal 2/plot.
- Radius 10 studs, kebal Frozen/Frosted.
- Kapasitas 500 unit. Konsumsi 0,5 unit/tick (8 jam 20 menit real-time saat penuh).
- Nilai Bahan: Daun (1), Tanaman Mati (5-20), Kayu (50).
- Bonus **Hot Embers**: tanaman mati memberi 1,5× durasi panas.

## 7. Mutation Winter
| Mutation | Sumber | Mekanisme | Peluang baseline | Rarity tier | Mutation Value |
|---|---|---|---:|---|---:|
| Snow | Snowfall | Continuous Roll | **2,5%/tick** | Common | **+1,5** |
| Rosy | Alpenglow | Continuous Roll | **0,75%/tick** | Rare | **+3,5** |
| Chill | Frost | Continuous Roll | **1,0%/tick** | Uncommon | **+2,5** |
| Icicle | Freezing Rain | Continuous Roll | **0,5%/tick** | Epic | **+4,5** |
| Glacial | Blizzard | Continuous Roll | **0,1%/tick** | Legendary | **+6,0** |

- Semua roll dilakukan per buah eligible setiap tick selama cuaca sumber aktif (D-114); 1 tick = 30 detik.
- Glacial adalah Mutation langka yang berdiri sendiri, bukan evolusi Icicle.
- Peluang baseline dan rarity tier pada tabel ditetapkan melalui D-115. Semua roll dilakukan per buah eligible setiap tick selama cuaca sumber aktif; 1 tick = 30 detik.
- Greenhouse tetap kebal terhadap Mutation yang bersumber dari cuaca.
- Mutation Value ditetapkan melalui D-116 dan bersifat aditif mengikuti D-101.
- Visual identity dan efek gameplay seluruh Mutation Winter masih BELUM DIPUTUSKAN.
- Jika satu buah memiliki kelima Mutation Winter sekaligus, total Mutation Value Winter adalah +18,0 sebelum Variant Factor; dampak akumulasi lintas musim terhadap inflasi Life Coin masih perlu diaudit.
- Catatan cakupan: roster cuaca pada bagian 3 masih memuat Heavy Snow dan belum memuat Alpenglow. Roster tersebut belum direvisi oleh D-115 dan harus direkonsiliasi melalui keputusan roster terpisah.

## 8. Ekonomi
- Tier benih: Common (100) s/d Mystic (250.000).
- Season Pill: 80% harga jual buah dewasa.
- Heater & bahan bakar: Beli di shop event atau tebang pohon/kumpulkan daun.

## 9. Kriteria Penerimaan
1. Winter 30 hari in-game dengan Soft Transition.
2. Mekanik Snow Accumulation + Snow Shovel + Frozen fungsional.
3. Blizzard (Event) mendatangi plot aktif sesuai aturan radius/Mutation.
4. Heater beroperasi dengan durasi/bonus bahan bakar yang benar.
5. Tanaman tidak mati langsung akibat Blizzard/Frost.
6. Status label Rest (bukan Dormant).
7. Tidak ada spec berstatus READY.
