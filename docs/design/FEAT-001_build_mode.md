# FEAT-001 · Build Mode & Hybrid Placement

| Field | Isi |
|---|---|
| Status | DRAFT |
| Versi | v1.6 |
| Prioritas | Must |
| Fase | 2 Vertical Slice (usulan; scope fase menunggu persetujuan pemilik) |
| Penulis | ChatGPT |
| Disetujui oleh | |
| Bergantung pada | D-003, D-004, D-005, D-006, D-007, D-098, D-099, D-100 |
| Perkiraan biaya | Belum dinilai Codex |

## 1. Tujuan pemain

Pemain dapat menata kebunnya dengan memasang, memindahkan, dan menyimpan tile, bangunan, tanaman, serta dekorasi secara intuitif. Sistem memberi struktur pada tile, tetapi tetap memberi kebebasan kreatif untuk objek kebun.

## 2. Aturan

### 2.1 Memasuki Build Mode
1. Pemain membuka Build Mode melalui tombol Build.
2. Build Mode menampilkan kategori inventori: Tiles, Decorations, Buildings, dan Plants.
3. Pemain hanya dapat melakukan perubahan pada plot yang sedang aktif dan jika server mengizinkan hak Build untuk pemain tersebut.
4. Saat Build Mode aktif, interaksi gameplay yang dapat mengubah objek yang sedang diedit dinonaktifkan untuk pemain tersebut.
5. Menutup Build Mode membatalkan preview yang belum dikonfirmasi dan mempertahankan seluruh perubahan yang sudah berhasil disimpan.

### 2.2 Memilih dan memasang objek
1. Pemain memilih objek yang jumlahnya tersedia di inventori.
2. Sistem membuat placement preview lokal. Preview tidak dianggap sebagai objek dunia yang tersimpan.
3. Pemain menggerakkan preview dengan mouse atau input sentuh.
4. Farm Tile dan Build Tile menggunakan grid placement 4×4 sel. Setiap sel berukuran 4×4 studs, sehingga footprint satu tile adalah 16×16 studs (D-099).
5. Tanaman menggunakan free placement dan wajib berada di area Farm Tile. Posisi tanaman tidak diwajibkan mengikuti grid tile.
6. Bangunan menggunakan free placement dan wajib berada di area Build Tile. Posisi bangunan tidak diwajibkan mengikuti grid tile.
7. Dekorasi menggunakan free placement dan boleh ditempatkan di seluruh area plot tanpa membutuhkan tile.
8. Satu Farm Tile dapat menampung banyak tanaman dan satu Build Tile dapat menampung banyak bangunan. Tile merupakan area penempatan berdasarkan kategori, bukan slot satu objek.
9. Server memvalidasi kategori objek terhadap area tile yang sesuai. Validasi area kategori ini terpisah dari pemeriksaan Hybrid Collision.
10. Snap to Grid merupakan opsi bagi objek free placement. Status ON/OFF dipertahankan selama sesi Build Mode; nilai default awal **ASUMSI: OFF** agar free placement terasa bebas. Saat ON, posisi snap menggunakan kelipatan 4 studs pada bidang horizontal, relatif terhadap origin grid plot yang ditetapkan server.
11. Semua objek dapat diputar dalam interval 90° sesuai D-004. Rotasi preview tidak mengubah data inventori.
12. Preview menampilkan status valid atau tidak valid. Pemain tidak dapat mengonfirmasi preview yang tidak valid.
13. Saat Place ditekan, client mengirim permintaan penempatan. Server memvalidasi ulang hak Build, inventori, batas plot, metadata objek, kesesuaian area kategori, dan collision.
14. Jika validasi server berhasil, server membuat objek pada posisi dan rotasi yang disetujui, menyimpan perubahan layout, lalu mengurangi inventori sebanyak 1.
15. Jika validasi gagal, tidak ada objek yang dibuat dan inventori tidak berubah.

### 2.3 Profil tabrakan (Hybrid Collision, D-005)
Setiap asset yang dapat ditempatkan wajib memiliki satu `PlacementProfile` dan bounding volume yang ditetapkan pada metadata asset.

| Profil | Contoh | Aturan tabrakan |
|---|---|---|
| GroundTile | Farm Tile, Build Tile | Tidak boleh overlap dengan GroundTile lain. Tidak memblokir Solid atau Detail. |
| Solid | Bangunan dan objek besar | Tidak boleh overlap dengan Solid atau Detail. |
| Detail | Tanaman, pot, lampu kecil, ornamen | Boleh overlap dengan Detail lain. Tidak boleh overlap dengan Solid. |

1. Tabrakan dihitung menggunakan bounding volume asset setelah rotasi diterapkan.
2. GroundTile hanya diuji terhadap GroundTile. Tile merupakan area penempatan berdasarkan kategori: tanaman hanya pada Farm Tile dan bangunan hanya pada Build Tile; dekorasi tidak membutuhkan tile. Validasi area kategori ini bukan pemeriksaan collision.
3. Solid diuji terhadap Solid dan Detail.
4. Detail diuji terhadap Solid; Detail tidak diuji terhadap Detail.
5. Asset tanpa PlacementProfile atau bounding volume yang valid tidak dapat ditempatkan.
6. Surface placement (contoh: pot di atas meja) **tidak termasuk** dalam v1. Objek tidak dapat diletakkan di atas objek lain kecuali asset dan aturan surface placement telah disediakan pada fitur terpisah.

### 2.4 Batas plot dan rotasi
1. Seluruh bounding volume objek harus berada di dalam batas area plot aktif.
2. Pemeriksaan batas menggunakan bounding volume setelah rotasi, bukan hanya posisi pivot.
3. Rotasi dilakukan satu langkah 90° per input dan berputar dalam siklus 0°, 90°, 180°, 270°.
4. Objek yang sudah ditempatkan tidak berpindah ketika pemain memulai placement objek baru.
5. Objek yang berada di luar area plot aktif tidak dapat dipindahkan lebih jauh ke luar area.

### 2.5 Move dan Store
1. Pemain memilih objek yang sudah terpasang lalu memilih Move atau Store.
2. Move membuat preview dari objek yang dipilih. Objek asli tetap tersimpan pada posisi lama sampai posisi baru dikonfirmasi.
3. Jika Move dibatalkan atau validasi posisi baru gagal, objek asli tetap berada pada posisi dan rotasi semula.
4. Jika Move berhasil, server mengganti transform objek yang sama dan menyimpan layout. Inventori tidak berubah.
5. Store menghapus objek dari dunia dan mengembalikan 1 item dengan ID yang sama ke inventori pemilik item.
6. Store tidak menghasilkan Life Coin dan tidak menghapus kepemilikan item.
7. Store untuk tanaman yang memiliki state pertumbuhan atau hasil panen **ditunda** sampai aturan farming/inventori tanaman ditetapkan. Pada v1, tanaman hanya dapat dipindahkan jika asset crop ditandai mendukung Move; tidak dapat di-Store melalui Build Mode.

### 2.6 Cancel dan penyimpanan
1. Cancel selama preview placement membatalkan preview tanpa mengubah inventori atau layout.
2. Cancel selama Move membatalkan perpindahan dan mempertahankan objek pada posisi semula.
3. Setiap Place, Move, atau Store yang berhasil merupakan satu operasi server-authoritative dan disimpan ke data layout plot.
4. Tidak ada tombol Delete permanen pada v1. Store adalah jalur pengambilan objek.
5. Undo multi-operasi tidak termasuk v1.
6. Jika pemain keluar saat preview berlangsung, preview dibuang. Jika pemain keluar setelah operasi server berhasil, perubahan tetap tersimpan.

### 2.7 Multiplayer dan keamanan
1. Server menjadi otoritas untuk inventori, hak Build, transform objek, collision, dan penyimpanan layout.
2. Client tidak boleh menentukan sendiri bahwa penempatan berhasil.
3. Server menolak permintaan untuk plot yang bukan plot aktif pemain atau ketika pemain tidak memiliki hak Build.
4. Saat satu objek sedang dipindahkan oleh seorang pemain, server memberi lock sementara pada objek tersebut. Permintaan Move/Store lain untuk objek yang sama ditolak sampai operasi selesai atau lock dilepas.
5. Lock dilepas setelah operasi berhasil, dibatalkan, pemain keluar, atau sesi Build Mode berakhir.
6. Permintaan Place/Move/Store yang dikirim berulang dengan operation ID yang sama hanya boleh diterapkan satu kali.
7. Hak Build mengikuti D-006 dan diperiksa server pada setiap operasi:
   - Original Owner dapat Place, Move, dan Store pada seluruh objek di plot.
   - Active Owner dapat Place, Move, dan Store pada seluruh objek di plot selama memegang kendali aktif.
   - Anggota dapat Place hanya dari inventori miliknya sendiri.
   - Anggota dapat Move atau Store hanya objek dengan `OwnerUserId` yang sama dengan UserId anggota tersebut.
   - Anggota tidak dapat Move atau Store objek milik pemain lain.
   - Anggota tidak dapat mengubah hak anggota plot melalui Build Mode.
8. Untuk operasi Place oleh anggota, server menetapkan `OwnerUserId` pada objek baru berdasarkan identitas pemain yang melakukan pembelian/pemilik item inventori; client tidak boleh mengirim atau mengganti nilai kepemilikan.
9. Untuk Move atau Store, server memeriksa peran pemain dan kepemilikan objek saat operasi diproses, bukan hanya saat UI dibuka.
10. Original Owner tetap memiliki otoritas penuh meskipun bukan Active Owner. Hak Active Owner berlaku selama status Active Owner masih valid; ketika status berpindah, izin langsung mengikuti status baru.

## 3. Data & angka tuning

| Parameter | Nilai | Satuan | Catatan |
|---|---:|---|---|
| Tile grid footprint | 4×4 | sel grid | D-099; satu tile = 16×16 studs |
| Grid cell size | 4×4 | studs | D-007; unit grid dasar pada bidang horizontal |
| Tile world footprint | 16×16 | studs | 4 sel × 4 studs per sel; tetap pada semua Stage |
| Stage 1 tile capacity | 25 | posisi gabungan | 5×5; Farm Tile + Build Tile |
| Stage 2 tile capacity | 100 | posisi gabungan | 10×10; Farm Tile + Build Tile |
| Stage 3 tile capacity | 225 | posisi gabungan | 15×15; Farm Tile + Build Tile |
| Stage 4 tile capacity | 400 | posisi gabungan | 20×20; Farm Tile + Build Tile |
| Tanaman placement area | Farm Tile | kategori area | Free placement di dalam area Farm Tile |
| Bangunan placement area | Build Tile | kategori area | Free placement di dalam area Build Tile |
| Dekorasi placement area | Seluruh plot | kategori area | Free placement tanpa tile |
| Snap interval | 4 | studs | Kelipatan unit grid; origin plot ditetapkan server |
| Rotation step | 90 | derajat | D-004 |
| Rotation states | 4 | orientasi | 0°, 90°, 180°, 270° |
| Snap to Grid default | OFF | boolean | ASUMSI desain, perlu persetujuan |
| Undo history | 0 | operasi | Tidak termasuk v1 |
| Permanent delete | Tidak tersedia | boolean | Gunakan Store |
| Placement preview | 1 | objek aktif per pemain | Mencegah beberapa preview yang membingungkan |
| Object lock | 1 | pemegang lock per objek | Lock hanya saat Move/Store |
| Store refund | 1 | item | Kembali ke inventori pemilik objek tanpa Life Coin |
| Build permission roles | 3 | peran | Original Owner, Active Owner, Member; aturan sesuai D-006 |
| Member object scope | Own objects only | cakupan | Anggota hanya Move/Store objek dengan OwnerUserId miliknya |
| Owner override | Full plot | cakupan | Original Owner dan Active Owner dapat mengelola semua objek |

## 4. Kondisi tepi & kegagalan

- Inventori kosong: tombol Place dinonaktifkan dan UI menampilkan pesan "Item tidak tersedia".
- Preview di luar plot: preview berstatus tidak valid dan Place dinonaktifkan.
- Tanaman di luar area Farm Tile: server menolak placement dan inventori tidak berubah.
- Bangunan di luar area Build Tile: server menolak placement dan inventori tidak berubah.
- Dekorasi tidak memerlukan tile, tetapi tetap wajib berada di dalam batas plot.
- Posisi tile tidak sejajar grid 4-stud: server menolak penempatan.
- Tile dengan footprint bukan 16×16 studs atau metadata grid yang tidak sesuai D-099: asset tidak dapat ditempatkan sampai metadata diperbaiki.
- Kapasitas gabungan Farm Tile dan Build Tile mengikuti Stage aktif: Stage 1 maksimal 25, Stage 2 maksimal 100, Stage 3 maksimal 225, dan Stage 4 maksimal 400. Server menolak penempatan yang melampaui kapasitas Stage aktif dan inventori tidak berubah.
- Collision tidak valid: preview berstatus tidak valid; tidak ada perubahan data.
- Metadata asset tidak lengkap: asset tidak dapat dipilih untuk placement.
- Pemain tidak memiliki hak Build: server menolak permintaan dan UI menampilkan pesan izin.
- Anggota mencoba Move/Store objek pemain lain: server menolak operasi, objek dan inventori tidak berubah.
- Anggota mencoba Place dengan AssetId yang tidak ada di inventori sendiri: server menolak operasi.
- Anggota memalsukan OwnerUserId pada payload: server mengabaikan nilai client dan menggunakan kepemilikan yang tercatat di server.
- Active Owner berubah ketika Build Mode masih terbuka: server memvalidasi ulang peran pada operasi berikutnya; operasi yang tidak lagi diizinkan ditolak.
- Pemain keluar saat preview: preview dibuang tanpa perubahan.
- Pemain keluar setelah server menerima operasi: server menyelesaikan operasi secara atomik atau menolak seluruh operasi; inventori dan layout tidak boleh berada pada kondisi setengah berubah.
- Dua pemain memindahkan objek yang sama: hanya pemegang lock yang dapat menyelesaikan operasi.
- Inventori gagal disimpan: operasi placement tidak boleh dianggap berhasil; server harus menjaga konsistensi layout dan inventori.
- Remote palsu atau data posisi di luar batas: server memvalidasi ulang seluruh field dan menolak permintaan tidak valid.
- Plot diperluas: objek yang sudah ditempatkan tetap pada koordinat dunia semula sesuai D-003; area baru menjadi area placement yang tersedia.
- Tanaman dengan state farming: Store tidak tersedia pada v1; aturan Move perlu mengikuti dukungan asset dan tidak boleh mereset state tanaman.

## 5. Data yang disimpan

### Data layout plot
| Field | Tipe | Keterangan |
|---|---|---|
| PlotId | string | ID plot persisten |
| PlacedObjectId | string | ID unik instance objek |
| AssetId | string | ID asset dari katalog |
| Category | enum | GroundTile / Decoration / Building / Plant |
| Position | Vector3 atau representasi serializable | Posisi dunia yang tervalidasi |
| RotationY | number | Sudut rotasi 0/90/180/270 |
| PlacementProfile | enum | GroundTile / Solid / Detail |
| OwnerUserId | number | Pemilik item, bila item bersifat personal |
| StateData | table | State tambahan objek; tanaman dikelola sistem farming |

### Inventori
- Menyimpan jumlah item berdasarkan AssetId dan pemilik inventori.
- Place mengurangi jumlah 1 hanya setelah server berhasil menyimpan objek.
- Store menambahkan kembali jumlah 1 setelah server berhasil menghapus objek dari layout.
- Move tidak mengubah jumlah inventori.

### Data sesi (tidak persisten)
- BuildModeActive
- ActivePreviewAssetId
- SnapToGridEnabled
- ActiveRotation
- ObjectLockOwner
- OperationId

## 6. UI yang dibutuhkan

1. Tombol Build pada HUD.
2. Panel kategori: Tiles, Decorations, Buildings, Plants.
3. Daftar item dengan thumbnail, nama, dan jumlah inventori.
4. Placement preview dengan indikator valid/tidak valid.
5. Tombol Place dan Cancel.
6. Tombol Rotate kiri/kanan atau satu tombol Rotate 90°.
7. Toggle Snap to Grid untuk objek free placement.
8. Saat memilih objek terpasang: menu Move dan Store.
9. Pesan kesalahan singkat untuk inventori kosong, posisi tidak valid, izin ditolak, atau objek sedang diedit pemain lain.
10. Kontrol harus tersedia untuk mouse/keyboard dan layar sentuh.

## 7. Asset yang dibutuhkan

| Asset | Status |
|---|---|
| Build button icon | Placeholder |
| Tile category icon | Placeholder |
| Decoration category icon | Placeholder |
| Building category icon | Placeholder |
| Plant category icon | Placeholder |
| Placement valid indicator | Placeholder |
| Placement invalid indicator | Placeholder |
| Rotate icon | Placeholder |
| Snap to Grid toggle icon | Placeholder |
| Move icon | Placeholder |
| Store icon | Placeholder |
| Item thumbnails | Menunggu katalog asset |

Setiap model yang dapat ditempatkan wajib menyediakan metadata PlacementProfile dan bounding volume. Skala, pivot, dan konfigurasi collision tiap asset harus mengikuti asset pipeline.

## 8. Analisis dampak

- **Dampak core loop:** Sangat langsung memperkuat loop dekorasi dan ekspresi personal. Pemain dapat bereksperimen tanpa kehilangan item saat membatalkan placement.
- **Source/sink ekonomi:** Build Mode tidak menciptakan Life Coin. Pembelian item/tile tetap menjadi sink pada sistem toko yang terpisah. Move dan Store tidak menghasilkan uang.
- **Risiko:**
  - Bounding volume yang tidak sesuai visual dapat membuat placement terasa terlalu ketat atau terlalu longgar.
  - Detail yang boleh overlap dapat menghasilkan clipping visual; tuning per asset diperlukan.
  - Multiplayer lock dan penyimpanan atomik menambah kompleksitas.
  - Perubahan Active Owner saat operasi Build berlangsung harus ditangani dengan validasi ulang izin di server.
  - Surface placement dan Store tanaman belum termasuk v1.
- **Metrik sukses (target playtest awal, ASUMSI):**
  - ≥95% operasi Place/Move/Store yang valid berhasil tanpa inkonsistensi inventori/layout.
  - 0 kasus duplikasi item dari pengiriman operasi berulang.
  - ≥90% pemain uji dapat memasang objek pertama tanpa bantuan moderator.
  - Median waktu dari memilih item hingga berhasil Place ≤15 detik setelah pemain memahami kontrol.
  - 0 objek tersimpan di luar batas plot.

## 9. Kriteria selesai (acceptance criteria)

- [ ] Pemain dapat membuka Build Mode dan melihat kategori inventori.
- [ ] Pemain dapat memilih objek dan melihat placement preview.
- [ ] Farm Tile dan Build Tile mengikuti grid placement 4×4 sel dengan ukuran 4 studs per sel.
- [ ] Footprint Farm Tile dan Build Tile adalah 16×16 studs.
- [ ] Ukuran tile tetap 16×16 studs pada seluruh Stage 1–4.
- [ ] Kapasitas gabungan Farm Tile dan Build Tile adalah 25 pada Stage 1, 100 pada Stage 2, 225 pada Stage 3, dan 400 pada Stage 4.
- [ ] Server menolak tile tambahan jika kapasitas gabungan Stage aktif sudah tercapai.
- [ ] Tanaman mendukung free placement hanya di area Farm Tile.
- [ ] Bangunan mendukung free placement hanya di area Build Tile.
- [ ] Dekorasi mendukung free placement di seluruh area plot tanpa tile.
- [ ] Satu Farm Tile dapat menampung banyak tanaman dan satu Build Tile dapat menampung banyak bangunan.
- [ ] Validasi kategori area tile dijalankan terpisah dari Hybrid Collision.
- [ ] Snap to Grid dapat diaktifkan dan dimatikan untuk objek free placement.
- [ ] Objek dapat diputar dalam interval 90°.
- [ ] GroundTile tidak dapat overlap dengan GroundTile lain.
- [ ] Solid tidak dapat overlap dengan Solid atau Detail.
- [ ] Detail dapat overlap dengan Detail tetapi tidak dengan Solid.
- [ ] GroundTile tidak memblokir penempatan Solid atau Detail.
- [ ] Preview di luar batas plot atau dengan collision tidak valid tidak dapat dikonfirmasi.
- [ ] Place mengurangi inventori tepat satu kali setelah server menyimpan objek.
- [ ] Move yang dibatalkan mempertahankan posisi dan rotasi objek asli.
- [ ] Store mengembalikan satu item ke inventori dan tidak memberikan Life Coin.
- [ ] Dua pemain tidak dapat mengubah objek yang sama secara bersamaan.
- [ ] Permintaan palsu atau tidak berizin ditolak server.
- [ ] Original Owner dapat Place, Move, dan Store objek milik anggota mana pun.
- [ ] Active Owner dapat Place, Move, dan Store objek milik anggota mana pun selama status Active Owner berlaku.
- [ ] Anggota dapat Place hanya menggunakan item inventori miliknya sendiri.
- [ ] Anggota dapat Move dan Store objek miliknya sendiri.
- [ ] Anggota tidak dapat Move atau Store objek milik pemain lain.
- [ ] Anggota tidak dapat mengubah hak anggota melalui Build Mode.
- [ ] Perubahan Active Owner langsung memengaruhi izin pada permintaan Build berikutnya.
- [ ] Perubahan layout tetap tersimpan setelah pemain keluar dan masuk kembali.
- [ ] Tidak ada error di Output selama seluruh skenario pengujian.

## 10. Riwayat revisi

| Versi | Tanggal | Perubahan | Alasan |
|---|---|---|---|
| v1 | 2026-11-15 | Draft awal Build Mode, Hybrid Placement, dan Hybrid Collision | Merinci keputusan D-003, D-004, dan D-005 |
| v1.1 | 2026-11-15 | Menetapkan matriks izin Build multiplayer | Pemilik menyetujui D-006; memperjelas izin berdasarkan peran dan kepemilikan objek |
| v1.2 | 2026-11-15 | Menetapkan ukuran grid dunia 4 studs dan footprint tile 20×20 studs | D-007 menyelaraskan grid tile dengan ukuran plot |
| v1.3 | 2026-12-03 | Memperjelas tile sebagai area penempatan kategori: tanaman di Farm Tile, bangunan di Build Tile, dekorasi bebas di plot | D-098 mengoreksi bagian D-004 yang sebelumnya membebaskan tanaman/bangunan dari kebutuhan area tile |
| v1.4 | 2026-12-03 | Mengubah footprint tile menjadi 16×16 studs (4×4 sel) dan menetapkan kapasitas Stage 1 sebanyak 25 tile gabungan | D-099 menggantikan ukuran tile 20×20 studs dan menetapkan susunan 5×5 pada plot 80×80 studs |
| v1.5 | 2026-12-03 | Menetapkan kapasitas gabungan Stage 1–4 menjadi 25/100/225/400 dengan ukuran tile tetap 16×16 studs | D-100 menetapkan kapasitas berdasarkan luas geometris plot tanpa batas tambahan |
| v1.6 | 2026-12-05 | Mengganti label penilai biaya dari Claude menjadi Codex | Menyelaraskan spec dengan penetapan Codex sebagai Engineer aktif |
