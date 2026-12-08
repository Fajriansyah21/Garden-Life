### D-108 · Kebijakan status tanaman dengan konsekuensi non-terminal
- Tanggal: 2026-12-05
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: D-104 menghapus kematian tanaman. Pemilik menetapkan bahwa status tanaman tetap memberi konsekuensi perawatan melalui efek atau penalti non-terminal.
- Keputusan:
  - Tanaman tidak dapat mati atau dihapus akibat status, cuaca, musim, atau kondisi lingkungan.
  - Setiap status kondisi tanaman yang memberi dampak merugikan atau memerlukan penanganan harus memiliki efek/penalti non-terminal yang ditetapkan secara eksplisit.
  - Nilai, pemicu, durasi, stacking, dan pemulihan untuk status yang belum diatur tetap BELUM DIPUTUSKAN. Jangan menyimpulkan atau memakai angka lama yang sudah dinyatakan legacy.
  - Efek Overheat dan Overwater yang sudah disetujui tetap mengikuti D-106 dan D-107. Status lain menunggu audit dan keputusan masing-masing.
- Dampak:
  - GDD, PRD Spring, dan FEAT-002 harus menghapus instruksi aktif yang menyebabkan kematian serta menandai penalti status yang belum ditetapkan sebagai terbuka.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-107 · Efek status Overwater
- Tanggal: 2026-12-05
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Status Overwatered perlu disederhanakan namanya dan diaudit ulang sebagai bagian dari sistem kondisi tanaman tanpa kematian berdasarkan D-104.
- Keputusan:
  - Nama status **Overwatered** diganti menjadi **Overwater**.
  - Saat tanaman berada dalam status Overwater, pertumbuhan menjadi **0,75×**, produksi buah menjadi **0,75×**, dan ukuran buah baru tetap **1,00×**.
  - Status Overwater pulih ketika WaterLevel kembali ke dalam rentang toleransi air tanaman yang bersangkutan.
  - Tidak ada timer kematian dan tanaman tidak dapat mati akibat Overwater.
  - Ambang WaterLevel spesifik setiap tanaman tetap mengikuti toleransi air tanaman; keputusan ini tidak menetapkan satu ambang universal baru.
- Dampak:
  - GDD dan FEAT-002 menggunakan Overwater sebagai nama status aktif.
  - Aturan lama Overwatered/Flooded yang memuat timer kematian dan status Dead menjadi materi legacy, bukan aturan aktif.
  - FEAT-002 tetap DRAFT; tidak ada spec yang dinaikkan menjadi READY.

### D-106 · Efek dan pemicu status Overheat
- Tanggal: 2026-12-05
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Efek Overheat perlu diselaraskan dengan D-104 agar memberi konsekuensi pada tanaman tanpa jalur kematian.
- Keputusan:
  - Status **Overheat** mengurangi modifier pertumbuhan menjadi **0,50×**, produksi buah menjadi **0,50×**, dan ukuran buah baru menjadi **0,75×**.
  - Jika modifier Heatwave dan Overheat memengaruhi atribut yang sama, gunakan **penalti terberat** (modifier dengan nilai paling rendah); modifier tidak dikalikan.
  - Tanaman **Heat-sensitive** memperoleh Overheat setelah **5 menit berturut-turut** terpapar Heatwave.
  - Tanaman **Extremely Heat-sensitive** memperoleh Overheat setelah **3 menit berturut-turut** terpapar Heatwave.
  - Timer paparan hanya berjalan selama tanaman berada dalam kondisi paparan Heatwave yang memenuhi syarat. Timer direset ke **0** ketika Heatwave berakhir atau tanaman keluar dari kondisi paparan yang memenuhi syarat. Paparan terputus tidak dapat dijumlahkan.
  - Recovery alami membutuhkan **30 menit** dalam cuaca sejuk atau hujan. Berakhirnya Heatwave saja tidak langsung menghapus Overheat.
  - **Cooling Balm** menghapus Overheat secara instan.
  - Overheat tidak memiliki peluang atau jalur kematian; tanaman tidak dapat mati akibat status ini.
- Batas interpretasi:
  - Aturan penalti terberat berlaku pada atribut yang sama dan tidak mengalikan modifier.
  - Produksi buah tidak memiliki modifier numerik Heatwave yang ditetapkan dalam keputusan ini; saat Overheat aktif, modifier produksi buah adalah 0,50×.
- Dampak:
  - GDD dan FEAT-002 mencatat aturan Overheat baru; angka kematian lama menjadi legacy dan tidak aktif.
  - FEAT-002 tetap DRAFT; tidak ada spec yang dinaikkan menjadi READY.

### D-105 · Nama pengganti status Layu adalah Wilted
- Tanggal: 2026-12-05
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Status Layu dipertahankan dalam sistem kondisi tanaman tanpa kematian berdasarkan D-104, tetapi nama statusnya perlu disesuaikan.
- Keputusan:
  - Nama status **Layu** diganti menjadi **Wilted**.
  - Wilted adalah nama status kondisi tanaman, bukan Mutation buah.
  - Perubahan ini hanya menetapkan nama. Pemicu, efek, durasi, pemulihan, dan UI Wilted belum ditetapkan ulang dan tetap menunggu pembahasan desain berikutnya.
  - Wilted mengikuti arah D-104: tanaman tidak dapat mati akibat status atau kondisi lingkungan.
- Dampak:
  - GDD, README, dan dokumen terkait menggunakan Wilted sebagai nama pengganti Layu.
  - FEAT-002 tetap DRAFT; tidak ada spec yang dinaikkan menjadi READY.

### D-104 · Arah baru sistem kondisi tanaman tanpa kematian
- Tanggal: 2026-12-05
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui sebagai arah desain; detail efek status masih memerlukan audit.
- Konteks: Sistem kondisi tanaman sebelumnya memiliki beberapa jalur kematian akibat ketidakcocokan musim, panas, kelebihan air, dan suhu dingin. Pemilik mengarahkan ulang sistem agar perawatan tanaman tetap memberi konsekuensi tanpa menghilangkan tanaman secara permanen.
- Keputusan:
  - Tanaman **tidak dapat mati** akibat status, cuaca, musim, atau kondisi lingkungan. Seluruh mekanisme yang mengubah tanaman menjadi status Dead dan menghapus tanaman karena kegagalan perawatan tidak lagi menjadi aturan aktif.
  - Status **Normal** dipertahankan.
  - Status **Rest** dipertahankan. Rest tetap menjadi status tanaman ketika musim tidak sesuai; rincian durasi dan efek lanjutannya harus mengikuti aturan Rest yang akan ditinjau tersendiri.
  - Klasifikasi kebutuhan lingkungan tanaman **Sun, Hot, Cool, Air, dan Water** tetap digunakan. Klasifikasi tersebut tidak menyebabkan kematian; pengaruhnya hanya berupa efek positif atau negatif terhadap tanaman. Angka dan bentuk efek tiap klasifikasi belum ditetapkan ulang oleh keputusan ini.
  - Status **Flooded** sebagai status kondisi tanaman dihapus. Keputusan ini tidak menghapus Mutation buah bernama Flooded atau aturan evolusi Mutation Wet → Flooded.
  - Status **Dead** dihapus dari sistem kondisi tanaman.
  - Status **Frosted** dihapus sebagai status terpisah dan digabungkan ke dalam jalur status dingin yang saat ini bernama Frozen. Nama pengganti Frozen belum diputuskan.
  - Status **Layu** belum dihapus, tetapi nama penggantinya harus dicari sebelum status dan efek final ditetapkan.
  - Status **Overheat, Overwatered, Frozen, Blocked, Scorched, dan Windblown** dipertahankan sebagai kandidat untuk audit efek. Keputusan ini tidak mengesahkan efek lama yang belum diaudit.
  - Status **Uprooted** tetap menjadi kandidat status, tetapi nama penggantinya harus dicari.
  - Efek, durasi, pemicu, pemulihan, interaksi antarstatus, dan dampak pada pertumbuhan/produksi untuk status yang diaudit belum ditetapkan ulang.
- Batas interpretasi:
  - Penghapusan status Flooded di sini hanya berlaku untuk status kondisi tanaman akibat WaterLevel 5,00. Mutation Flooded pada buah tetap berlaku.
  - Penggabungan Frosted ke Frozen berarti tidak ada dua status dingin yang terpisah; nama final dan aturan gabungannya menunggu hasil pembahasan.
  - Status yang disebut untuk audit tidak otomatis memiliki efek lama yang masih aktif. Detailnya harus disepakati sebelum spec implementasi diperbarui.
- Dampak:
  - Sistem perawatan diarahkan pada konsekuensi non-terminal: perlambatan/peningkatan pertumbuhan atau produksi, perubahan kondisi, dan pemulihan, bukan kematian tanaman.
  - GDD dan seluruh spec terkait harus direkonsiliasi agar tidak lagi menginstruksikan penghapusan tanaman karena status lingkungan.
  - FEAT-002 tetap DRAFT; tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih terbuka:
  - Nama pengganti Layu, Frozen, dan Uprooted.
  - Efek Overheat, Overwatered, status dingin gabungan, Blocked, Scorched, dan Windblown.
  - Aturan final Rest dan interaksinya dengan klasifikasi Sun/Hot/Cool/Air/Water.
  - Aturan pemulihan, prioritas jika beberapa status aktif bersamaan, serta indikator UI untuk setiap status.

### D-092 · Nama Mutation cuaca Misty adalah Hazy
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk identitas konsep; peluang dan multiplier belum final
- Konteks: Nama Mutation Misty sama dengan nama cuaca Misty, sehingga identitas cuaca dan Mutation perlu dibedakan.
- Keputusan:
  - Nama Mutation yang diperoleh dari cuaca Misty adalah **Hazy**.
  - Hazy menggambarkan buah yang diselimuti haze/kabut tipis.
  - **Foggy** tetap merupakan evolusi Hazy dan menggambarkan buah yang tertutup kabut tebal sesuai D-091.
  - Saat evolusi berhasil, Foggy menggantikan Hazy; Hazy tidak lagi tercatat pada buah, mengikuti aturan evolusi yang telah berlaku.
  - Sumber Hazy tetap cuaca Misty. Sumber Wet dari Misty tetap berlaku sesuai D-086.
  - Peluang Mutation, peluang evolusi, multiplier harga, dan detail tampilan/efek gameplay belum ditetapkan dan akan dibahas setelah roster Mutation Spring selesai.
- Dampak:
  - GDD, PRD Spring, dan README menggunakan nama Hazy untuk Mutation, serta Misty untuk cuaca.
  - Tidak ada perubahan peluang atau balancing pada keputusan ini.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-090 · Nama final evolusi Wet adalah Flooded
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Menggantikan: Pernyataan bahwa nama Flooded masih nama kerja pada D-088 dan D-089. Aturan lain pada D-088 dan D-089 tetap berlaku.
- Keputusan:
  - Nama final Mutation evolusi Wet adalah **Flooded**.
  - Flooded menggambarkan buah yang tergenang atau terlalu basah.
  - Flooded tetap merupakan evolusi Wet selama Rainy dan menggantikan Wet ketika evolusi berhasil.
- Dampak:
  - Nama Flooded digunakan sebagai nama final pada dokumen desain.
  - Peluang evolusi dan multiplier harga tetap menunggu balancing Mutation setelah roster Spring selesai.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-089 · Identitas konsep evolusi Wet
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; nama final dan angka balancing belum dipilih
- Konteks: Evolusi Wet harus memiliki identitas yang berbeda dari Mutation Wet asal dan sesuai nuansa cozy Garden Life.
- Keputusan:
  - Hasil evolusi Wet menggambarkan buah yang **tergenang atau terlalu basah**.
  - Konsep ini menjelaskan kondisi buah setelah Wet berevolusi, bukan sumber perolehan Wet. Wet tetap diperoleh dari cuaca basah sesuai D-086.
  - Evolusi tetap menggantikan Wet sesuai D-088; Wet dan multiplier-nya tidak lagi berlaku setelah evolusi berhasil.
  - Flooded tetap nama kerja sampai pemilik memilih nama final.
- Dampak:
  - GDD dan PRD Spring mencatat identitas konseptual evolusi ini.
  - Peluang evolusi dan multiplier harga tetap menunggu balancing Mutation setelah roster Spring selesai.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-088 · Wet digantikan oleh Mutation evolusi Flooded
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; nama akhir Mutation belum dipilih
- Konteks: Flooded merupakan Mutation evolusi dari Wet, bukan Mutation yang ditambahkan secara bersamaan.
- Keputusan:
  - Ketika evolusi berhasil, Mutation Wet **digantikan** oleh Mutation evolusi tersebut.
  - Wet tidak lagi tercatat pada buah setelah evolusi; atribut dan multiplier Wet tidak lagi berlaku.
  - Mutation hasil evolusi menjadi Mutation yang tercatat pada buah. Peluang dan multiplier ekonomi dibahas pada tahap balancing Mutation.
  - Nama Flooded masih berupa nama kerja dan akan dipilih ulang agar lebih sesuai dengan nuansa cozy Garden Life.
- Dampak:
  - Aturan penggantian Wet tetap berlaku pada evolusi Wet → Flooded.
  - GDD/PRD akan menggunakan nama final setelah pemilik memilihnya.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-086 · Sumber perolehan Mutation Wet berdasarkan cuaca basah
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; peluang dan balancing Mutation belum final
- Konteks: Mutation Wet harus mewakili buah yang menjadi basah akibat cuaca, bukan Mutation yang hanya terikat pada nama cuaca hujan tertentu atau pada aktivitas pemain.
- Keputusan:
  - Wet dapat diperoleh dari **semua cuaca yang diklasifikasikan sebagai cuaca basah**.
  - Wet hanya berasal dari cuaca. Aktivitas pemain, alat penyiraman, WaterLevel tinggi, dan sumber non-cuaca tidak memberikan Mutation Wet.
  - Cuaca basah Spring yang telah dikonfirmasi: **Drizzle, Rainy, Misty, dan Thunderstorm**.
  - Cuaca basah pada musim lain juga menjadi sumber Wet jika cuaca tersebut secara desain diklasifikasikan sebagai cuaca basah.
  - Setiap buah hanya dapat memiliki satu Mutation Wet. Aturan evolusi yang menggantikan Wet, seperti Wet → Flooded, tetap mengikuti keputusan Mutation terkait.
  - D-061 diperluas pada klasifikasi sumber Wet. Angka peluang Wet yang tercatat sebelumnya belum menjadi balancing final dan akan ditetapkan setelah roster serta aturan Mutation dibahas lengkap.
- Alternatif yang ditolak: Membatasi Wet hanya pada Drizzle/Rainy atau memberi Wet dari penyiraman pemain.
- Dampak:
  - Misty dan Thunderstorm ditambahkan sebagai sumber Wet di Spring.
  - Peluang Wet tidak ditetapkan ulang dalam keputusan ini; peluang per cuaca dan simulasi akan dibahas pada tahap balancing Mutation.
  - GDD dan PRD Spring harus mengikuti klasifikasi sumber ini.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-087 · Menghapus perolehan Mutation Flooded dari WaterLevel tinggi
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; detail Mutation lainnya tetap terbuka
- Menggantikan: Jalur perolehan Flooded melalui WaterLevel tinggi pada D-035. D-035 tetap menjadi riwayat untuk jalur tersebut, bukan aturan aktif.
- Konteks: Flooded tidak lagi diperoleh hanya karena WaterLevel tanaman berada pada level tinggi; sumber Flooded harus berasal dari aturan Mutation cuaca yang telah ditetapkan.
- Keputusan:
  - **Hapus seluruh roll Mutation Flooded yang dipicu oleh WaterLevel tinggi**, termasuk roll pada rentang WaterLevel 4,00-4,99 dan 5,00.
  - Jalur evolusi **Wet → Flooded selama Rainy tetap berlaku** sesuai aturan yang sudah ada; keputusan ini tidak menghapus atau mengubah jalur evolusi tersebut.
  - Flooded tetap merupakan Mutation yang sama dan hanya dapat diperoleh satu kali per buah.
  - WaterLevel tinggi tetap dapat memicu kondisi tanaman terkait overwatering sesuai sistem kondisi tanaman, tetapi tidak memberikan Mutation Flooded.
- Alternatif yang ditolak: Mempertahankan jalur Flooded dari WaterLevel tinggi sebagai jalur tambahan.
- Dampak:
  - D-035 tidak lagi menjadi sumber aktif untuk roll Flooded dari WaterLevel tinggi.
  - GDD dan PRD Spring harus menghapus jalur Flooded dari WaterLevel tinggi dan mempertahankan Wet → Flooded saat Rainy.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-085 · Kalender global, durasi hari, dan siklus spawn batch buah
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; konfigurasi titik awal kalender ditetapkan sebelum launch
- Konteks: Kalender musim harus konsisten antar-server dan durasi siklus tanaman perlu memiliki titik spawn buah yang jelas untuk menghitung Mutation per instance.
- Keputusan:
  - **1 hari in-game berlangsung 6 jam nyata.** Batas hari jatuh pada pukul 00:00, 06:00, 12:00, dan 18:00 UTC.
  - Kalender dan musim menggunakan waktu global berbasis UTC, bukan waktu uptime server. Semua server menampilkan hari dan musim in-game yang sama; kalender tetap maju ketika server kosong.
  - Urutan musim adalah Spring → Summer → Autumn → Winter, masing-masing 30 hari in-game. Satu musim berlangsung 180 jam nyata (7 hari 12 jam); satu tahun 120 hari in-game berlangsung 720 jam nyata (30 hari).
  - Cuaca tetap **shared per server**, sesuai D-061. Kalender musim global tidak berarti episode cuaca harus sama antar-server.
  - Titik epoch/awal kalender global menjadi konfigurasi tetap yang ditetapkan sebelum launch. Saat epoch ditetapkan, hari 1 dimulai pada Spring; Soft Transition yang sudah ditetapkan untuk tiap musim tetap berlaku.
  - Setiap siklus pertumbuhan tanaman, termasuk siklus regrow, memiliki progres 0-100%. Batch buah spawn ketika progres siklus mencapai **50%**; buah matang dan siap dipanen pada **100%**.
  - Setiap batch memiliki instance buah yang terpisah. Buah mulai eligible untuk Mutation alami saat spawn pada 50% progres dan berhenti eligible ketika dipanen atau dihapus, mengikuti D-084.
  - Jumlah buah dalam satu batch dihitung dan dikunci saat batch spawn menggunakan Base Yield dan modifier jumlah yang berlaku pada titik spawn. Modifier yang berubah setelah spawn tidak mengubah jumlah instance batch tersebut.
  - Ketentuan ini memperjelas dan menggantikan timing perhitungan jumlah batch pada D-073 dan D-074; modifier jumlah batch tidak dihitung ulang saat panen. Penalti yang secara eksplisit didefinisikan sebagai aturan saat panen tetap diterapkan pada saat panen.
  - Modifier kondisi tanaman yang secara eksplisit didefinisikan sebagai penalti saat panen (misalnya status Scorched) tetap diterapkan pada saat panen sebagai aturan terpisah.
  - Perhitungan jumlah batch mengikuti aturan pembulatan D-074. Aturan khusus hasil panen/status yang sudah ditetapkan tetap berlaku.
- Alternatif yang ditolak: Hari 24 jam, kalender yang berjalan berdasarkan uptime tiap server, buah eligible sejak benih ditanam, dan jumlah buah batch yang berubah terus sampai waktu panen.
- Dampak:
  - Satu Spring berlangsung 7 hari 12 jam nyata; satu siklus empat musim berlangsung 30 hari nyata.
  - Durasi eligible buah dari spawn sampai matang adalah 50% progres siklus, bukan 50% waktu nyata tetap; weather/environment growth modifiers memengaruhi waktu nyata yang diperlukan untuk mencapai titik tersebut.
  - D-073 dan D-074 diperjelas: jumlah batch ditentukan saat spawn, bukan dihitung ulang saat panen. Modifier panen eksplisit seperti Scorched tetap terpisah.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Nilai timestamp epoch kalender global yang akan dipakai saat launch.
  - Balancing Mutation, multiplier harga Mutation, dan audit ekonomi bibit/hasil panen.

### D-084 · Eligibilitas Mutation berdasarkan siklus hidup buah
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; detail implementasi belum ditetapkan
- Konteks: Audit peluang Mutation harus dihitung berdasarkan masa hidup setiap buah, bukan menganggap seluruh durasi tanaman sebagai masa paparan satu buah. Aturan ini juga harus konsisten untuk tanaman Multi Harvest.
- Keputusan:
  - Mutation alami yang diterapkan melalui roll per tick atau interval dihitung **per instance buah**.
  - Buah mulai eligible untuk roll Mutation ketika buah tersebut **spawn pada tanaman**. Buah tidak menerima roll sebelum spawn.
  - Buah tetap eligible selama berada pada tanaman, termasuk saat masih dalam fase pertumbuhan buah dan belum siap dipanen.
  - Setelah buah dipanen atau dihapus dari tanaman, buah berhenti menerima roll Mutation alami. Mutation yang sudah dimiliki tetap tersimpan pada buah hasil panen.
  - Setiap batch baru menghasilkan instance buah baru. Buah pada batch baru memiliki eligibilitas dan riwayat Mutation masing-masing; tidak mewarisi Mutation dari batch sebelumnya.
  - Aturan ini tidak mengubah sumber Mutation yang diberikan secara langsung (misalnya efek Thunderstorm 100% pada buah yang terkena) atau aturan sumber Mutation yang memiliki syarat khusus.
  - Batas dan kekebalan yang sudah ditetapkan tetap berlaku, termasuk satu jenis Mutation per buah, evolusi yang menggantikan Mutation asal, plot kosong yang membekukan efek tanaman, dan kekebalan Mutation cuaca di Greenhouse.
- Alternatif yang ditolak: Menghitung peluang Mutation sejak benih ditanam atau menerapkan satu peluang kumulatif ke seluruh umur tanaman tanpa memisahkan instance buah.
- Dampak:
  - Perhitungan peluang Mutation dan expected Mutation yield harus menggunakan durasi eligible setiap buah dan jumlah batch.
  - Tanaman Multi Harvest dapat menghasilkan buah dengan riwayat Mutation berbeda pada batch yang berbeda.
  - Tidak mengubah harga bibit, harga jual, multiplier Mutation, atau ekonomi final; parameter tersebut tetap perlu diaudit.
  - Baseline matematis (buah eligible sepanjang durasi asumsi) dan simulasi realistis (berdasarkan batch dan siklus buah) digunakan sebagai dua lapisan analisis, bukan aturan gameplay tambahan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Titik spawn batch dan durasi pertumbuhan buah telah ditetapkan melalui D-085: spawn pada 50% progres siklus, matang pada 100%.
  - Multiplier harga Mutation tetap dibahas terpisah dari aturan eligibilitas ini.

### D-046 · Mekanik Heatwave, Overheat, dan mutasi buah Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Heatwave harus memiliki dampak gameplay yang berbeda dari Sunny, memengaruhi pengelolaan air, kecocokan tanaman terhadap panas, kondisi tanaman, dan Mutation buah.
- Keputusan:
  - Selama Heatwave, WaterLevel seluruh tanaman di seluruh plot berkurang secara bertahap. Pengurangan tidak boleh membuat WaterLevel kurang dari 0,000 dan berhenti ketika Heatwave berakhir.
  - Besar pengurangan WaterLevel per tick masih BELUM DIPUTUSKAN karena perlu disesuaikan dengan toleransi air masing-masing tanaman.
  - Klasifikasi kebutuhan panas tanaman terdiri dari Heat-loving, Heat-neutral, Heat-sensitive, dan Extremely Heat-sensitive.
  - Heat-loving memperoleh bonus pertumbuhan selama Heatwave. Besar bonus masih BELUM DIPUTUSKAN.
  - Heat-neutral tidak memperoleh bonus atau penalti pertumbuhan akibat Heatwave.
  - Heat-sensitive mengalami perlambatan pertumbuhan dan produksi buah lebih lama; ukuran buah lebih kecil. Besar perlambatan dan pengurangan ukuran masih BELUM DIPUTUSKAN.
  - Extremely Heat-sensitive merupakan klasifikasi terpisah yang sangat rentan terhadap panas; besaran efek pertumbuhan, produksi buah, ukuran buah, dan peluang kematian masih BELUM DIPUTUSKAN.
  - Tanaman Heat-sensitive dan Extremely Heat-sensitive memperoleh status **Overheat** setelah terpapar cuaca panas selama 3 menit berturut-turut.
  - Risiko kematian tanaman diperiksa ketika status Overheat mulai diberikan, bukan sejak Heatwave dimulai.
  - Tanaman Heat-sensitive memiliki peluang kematian di bawah 50%. Nilai peluang pastinya masih BELUM DIPUTUSKAN.
  - Tanaman Extremely Heat-sensitive dapat mati akibat panas saat Overheat dimulai; nilai peluang kematiannya masih BELUM DIPUTUSKAN.
  - Status Overheat membutuhkan 30 menit waktu pemulihan dalam kondisi yang memungkinkan pemulihan, yaitu ketika lingkungan/cuaca tidak lagi panas atau ketika hujan turun. Status tidak langsung hilang hanya karena Heatwave berakhir.
  - Item Ice Cooler direncanakan dapat menghilangkan Overheat. Fungsi ini dikonfirmasi secara konsep; aturan item, konsumsi, harga, dan UI akan dibahas pada rancangan item.
  - Mutation **Sunburnt** dan **Blazing** adalah dua Mutation berbeda dan dapat dimiliki bersamaan pada buah yang sama, mengikuti prinsip multi-Mutation D-022.
  - Dengan asumsi satu episode Heatwave berlangsung 20 tick (mengikuti durasi standar cuaca non-Sunny D-031), target peluang kumulatif per buah setelah 20 roll eligible adalah 45% untuk Sunburnt dan 10% untuk Blazing.
  - Peluang per tick hasil perhitungan untuk 20 roll independen: Sunburnt **2,945%** dan Blazing **0,5254%**. Roll dilakukan secara independen untuk setiap buah pada setiap tick; Mutation yang sama tidak dicatat dua kali pada buah yang sama sesuai D-022.
  - Peluang mutasi di atas bergantung pada asumsi 20 tick / 10 menit. Durasi Heatwave dan penerapan roll pada buah yang baru muncul selama episode masih perlu dipastikan.
  - Seasons & Weather tetap berstatus eksplorasi dan tidak otomatis menjadi scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menjadikan Heatwave sekadar perubahan pencahayaan Sunny tanpa dampak gameplay; menambahkan Overheat langsung saat Heatwave dimulai tanpa masa paparan; menghilangkan Overheat seketika ketika Heatwave berakhir; atau membuat Sunburnt dan Blazing saling menggantikan.
- Dampak:
  - Heatwave mendorong pemain memantau WaterLevel dan lebih aktif merawat tanaman.
  - Klasifikasi panas memberi konsekuensi berbeda pada pemilihan tanaman dan komposisi kebun.
  - Overheat menambah kondisi tanaman yang memerlukan pemulihan, sementara Ice Cooler direncanakan sebagai item penguras/alat pemulihan inventori.
  - Sunburnt dan Blazing menambah jalur Mutation yang berpotensi meningkatkan nilai jual sesuai sistem harga buah D-022; multiplier kedua Mutation belum ditetapkan sehingga dampak ekonomi belum dapat dihitung.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Pengurangan WaterLevel per tick dan hubungan nilainya dengan toleransi air setiap tanaman.
  - Besar bonus pertumbuhan Heat-loving, penalti pertumbuhan Heat-sensitive/Extremely Heat-sensitive, dan pengurangan ukuran buah.
  - Peluang kematian tepat untuk Heat-sensitive dan Extremely Heat-sensitive.
  - Apakah durasi pemulihan 30 menit menghitung waktu hanya ketika kondisi sejuk/hujan terpenuhi, serta perilaku timer jika cuaca panas kembali.
  - Durasi Heatwave final dan penanganan tanaman/buah yang muncul di tengah episode.
  - Multiplier, tampilan, dan detail penerapan Mutation Sunburnt/Blazing.
  - Aturan item Ice Cooler, termasuk cara memperoleh, jumlah penggunaan, durasi/target efek, harga, dan UI.
  - Apakah Heatwave hanya muncul sebagai bagian rantai Tornado D-045 atau juga dapat muncul sebagai cuaca Summer biasa; jika muncul secara terpisah, apakah episode tersebut berpengaruh pada pemeriksaan rantai Tornado.
  - Durasi Summer dan cuaca Summer agar rantai Tornado yang dijamin pada progres 85% dapat selesai sebelum musim berakhir.

### D-045 · Pemicu dan distribusi kejadian Tornado Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Tornado harus menjadi kejadian langka selama Summer, tetapi tetap memiliki batas minimal dan maksimal yang terkontrol. Pemicu Tornado juga harus terkait dengan rangkaian cuaca yang jelas.
- Keputusan:
  - Penghitung Tornado berlaku untuk satu server secara keseluruhan, bukan per plot. Semua plot berbagi satu penghitung.
  - Dalam satu musim Summer, Tornado terjadi minimal 1 kali dan maksimal 5 kali.
  - Tornado baru eligible mulai progres musim 50%.
  - Sistem memiliki lima kesempatan pemeriksaan pada progres musim 50%, 60%, 70%, 80%, dan 85%.
  - Peluang memulai rantai pada empat kesempatan pertama masing-masing 10%.
  - Pada kesempatan kelima (85%), peluangnya 10% jika server sudah mengalami setidaknya satu Tornado. Jika belum ada Tornado sama sekali, rantai pemicu dijamin dimulai.
  - Rantai pemicu harus berurutan: Heatwave → Summer Shower → Muggy → Tornado.
  - Pada empat kesempatan biasa, jika cuaca lain menyela sebelum Muggy selesai, rantai dibatalkan dan kesempatan yang telah digunakan tidak dikembalikan.
  - Jika kesempatan kelima menjadi jaminan minimum, rangkaian Heatwave → Summer Shower → Muggy dilindungi dari interupsi cuaca lain agar minimal satu Tornado dapat terjadi.
  - Satu rangkaian hanya menghasilkan satu Tornado. Setelah Tornado kelima dimulai, seluruh pemicu Tornado dinonaktifkan sampai Summer berikutnya.
  - Penghitung direset ketika musim Summer baru dimulai.
- Alternatif yang ditolak: Tornado muncul secara acak tanpa syarat, atau penghitung terpisah untuk setiap plot. Pendekatan tersebut tidak memberi kontrol yang cukup terhadap kelangkaan dan total kejadian per server.
- Dampak:
  - Sistem cuaca memerlukan penghitung server-wide dan pencatatan kesempatan pemeriksaan per musim.
  - Distribusi ini menjaga Tornado tetap langka sambil menjamin minimal satu kejadian.
  - Durasi Summer dan durasi masing-masing cuaca tetap perlu ditentukan agar rangkaian jaminan pada 85% memiliki waktu untuk selesai sebelum musim berakhir.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Efek gameplay, visual, durasi, lintasan, radius dampak, dan perlindungan Tornado.
  - Durasi musim Summer dan durasi cuaca Summer.
  - Detail perilaku transisi cuaca Summer selain rantai Tornado yang ditetapkan di sini.

### D-044 · Pembagian warna lingkungan Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: D-043 menetapkan arah palet Fresh Summer. Pembagian warna per elemen diperlukan agar identitas visual dapat diterapkan secara konsisten pada lingkungan Countryside Summer.
- Keputusan:
  - Rumput dan padang menggunakan variasi hijau segar, hijau muda, dan hijau tua.
  - Langit menggunakan biru cerah; awan menggunakan putih.
  - Bunga dan padang bunga menggunakan kuning cerah, putih, dan krem sebagai warna utama yang diselingi variasi alami.
  - Kebun buah menggunakan dedaunan hijau dengan warna buah cerah sesuai jenis buah.
  - Pagar dan properti kayu menggunakan kayu cokelat muda, beige, dan krem; hindari kesan kayu gelap atau lapuk sebagai karakter dominan.
  - Jalan setapak menggunakan beige dan warna tanah hangat yang tidak mengambil perhatian dari tanaman.
  - Aksen emas digunakan secara terbatas pada pantulan cahaya di daun, rumput, bunga, buah, tepi properti, dan efek atmosfer.
  - Emas tidak menjadi warna dominan lingkungan; hijau tetap menjadi warna dominan agar Summer terasa segar dan subur.
  - Pembagian ini adalah arah warna konseptual, bukan kode HEX/RGB, material, nilai saturasi, intensitas pencahayaan, atau spesifikasi aset final.
  - Seasons & Weather tetap berstatus eksplorasi dan tidak otomatis menjadi scope First Release atau Vertical Slice.
- Dampak:
  - Eksplorasi aset Summer mengikuti pembagian warna per elemen di atas.
  - Warna netral kayu dan jalan berfungsi sebagai pendamping, bukan pusat perhatian.
  - Tidak ada angka balancing ekonomi atau gameplay yang ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Kode warna dan proporsi warna tiap elemen.
  - Intensitas, arah, dan temperatur pencahayaan serta efek atmosfer.
  - Jenis vegetasi, bunga, pohon buah, dan aset lingkungan spesifik.
  - Roster cuaca, distribusi, durasi, transisi, serta efek gameplay Summer.
  - Tanaman musiman, kalender, dan apakah Seasons & Weather masuk scope rilis.

### D-043 · Palet warna Summer: Fresh Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: D-041 menetapkan suasana Summer sebagai Golden Summer dan D-042 menetapkan arah lingkungannya sebagai Countryside Summer. Palet warna diperlukan untuk menyatukan keduanya menjadi identitas visual yang konsisten.
- Keputusan:
  - Palet warna utama Summer menggunakan arah **Fresh Summer**.
  - Warna utama dan aksen yang menjadi acuan adalah hijau segar, biru langit, kuning cerah, dan putih.
  - Aksen emas dari identitas **Golden Summer** tetap digunakan untuk memberi kesan cahaya hangat musim panas.
  - Palet ini diterapkan pada arah lingkungan Countryside Summer, sehingga lanskap tetap terasa hijau, subur, cerah, dan hidup; bukan kering atau didominasi warna cokelat.
  - Keputusan ini menetapkan arah palet, bukan kode warna, nilai HEX/RGB, material, intensitas pencahayaan, atau aturan implementasi aset.
  - Seasons & Weather tetap berstatus eksplorasi dan tidak otomatis menjadi scope First Release atau Vertical Slice.
- Alternatif yang tidak dipilih: Golden Warm dan Soft Countryside sebagai palet utama.
- Dampak:
  - Eksplorasi visual Summer berikutnya menggunakan Fresh Summer dengan aksen emas.
  - Palet perlu menjaga keseimbangan hijau-biru-kuning-putih dan tidak menggeser lanskap menjadi kering atau autumn-like.
  - Tidak ada angka balancing ekonomi atau gameplay yang ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Kode warna, rentang hue/saturasi/value, dan proporsi tiap warna.
  - Warna langit, rumput, bunga, kebun buah, pagar, jalan, dan properti.
  - Intensitas, arah, dan temperatur pencahayaan serta efek atmosfer.
  - Jenis vegetasi, bunga, pohon buah, dan aset lingkungan spesifik.
  - Roster cuaca, distribusi, durasi, transisi, serta efek gameplay Summer.
  - Tanaman musiman, kalender, dan apakah Seasons & Weather masuk scope rilis.

### D-042 · Arah lingkungan Summer: Countryside Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: D-041 menetapkan suasana Summer sebagai Golden Summer yang cerah dan hangat. Lingkungan khas diperlukan agar Summer memiliki identitas yang berbeda dari Spring.
- Keputusan:
  - Arah lingkungan Summer menggunakan **Countryside Summer**.
  - Ciri visual utamanya adalah suasana pedesaan musim panas: hamparan rumput, padang bunga, kebun buah, pagar kayu, dan nuansa lanskap pedesaan yang disinari matahari hangat.
  - Arah Countryside Summer menjadi interpretasi lingkungan dari identitas Golden Summer; keduanya digunakan bersama, bukan sebagai pilihan yang saling menggantikan.
  - Detail palet warna final, bentuk/jenis vegetasi, spesies bunga dan pohon buah, aset lingkungan, tata letak, serta pencahayaan spesifik masih BELUM DIPUTUSKAN.
  - Keputusan ini hanya menetapkan arah visual lingkungan dan tidak menetapkan roster cuaca atau mekanik gameplay.
  - Seasons & Weather tetap berstatus eksplorasi dan tidak otomatis menjadi scope First Release atau Vertical Slice.
- Alternatif yang tidak dipilih: Tropical Summer sebagai arah lingkungan utama.
- Dampak:
  - Eksplorasi aset dan lingkungan Summer berikutnya harus mengutamakan karakter countryside, bukan lanskap tropis.
  - Identitas visual tetap perlu terasa cozy dan selaras dengan prioritas dekorasi serta ekspresi personal Garden Life.
  - Tidak ada angka balancing ekonomi atau gameplay yang ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Palet warna, pencahayaan, langit, dan tingkat saturasi visual.
  - Jenis bunga, pohon, tanaman buah, rumput, dan elemen lanskap yang spesifik.
  - Detail prop seperti pagar, jalan setapak, bangku, lumbung, atau bangunan pedesaan lainnya.
  - Roster cuaca, distribusi, durasi, dan transisi cuaca Summer.
  - Efek cuaca pada WaterLevel, pertumbuhan, buah, Mutation, serta kondisi tanaman.
  - Tanaman musiman, kalender, dan hubungan Summer dengan sistem musim lainnya.
  - Apakah dan kapan Seasons & Weather masuk scope rilis.

### D-041 · Identitas visual musim Summer: Golden Summer
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Setelah eksplorasi identitas Spring, musim berikutnya yang dibahas adalah Summer. Setiap musim perlu memiliki identitas suasana yang mudah dikenali.
- Keputusan:
  - Identitas visual dan suasana Summer menggunakan konsep **Golden Summer**.
  - Summer harus terasa **cerah dan hangat**.
  - Keputusan ini menetapkan arah suasana musim, bukan detail final lingkungan, palet warna, aset visual, kalender, distribusi cuaca, atau mekanik gameplay.
  - Seasons & Weather tetap berstatus eksplorasi dan tidak otomatis menjadi scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menetapkan identitas Summer yang redup atau dingin sebagai arah utama musim.
- Dampak:
  - Eksplorasi visual Summer berikutnya harus konsisten dengan suasana cerah dan hangat.
  - Mekanik gameplay dan ekonomi Summer masih perlu dirancang terpisah; belum ada angka balancing yang ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Palet warna, tampilan langit, pencahayaan, vegetasi, bunga, dan lingkungan khas Summer.
  - Roster cuaca, distribusi, durasi, dan transisi cuaca Summer.
  - Efek cuaca pada WaterLevel, pertumbuhan, buah, Mutation, serta kondisi tanaman.
  - Tanaman musiman, kalender, dan hubungan Summer dengan sistem musim lainnya.
  - Apakah dan kapan Seasons & Weather masuk scope rilis.

### D-040 · Efek penggunaan Vitamin untuk memulihkan tanaman Scorched
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: D-039 menetapkan Vitamin sebagai satu-satunya cara memulihkan tanaman Scorched. Efek dan jumlah konsumsi item perlu ditentukan agar perilaku pemulihan jelas.
- Keputusan:
  - Menggunakan **1 item Vitamin** pada **1 tanaman Scorched** menghilangkan status Scorched dari tanaman tersebut.
  - Satu item Vitamin hanya dapat memulihkan satu tanaman.
  - Pemulihan hanya menghapus status Scorched. Vitamin tidak mengubah atau mereset umur tanaman, ukuran tanaman, maupun progres pertumbuhan yang sudah dimiliki.
  - Setelah status Scorched dihapus, tanaman kembali menghasilkan jumlah buah normal sesuai aturan tanaman tersebut.
  - Vitamin tidak dapat digunakan pada tanaman yang tidak berstatus Scorched; aturan konsumsi pada percobaan penggunaan yang tidak valid perlu mengikuti validasi server dan tidak boleh menghabiskan item.
  - Cara memperoleh Vitamin, harga, batas stack inventori, tampilan UI, animasi, dan feedback penggunaan masih BELUM DIPUTUSKAN.
  - Aturan ini merupakan rancangan konsep Thunderstorm dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menggunakan lebih dari satu Vitamin untuk satu tanaman; mereset umur, ukuran, atau progres pertumbuhan saat pemulihan; atau membuat Vitamin mengubah parameter tanaman selain status Scorched.
- Dampak:
  - Sistem item perlu mengonsumsi satu Vitamin untuk satu pemulihan tanaman Scorched.
  - Sistem kondisi tanaman menghapus Scorched setelah penggunaan valid dan mempertahankan state tanaman lainnya.
  - Sistem panen kembali menggunakan hasil normal setelah Scorched dihapus.
  - Vitamin menjadi item pemulihan dan penguras inventori; harga serta sumber perolehannya belum ditetapkan sehingga dampak Life Coin belum dapat dihitung.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Cara memperoleh Vitamin dan harga toko atau sumber lainnya.
  - Batas stack dan kapasitas inventori Vitamin.
  - UI, animasi, feedback, serta cara memilih tanaman target.
  - Detail kondisi tanaman mati, konversi menjadi pupuk, dan revive Robux sesuai D-038.

### D-039 · Status Scorched dan penalti hasil buah
- Tanggal: 2026-11-17
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Tanaman yang terkena hasil kerusakan gosong dari Thunderstorm perlu memiliki identitas visual, penalti hasil panen, dan jalur pemulihan yang jelas.
- Keputusan:
  - Tanaman dengan kondisi **Scorched** ditampilkan berwarna hitam seperti tanaman yang hangus terbakar.
  - Tanaman Scorched hanya menghasilkan **50% dari jumlah buah normal** pada setiap hasil panen selama status tersebut aktif.
  - Jumlah buah hasil panen Scorched dihitung dengan rumus: `floor(jumlah_buah_normal × 0,5)`. Hasil selalu dibulatkan ke bawah ke bilangan bulat.
  - Jika jumlah buah normal adalah 1, tanaman Scorched menghasilkan **0 buah**.
  - Status Scorched tidak memiliki batas waktu dan tidak pulih secara otomatis.
  - Satu-satunya cara menghilangkan status Scorched adalah menggunakan item **Vitamin**.
  - Jumlah Vitamin yang dibutuhkan, aturan konsumsi item, target penggunaan, animasi/UI, dan detail efek pemulihan masih BELUM DIPUTUSKAN.
  - Aturan ini merupakan rancangan konsep Thunderstorm dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Membatasi penalti berdasarkan timer atau memulihkan Scorched secara otomatis; membulatkan hasil buah ke atas; atau menjamin minimal satu buah untuk tanaman yang normalnya menghasilkan satu buah.
- Dampak:
  - Sistem panen perlu menerapkan hasil 50% dengan pembulatan ke bawah pada tanaman berstatus Scorched.
  - Sistem kondisi tanaman perlu mempertahankan Scorched sampai item Vitamin berhasil digunakan.
  - Visual tanaman perlu membedakan kondisi Scorched melalui tampilan hitam seperti hangus.
  - Tanaman dengan hasil normal satu buah tidak menghasilkan buah selama Scorched, sehingga pemulihan menggunakan Vitamin menjadi penting.
  - Harga, ketersediaan, dan konsumsi Vitamin belum ditentukan; dampak ekonomi belum dapat dihitung.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Jumlah Vitamin yang digunakan per tanaman dan apakah satu item menyembuhkan satu tanaman.
  - Cara memperoleh Vitamin, harga toko, dan apakah Vitamin dapat ditumpuk dalam inventori.
  - UI, animasi, dan feedback saat Vitamin digunakan.
  - Penalti pertumbuhan atau efek lain selain pengurangan jumlah buah; saat ini hanya penalti hasil buah yang dikonfirmasi.
  - Detail kondisi tanaman mati, konversi menjadi pupuk, dan revive Robux tetap terbuka sesuai D-038.

### D-038 · Aturan gameplay Thunderstorm, sambaran petir, dan item perlindungan
- Tanggal: 2026-11-16
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Thunderstorm menjadi cuaca Spring yang jarang menimbulkan sambaran di plot pemain, memberi peluang Mutation eksklusif, tetapi membawa risiko kerusakan tanaman yang dapat dikurangi melalui item perlindungan.
- Keputusan:
  - Thunderstorm mengikuti durasi cuaca non-Sunny pada D-031, yaitu **20 tick / 10 menit**, dengan satu tick setiap **30 detik**.
  - Pada setiap tick Thunderstorm, setiap plot melakukan roll sambaran secara independen dengan peluang **1% per plot per tick**.
  - Maksimal terjadi **5 sambaran per plot dalam satu episode Thunderstorm**. Batas ini menghitung seluruh kejadian sambaran, termasuk sambaran yang berhasil dialihkan oleh Lightning Rod.
  - Dengan 20 roll independen pada peluang 1%, peluang satu plot mengalami setidaknya satu sambaran dalam satu episode adalah sekitar **18,21%** sebelum memperhitungkan batas maksimum; jumlah sambaran rata-rata teoritis adalah **0,2 per episode**.
  - Titik sambaran ditentukan secara acak di dalam plot. Area dampak setiap sambaran berbentuk lingkaran dengan radius **8 studs**. Hanya tanaman yang berada di dalam area dampak yang terkena efek sambaran.
  - Setiap buah pada tanaman yang terkena sambaran memperoleh Mutation **Shocked** dengan peluang **100%** dan melakukan roll Mutation **Charged** secara independen dengan peluang **15%**. Shocked dan Charged dapat dimiliki bersamaan pada buah yang sama sesuai D-022. Multiplier harga dan tampilan kedua Mutation masih BELUM DIPUTUSKAN.
  - Hasil kondisi tanaman akibat satu sambaran bersifat saling eksklusif: **60% tidak mengalami kerusakan**, **25% menjadi gosong**, dan **15% mati**.
  - Tanaman gosong masih dapat dirawat, tetapi penalti dan durasi efeknya masih BELUM DIPUTUSKAN.
  - Tanaman mati tidak dapat dipulihkan melalui perawatan biasa. Pemain dapat membuangnya, mengolahnya menjadi pupuk, atau memilih opsi revive menggunakan Robux. Harga Robux, hasil pupuk, dan aturan revive masih BELUM DIPUTUSKAN.
  - WaterLevel selama Thunderstorm bertambah **0,075 per tick**, mengikuti Rainy pada D-034 dan presisi D-033.
  - Seluruh tanaman menerima tambahan waktu pertumbuhan **20%** selama Thunderstorm, mengikuti Rainy pada D-034. Thunderstorm tidak memberikan bonus atau percepatan pertumbuhan.
  - **Lightning Rod** memiliki area berbentuk lingkaran dengan radius **24 studs**. Setiap kejadian sambaran yang titiknya berada dalam area tersebut memiliki peluang **50%** untuk dialihkan ke Lightning Rod. Satu Lightning Rod dapat menahan maksimal **3 sambaran yang berhasil dialihkan**, lalu habis/tidak lagi memberi perlindungan. Sambaran yang dialihkan tetap dihitung terhadap batas 5 sambaran per plot per episode.
  - **Thunderstorm Relief** memiliki area berbentuk lingkaran dengan radius **20 studs**. Tanaman di dalam area menerima pengurangan peluang gosong sebesar **5 poin persentase** dan pengurangan peluang mati sebesar **5 poin persentase** per stack aktif.
  - Thunderstorm Relief dapat ditumpuk maksimal **3 item** pada area yang sama. Tiga stack aktif menurunkan peluang gosong dari 25% menjadi 10% dan peluang mati dari 15% menjadi 0%; peluang tidak rusak menjadi 90%.
  - Setiap Thunderstorm Relief memiliki durabilitas **3 sambaran yang dilindungi** secara individual. Setiap sambaran mengurangi durabilitas **masing-masing item Relief yang area lingkarannya mencakup titik sambaran sebesar 1**, secara bersamaan dan independen. Jika satu sambaran berada di area dua Relief, kedua item masing-masing kehilangan 1 durabilitas; jika berada di area tiga Relief, ketiganya masing-masing kehilangan 1 durabilitas. Item yang tidak mencakup titik sambaran tidak kehilangan durabilitas. Setelah suatu item kehabisan 3 durabilitas, item tersebut tidak lagi memberi pengurangan risiko. Pengurangan risiko pada tanaman dihitung dari jumlah item Relief aktif yang area lingkarannya mencakup tanaman tersebut: 5 poin persentase untuk gosong dan 5 poin persentase untuk mati per item aktif.
  - Efek perlindungan berlaku pada tanaman yang berada di dalam area lingkaran masing-masing item. Tanaman di luar area tidak menerima efeknya.
  - Aturan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Membuat Thunderstorm sebagai cuaca yang sering menyambar; memberi efek kerusakan seluruh plot; atau menjadikan risiko gosong dan mati dapat terjadi bersamaan pada satu hasil sambaran.
- Dampak:
  - Sistem cuaca perlu menjalankan roll sambaran independen per plot setiap tick Thunderstorm dan membatasi total kejadian per plot per episode menjadi 5.
  - Sistem sambaran perlu menentukan titik dampak acak, menghitung tanaman dalam radius 8 studs, lalu memproses pengalihan Lightning Rod dan perlindungan Thunderstorm Relief.
  - Sistem Mutation perlu memberikan Shocked kepada seluruh buah pada tanaman yang terkena dan melakukan roll Charged 15% per buah.
  - Sistem kondisi tanaman perlu memilih tepat satu hasil dari tidak rusak/gosong/mati sesuai peluang yang ditetapkan dan menghitung pengurangan risiko dari Relief aktif.
  - Thunderstorm Relief menambahkan mekanisme perlindungan area dan durabilitas item; Lightning Rod menambahkan mekanisme pengalihan sambaran.
  - Mutation dan opsi revive Robux berpotensi memengaruhi ekonomi/monetisasi. Multiplier Mutation, penalti gosong, hasil pupuk, dan harga revive belum ditetapkan sehingga dampak ekonomi final belum dapat dihitung.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Perilaku beberapa Lightning Rod dengan area tumpang tindih: urutan roll pengalihan atau pemilihan satu rod.
  - Penalti dan durasi status gosong.
  - Detail pemulihan tanaman gosong, hasil konversi tanaman mati menjadi pupuk, dan harga/aturan revive Robux.
  - Multiplier harga dan tampilan visual Mutation Shocked/Charged.
  - Aturan penanaman tanaman baru saat Thunderstorm sedang berlangsung.
  - Peluang kemunculan Thunderstorm dalam distribusi cuaca Spring dan aturan transisinya.

### D-037 · Aturan gameplay cuaca Misty dan evolusi Foggy
- Tanggal: 2026-11-16
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Misty perlu memiliki identitas gameplay berbasis Mutation yang berbeda dari cuaca hujan, dengan Foggy sebagai evolusi langka dari Misty.
- Keputusan:
  - Selama Misty, WaterLevel setiap tanaman yang terkena efek cuaca bertambah **0,25 satu kali saat episode Misty dimulai**, mengikuti aturan Cloudy. Tidak ada penambahan WaterLevel berkala selama episode.
  - Seluruh tanaman menerima tambahan waktu pertumbuhan **15%** selama Misty, mengikuti modifier pertumbuhan Drizzle. Misty tidak memberikan bonus atau percepatan pertumbuhan.
  - Setiap tick, setiap buah eligible yang **belum memiliki Mutation Misty** melakukan roll secara independen untuk memperoleh Mutation **Misty** dengan peluang **6,697% per buah per tick**.
  - Peluang 6,697% menghasilkan peluang kumulatif sekitar **75%** setelah 20 roll independen pada satu buah yang eligible sepanjang episode penuh.
  - Setiap tick, setiap buah yang **sudah memiliki Mutation Misty dan belum memiliki Foggy** melakukan roll evolusi secara independen dengan peluang **0,809% per buah per tick** untuk berevolusi menjadi Mutation **Foggy**.
  - Peluang 0,809% menghasilkan peluang kumulatif sekitar **15% setelah 20 roll evolusi eligible**. Karena buah baru eligible setelah memperoleh Misty, jumlah roll evolusi aktual dalam satu episode dapat kurang dari 20; peluang Foggy aktual per episode karena itu bergantung pada tick saat Misty diperoleh.
  - Jika evolusi berhasil, Mutation Misty **digantikan** oleh Mutation Foggy. Misty tidak lagi tercatat pada buah tersebut dan multiplier Misty tidak lagi berlaku; multiplier Foggy masih BELUM DIPUTUSKAN.
  - Roll Mutation Misty dan evolusi Misty→Foggy dilakukan independen per buah. Buah yang telah memiliki Misty tidak lagi melakukan roll Misty; buah yang telah berevolusi menjadi Foggy tidak lagi melakukan roll evolusi.
  - Tick Misty mengikuti interval 30 detik dan durasi cuaca non-Sunny mengikuti D-031, yaitu 20 tick / 10 menit.
  - Aturan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menumpuk Misty dan Foggy pada buah yang sama setelah evolusi; Foggy dipilih sebagai evolusi yang menggantikan Mutation asal agar status evolusi tetap tunggal dan jelas.
- Dampak:
  - Sistem cuaca perlu menjalankan roll Misty per buah yang belum memiliki Misty dan roll evolusi Foggy hanya pada buah yang telah memiliki Misty.
  - Sistem Mutation perlu mengganti status Misty menjadi Foggy ketika evolusi berhasil, bukan menyimpan keduanya.
  - Sistem WaterLevel perlu menerapkan kenaikan satu kali +0,25 pada awal episode Misty.
  - Sistem pertumbuhan perlu menerapkan tambahan waktu 15% untuk seluruh tanaman selama Misty.
  - Multiplier harga dan tampilan visual Mutation Misty/Foggy masih belum ditentukan; dampak ekonomi belum dapat dihitung.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-036 · Aturan gameplay cuaca Windy
- Tanggal: 2026-11-16
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Windy perlu menjadi cuaca ringan yang mendukung perawatan dan pertumbuhan tanaman tanpa menambahkan tekanan atau Mutation.
- Keputusan:
  - Windy digambarkan sebagai **angin sepoi-sepoi**, bukan angin kencang.
  - Selama Windy, WaterLevel setiap tanaman yang terkena efek cuaca berkurang **0,005 setiap 2 tick**. Satu tick berdurasi 30 detik berdasarkan D-018, sehingga pengurangan terjadi setiap 60 detik.
  - WaterLevel tidak boleh turun di bawah **0,000**. Perhitungan mengikuti presisi internal 0,001 dari D-033.
  - Selama Windy, kecepatan seluruh proses pertumbuhan tanaman dan pertumbuhan buah menjadi **1,5x** dari kecepatan normal (1,0x). Ini adalah multiplier laju pertumbuhan, bukan perubahan permanen pada durasi dasar tanaman.
  - Bonus kecepatan 1,5x berlaku untuk **semua tanaman**, tanpa pengecualian berdasarkan kebutuhan sinar matahari.
  - Windy **tidak menghasilkan Mutation**.
  - Durasi Windy mengikuti aturan cuaca non-Sunny pada D-031, yaitu 20 tick / 10 menit.
  - Aturan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menggambarkan Windy sebagai angin kencang; memberi efek pertumbuhan hanya pada klasifikasi tanaman tertentu; atau menghasilkan Mutation dari Windy.
- Dampak:
  - Sistem WaterLevel perlu mengurangi nilai sebesar 0,005 pada interval dua tick selama Windy, dengan batas minimum 0,000.
  - Sistem pertumbuhan perlu menerapkan multiplier laju 1,5x pada seluruh tanaman dan proses pertumbuhan buah selama episode Windy.
  - Windy tidak menambah jalur perolehan Mutation dan tidak menambah multiplier harga buah.
  - Pengurangan WaterLevel dapat membantu mengurangi risiko overwatering, sementara percepatan pertumbuhan dapat meningkatkan frekuensi panen. Dampak ekonomi perlu dievaluasi setelah data tanaman, harga jual, dan durasi pertumbuhan ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.


### D-032 · Skip Tutorial dan mulai ulang tutorial dari Pengaturan
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Pemain perlu memiliki pilihan yang jelas untuk melewati panduan awal tanpa kehilangan akses gameplay, sekaligus tetap dapat mempelajari tutorial kembali jika berubah pikiran.
- Keputusan:
  - Setelah pemain menutup Inventory pada alur First Visit, tampilkan panel pilihan aktivitas yang berisi **Mulai Bertani**, **Mulai Mendekorasi**, dan **Skip Tutorial**.
  - Panel pilihan aktivitas hanya ditampilkan satu kali dalam satu rangkaian tutorial. Panel tidak muncul kembali secara otomatis setelah pemain memilih salah satu jalur atau Skip Tutorial.
  - Jika pemain memilih **Skip Tutorial**, tutup panel dan tandai onboarding sebagai selesai/dilewati. Pemain tidak menerima panduan jalur bertani maupun jalur dekorasi pada rangkaian tersebut.
  - Skip Tutorial tidak mengunci atau menyembunyikan fitur gameplay. Pemain tetap dapat menggunakan Inventory, bertani, mendekorasi, dan mengakses seluruh fitur yang tersedia secara normal.
  - Jika pemain memilih Mulai Bertani atau Mulai Mendekorasi, jalankan panduan jalur yang dipilih sesuai D-025. Onboarding selesai setelah satu tindakan kreatif berhasil.
  - Sediakan opsi **Mulai Ulang Tutorial** pada menu Pengaturan. Saat dipilih, tutorial dimulai kembali dari tahap pengenalan Inventory, kemudian berlanjut ke panel pilihan aktivitas dan panduan jalur.
  - Mulai Ulang Tutorial tidak mengulang pesan sambutan D-026. Pesan sambutan tetap hanya menjadi bagian dari kedatangan pertama pemain.
  - Memulai ulang tutorial hanya mengulang state/panduan onboarding. Tidak boleh mereset atau mengubah Life Coin, inventori, Starter Kit, objek yang telah ditempatkan, tanaman, atau progres gameplay pemain.
  - Setelah tutorial selesai atau dilewati, pemain dapat memulainya kembali secara manual melalui Pengaturan.
  - Perilaku penyimpanan dan pemulihan state tutorial ketika pemain disconnect atau keluar di tengah tutorial masih perlu dirinci dalam spec; D-032 tidak menetapkan aturan sesi tersebut.
- Alternatif yang ditolak: Menggunakan tombol "Nanti saja" yang menyiratkan panel akan muncul lagi otomatis; menjadikan panel pilihan aktivitas sebagai fitur permanen; atau mengulang pesan sambutan saat tutorial dimulai ulang.
- Dampak:
  - D-032 melengkapi D-025 dan alur First Visit; tidak menggantikan D-025, D-026, atau D-027.
  - PLAYER_JOURNEY.md dan GDD diperbarui untuk membedakan penyelesaian tutorial, skip, dan restart manual.
  - Menu Pengaturan membutuhkan entri **Mulai Ulang Tutorial**.
  - Tidak ada perubahan pada Starter Kit, inventori, ekonomi, atau akses gameplay.
  - Tidak ada spec yang dinaikkan menjadi READY.


### D-033 · Presisi internal WaterLevel hingga seperseribu
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Menggantikan: Ketentuan presisi 0,01 dan representasi integer seperseratus pada D-018; rentang WaterLevel, batas, label, dan aturan lain D-018 tetap berlaku.
- Konteks: Efek cuaca Rainy membutuhkan penambahan WaterLevel +0,075 per tick. Presisi 0,01 akan memaksa pembulatan dan membuat total perubahan selama satu episode tidak akurat.
- Keputusan:
  - WaterLevel tetap memiliki rentang 0,00 sampai 5,00.
  - Nilai WaterLevel disimpan secara internal dengan presisi 0,001, direpresentasikan sebagai integer 0-5000 dalam satuan seperseribu (misalnya field konseptual `WaterLevelMilli`).
  - UI tetap menampilkan WaterLevel dengan 2 angka desimal. Tampilan dibulatkan untuk presentasi saja; nilai internal tidak boleh dibulatkan pada setiap tick.
  - Semua perubahan WaterLevel dihitung dari nilai internal presisi 0,001, lalu dibatasi pada rentang 0,000-5,000.
  - Contoh: Rainy menambah 0,075 per tick. Setelah 20 tick, total kenaikan adalah tepat 1,500 sebelum penerapan batas maksimum 5,000.
  - D-033 mengubah presisi penyimpanan dan perhitungan, bukan nilai balancing Watering Can, Sprinkler, Soil Aerator, Cloudy, atau Drizzle.
- Alternatif yang ditolak: Membulatkan +0,075 menjadi +0,08 setiap tick, karena menghasilkan total +1,60 setelah 20 tick dan mengubah balancing yang dipilih.
- Dampak:
  - Representasi WaterLevel pada GDD dan FEAT-002 harus menggunakan integer seperseribu.
  - UI tetap menggunakan format dua angka desimal agar mudah dibaca.
  - Semua operasi perubahan WaterLevel wajib server-authoritative.
  - D-033 tidak mengubah rentang bahaya, timer kematian, atau batas maksimum D-018.

### D-034 · Aturan gameplay cuaca Rainy
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Rainy perlu terasa lebih intens daripada Drizzle, tetapi tetap nyaman dan menenangkan, bukan badai atau cuaca ekstrem.
- Keputusan:
  - Rainy memiliki intensitas hujan sedang hingga deras dengan suasana tetap tenang, sejuk, dan sedikit sendu. Rainy bukan Thunderstorm.
  - Selama Rainy, WaterLevel setiap tanaman yang terkena efek cuaca bertambah **0,075 per tick**.
  - Setiap tick, setiap buah eligible melakukan roll Mutation **Wet (Basah)** secara independen dengan peluang **5% per buah per tick**.
  - Setiap tick, buah yang telah memiliki Mutation Wet dan masih eligible melakukan roll evolusi Wet menjadi Mutation **Flooded** dengan peluang **2,5% per buah per tick**.
  - Ketika evolusi berhasil, Mutation Wet digantikan oleh Mutation Flooded pada buah tersebut. Wet tidak lagi tercatat pada buah itu dan multiplier Wet tidak lagi berlaku; multiplier Flooded yang berlaku masih BELUM DIPUTUSKAN.
  - Flooded dari evolusi Rainy adalah Mutation yang sama dengan Flooded yang dapat diperoleh melalui paparan WaterLevel tinggi. Batas satu kali Flooded per buah mengikuti D-035.
  - Seluruh tanaman menerima tambahan waktu pertumbuhan **20%** selama Rainy, tanpa membedakan klasifikasi kebutuhan sinar matahari.
  - Rainy tidak memberikan bonus atau percepatan pertumbuhan.
  - WaterLevel tidak boleh melampaui 5,00. Perhitungan mengikuti presisi internal 0,001 dari D-033.
  - Tick Rainy mengikuti interval 30 detik pada D-018 dan durasi episode mengikuti D-031, yaitu 20 tick / 10 menit.
  - Efek visual dan audio Rainy harus membedakannya dari Drizzle melalui hujan yang lebih tebal/deras, langit lebih kelabu, dedaunan basah, dan genangan kecil/refleksi; detail asset final belum ditetapkan.
  - Peluang kemunculan Rainy, aturan transisi, multiplier dan tampilan Mutation Wet/Flooded, serta penerapan modifier pada tanaman yang baru ditanam ketika Rainy sedang berlangsung masih BELUM DIPUTUSKAN.
  - Aturan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menyamakan Rainy dengan Drizzle; memberi bonus pertumbuhan; atau menjadikan Rainy sebagai badai/Thunderstorm.
- Dampak:
  - Sistem cuaca perlu menjalankan roll Wet dan evolusi Wet→Flooded secara independen per buah eligible.
  - Sistem pertumbuhan perlu menerapkan tambahan waktu 20% untuk semua tanaman.
  - Sistem WaterLevel harus mempertahankan pecahan 0,075 tanpa pembulatan per tick sesuai D-033.
  - Flooded tetap dibatasi satu kali per buah dan berbagi identitas Mutation dengan jalur WaterLevel tinggi sesuai D-035.
  - Tidak ada perubahan source/sink ekonomi yang ditetapkan; multiplier Mutation masih terbuka.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-035 · Peluang Mutation Flooded dan batas satu kali per buah
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Menggantikan: Nilai peluang mutasi banjir pada D-019 dan D-020. Ketentuan satu kali berhasil per buah pada D-021 tetap berlaku dan diperjelas lintas semua jalur perolehan.
- Konteks: Mutation Flooded memiliki dua jalur perolehan, yaitu evolusi Wet selama Rainy dan paparan WaterLevel tinggi. Peluang jalur WaterLevel perlu diturunkan agar seimbang dengan jalur cuaca.
- Keputusan:
  - Pada WaterLevel **4,00-4,99**, setiap buah eligible melakukan roll Mutation Flooded dengan peluang **2,5% per interval paparan 2 menit**.
  - Pada WaterLevel **5,00**, setiap buah eligible melakukan roll Mutation Flooded dengan peluang **2,5% per interval paparan 1 menit**.
  - Interval paparan tetap mengikuti ketentuan D-019 dan D-020; hanya peluangnya yang diubah dari 5% menjadi 2,5%.
  - Mutation Flooded yang diperoleh dari Rainy dan Mutation Flooded yang diperoleh dari WaterLevel tinggi adalah jenis Mutation yang sama.
  - Satu buah hanya dapat memperoleh Mutation Flooded **satu kali sepanjang siklus hidup buah**, tanpa memandang jalur perolehannya.
  - Jika buah memperoleh Flooded melalui evolusi Wet saat Rainy, buah tidak lagi eligible untuk roll Flooded dari WaterLevel tinggi. Jika buah memperoleh Flooded dari WaterLevel tinggi lebih dahulu, buah tidak lagi eligible untuk evolusi Wet menjadi Flooded.
  - Evolusi Wet menjadi Flooded menggantikan Wet sesuai D-034; aturan umum Mutation lain tetap mengikuti D-022.
  - Aturan akumulasi sisa waktu paparan ketika WaterLevel berpindah antara rentang 4,00-4,99 dan 5,00 masih BELUM DIPUTUSKAN.
  - Keputusan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Mempertahankan peluang 5% pada kedua rentang WaterLevel; peluang yang lebih tinggi berisiko membuat Flooded terlalu sering diperoleh selama paparan berbahaya.
- Dampak:
  - D-019 dan D-020 tetap tersimpan sebagai riwayat, tetapi angka peluang aktif digantikan oleh D-035.
  - FEAT-002 dan GDD harus menampilkan peluang 2,5% pada kedua rentang WaterLevel.
  - Status Flooded harus disimpan per buah dan mencegah roll dari semua jalur setelah berhasil.
  - Tidak ada multiplier harga yang ditetapkan; dampak ekonomi masih perlu dianalisis setelah multiplier Mutation diputuskan.
  - Tidak ada spec yang dinaikkan menjadi READY.


### D-031 · Durasi standar episode cuaca non-Sunny
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Sistem cuaca membutuhkan durasi episode yang konsisten agar efek lingkungan, pergantian cuaca, dan perhitungan tick dapat dirancang serta diuji secara terukur.
- Keputusan:
  - Setiap episode cuaca selain **Sunny** berlangsung selama **20 tick**, setara dengan **600 detik atau 10 menit**.
  - Satu tick cuaca berdurasi **30 detik**, mengikuti interval tick lingkungan yang telah digunakan pada D-018.
  - Aturan durasi ini berlaku untuk seluruh cuaca non-Sunny, bukan hanya roster Spring.
  - **Sunny dikecualikan** dari durasi standar ini. Durasi Sunny masih BELUM DIPUTUSKAN.
  - Durasi episode tidak menetapkan peluang kemunculan, urutan transisi, atau jeda antarcuaca.
  - Keputusan ini merupakan aturan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Menggunakan durasi acak untuk setiap episode cuaca non-Sunny sebelum ada kebutuhan desain khusus.
- Dampak:
  - Semua efek cuaca berkala dapat menggunakan 20 tick sebagai durasi episode standar non-Sunny.
  - Efek per tick harus dihentikan setelah episode berakhir dan tidak boleh berjalan melewati batas episode.
  - Sistem cuaca perlu membedakan Sunny dari cuaca lain saat menentukan durasi.
  - Tidak menetapkan perubahan source/sink ekonomi.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-030 · Aturan gameplay cuaca Drizzle
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Drizzle perlu memiliki identitas gerimis lembut dan menenangkan, dengan efek tanaman yang terasa berbeda dari Cloudy tanpa menjadikan hujan ringan sebagai hukuman berat.
- Keputusan:
  - Drizzle memiliki suasana gerimis lembut, tenang, dan menenangkan.
  - Selama Drizzle, WaterLevel setiap tanaman yang terkena efek cuaca bertambah **0,05 per tick**.
  - Penambahan WaterLevel tidak boleh melampaui batas maksimum **5,00** yang ditetapkan D-018.
  - Setiap tick, setiap buah yang eligible melakukan roll Mutation **Wet (Basah)** secara independen dengan peluang **2,5% per buah per tick**.
  - Roll Wet satu buah tidak memengaruhi hasil roll buah lain. Aturan D-022 tetap berlaku: jenis Mutation yang sama hanya dapat tercatat satu kali pada buah yang sama.
  - Selama Drizzle, seluruh tanaman menerima tambahan waktu pertumbuhan **15%**, tanpa membedakan klasifikasi kebutuhan sinar matahari.
  - Drizzle tidak memberikan bonus atau percepatan pertumbuhan.
  - Drizzle tidak menimbulkan efek gameplay lain di luar aturan yang disebutkan, kecuali jika ditetapkan melalui keputusan baru.
  - Tick Drizzle mengikuti interval **30 detik** pada D-018. Durasi episode mengikuti aturan cuaca non-Sunny pada D-031.
  - Multiplier harga Mutation Wet, detail visual Wet, dan aturan penerapan modifier pada tanaman yang baru ditanam ketika Drizzle sedang berlangsung masih BELUM DIPUTUSKAN.
  - Aturan ini merupakan rancangan konsep dan tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Roll Mutation satu kali untuk seluruh tanaman; memberi bonus pertumbuhan pada Drizzle; atau membatasi modifier waktu tumbuh hanya pada tanaman dengan kebutuhan sinar matahari tinggi.
- Dampak:
  - Sistem cuaca perlu menjalankan roll Mutation secara independen untuk setiap buah eligible pada setiap tick Drizzle.
  - Sistem tanaman perlu membedakan WaterLevel dari modifier waktu pertumbuhan; penambahan air tidak otomatis mempercepat pertumbuhan.
  - Karena 2,5% berlaku pada setiap tick, peluang kumulatif dapat menjadi signifikan untuk buah yang eligible sepanjang episode penuh. Nilai ini perlu dievaluasi melalui balancing/playtest tanpa mengubah keputusan secara diam-diam.
  - Tidak ada perubahan source/sink ekonomi yang ditetapkan; Wet berpotensi memengaruhi harga jual setelah multipliernya diputuskan.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-028 · Konsep cuaca Spring: Sunny dan Cloudy
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; belum menjadi persetujuan scope implementasi
- Konteks: Musim Spring membutuhkan identitas atmosfer dan aturan awal cuaca yang konsisten dengan visi Cozy Garden Life Simulator. Cuaca juga menjadi salah satu sumber kondisi lingkungan untuk tanaman dan Mutation, tetapi tidak setiap cuaca harus menghasilkan Mutation.
- Keputusan:
  - Identitas visual Spring adalah **Fresh Nature**: dominasi hijau segar, kuning, dan warna bunga alami; suasana hidup, cerah, dan penuh energi.
  - Pola cuaca normal Spring adalah **Balanced**, dengan cuaca cerah dan hujan relatif seimbang. Distribusi peluang numerik belum ditetapkan.
  - Roster konsep Spring terdiri dari tujuh cuaca: **Sunny, Cloudy, Drizzle, Rainy, Windy, Misty, dan Thunderstorm**.
  - **Sunny** adalah cuaca awal ketika musim Spring dimulai, berperan sebagai cuaca dasar dan sering muncul kembali selama Spring. Sunny bersifat netral: tidak mengubah WaterLevel, waktu pertumbuhan, ukuran buah, atau status tanaman; Sunny tidak menghasilkan Mutation.
  - **Cloudy** berperan sebagai cuaca transisi yang dapat mendahului Drizzle, Rainy, atau Thunderstorm.
  - Saat satu episode Cloudy dimulai, WaterLevel setiap tanaman yang terkena efek cuaca bertambah **0,25 satu kali**. Tidak ada penambahan WaterLevel berkala selama episode Cloudy.
  - Tanaman dengan kebutuhan sinar matahari tinggi menerima tambahan waktu tumbuh **15%** selama Cloudy. Tanaman dengan kebutuhan sinar matahari rendah atau sedang tidak terkena modifier ini.
  - Jika Cloudy dimulai ketika tanaman yang memenuhi syarat sedang dalam proses tumbuh, **sisa waktu pertumbuhannya bertambah 15%**. Progres yang telah diperoleh tidak dihapus.
  - Cloudy tidak menghasilkan Mutation.
  - Durasi, peluang kemunculan, distribusi cuaca, nilai penurunan/penambahan selain yang disebut di atas, dan aturan transisi lengkap masih BELUM DIPUTUSKAN.
  - Roster dan aturan Spring ini merupakan hasil eksplorasi konsep; tidak otomatis memasukkan Seasons & Weather ke scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Mengharuskan semua cuaca menghasilkan Mutation; memberi efek pertumbuhan negatif kepada semua tanaman saat Cloudy; dan menambah WaterLevel secara berkala selama Cloudy.
- Dampak:
  - Concept Backlog dan GDD mencatat identitas Spring serta aturan awal Sunny dan Cloudy sebagai konsep terkonfirmasi.
  - Sistem data tanaman nantinya perlu memiliki klasifikasi kebutuhan sinar matahari agar modifier Cloudy dapat diterapkan secara selektif.
  - Sistem pertumbuhan perlu memperhitungkan modifier waktu pada tanaman yang sedang tumbuh ketika Cloudy dimulai.
  - Semua perubahan WaterLevel dan waktu pertumbuhan tetap harus dihitung server-authoritative jika kelak masuk implementasi.
  - Tidak ada perubahan source/sink ekonomi yang ditetapkan.
  - D-028 tidak menetapkan durasi musim, durasi cuaca, peluang kemunculan, Mutation Cloudy, atau scope rilis.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-029 · Menu informasi kondisi tanaman
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk kebutuhan konseptual UI; detail belum ditetapkan
- Konteks: Pemain perlu dapat memeriksa kondisi tanaman dan memahami faktor yang sedang memengaruhi pertumbuhannya, termasuk efek musim dan cuaca.
- Keputusan:
  - Garden Life akan menyediakan **menu khusus informasi tanaman** yang dapat digunakan pemain untuk memeriksa kondisi tanaman.
  - Menu tersebut harus membantu pemain memahami kondisi tanaman yang dipilih. Informasi rinci yang ditampilkan, susunan panel, cara membuka, interaksi, dan perilaku pada PC/perangkat sentuh masih BELUM DIPUTUSKAN.
  - Informasi efek cuaca yang relevan, termasuk modifier waktu tumbuh Cloudy, perlu dapat dijelaskan kepada pemain melalui UI informasi tanaman ketika efek tersebut berlaku.
  - Contoh field seperti tahap pertumbuhan, progres, sisa waktu, WaterLevel, dan status kondisi masih merupakan kandidat rancangan, bukan daftar final yang disetujui.
  - Keputusan ini menetapkan kebutuhan konseptual UI dan tidak otomatis menetapkan scope First Release atau Vertical Slice.
- Alternatif yang ditolak: Mengharuskan pemain menebak kondisi tanaman hanya dari tampilan visual tanpa akses ke informasi kondisi.
- Dampak:
  - GDD dan Concept Backlog mencatat kebutuhan menu informasi tanaman.
  - Detail UI, field, interaksi, aksesibilitas, dan prioritas implementasi perlu dirancang dalam pembahasan/spec terpisah.
  - Tidak ada perubahan pada ekonomi, pertumbuhan, atau aturan tanaman selain kebutuhan penyampaian informasi yang sudah ditetapkan.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-027 · Prompt Inventory tetap tersedia sampai dibuka
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Pemain perlu mendapat arahan untuk menemukan Starter Kit tanpa harus menghentikan eksplorasi kebun atau terus-menerus dikejar oleh UI.
- Keputusan:
  - Setelah pesan sambutan D-026 selesai dan menghilang, tampilkan penanda visual pada tombol Inventory beserta prompt: **"Perlengkapan kebunmu sudah tersedia. Buka Inventory untuk melihatnya!"**
  - Penanda visual dan prompt tetap tersedia secara halus sampai pemain membuka Inventory.
  - Jika pemain memilih menjelajahi plot dan belum membuka Inventory, prompt tetap tersedia; sistem tidak memaksa pemain kembali ke tombol atau menghentikan eksplorasi.
  - Penanda visual berada pada tombol Inventory, bukan mengikuti posisi karakter atau kamera.
  - Gunakan satu penekanan visual awal yang halus. Jangan mengulang pulse terus-menerus atau menggunakan kedipan cepat.
  - Saat pemain membuka Inventory, prompt dan penanda visual onboarding ini langsung dihilangkan.
  - Jika pemain membuka Inventory sebelum pesan sambutan 3 detik selesai, prompt Inventory tidak perlu ditampilkan setelah pesan sambutan menghilang.
  - Inventory tetap dibuka atas tindakan pemain sendiri; tidak pernah terbuka otomatis.
- Alternatif yang ditolak: Menghilangkan prompt setelah jeda singkat meskipun belum dibuka; membuat prompt mengikuti karakter; mengulang animasi pulse tanpa henti; atau memaksa pemain membuka Inventory.
- Dampak:
  - D-027 melengkapi urutan Arrival & First Impression D-026 dan onboarding Inventory D-025; tidak menggantikan keduanya.
  - PLAYER_JOURNEY.md dan GDD diperbarui untuk menjelaskan perilaku prompt yang persisten tetapi tidak memaksa.
  - Tidak mengubah isi Starter Kit, inventori, source/sink ekonomi, atau aturan gameplay.
  - Tidak menetapkan pemulihan onboarding lintas disconnect/sesi; hal tersebut tetap perlu dirinci dalam spec onboarding.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-026 · Arrival & First Impression pemain baru
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Kedatangan pertama pemain perlu terasa langsung dan ramah, tanpa mengambil alih kontrol atau menambah karakter pemandu yang memperpanjang onboarding.
- Keputusan:
  - Pemain muncul langsung di plot pribadinya dan dapat menggerakkan karakter sejak awal.
  - Kamera menggunakan kondisi normal; tidak ada cinematic, camera lock, atau urutan kamera khusus.
  - Tidak ada NPC pemandu pada momen kedatangan pertama.
  - Saat tiba, tampilkan pesan sambutan singkat: **"Selamat datang di kebunmu! Tempat kecil untuk menciptakan kebun impianmu."**
  - Pesan sambutan tampil selama **3 detik**, lalu menghilang otomatis.
  - Pesan tidak memblokir pergerakan, kamera, atau interaksi pemain. Tidak ada tombol konfirmasi dan pemain tidak perlu menunggu pesan selesai untuk bergerak.
  - Setelah pesan sambutan menghilang, lanjutkan arahan penanda visual dan prompt Inventory sesuai D-025.
  - Pesan sambutan hanya ditampilkan pada kunjungan pertama pemain ke plot pribadinya.
- Alternatif yang ditolak: Cinematic/camera lock saat spawn, NPC pemandu yang menyapa pemain, dan dialog sambutan yang mewajibkan konfirmasi.
- Dampak:
  - PLAYER_JOURNEY.md bagian First Visit diperbarui untuk memasukkan momen kedatangan dan durasi pesan.
  - GDD merangkum pendekatan Arrival & First Impression dan merujuk D-026.
  - Tidak ada perubahan pada Starter Kit, inventori, source/sink ekonomi, atau aturan gameplay.
  - D-026 melengkapi urutan onboarding D-025 dan tidak menggantikannya.
  - D-026 tidak menyetujui scope implementasi di luar pengalaman kedatangan yang dijelaskan dan tidak menaikkan spec apa pun menjadi READY.

### D-025 · Onboarding First Visit dan pengenalan Starter Kit
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Pemain baru perlu memahami bahwa plot awal memang kosong, sementara Starter Kit tersedia di Inventory. Pengenalan harus memberi arah tanpa mengambil kendali pemain atau menjadikan farming sebagai kewajiban.
- Keputusan:
  - Onboarding First Visit menggunakan pendekatan kontekstual dan bertahap, bukan tutorial panjang yang mengunci urutan tindakan pemain.
  - Setelah pemain mengenali plot, UI memberi penanda visual pada tombol Inventory beserta prompt singkat yang menjelaskan bahwa perlengkapan kebun tersedia di sana.
  - Inventory tidak dibuka otomatis. Pemain harus menekan tombol Inventory sendiri.
  - Saat Inventory pertama kali dibuka, ketiga kelompok Starter Kit langsung terlihat: **Tools**, **Farming**, dan **Decorations**.
  - Kelompok diperkenalkan secara bertahap dengan urutan Tools -> Farming -> Decorations melalui highlight dan tooltip/prompt kontekstual.
  - Isi kelompok:
    | Kelompok | Item Starter Kit |
    |---|---|
    | Tools | Shovel, Trowel, Watering Can, Pupuk |
    | Farming | Farm Tile, Benih Wortel |
    | Decorations | Kursi Kayu, Lampu Taman |
  - Pengenalan kelompok tidak mengunci navigasi Inventory. Pemain bebas memilih kelompok lain, melihat item, atau menjelajahi Inventory selama pengenalan berlangsung.
  - Pemain dapat melewati penjelasan kelompok. Detail kontrol dan tampilan final tetap harus dijabarkan dalam dokumen desain/spec UI.
  - Inventory tidak ditutup otomatis. Pemain menutup panel sendiri.
  - Setelah Inventory ditutup, onboarding memperkenalkan pilihan aktivitas awal: **Mulai Bertani** atau **Mulai Mendekorasi**.
  - Kedua pilihan merupakan jalur yang valid. Farming boleh ditonjolkan sebagai jalur rekomendasi, tetapi tidak wajib dan tidak boleh menghalangi pemain memilih dekorasi.
  - Jalur bertani mengarahkan pemain untuk menempatkan Farm Tile, memilih Benih Wortel, lalu menanam. Jalur dekorasi mengarahkan pemain untuk menempatkan Kursi Kayu atau Lampu Taman.
  - Onboarding awal berakhir setelah pemain berhasil melakukan satu tindakan kreatif pada jalur yang dipilih. Setelah itu pemain bebas mengeksplorasi game.
  - Keputusan ini tidak menetapkan waktu tumbuh, hasil panen, harga jual, reward, maupun aturan ekonomi tanaman yang belum memiliki keputusan/spec.
- Alternatif yang ditolak: Membuka Inventory secara otomatis; menyembunyikan kelompok item sampai tutorial selesai; mengunci pemain pada urutan tutorial; atau mewajibkan farming sebelum pemain boleh mendekorasi.
- Dampak:
  - PLAYER_JOURNEY.md bagian First Visit menjadi acuan alur onboarding dan tetap berstatus DRAFT sampai keseluruhan rancangan ditinjau.
  - GDD merangkum prinsip onboarding dan merujuk D-025.
  - UI Inventory perlu mendukung kategori yang langsung terlihat, highlight kontekstual, tooltip/prompt, serta navigasi bebas.
  - Onboarding tidak menambah atau mengurangi item Starter Kit dan tidak menciptakan source/sink ekonomi baru.
  - Metrik evaluasi kandidat: pemain berhasil membuka Inventory sendiri, memahami keberadaan Starter Kit, dan melakukan tindakan kreatif pertama; target numerik menunggu playtest.
  - D-025 tidak menyetujui scope implementasi First Release di luar onboarding yang dirancang dan tidak menaikkan spec apa pun menjadi READY.

### D-022 · Sistem Variant, Mutation, dan perhitungan harga buah
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Buah membutuhkan dua lapisan atribut khusus yang sama-sama mengubah tampilan dan nilai jual, tetapi memiliki aturan perolehan, penumpukan, serta prioritas visual yang berbeda.
- Keputusan:
  - Variant dan Mutation adalah dua sistem terpisah. Keduanya dapat dimiliki oleh buah yang sama dan sama-sama meningkatkan harga jual.
  - Satu buah hanya dapat memiliki satu Variant. Variant yang sudah diperoleh bersifat permanen pada buah tersebut: tidak dapat diganti, ditimpa, atau ditumpuk dengan Variant lain.
  - Variant mengubah tampilan buah dan memiliki prioritas visual tertinggi. Tampilan Variant tidak dapat ditimpa oleh tampilan Mutation.
  - Variant yang telah diperoleh tetap menjadi atribut buah dan tidak hilang ketika buah memperoleh Mutation.
  - Variant Seasonal meningkatkan Rarity buah. Variant Seasonal sangat langka dan memerlukan kondisi khusus. Nama Variant Winter diubah menjadi **Cristal**.
  - Multiplier Variant:
    | Variant | Multiplier harga |
    |---|---:|
    | Seasonal: Cristal (Winter) | 5x |
    | Silver | 1,5x |
    | Gold | 3x |
    | Rainbow | 4x |
  - Mutation juga mengubah tampilan buah dan meningkatkan harga jual. Sebuah buah dapat memiliki beberapa jenis Mutation sekaligus.
  - Mutation yang baru diperoleh dapat menggantikan tampilan Mutation sebelumnya, tetapi tidak menghapus Mutation sebelumnya sebagai atribut atau menghilangkan multiplier ekonominya.
  - Satu jenis Mutation hanya dapat tercatat satu kali pada buah yang sama. Mendapatkan jenis Mutation yang sudah dimiliki tidak menambahkan stack duplikat.
  - Mutation dapat diperoleh melalui cuaca, musim, metode khusus, atau Plant Sprayer. Peluang, kondisi, dan multiplier masing-masing Mutation ditentukan secara individual; nilai multiplier Mutation belum ditetapkan secara global.
  - Perhitungan harga jual menggunakan urutan: **Harga Dasar × Multiplier Variant × Jumlah Multiplier Mutation**.
  - Multiplier Mutation dijumlahkan terlebih dahulu. Contoh: harga dasar 100 C, Variant Seasonal 5x, dan dua Mutation dengan multiplier 2x serta 5x menghasilkan 100 C × 5 × (2 + 5) = **3.500 C**.
  - Jika buah tidak memiliki Variant, faktor Variant menggunakan nilai netral 1x. Jika buah tidak memiliki Mutation, faktor Mutation menggunakan nilai netral 1x.
  - Angka 2x dan 5x pada contoh perhitungan hanya ilustrasi, bukan nilai multiplier Mutation yang telah disetujui.
- Alternatif yang ditolak: Menjadikan Variant dan Mutation satu sistem; mengizinkan Variant ditimpa; menghapus efek ekonomi Mutation yang tampilannya ditimpa; serta mengalikan semua multiplier Mutation satu per satu tanpa penjumlahan terlebih dahulu.
- Dampak:
  - Data buah perlu menyimpan VariantId tunggal dan kumpulan MutationId unik secara persisten.
  - Tampilan buah harus menerapkan prioritas Variant di atas Mutation, sementara semua atribut Mutation tetap dihitung untuk ekonomi.
  - Sistem harga harus menghitung multiplier Variant dan Mutation secara terpisah sesuai urutan rumus.
  - D-021 tetap berlaku khusus untuk batas satu keberhasilan mutasi banjir per buah; D-022 tidak menghapus batas tersebut.
  - Detail tiap Mutation, peluang perolehan, efek tambahan, dan multiplier individual masih harus ditetapkan sebelum spec implementasi dinyatakan lengkap.

### D-023 · Identitas visi jangka panjang Garden Life
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Roadmap perlu memiliki arah produk jangka panjang yang konsisten agar pengembangan sistem dan konten tidak kehilangan identitas utama Garden Life.
- Keputusan:
  - Identitas pengalaman jangka panjang Garden Life adalah **Cozy Garden Life Simulator**.
  - Garden Life berpusat pada kebun pribadi pemain sebagai ruang personal yang terus berkembang.
  - Pengalaman utama yang ingin didukung adalah mendekorasi dan mengekspresikan gaya kebun, mengoleksi tanaman unik, merawat kebun, serta mengunjungi kebun teman.
  - Farming merupakan aktivitas pendukung perkembangan kebun, bukan satu-satunya tujuan permainan.
  - Visi ini berlaku sebagai arah jangka panjang dan tidak otomatis menjadikan seluruh sistem atau ide sebagai scope First Release.
  - Pembagian pekerjaan ke First Release, Post-Release, dan Long-Term Vision digunakan untuk memisahkan prioritas rilis dari pengembangan masa depan. Detail scope tiap lapisan tetap memerlukan analisis dan persetujuan pemilik.
- Alternatif yang ditolak: Memposisikan Garden Life terutama sebagai farming simulator atau game manajemen pertanian berat, karena tidak sesuai dengan prioritas dekorasi, ekspresi personal, dan pengalaman cozy.
- Dampak:
  - GDD dan Roadmap harus menggunakan identitas ini sebagai acuan saat menyusun player journey, prioritas sistem, dan scope.
  - Fitur baru perlu dinilai berdasarkan kontribusinya terhadap kebun sebagai ruang personal, koleksi, perawatan santai, atau interaksi sosial.
  - D-023 tidak menetapkan fitur baru, angka balancing, maupun scope implementasi First Release.

### D-024 · Struktur empat tahap Player Journey
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Garden Life membutuhkan kerangka perjalanan pemain dari pertama kali masuk hingga kebun berkembang agar desain onboarding, core loop, progres, dan fitur jangka panjang memiliki urutan pengalaman yang jelas.
- Keputusan:
  - Player Journey Garden Life dibagi menjadi empat tahap pengalaman:
    1. **First Visit:** pemain mengenal dunia, plot, inventori awal, dan cara memulai.
    2. **Early Garden:** pemain mulai membentuk kebun melalui dekorasi, penanaman, dan perawatan dasar.
    3. **Growing Garden:** pemain memperluas kebun melalui koleksi, variasi, progres, dan interaksi sosial.
    4. **Established Garden:** pemain memiliki kebun dengan identitas personal dan aktivitas berkelanjutan, termasuk aktivitas sosial yang lebih luas.
  - Keempat tahap adalah kerangka pengalaman, bukan level, ranking, atau gerbang waktu. Pemain dapat bergerak dengan kecepatan berbeda dan memilih aktivitasnya.
  - Tahap Established Garden bukan kondisi tamat; tahap tersebut merupakan keadaan berkelanjutan untuk menata, menikmati, berbagi, menemukan inspirasi, dan mengembangkan kebun kembali.
  - Struktur empat tahap menjadi dasar penyusunan Player Journey dan pembahasan scope berikutnya.
  - Persetujuan struktur tidak otomatis menyetujui seluruh fitur yang disebut dalam tahap sebagai scope First Release atau fitur implementasi.
- Alternatif yang ditolak: Menjadikan tahap sebagai level atau milestone waktu yang kaku, karena dapat menciptakan tekanan progres yang tidak sesuai dengan visi cozy.
- Dampak:
  - Dokumen PLAYER_JOURNEY.md menjadi acuan pengalaman dari onboarding hingga jangka panjang.
  - GDD dan Roadmap perlu menautkan Player Journey sebagai artefak Fase 1.
  - Target waktu, level, metrik, dan scope tiap tahap tetap perlu dianalisis dan disetujui terpisah.

# DECISIONS · Log Keputusan

Aturan: **hanya ditambah, tidak dihapus.** Untuk mengubah keputusan, tulis entri baru yang menyebut "Menggantikan D-0xx".
Entri terbaru di paling atas.

### D-128 · Flooded dapat berevolusi selama Rainy dan Thunderstorm
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Menggantikan:
  - Batas sumber evolusi Flooded pada D-094 yang sebelumnya hanya mengizinkan evolusi selama Rainy.
  - Batas sumber Flooded selama Rainy pada D-087 dan D-090 hanya sejauh keputusan tersebut menyebut Rainy sebagai satu-satunya cuaca evolusi. Penghapusan jalur WaterLevel tinggi pada D-087 tetap berlaku.
- Konteks: Pemilik menegaskan bahwa Flooded dapat diperoleh dari hujan yang cukup deras, tetapi bukan dari semua cuaca basah. Rainy dan Thunderstorm termasuk hujan; Drizzle hanya gerimis ringan dan Misty bukan hujan.
- Keputusan:
  - Mutation Flooded hanya dapat diperoleh melalui evolusi Wet → Flooded selama **Rainy** atau **Thunderstorm**.
  - Peluang evolusi Flooded adalah **1,0% per buah per tick** pada Rainy dan **1,0% per buah per tick** pada Thunderstorm.
  - Drizzle tidak memberikan roll evolusi Flooded karena hanya gerimis ringan.
  - Misty tidak memberikan roll evolusi Flooded karena bukan cuaca hujan.
  - Buah harus sudah memiliki Wet sebelum tick berjalan untuk melakukan roll evolusi. Buah yang baru memperoleh Wet pada tick berjalan tidak melakukan roll Flooded pada tick yang sama.
  - Jika evolusi berhasil, Flooded menggantikan Wet. Wet tidak lagi tercatat pada buah.
  - Flooded tidak diperoleh dari WaterLevel tinggi. Batas satu kali per buah tetap berlaku.
  - Peluang Wet 2,5% per tick pada Drizzle, Rainy, Misty, dan Thunderstorm tetap mengikuti D-086/D-094.
- Dampak:
  - GDD, PRD Spring, Mutation Database, dan README harus mencatat Rainy serta Thunderstorm sebagai sumber evolusi Flooded; Drizzle dan Misty bukan sumber evolusi.
  - D-094 tetap berlaku untuk peluang 1,0%, urutan evaluasi, dan penggantian Wet, dengan cakupan cuaca diperluas oleh keputusan ini.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-127 · Evolusi Shocked menjadi Charged hanya pada sambaran petir lanjutan
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Menggantikan:
  - Ketentuan D-094 dan D-101 yang menempatkan roll Charged 15% pada sambaran yang sama ketika Shocked pertama kali diberikan.
  - Interpretasi timing evolusi Shocked → Charged yang bertentangan pada dokumen turunan.
- Konteks: Pemilik menetapkan bahwa Charged hanya muncul ketika buah yang sudah memiliki Shocked terkena sambaran petir lagi. Charged juga harus menjadi hasil evolusi yang permanen.
- Keputusan:
  - Buah yang belum memiliki Shocked dan terkena sambaran petir memperoleh Shocked dengan peluang **100%**.
  - Sambaran yang sama yang pertama kali memberikan Shocked **tidak** melakukan roll Charged.
  - Jika buah yang sudah memiliki Shocked sebelum sambaran petir berikutnya terkena sambaran, buah tersebut melakukan roll Charged dengan peluang **15% per buah per sambaran**.
  - Jika roll berhasil, Charged menggantikan Shocked. Shocked dan Charged tidak dapat dimiliki bersamaan.
  - Jika roll gagal, buah tetap memiliki Shocked dan eligible untuk roll Charged pada sambaran petir berikutnya selama syarat lainnya tetap terpenuhi.
  - Buah yang sudah memiliki Charged mempertahankan Charged secara permanen. Sambaran petir berikutnya tidak menghapus, mengubah, atau melakukan roll ulang terhadap Charged.
  - Charged tetap memiliki Mutation Value **+6,0** sesuai D-103. Shocked tetap memiliki Mutation Value **+4,0** sesuai D-101; nilai Shocked tidak lagi dihitung setelah evolusi.
  - Identitas Shocked sebagai dampak listrik langsung dan Charged sebagai energi listrik tersimpan tetap mengikuti D-093.
- Dampak:
  - GDD, PRD Spring, dan Mutation Database harus menggunakan urutan pemberian Shocked pada sambaran pertama dan roll evolusi Charged hanya pada sambaran berikutnya.
  - D-101 tetap berlaku untuk model Mutation Value aditif, rumus harga, dan prinsip evolusi yang menggantikan Mutation asal, kecuali timing roll Charged yang diperbarui oleh D-127.
  - D-094 tetap berlaku untuk aturan evaluasi Mutation Spring lainnya; hanya timing roll Charged yang digantikan oleh D-127.
  - Tidak ada perubahan pada rarity, visual identity, gameplay effect, eligibility universal, atau nilai Mutation Shocked/Charged.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.


### D-021 · Setiap buah hanya dapat memperoleh mutasi banjir satu kali
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Menggantikan: D-019 dan D-020 hanya pada bagian apakah buah yang sudah berhasil bermutasi dapat menerima mutasi banjir lanjutan.
- Konteks: Peluang mutasi banjir 5% per menit tetap dapat menghasilkan mutasi berulang pada buah yang sama jika tanaman dibiarkan kebanjiran cukup lama. Mutasi bertumpuk dapat menjadikan membiarkan tanaman dalam kondisi berbahaya sebagai strategi farming yang terlalu menguntungkan.
- Keputusan:
  - Setiap buah hanya dapat berhasil memperoleh mutasi banjir satu kali sepanjang siklus hidup buah tersebut.
  - Setelah mutasi banjir berhasil diterapkan pada sebuah buah, buah itu tidak lagi mengikuti roll mutasi banjir berikutnya.
  - Jika roll gagal, buah tetap eligible untuk roll berikutnya sesuai interval paparan dan peluang yang berlaku pada WaterLevel.
  - Aturan ini tidak mengubah peluang atau interval: WaterLevel 4,00-4,99 tetap 5% per 2 menit paparan; WaterLevel 5,00 tetap 5% per 1 menit paparan, mengikuti D-019 dan D-020.
  - Status keberhasilan mutasi banjir harus disimpan per buah dan divalidasi server-authoritative.
- Alternatif yang ditolak: Mengizinkan mutasi banjir berulang/bertumpuk pada buah yang sama, karena durasi banjir yang lebih lama akan memberi keuntungan mutasi berulang dan mendorong pemain sengaja membiarkan tanaman dalam kondisi berbahaya.
- Dampak: FEAT-002 diperbarui ke v11. Data buah perlu menyimpan penanda apakah mutasi banjir sudah berhasil diterapkan. Buah yang sudah bermutasi tetap dapat dipanen seperti biasa; aturan ini hanya membatasi roll mutasi banjir lanjutan.
 

### D-011 · Area dan penumpukan efek penyiraman
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Menentukan bentuk area penyiraman dan batas penumpukan efek agar Watering Can serta Sprinkler memiliki aturan dasar yang konsisten.
- Keputusan:
  - Area efek penyiraman berbentuk lingkaran.
  - Efek penyiraman dapat bertambah melalui penggunaan berulang atau sumber penyiraman lain, tetapi hanya sampai batas maksimum.
  - Efek gabungan tidak boleh melewati batas maksimum yang ditetapkan dalam balancing.
  - Radius area dan nilai batas maksimum belum ditentukan dan harus ditetapkan dalam spec sebelum implementasi.
- Alternatif yang ditolak: Efek penyiraman tanpa batas, karena dapat mempercepat pertumbuhan secara tidak terkendali dan merusak ekonomi tanaman.
- Dampak: Watering Can dan Sprinkler menggunakan area lingkaran. Sistem pertumbuhan perlu menghitung efek gabungan secara server dan membatasi hasilnya pada cap. Angka radius serta cap tetap menjadi parameter tuning.


### D-012 · Toleransi air dan risiko overwatering tanaman
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Penyiraman yang dapat ditumpuk membutuhkan batas biologis agar pemain tidak memperoleh keuntungan tanpa risiko dari penyiraman berulang.
- Keputusan:
  - Setiap tanaman memiliki batas toleransi terhadap air.
  - Penyiraman berlebihan yang melewati toleransi tanaman dapat menyebabkan tanaman mati.
  - Batas toleransi dapat berbeda antarjenis tanaman dan harus menjadi parameter data tanaman.
  - Nilai toleransi, akumulasi air per aplikasi, pemulihan kadar air, serta durasi/kondisi kematian belum ditentukan dan harus dirinci dalam spec.
- Alternatif yang ditolak: Semua tanaman menerima penyiraman tanpa risiko, karena menghilangkan konsekuensi dari penggunaan alat secara berlebihan.
- Dampak: Sistem tanaman perlu melacak kadar air secara terpisah dari bonus pertumbuhan. Watering Can dan Sprinkler dapat menambah kadar air; sistem harus memeriksa toleransi tanaman secara server-authoritative.

### D-013 · Pemulihan tanaman dari overwatering
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Kematian tanaman akibat kelebihan air perlu memberi konsekuensi tanpa menghukum pemain secara instan.
- Keputusan:
  - Tanaman yang kadar airnya melewati toleransi masuk status Overwatered, bukan langsung mati.
  - Tanaman memiliki kesempatan pulih jika kadar air turun kembali ke atau di bawah batas toleransi sebelum durasi kematian tercapai.
  - Jika tanaman terus berada di atas batas toleransi hingga durasi kematian tercapai, tanaman mati.
  - Pemulihan membatalkan hitungan waktu menuju kematian dan mengembalikan status tanaman ke kondisi tidak Overwatered.
  - Durasi kematian, laju penurunan kadar air, serta aturan apakah tanaman yang pulih mengalami penalti sementara masih harus ditentukan dalam balancing/spec.
- Alternatif yang ditolak: Kematian instan saat toleransi terlampaui; dianggap terlalu menghukum untuk game santai.
- Dampak: Sistem tanaman perlu mencatat awal status Overwatered, mengevaluasi kadar air secara server-authoritative, membatalkan timer kematian ketika kadar air pulih, dan menyimpan status secara aman saat plot unload atau pemain disconnect.

### D-014 · Kebutuhan alat untuk mengurangi kadar air tanah
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Tanaman yang Overwatered membutuhkan cara aktif untuk mengurangi kadar air agar pemain memiliki kesempatan menyelamatkannya sebelum durasi kematian tercapai.
- Keputusan:
  - Garden Life membutuhkan satu tool yang dapat membantu mengurangi kadar air berlebih pada tanah/tanaman.
  - Tool ini menjadi opsi pemulihan aktif selain menunggu kadar air berkurang secara alami.
  - Nama tool, status permanen/consumable, target penggunaan, besaran pengurangan air, dan cooldown BELUM DIPUTUSKAN.
- Alternatif yang ditolak: Hanya mengandalkan pengeringan alami, karena pemain tidak memiliki tindakan langsung untuk menyelamatkan tanaman yang mendekati batas kematian.
- Dampak: FEAT-002 harus mencakup tool pengurang kadar air. Semua angka dan detail operasional wajib ditentukan sebelum spec READY.

### D-015 · Mekanik Soil Aerator
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Pemain membutuhkan cara aktif untuk mengurangi kadar air berlebih pada beberapa tanaman sekaligus tanpa membuat pemulihan terjadi secara instan.
- Keputusan:
  - Nama tool: Soil Aerator.
  - Soil Aerator merupakan consumable.
  - Area efek Soil Aerator berbentuk lingkaran.
  - Soil Aerator mempercepat pengeringan secara bertahap, bukan mengurangi kadar air secara instan.
  - Radius, laju pengeringan, durasi efek, konsumsi per penggunaan, dan aturan penumpukan area masih harus ditetapkan dalam balancing/spec.
- Alternatif yang ditolak: Alat permanen dengan target satu tanaman dan pengurangan instan; pemilik memilih item consumable dengan efek area dan pengeringan bertahap.
- Dampak: FEAT-002 harus memproses pengurangan WaterLevel secara berkala pada tanaman yang berada di area lingkaran selama efek aktif. Pemulihan dari Overwatered tetap mengikuti D-013.

### D-016 · Durasi zona Soil Aerator
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Digantikan oleh D-018
- Konteks: Menentukan lama efek pengeringan area dari satu penggunaan Soil Aerator.
- Keputusan:
  - Satu zona Soil Aerator aktif selama 3 menit (180 detik) sejak aktivasi berhasil.
  - Setelah durasi habis, zona berhenti memberikan efek pengeringan.
  - Radius, interval tick, dan laju pengurangan kadar air masih harus ditentukan melalui balancing.
- Alternatif yang ditolak: Durasi 5 atau 10 menit; pemilik memilih 3 menit.
- Dampak: FEAT-002 harus menghentikan efek zona tepat setelah 180 detik berdasarkan waktu server.

### D-020 · Peluang mutasi banjir diturunkan menjadi 5%
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Menggantikan: D-019 khusus nilai peluang mutasi pada WaterLevel 5,00. Aturan independen per buah dan interval 1 menit tetap berlaku.
- Konteks: Peluang mutasi banjir 15% per buah per menit menghasilkan peluang kumulatif sekitar 91,3% selama 15 roll, terlalu tinggi untuk pengalaman cozy dan durasi kematian tanaman 15 menit.
- Keputusan:
  - Setiap buah memiliki roll mutasi independen; hasil satu buah tidak memengaruhi buah lain.
  - Pada WaterLevel 4,00-4,99, peluang mutasi tetap 5% per buah untuk setiap interval paparan lengkap selama 2 menit.
  - Pada WaterLevel 5,00, peluang mutasi banjir diturunkan dari 15% menjadi 5% per buah untuk setiap interval paparan lengkap selama 1 menit.
  - Roll mutasi diproses server-authoritative.
  - Jika satu buah menerima 15 roll independen pada level 5, peluang kumulatif minimal satu mutasi adalah 1 - (0,95^15) = sekitar 53,7%.
  - Urutan pemrosesan roll interval terakhir dan timer kematian pada batas 15 menit perlu ditetapkan di spec; jika tanaman mati sebelum roll ke-15, hanya 14 roll yang terjadi dan peluang kumulatifnya sekitar 51,2%.
  - Aturan sisa waktu paparan saat WaterLevel berpindah antara 4,00-4,99 dan 5,00, serta apakah buah yang sudah bermutasi dapat mengalami mutasi lanjutan, masih BELUM DIPUTUSKAN.
- Alternatif yang ditolak: Mempertahankan 15% per menit, karena peluang kumulatifnya terlalu tinggi untuk risiko yang seharusnya tetap terasa sebagai kejadian khusus.
- Dampak: FEAT-002 diperbarui ke v10. Risiko mutasi banjir tetap lebih tinggi per satuan waktu daripada mutasi level 4, tetapi tidak lagi hampir pasti selama seluruh jendela Overwatered.

### D-019 · Mutasi buah dihitung secara independen per buah
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif, dengan peluang level 5 digantikan oleh D-020
- Konteks: Mutasi akibat kelebihan air perlu menghasilkan variasi per buah, bukan satu hasil mutasi yang diterapkan ke seluruh tanaman.
- Keputusan:
  - Setiap buah yang terpapar kondisi air berlebih memiliki peluang mutasi sendiri. Hasil roll satu buah tidak memengaruhi buah lain pada tanaman yang sama.
  - Pada WaterLevel 4,00-4,99, peluang mutasi adalah 5% untuk setiap buah pada setiap interval paparan 2 menit.
  - Pada WaterLevel 5,00, peluang mutasi banjir awalnya 15% untuk setiap buah pada setiap interval paparan 1 menit; nilai ini kemudian diturunkan menjadi 5% oleh D-020.
  - Roll mutasi diproses server-authoritative.
  - Aturan akumulasi sisa waktu paparan ketika WaterLevel berpindah antara rentang 4 dan level 5, serta apakah buah yang sudah bermutasi masih dapat mengalami mutasi lanjutan, belum diputuskan dan tidak boleh ditebak saat implementasi.
- Analisis balancing:
  - Analisis awal 15% per roll menghasilkan peluang kumulatif 91,3%; nilai peluang tersebut digantikan oleh D-020.
  - Pada WaterLevel 4 dengan 7 roll independen selama 14 menit, peluang kumulatif minimal satu mutasi adalah 1 - (0,95^7) = sekitar 30,2%.
  - Angka 15% dipilih pemilik sebagai risiko mutasi banjir yang tinggi. Angka ini bukan peluang sekali per tanaman, melainkan per buah per interval.
- Dampak: Setiap buah membutuhkan pencatatan paparan/roll yang cukup agar peluang diterapkan independen dan tidak bergantung pada frekuensi update client.

### D-018 · Skala WaterLevel pecahan dan tuning penyiraman/pengeringan
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Menggantikan: D-017 untuk representasi skala dan nilai perubahan WaterLevel, serta D-016 untuk durasi Soil Aerator. Ketentuan level 4/5 sebagai kondisi berbahaya tetap dipertahankan dengan penyesuaian numerik.
- Konteks: Nilai penyiraman dan pengeringan membutuhkan perubahan pecahan, sehingga WaterLevel integer 0-5 tidak lagi memadai.
- Keputusan:
  - WaterLevel memiliki rentang 0,00 sampai 5,00 dan presisi 0,01. Rekomendasi implementasi: simpan sebagai integer 0-500 dalam satuan seperseratus untuk menghindari galat floating point.
  - Label: 0 = Kering; 1 = Tanah sedikit basah; 2 = Tanah lumayan basah; 3 = Tanah Basah (rekomendasi umum); 4 = Tanah terlalu basah/Overwatered; 5 = Tanah kebanjiran/Flooded. Nilai pecahan di antara label tetap valid.
  - WaterLevel >=4,00 memicu kondisi berbahaya dan timer kematian. Tanaman mati setelah 15 menit terus-menerus berada pada WaterLevel >=4,00. Jika WaterLevel turun di bawah 4,00 sebelum timer habis, tanaman pulih dan timer dibatalkan.
  - Satu tick sistem berdurasi 30 detik.
  - Watering Can menambah WaterLevel 0,50 per penggunaan pada setiap tanaman yang terkena.
  - Sprinkler menambah WaterLevel 0,15 per tick selama 10 menit (600 detik / 20 tick).
  - Soil Aerator mengurangi WaterLevel 0,50 per tick dan zona aktif selama 2,5 menit (150 detik / 5 tick).
  - Pengeringan alami dipicu cuaca panas atau musim Summer. Laju dan interval pengurangan belum ditentukan.
  - Saat WaterLevel mencapai 4,00 atau lebih, Billboard Alert muncul di atas tanaman.
  - Pemicu mutasi buah (nilai awal): pada rentang WaterLevel 4,00-4,99, peluang mutasi 5% per 2 menit paparan; pada WaterLevel 5,00, peluang mutasi banjir 25% per 1 menit paparan. Nilai 25% level 5 kemudian digantikan oleh D-019 menjadi 15% per buah per 1 menit.
- Alternatif yang ditolak: Mempertahankan WaterLevel integer saja, karena tidak dapat mewakili penambahan 0,15 dari Sprinkler.
- Dampak: FEAT-002 dan GDD harus menggunakan skala pecahan yang sama. Seluruh perubahan WaterLevel, timer kematian, dan peluang mutasi dihitung server-authoritative.

### D-017 · Skala kadar air tanaman 0-5
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Digantikan oleh D-018
- Konteks: Sistem kadar air perlu memakai skala sederhana dan mudah dibaca pemain, sekaligus membedakan kelebihan air dari kondisi banjir.
- Keputusan:
  - WaterLevel menggunakan bilangan bulat dari 0 sampai 5.
  - Level 4 berarti Overwatered (kelebihan air).
  - Level 5 berarti Flooded (tanah/tanaman berada dalam kondisi banjir).
  - Level tidak boleh kurang dari 0 atau lebih dari 5.
  - Turun dari level 5 ke level 4 belum memulihkan tanaman; pemulihan baru terjadi ketika WaterLevel turun ke level 3 atau lebih rendah, mengikuti D-013.
  - Episode Overwatered dimulai ketika WaterLevel naik dari level 0-3 ke level 4 atau 5. Timer kematian terus berjalan selama WaterLevel berada pada level 4 atau 5; perpindahan antara level 4 dan 5 tidak memulai ulang timer.
  - Rentang kadar air ideal dapat berbeda menurut jenis tanaman pada level 0-3. Level 4 dan 5 selalu dianggap kondisi kelebihan air.
  - Soil Aerator mengurangi WaterLevel sebanyak 1 level per tick pada setiap tanaman di area lingkaran selama zona aktif. Interval tick masih harus ditentukan melalui balancing.
- Alternatif yang ditolak: Skala kontinu 0-100 untuk WaterLevel, karena pemilik memilih level diskret yang lebih mudah dibaca dan diseimbangkan.
- Dampak: FEAT-002 menggunakan integer WaterLevel 0-5. Logika status tanaman, UI, Watering Can, Sprinkler, pengeringan alami, dan Soil Aerator harus memakai skala yang sama. Rekomendasi interval tick, radius, dan jumlah zona aktif tetap parameter tuning terpisah.

## Format

```
### D-XXX · Judul singkat
- Tanggal:
- Diputuskan oleh: Pemilik / ChatGPT disetujui / Claude disetujui
- Status: Aktif / Digantikan oleh D-YYY
- Konteks: kenapa ini perlu diputuskan
- Keputusan: apa yang dipilih
- Alternatif yang ditolak: dan alasannya
- Dampak: ke desain / kode / asset
```

---

### D-010 · Komposisi Starter Kit pemain baru
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Menentukan perlengkapan awal agar pemain dapat memulai pertanian di plot kosong dan memiliki sedikit dekorasi untuk personalisasi.
- Keputusan:
  - Starter Kit gratis berisi 8 jenis item dengan jumlah awal:
    | Item | Jumlah |
    |---|---:|
    | Shovel | 1 |
    | Watering Can | 10 |
    | Pupuk | 1 |
    | Farm Tile | 2 |
    | Trowel | 1 |
    | Benih Wortel | 10 |
    | Kursi Kayu | 1 |
    | Lampu Taman | 1 |
  - Shovel digunakan untuk menghapus tanaman dan merupakan alat permanen, tidak habis karena digunakan.
  - Trowel digunakan untuk memindahkan tanaman dan merupakan alat permanen, tidak habis karena digunakan.
  - Kursi Kayu dan Lampu Taman adalah dua dekorasi dalam Starter Kit.
  - Watering Can berjumlah 10 unit item. Kapasitas, konsumsi air, refill, dan apakah tiap unit merupakan alat terpisah atau persediaan belum ditentukan.
  - Efek numerik, target penggunaan, dan aturan konsumsi Pupuk belum ditentukan.
  - Waktu pemberian Starter Kit dan kebijakan pemberian ulang setelah reset akun tetap BELUM DIPUTUSKAN.
- Alternatif yang ditolak: Starter Kit dekorasi-dominan atau kit tanpa perlengkapan farming; pemilik memilih kit yang memprioritaskan pertanian.
- Dampak: Inventori/onboarding harus memberikan kuantitas di atas tanpa menempatkan objek otomatis di plot. Kit menjadi sumber item awal, bukan sumber Life Coin. Detail alat dan farming harus ditetapkan dalam spec sebelum implementasi.

---

### D-009 · Starter Kit gratis untuk pemain baru
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Plot dimulai kosong sesuai D-008. Pemain tetap membutuhkan cara untuk mulai membangun tanpa harus menghabiskan saldo awal sebelum memahami permainan.
- Keputusan:
  - Pemain baru menerima Starter Kit secara gratis.
  - Starter Kit diberikan sebagai item inventori, bukan objek yang otomatis ditempatkan di plot.
  - Jenis item, jumlah tiap item, waktu pemberian yang tepat, dan apakah kit dapat diperoleh kembali setelah reset akun masih BELUM DIPUTUSKAN.
- Alternatif yang ditolak: Memulai dengan inventori kosong dan mewajibkan pembelian item pertama menggunakan Life Coin; pendekatan ini berisiko menghambat pengalaman awal.
- Dampak: Onboarding dan inventori harus mendukung pemberian item gratis. Starter Kit menjadi sumber item awal (bukan sumber Life Coin); harga toko dan ekonomi tetap perlu diseimbangkan terpisah.

### D-008 · Kondisi awal plot pemain
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Garden Life berfokus pada kreativitas dan ekspresi personal melalui pembangunan serta dekorasi kebun. Kondisi awal plot menentukan seberapa besar ruang kreasi yang dimiliki pemain sejak pertama masuk.
- Keputusan:
  - Saat pertama kali pemain memasuki plot miliknya, area plot dimulai dalam kondisi kosong.
  - Tidak ada dekorasi, bangunan, atau tanaman yang sudah ditempatkan di plot pada kondisi awal.
  - Keputusan ini mengatur objek yang sudah berada di dunia/plot, bukan isi inventori. Starter inventory, hadiah tutorial, dan item awal masih belum diputuskan.
- Alternatif yang ditolak: Kebun starter yang sudah memiliki dekorasi dan tanaman; ditolak agar pemain membentuk identitas kebunnya sendiri sejak awal.
- Dampak: Onboarding perlu membantu pemain memperoleh atau menempatkan objek pertama tanpa mengandalkan dekorasi bawaan. Isi starter inventory dan hadiah tutorial harus dirancang terpisah dan tidak boleh diasumsikan dari keputusan ini.

### D-007 · Skala world grid dan footprint tile
- Tanggal: 2026-11-15
- Diputuskan oleh: ChatGPT (rekomendasi desain; disetujui melalui delegasi pemilik)
- Status: Aktif
- Konteks: Istilah grid 5×5 perlu diterjemahkan menjadi ukuran dunia Roblox yang konsisten dengan ukuran plot dan mudah digunakan untuk menyusun tile.
- Keputusan:
  - Satu sel grid berukuran 4 × 4 studs.
  - Satu Farm Tile atau Build Tile memiliki footprint 5 × 5 sel grid, yaitu 20 × 20 studs.
  - Ukuran plot Stage 1 sebesar 80 × 80 studs setara dengan area 4 × 4 footprint tile; Stage 2 = 8 × 8, Stage 3 = 12 × 12, dan Stage 4 = 16 × 16 footprint tile.
  - Ukuran 4 studs per sel menjadi unit grid dasar untuk placement tile. Objek free placement tetap mengikuti aturan free placement; Snap to Grid menggunakan kelipatan unit grid ini kecuali aturan asset tertentu ditetapkan kemudian.
- Alternatif yang ditolak: 1 stud per sel karena menghasilkan footprint tile 5 × 5 studs dan grid sangat rapat; 5 studs per sel karena footprint tile menjadi 25 × 25 studs dan tidak membagi ukuran plot 80 studs secara utuh.
- Dampak: FEAT-001 dan asset pipeline harus menggunakan skala grid 4 studs. Tile perlu memiliki footprint 20 × 20 studs. Batas pivot, origin grid plot, toleransi snapping, dan ukuran bounding volume asset tetap harus ditentukan secara teknis tanpa mengubah unit dasar ini.

### D-006 · Hak Build multiplayer berdasarkan kepemilikan objek
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Menetapkan batas kolaborasi Build Mode agar anggota dapat berkontribusi pada kebun bersama tanpa kehilangan kendali atas objek yang mereka miliki.
- Keputusan:
  - Original Owner memiliki hak pengelolaan penuh atas Build Mode dan seluruh objek pada plot.
  - Active Owner memiliki hak pengelolaan penuh selama memegang kendali aktif plot.
  - Anggota dapat memasang objek dari inventori miliknya sendiri.
  - Anggota dapat memindahkan dan menyimpan hanya objek yang OwnerUserId-nya sama dengan UserId anggota tersebut.
  - Anggota tidak dapat memindahkan atau menyimpan objek milik pemain lain.
  - Anggota tidak dapat mengelola hak anggota plot.
  - Server wajib memvalidasi peran pemain dan kepemilikan objek untuk setiap operasi Place, Move, dan Store; UI client bukan sumber otoritas izin.
- Alternatif yang ditolak: Semua anggota dapat mengubah semua objek, karena berisiko menghilangkan hasil dekorasi pemain lain; hanya Original Owner yang boleh Build, karena terlalu membatasi co-op.
- Dampak: FEAT-001 harus menerapkan pemeriksaan izin berbasis peran dan OwnerUserId. Original Owner dan Active Owner dapat membantu mengatur seluruh kebun, sedangkan anggota memiliki ruang kontribusi yang terbatas pada objek sendiri. Hak Shared Savings, farming, undangan, dan pengelolaan anggota di luar Build Mode tidak ditentukan oleh keputusan ini.

### D-005 · Hybrid Collision untuk Build Mode
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Menjaga struktur bangunan tetap rapi tanpa menghilangkan kebebasan menyusun tanaman dan dekorasi kecil.
- Keputusan: Build Mode menggunakan Hybrid Collision. GroundTile tidak boleh bertumpuk dengan GroundTile lain dan tidak memblokir objek di atasnya. Solid (bangunan/objek besar) tidak boleh bertabrakan dengan Solid atau Detail. Detail (tanaman/dekorasi kecil) boleh bertumpuk dengan Detail lain, tetapi tidak boleh menembus Solid. Setiap asset wajib memiliki PlacementProfile dan bounding volume.
- Alternatif yang ditolak: Strict Placement untuk semua objek karena terlalu membatasi dekorasi; Full Free Placement karena memungkinkan bangunan saling menembus.
- Dampak: Metadata setiap asset harus mendefinisikan profil tabrakan dan bounding volume. Surface placement seperti pot di atas meja belum termasuk dan memerlukan aturan terpisah.

### D-004 · Sistem Hybrid Placement untuk tile dan objek kebun
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Menetapkan fondasi penempatan agar penyusunan area kebun tetap rapi tanpa membatasi kreativitas dekorasi.
- Keputusan:
  - Farm Tile dan Build Tile menggunakan grid placement dengan ukuran grid 5×5.
  - Dekorasi, bangunan, dan tanaman menggunakan free placement; objek tersebut tidak wajib berada pada titik grid dan tidak memerlukan tile sebagai alas/slot.
  - Pemain dapat mengaktifkan atau menonaktifkan Snap to Grid sebagai bantuan opsional untuk objek free placement.
  - Rotasi objek menggunakan interval 90° sebagai aturan awal.
- Alternatif yang ditolak: Mewajibkan semua objek mengikuti grid, karena membatasi kebebasan menata kebun; menempatkan tile secara bebas, karena menghilangkan struktur dasar area.
- Dampak: Build Mode perlu membedakan kategori penempatan tile dan objek free placement. UI harus menyediakan kontrol Snap to Grid dan rotasi. Batas area, tabrakan, batas jumlah objek, pemindahan, serta penyimpanan layout masih memerlukan perincian sebelum implementasi.

### D-002 · Identitas Garden Life: dekorasi kebun sebagai fokus utama
- Tanggal: 2026-11-15
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Menentukan arah utama agar fitur farming, sosial, dan ekonomi tidak membuat game kehilangan identitas.
- Keputusan: Garden Life berfokus pada pengalaman santai membangun dan mendekorasi kebun. Manajemen dan ekonomi hadir dalam porsi ringan sebagai pendukung pengalaman tersebut.
- Alternatif yang ditolak: Farming simulator dengan manajemen/ekonomi mendalam sebagai fokus utama.
- Dampak: Prioritas desain adalah dekorasi dan ekspresi personal, lalu pengalaman sosial/co-op, farming santai, dan terakhir manajemen/ekonomi ringan. Fitur yang menambah grind atau tekanan ekonomi harus dievaluasi terhadap identitas ini.

### D-003 · Fondasi plot, tile, ekspansi, dan Shared Savings
- Tanggal: 2026-09-13 (diskusi desain; dicatat ke repo 2026-11-15)
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Menetapkan fondasi kebun pribadi dan kolaborasi agar sistem dekorasi dan ekonomi bersama punya aturan kepemilikan yang jelas.
- Keputusan:
  - Satu server menyediakan 4 plot persisten.
  - Setiap plot memiliki Original Owner permanen dan Active Owner untuk kendali aktif.
  - Kapasitas awal plot adalah 2 pemain dan dapat ditingkatkan menjadi maksimal 3 pemain.
  - Pemain yang menerima undangan berpindah dari plot miliknya sendiri ke plot pengundang; plot asalnya menjadi tersedia.
  - Jika Active Owner terputus, kendali berpindah ke anggota lain sesuai aturan transfer; ketika Original Owner kembali, kendali kembali kepadanya.
  - Farm Tile dan Build Tile berukuran 5×5, dibeli dan masuk inventori sebelum ditempatkan. Dekorasi tidak memerlukan tile.
  - Ukuran plot: Stage 1 = 80×80, Stage 2 = 160×160, Stage 3 = 240×240, Stage 4 = 320×320.
  - Setiap upgrade menambah +40 area kiri, +40 kanan, +80 belakang, dan +0 depan. Objek yang sudah ditempatkan tetap pada posisi tetap.
  - Saldo awal pribadi adalah 1.000 Life Coin.
  - Shared Savings dimiliki plot dan terpisah dari saldo pribadi.
  - Anggota yang sudah berada di plot saat Shared Savings dibuat mendapat akses otomatis. Anggota yang bergabung kemudian membayar biaya administrasi 5.000 Life Coin dan harus disetujui Original Owner.
  - Spending Limit mingguan berlaku pada seluruh pembelian yang memakai Shared Savings. Original Owner dapat mengubah atau menghapus batas tersebut (Unlimited).
- Alternatif yang ditolak: Menyamakan Active Owner dengan pemilik permanen; menjadikan dekorasi bergantung pada tile; mencampur saldo pribadi dengan saldo plot.
- Dampak: Sistem data harus memisahkan identitas pemilik permanen, kendali aktif, saldo pribadi, saldo bersama, inventori, dan hak akses. Detail transfer Active Owner, transaksi, serta biaya upgrade masih memerlukan spec.

### D-001 · Repo GitHub sebagai sumber kebenaran
- Tanggal: [ISI]
- Diputuskan oleh: Pemilik
- Status: Aktif
- Konteks: Dua AI (ChatGPT dan Claude) bekerja di proyek yang sama dan perlu konteks yang identik.
- Keputusan: Semua dokumen, spec, kode, dan daftar asset disimpan di repo ini. Pembagian peran: ChatGPT = Perancang, Claude = Engineer, Pemilik = penyetuju.
- Alternatif yang ditolak: Menyalin konteks manual antar chat (rawan selisih).
- Dampak: Semua alur kerja mengikuti `00_WORKFLOW.md`.

### D-047 · Transisi musim, toleransi tanaman, dan perlindungan musim
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Empat musim direncanakan lengkap pada First Release. Transisi musim perlu terasa alami, memberi strategi perawatan, dan menghindari hukuman offline yang tidak sejalan dengan pengalaman cozy.
- Keputusan:
  - Setiap musim berlangsung 30 hari in-game. Satu hari berdurasi 720 tick × 30 detik = 6 jam real-time; satu musim setara 180 jam real-time.
  - Transisi musim menggunakan **Soft Transition** selama hari 28-30. Perubahan visual lingkungan berlangsung bertahap.
  - Tanaman yang tidak cocok dengan musim baru memasuki status **Dormant** pada hari pertama musim baru.
  - Dormant berlangsung 7 hari in-game aktif: timer hanya berjalan saat plot ditempati minimal satu pemain dan freeze saat plot kosong. Pertumbuhan tanaman freeze selama Dormant.
  - Buah pada tanaman Dormant tetap eligible untuk roll Mutation cuaca selama plot ditempati. Ketika plot kosong, roll Mutation cuaca dan efek cuaca pada tanaman di plot tersebut freeze; kalender dan visual cuaca server tetap berjalan.
  - Setelah Dormant habis, efek luar musim memakai tiga tingkat toleransi tanaman:
    - **Tolerant:** laju pertumbuhan 0,7× dan hasil 80%; tidak mati karena ketidakcocokan musim.
    - **Sensitive:** laju pertumbuhan 0,4× dan hasil 50%; tidak mati karena ketidakcocokan musim.
    - **Strict:** memasuki fase **Layu** selama 1 hari in-game aktif (6 jam online). Pertumbuhan, produksi buah, dan Mutation berhenti selama Layu.
  - Jika tanaman Strict Layu tidak dirawat sampai timer habis, tanaman Mati. Opsi tanaman mati mengikuti D-038: cabut/buang, jadikan pupuk, atau revive memakai Robux.
  - **Herbal Tea** adalah item perawatan khusus tanaman Layu akibat musim. Satu penggunaan memulai pemulihan 30 menit online dan memerlukan satu kali penyiraman. Saat berhasil, tanaman kembali ke Dormant 7 hari aktif. Herbal Tea tidak menyembuhkan status lain.
  - **Season Pill** diterapkan ke satu tanaman dan membuatnya kompatibel dengan musim aktif sampai musim itu berakhir. Efek hilang jika tanaman dicabut atau dibuang; Pill tidak menghapus kondisi buruk lain dan tidak dapat dipakai pada tanaman mati.
  - **Greenhouse** masuk target First Release, memiliki kapasitas 18 tanaman, dan membebaskan tanaman di dalam dari Dormant serta Layu akibat musim. Greenhouse tidak memberi Mutation cuaca. Tanaman tetap membutuhkan air dan tetap dapat mengalami Overwatered karena penyiraman atau Sprinkler berlebih. Greenhouse tidak menghapus kondisi buruk yang sudah ada.
- Dampak:
  - Sistem tanaman membutuhkan data kompatibilitas musim dan tingkat toleransi Tolerant/Sensitive/Strict.
  - Sistem plot menentukan "ditempati" berdasarkan kehadiran minimal satu pemain, bukan hanya Original Owner.
  - UI harus memperingatkan pemain sebelum musim berganti, saat Dormant/Layu dimulai, dan sebelum timer Layu habis; interval notifikasi detail masih BELUM DIPUTUSKAN.
  - Harga, sumber, stack, dan biaya Greenhouse/Season Pill/Herbal Tea masih BELUM DIPUTUSKAN; tidak ada angka ekonomi yang ditetapkan oleh keputusan ini.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-048 · Durasi, distribusi, dan transisi cuaca Spring
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Spring membutuhkan ritme cuaca Balanced yang memberi ruang bermain santai, sementara cuaca berisiko tetap jarang dan mudah dipahami.
- Keputusan:
  - Sunny berlangsung 40 tick / 20 menit. Aturan 20 tick / 10 menit untuk seluruh cuaca non-Sunny dari D-031 tetap berlaku.
  - Spring dimulai dengan Sunny. Satu server memakai satu cuaca bersama untuk semua plot dan pemain melihat kondisi langit yang sama.
  - Distribusi pemilihan cuaca Spring menggunakan bobot berikut sebagai **ASUMSI balancing** sampai playtest ekonomi selesai: Sunny 34, Cloudy 16, Drizzle 14, Windy 12, Rainy 10, Misty 8, Thunderstorm 6.
  - Cuaca yang baru selesai tidak boleh langsung terpilih lagi; Sunny tetap boleh menyusul cuaca apa pun.
  - Thunderstorm hanya dapat mengikuti Cloudy atau Rainy dan maksimal terjadi 2 episode per hari in-game.
  - Misty hanya dapat mengikuti Cloudy, Drizzle, atau Rainy.
  - Drizzle dapat mengikuti Rainy dan Rainy dapat mengikuti Drizzle.
  - Windy dapat mengikuti cuaca mana pun selain Windy.
  - Setelah Thunderstorm, cuaca berikutnya dipilih Sunny atau Cloudy dengan peluang 50/50.
  - Pada Soft Transition hari 28-30, 20% pemilihan cuaca memakai tabel musim berikutnya hanya untuk visual. Efek gameplay cuaca musim baru baru mulai pada hari pertama musim baru.
  - Saat plot kosong, visual dan kalender cuaca server tetap berjalan; efek cuaca, WaterLevel, pertumbuhan, dan Mutation pada tanaman di plot kosong freeze sesuai D-047.
- Dampak:
  - Bobot adalah parameter tuning, bukan harga atau source/sink ekonomi final. Dampaknya pada pasokan Mutation, panen, dan WaterLevel wajib dievaluasi lewat simulasi/playtest.
  - Aturan cuaca musim berikutnya diperlukan sebelum aturan Soft Transition lintas semua musim dapat dinyatakan lengkap.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-049 · Pupuk, timer plot kosong, dan batas Mutation
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Pupuk perlu mempercepat pertumbuhan tanpa mengubah WaterLevel, Mutation, Variant, atau kualitas buah. Sistem harus tetap ringan dan konsisten dengan aturan plot kosong.
- Keputusan:
  - Timer dan efek pupuk **freeze saat plot kosong**. Timer berjalan kembali ketika minimal satu pemain menempati plot.
  - Kalender musim dan cuaca server tetap berjalan saat plot kosong, tetapi pupuk tidak mengonsumsi durasi dan tidak mempercepat pertumbuhan tanaman di plot tersebut.
  - First Release menggunakan 2 tier pupuk: **Basic Fertilizer** dan **Premium Fertilizer**. Konsep 5 tier pupuk tetap belum digunakan.
  - Basic Fertilizer memberi bonus laju pertumbuhan **+0,2×** selama **120 tick**.
  - Premium Fertilizer memberi bonus laju pertumbuhan **+0,5×** selama **240 tick**.
  - Satu tanaman hanya dapat memiliki satu efek pupuk aktif. Pupuk baru tidak dapat ditumpuk atau menggantikan pupuk aktif.
  - Pupuk dapat digunakan bersama Season Pill, multiplier cuaca, dan Greenhouse.
  - Pupuk tidak dapat digunakan pada tanaman Dormant, Layu, atau Mati.
  - Pupuk tidak mengubah Mutation, Variant, WaterLevel, kualitas buah, atau kondisi tanaman.
  - Perhitungan laju pertumbuhan menggunakan bonus pupuk aditif terhadap multiplier pertumbuhan aktif; formula final sistem pertumbuhan masih perlu dirinci dalam spec.
  - Batas **15** berlaku untuk jumlah Mutation unik yang dapat tersimpan pada satu buah, bukan batas multiplier pertumbuhan tanaman.
- Dampak:
  - Semua durasi pupuk disimpan dalam tick; 120 tick = 1 jam real-time dan 240 tick = 2 jam real-time.
  - UI perlu menampilkan efek dan sisa timer pupuk, termasuk status paused saat plot kosong.
  - Harga, sumber, kapasitas stack inventori, dan tampilan Basic/Premium Fertilizer masih BELUM DIPUTUSKAN.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-050 · Variant musiman dan perlindungan Thunderstorm
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Spring membutuhkan reward koleksi yang tidak memaksa pemain grind, serta perlindungan Thunderstorm yang memberi pilihan antara Life Coin dan Robux tanpa keunggulan eksklusif Robux.
- Keputusan:
  - Variant musiman muncul alami selama musim dengan satu roll harian per plot.
  - Peluang dasar adalah **0,5% per plot per hari in-game**. Setiap kegagalan menaikkan peluang roll berikutnya sebesar **0,05 poin persentase**. Peluang reset ke 0,5% saat musim berganti.
  - Variant musiman disimpan persisten pada data tanaman dan tetap terpisah dari Mutation.
  - Rebranding cozy: Vitamin menjadi **Scorch Balm** untuk Scorched; Herbal Tea menjadi **Bloom Tea** untuk Layu musim; Lightning Rod menjadi **Storm Catcher**; Thunderstorm Relief menjadi **Storm Shield**. Nama final tetap dapat ditinjau sebelum spec.
  - Storm Catcher maksimal 2 per plot.
  - Storm Shield maksimal 1 per plot. Radius dan efek Storm Shield dapat di-upgrade maksimal 3 level; setiap upgrade mengorbankan satu Storm Shield tambahan, sehingga total 3 item diperlukan untuk hasil maksimal.
  - **Small Protection Kit** dibeli dengan Life Coin. **Medium Protection Kit** dibeli dengan Robux dan hanya berisi jumlah item lebih banyak, tanpa keunggulan mekanik. Detail isi dan jumlah masih BELUM DIPUTUSKAN.
  - Season Pill diarahkan memiliki harga 80% dari harga jual tanaman dewasa yang menjadi targetnya. Angka ekonomi final menunggu data harga tanaman dan buah.
  - Tanaman mati akibat Thunderstorm tidak menghasilkan item khusus. Pilihannya sama dengan tanaman mati lain: cabut/buang, jadikan pupuk biasa, atau revive dengan Robux.
- Dampak:
  - Sistem Variant harus membedakan roll harian per plot dari roll Mutation per tick saat plot ditempati.
  - Ekonomi perlu menguji pity Variant agar tidak menghasilkan pasokan Variant atau pendapatan berlebih.
  - Harga dan isi semua item perlindungan, Scorch Balm, Bloom Tea, serta Season Pill masih perlu ditetapkan melalui audit ekonomi.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-051 · Roster cuaca Summer, rantai Tornado, dan mekanik Overheat
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Musim Summer memerlukan siklus cuaca lengkap yang mendukung identitas Golden Summer, Countryside Summer, dan Fresh Summer, sekaligus menyelesaikan detail rantai Tornado D-045 dan Heatwave D-046.
- Keputusan:
  - Roster cuaca Summer terdiri dari: **Sunny, Cloudy, Windy, Heatwave, Summer Shower, Muggy, dan Tornado**.
  - Sunny berlangsung 40 tick / 20 menit (D-048). Cuaca non-Sunny berlangsung 20 tick / 10 menit (D-031).
  - Tornado adalah cuaca event khusus server-wide dan hanya dapat muncul sebagai endpoint rantai `Heatwave → Summer Shower → Muggy → Tornado` (D-045); Tornado tidak dipilih sebagai cuaca normal dari tabel acak.
  - Heatwave dapat muncul sebagai cuaca panas biasa dengan frekuensi rendah di luar rantai Tornado. Heatwave biasa dan Heatwave rantai memiliki efek dasar yang sama, tetapi state pemicu rantai dibedakan di UI/sistem.
  - Setelah episode Tornado selesai, cuaca berikutnya dipilih antara Sunny atau Cloudy dengan peluang 50/50.
  - **Summer Shower (Rantai 2):** WaterLevel **+0,05 per tick**; laju pertumbuhan **1,0×**; Mutation **Verdant (Rare)** dengan peluang **2% per buah/tick**; Mutation **Wet (Common)** dengan peluang **2,5% per buah/tick**; episode ini memulai timer pemulihan 30 menit Overheat.
  - **Muggy (Rantai 3):** WaterLevel **0,00 per tick**; laju pertumbuhan **0,85×**; Mutation **Lush (Uncommon)** dengan peluang **1,5% per buah/tick**; timer pemulihan Overheat **dijeda (pause)** selama episode Muggy; Notifikasi visual warning Tornado aktif.
  - **Tornado (Rantai 4 / Event):**
    - Tornado mendatangi setiap plot yang ditempati (minimal 1 pemain) satu per satu. Plot kosong dan Greenhouse tidak terkena Tornado.
    - Titik dampak memilih area kebun valid dengan radius **14 studs**.
    - Tanaman dalam radius mengalami penurunan instan **-1,000 WaterLevel** satu kali (minimum 0,000).
    - Buah eligible dalam radius melakukan roll 1× saat terkena: **Whirlwind (Rare)** dengan peluang **35%** dan **Tempest (Epic)** dengan peluang **8%**.
    - Tanaman bibit/muda dalam radius berisiko **Uprooted (30%)**; tanaman menengah berisiko **Uprooted (10%)** atau **Windblown (35%)**; tanaman dewasa berisiko **Windblown (30%)** tanpa risiko Uprooted. Tornado tidak membunuh tanaman secara langsung.
    - Tanaman **Uprooted** tersimpan progres, buah, Variant, dan Mutation-nya; ditanam ulang di Farm Tile valid menggunakan **Trowel**, lalu menerima status Windblown sementara.
    - Status **Windblown** menghentikan pertumbuhan dan produksi buah sementara, lalu pulih otomatis setelah timer selesai.
  - **Mekanik Heatwave (D-046 diselesaikan):**
    - Penguapan WaterLevel outdoor **-0,01 per tick** (minimum 0,000).
    - Modifier laju pertumbuhan: Heat-loving **1,25×**, Heat-neutral **1,0×**, Heat-sensitive **0,75×**, Extremely Heat-sensitive **0,50×**.
    - Status **Overheat** diberikan setelah 3 menit (6 tick) paparan berturut-turut pada tanaman Heat-sensitive dan Extremely Heat-sensitive.
    - Roll kematian saat Overheat mulai (1× per episode): Heat-sensitive **20%**, Extremely Heat-sensitive **40%**.
    - Mutation Heatwave: **Sunburnt (Uncommon)** `2,945% per buah/tick` (~45% kumulatif); **Blazing (Rare)** `0,5254% per buah/tick` (~10% kumulatif).
    - Rebranding item: Ice Cooler menjadi **Cooling Balm**. Satu Cooling Balm menghapus status Overheat seketika. Pemulihan alami membutuhkan 30 menit online dalam kondisi sejuk atau hujan.
- Dampak:
  - Rantai Tornado dan efek per plot terdefinisi penuh untuk kebutuhan PRD dan spec.
  - Penggunaan Trowel diperluas untuk menanam ulang tanaman status Uprooted.
  - Harga item Cooling Balm, multiplier harga Verdant/Lush/Whirlwind/Tempest/Sunburnt/Blazing, dan bobot numerik tabel cuaca Summer normal masih BELUM DIPUTUSKAN.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-052 · Standarisasi tier tanaman dan baseline ekonomi benih
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Diperlukan struktur rarity yang jelas untuk tanaman dan baseline ekonomi untuk harga benih guna menyeimbangkan sistem toko dan retensi pemain.
- Keputusan:
  - Rarity tanaman (benih dan buah) terdiri dari 6 tier: Common, Uncommon, Rare, Epic, Legendary, dan Mystic.
  - Terdapat tier khusus yaitu Transcendent untuk tanaman musim yang diperoleh lewat cara unik.
  - Baseline harga beli benih di toko:
    - Common: 100 Life Coin
    - Uncommon: 500 Life Coin
    - Rare: 2.500 Life Coin
    - Epic: 10.000 Life Coin
    - Legendary: 50.000 Life Coin
    - Mystic: 250.000 Life Coin
  - Toko benih Spring dibatasi hanya menjual tier Common, Uncommon, dan Rare untuk menjaga ekonomi awal.
- Dampak:
  - Sistem ekonomi harus memperhitungkan kelangkaan tier saat menentukan harga jual buah dewasa.
  - Transcendent tidak dijual di toko dan memiliki cara perolehan spesifik yang akan didetailkan pada spec terpisah.

### D-053 · Kalender Summer dan distribusi cuaca normal
- Tanggal: 2026-11-21
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Diperlukan aturan durasi musim dan pembobotan cuaca normal Summer agar pengalaman bermain seimbang antara hari-hari biasa dan kejadian ekstrem seperti Tornado.
- Keputusan:
  - Durasi Summer ditetapkan **30 hari in-game**, konsisten dengan Spring.
  - Mekanik **Soft Transition (3 hari)** berlaku di akhir Summer (Hari 28-30). Preview cuaca musim berikutnya bersifat visual (peluang 20%) tanpa efek gameplay.
  - Summer Shower dan Muggy tersedia sebagai cuaca normal yang dapat muncul secara acak, di luar rantai Tornado. Kemunculan normal tidak memajukan progres rantai Tornado.
  - Tabel bobot pemilihan cuaca normal Summer:
    - Sunny: 40
    - Cloudy: 20
    - Windy: 15
    - Heatwave: 10
    - Summer Shower: 10
    - Muggy: 5
  - Durasi cuaca: Sunny (40 tick / 20 menit); cuaca non-Sunny lainnya (20 tick / 10 menit).
  - Hanya Muggy yang dipicu melalui rantai Tornado yang menampilkan notifikasi peringatan Tornado. Muggy normal hanya memberikan efek cuaca dan peluang Mutation Lush.
  - Transisi cuaca normal tidak diperbolehkan mengulang cuaca yang sama secara berturut-turut.
- Dampak:
  - Rantai Tornado tetap menjadi event eksklusif yang memotong siklus cuaca normal.
  - Pemanfaatan Mutation Verdant (Summer Shower) dan Lush (Muggy) menjadi lebih sering bagi pemain karena dapat muncul tanpa harus menunggu Tornado.
  - Kesiapan sistem cuaca Summer kini lengkap untuk keperluan PRD.

### D-054 · Kalender, cuaca, dan toleransi dingin Autumn
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Sebagian digantikan oleh D-112 untuk roster cuaca, Frost, dan Mutation Autumn; durasi 30 hari serta sistem Leaf Accumulation tetap berlaku
- Konteks: Autumn membutuhkan identitas Cozy Harvest, gameplay Harvest & Cleanup, serta persiapan bertahap menuju Winter tanpa membuat roster cuaca monoton.
- Keputusan:
  - Durasi Autumn adalah **30 hari in-game**.
  - Roster cuaca normal Autumn terdiri dari: Sunny, Cloudy, Windy, Drizzle, Rainy, Misty, dan Leaffall.
  - Bobot cuaca normal: Sunny **35**, Cloudy **20**, Windy **15**, Drizzle **10**, Rainy **8**, Misty **7**, Leaffall **5**.
  - Sunny, Windy, Rainy, Drizzle, dan Misty memakai mekanik shared yang sama dengan musim lain.
  - Leaffall adalah cuaca khas Autumn yang menempatkan tumpukan daun pada berbagai titik di plot aktif.
  - Frost bukan cuaca normal. Frost mulai dapat muncul pada **hari ke-25** hingga pergantian ke Winter; pada hari 25-27 peluangnya **10% per pemilihan cuaca**. Frost menjadi bagian nuansa transisi akhir Autumn.
  - Frost memberikan status **Frosted** dan menurunkan suhu tanaman. Tidak ada kematian langsung akibat Frost.
  - Tiga toleransi dingin: **Cold-hardy**, **Temperature-sensitive**, dan **Cold-sensitive**. Cold-hardy tidak mendapat penalti; Temperature-sensitive tumbuh **0,75×** selama Frost; Cold-sensitive berhenti tumbuh selama Frost dan masuk Dormant jika Frost berakhir tanpa Greenhouse atau Season Pill.
  - Leaf Accumulation menjadi gameplay Harvest & Cleanup. **Garden Rake** mengumpulkan daun ke satu titik di bawah; daun di titik tersebut dapat diambil satu per satu dengan tangan atau seluruhnya sekaligus memakai **Leaf Basket**. Leaf Basket sekali pakai.
  - Daun yang diambil masuk inventory dan dapat dimasukkan ke alat pembuat pupuk untuk menghasilkan pupuk organik.
  - Daun yang tidak dibersihkan selama **2 hari in-game** memberi status **Blocked** pada tanaman di bawahnya dan mengurangi pertumbuhan **50%**.
  - Mutation Autumn: Sunny dan Windy tidak memberi Mutation khusus; Mutation Frost bernama **Chill**; Mutation Leaffall bernama **Fall**. Detail tier dan chance Chill/Fall masih BELUM DIPUTUSKAN.
- Dampak:
  - Autumn memiliki identitas berbeda dari Spring dan Summer melalui pembersihan daun, bahan pupuk, Leaffall, dan Frost akhir musim.
  - Sistem membutuhkan model area lingkaran Garden Rake/Leaf Basket, inventory daun, dan alat pembuat pupuk.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-055 · Leafy Compost Bin & Plant Death Economy
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Tanaman mati dapat diolah menjadi pupuk via Leafy Compost Bin. 100 poin bahan = 1 pupuk. Daun = 5 poin, 20 daun = 1 pupuk.
- Keputusan:
  - Fasilitas: Leafy Compost Bin (3 batch berurutan per Bin).
  - Waktu proses: 30 menit per batch (persistent/offline).
  - Ekonomi: 100 poin bahan = 1 pupuk.
  - Daun (Fallen Leaves): 5 poin per daun.
  - Tanaman Mati (Poins): Common (10), Uncommon (25), Rare (50), Epic (100), Legendary (200), Mystic (500).
  - Saldo: Poin sisa >100 disimpan sebagai saldo di Bin.
  - Aturan: Daun tidak dibersihkan >2 hari -> status Blocked (-50% pertumbuhan).
  - Tingkat pupuk: Biasa, Medium, Super (ditentukan oleh tier bahan tertinggi).

### D-056 · Rest, Tier Ceiling kompos, dan alat daun Autumn
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; masuk target First Release
- Konteks: Nama Dormant membingungkan. Autumn juga butuh batas tier pupuk dan peran jelas antara Garden Rake dan Leaf Basket.
- Keputusan:
  - Status tanaman yang berhenti tumbuh karena musim tidak cocok atau dingin bernama **Rest**, bukan Dormant dan bukan fase.
  - Rest membekukan pertumbuhan. Tanaman Rest tidak bisa diberi pupuk, dipanen, atau menerima Mutation cuaca. Bukan mati.
  - Rest berakhir lewat Season Pill, Greenhouse, atau saat musim yang cocok kembali.
  - Frosted tetap status penalti sementara. Cold-sensitive masuk Rest setelah Frost berakhir jika tidak dilindungi Greenhouse atau Season Pill. Frost tidak membunuh langsung.
  - Tier Ceiling Leafy Compost Bin: daun atau tanaman mati Common menghasilkan maksimal Basic; Uncommon atau Rare maksimal Medium; Epic, Legendary, atau Mystic maksimal Super. Poin hanya mengisi 100 per pupuk. Sisa poin tersimpan.
  - Garden Rake mengumpulkan daun ke satu titik dan bisa dipakai berulang. Leaf Basket sekali pakai mengambil semua daun dalam radius langsung ke inventory. Tangan mengambil daun satu per satu dari titik tumpukan.
- Dampak:
  - UI memakai label Rest, bukan Dormant.
  - Daun tidak bisa menghasilkan Super Fertilizer.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-057 · Bugfixes: Mekanik Rest, Uprooted, Wet, dan Kompos
- Tanggal: 2026-11-22
- Status: Final
- Keputusan: Status "Rest" mengunci tanaman total dari cuaca/mutasi. Uprooted universal untuk semua badai. Mutation Wet universal. Bin memproses semua tanaman mati.

### D-058 · Mekanik Musim Winter
- Tanggal: 2026-11-22
- Keputusan: Durasi 30 hari, Soft Transition 3 hari. Roster: Sunny, Overcast, Snowfall, Heavy Snow, Frost, Freezing Rain, Blizzard. Mekanik salju: Heavy Snow/Blizzard (>2 hari = Frozen -50%). Snow Shovel -> Snow Block. Blizzard (event, 14 studs, Mutation Glacial Epic, Blizzard Legendary). Heater (10 studs, kebal Frozen/Frosted, kapasitas 500, bahan bakar kayu/organik).

### D-059 · Mekanik Heater dan Frozen
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Final untuk implementasi
- Keputusan:
  - Frozen: Tanaman yang tertutup salju >2 hari = pertumbuhan 0× (Freeze total). Bukan mati.
  - Heater: Radius 10 studs, kebal Frozen/Frosted, kapasitas 500 unit.
  - Konsumsi Heater: 0,5 unit/tick (setara ~25 jam real-time jika penuh).
  - Nilai Bahan Bakar: Daun (1), Tanaman Mati (5-20), Kayu (50).
  - Bonus "Hot Embers": Tanaman mati memberikan durasi panas 1,5× lipat karena kepadatan energi lebih tinggi.

### D-060 · Koreksi durasi bahan bakar Heater
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep
- Keputusan: Kapasitas Heater tetap **500 unit** dan konsumsi tetap **0,5 unit per tick**. Dengan 1 tick = 30 detik, durasi penuh Heater adalah **1.000 tick = 500 menit = 8 jam 20 menit waktu real-time aktif**. Catatan D-059 yang menyebut sekitar 25 jam dikoreksi oleh keputusan ini.
- Dampak: Balancing bahan bakar, kayu, daun, tanaman mati, dan cakupan Heater harus memakai durasi 8 jam 20 menit sebagai baseline.

### D-061 · Shared Weather v1, prioritas status, dan sistem Meltwater
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Final untuk implementasi
- Keputusan:
  - **Shared Weather v1:**
    - Sunny: Netral, 1,0×, tanpa Mutation.
    - Cloudy: +0,25 WaterLevel sekali, Sun-loving 0,85×.
    - Windy: -0,005 WaterLevel tiap 2 tick, 1,5× pertumbuhan, tanpa Mutation.
    - Drizzle: +0,05/tick, 0,85×, Wet (2,5%).
    - Rainy: +0,075/tick, 0,80×, Wet (2,5%), evolusi Flooded (2,5%).
    - Misty: +0,25 sekali, 0,85×, Misty (6,697%), evolusi Foggy (0,809%).
    - Multiplier Wet global: **2,5%** per buah/tick di semua cuaca hujan.
  - **Prioritas Status Tanaman:**
    `Dead > Uprooted > Rest > Frozen > Frosted > Overwatered > Blocked > Windblown > Normal`
    - Uprooted **tidak menghapus** status sementara lain (Blocked/Frosted/Frozen/Windblown).
    - Frozen **butuh Heater** untuk hilang (pembersihan salju tidak otomatis menghapus Frozen).
    - Rest membekukan WaterLevel; kebal semua cuaca/Mutation; tidak otomatis bangun di Greenhouse.
    - Greenhouse: tetap bisa Overwatered; kebal efek cuaca lain, status dingin, badai, dan Mutation cuaca.
  - **Salju & Meltwater:**
    - Snow Block tersimpan di inventory. Meleleh hanya di luar Winter; dekorasi salju hilang di luar Winter.
    - 1 Snow Block -> 5 menit di Melting Vat -> 1 Meltwater Bottle (+1,000 WaterLevel). Tidak dapat digunakan saat Overwatered.
  - **Daun & Bahan Organik:**
    - Produksi Leaffall: 1-3 tumpukan per plot/episode (10-20 daun/tumpukan). Kapasitas inventory: 500 Fallen Leaves.
    - Eksklusivitas: 1 bahan organik = pilih Heater ATAU Bin. UI konfirmasi wajib.
  - **Offline & Persistence:**
    - Heater tetap berjalan offline jika ON. Salju/daun tidak bertambah saat plot kosong.
    - Rejoin memulihkan status dari server. Tidak ada roll catch-up Mutation.

### D-062 · Struktur dan aturan roll Variant final
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk rancangan konsep; detail multiplier ekonomi tetap terbuka
- Struktur tier dan nama:
  - **Uncommon:** Silver (Natural)
  - **Rare:** Gold (Natural)
  - **Epic:** Rainbow (Natural)
  - **Legendary / Seasonal:** Bloom (Spring), Heat (Summer), Amber (Autumn), Cristal (Winter).
- Variant Seasonal memiliki multiplier harga **5×** dan efek khusus area. Multiplier Silver/Gold/Rainbow tetap mengikuti D-022 sampai audit ekonomi berikutnya.
- Aturan roll:
  - Sistem melakukan **3 roll independen per plot per hari in-game**.
  - Roll hanya berjalan jika plot memiliki minimal satu buah eligible dan plot sedang ditempati/aktif. Jika tidak ada buah eligible, roll hangus; tidak ada roll catch-up saat offline.
  - Setiap roll sukses memilih satu buah eligible secara acak. Buah yang sudah memiliki Variant tidak eligible. Satu buah tidak dapat menerima lebih dari satu Variant.
  - Maksimum tiga buah baru menerima Variant dari sistem roll per plot per hari.
  - Pity naik **+0,05 poin persentase per kegagalan harian** pada plot yang memiliki buah eligible. Pity reset ketika musim berganti.
  - Greenhouse tetap eligible untuk Variant, meskipun kebal Mutation cuaca.
  - Tanaman Rest dan Uprooted tidak melakukan roll. Buah Variant yang sudah dimiliki tetap tersimpan ketika tanaman menjadi Uprooted; roll kembali aktif setelah tanaman ditanam ulang dan aktif.
  - Variant melekat pada **buah**, bukan tanaman. Variant tetap tersimpan ketika buah dipajang atau dipanen. Tanaman induk tidak menjamin Variant pada buah berikutnya.
  - Efek Seasonal aktif hanya selama buah Variant masih berada pada tanaman. Setelah buah dipanen, efek area berhenti.
- Efek Variant Seasonal:
  - **Bloom:** radius 6 studs, mengalikan ukuran/berat buah tanaman sekitar **1,5×**; Mutation area Bloomshine (Rare), chance **0,1% per tick**.
  - **Heat:** radius 6 studs, mengurangi WaterLevel tanaman sekitar **0,005 per tick**; Mutation area Heatstrike (Rare), chance **0,1% per tick**.
  - **Amber:** radius 6 studs, memberi chance Mutation area Honeyveil (Rare), **0,2% per tick**.
  - **Cristal:** radius 30 studs; sekali aktif, mengonsumsi dan menghancurkan buah Cristal untuk mencegah kematian tanaman akibat Frost, Frozen, Overheat, Overwatered, atau status musim. Tidak berlaku untuk tanaman yang sudah mati atau Rest. Tanaman menjadi status **Crystalrest** selama 1 hari in-game, menghasilkan sekitar **20%** buah normal, dan setiap buah yang dihasilkan memiliki chance **50%** mendapat Mutation Crystal Dew (Epic). Setelah 1 hari, tanaman kembali normal.
- Persistensi: Data buah menyimpan VariantId menggunakan Short ID/representasi efisien. Buah Variant dapat dipajang sebagai koleksi.
- Angka chance, ukuran, durasi, dan efek harga yang ditandai di atas adalah baseline desain; multiplier ekonomi selain Seasonal 5× tetap BELUM DIPUTUSKAN.
- Tidak ada spec yang dinaikkan menjadi READY.



### D-063 · Klarifikasi Rest dan perlindungan Greenhouse
- Tanggal: 2026-11-22
- Diusulkan oleh: ChatGPT, menunggu persetujuan pemilik
- Status: DRAFT / usulan klarifikasi
- Konteks: D-056 menyebut Greenhouse sebagai salah satu cara mengakhiri Rest, sedangkan D-061 menetapkan bahwa tanaman Rest tidak otomatis bangun di Greenhouse. Aturan perlu membedakan perlindungan sebelum status diberikan dan pemulihan setelah status aktif.
- Usulan klarifikasi:
  - Greenhouse mencegah tanaman masuk Rest akibat ketidakcocokan musim selama tanaman berada dalam perlindungan Greenhouse.
  - Greenhouse **tidak menghapus atau mengakhiri Rest yang sudah aktif**.
  - Tanaman yang sudah Rest pulih melalui Season Pill atau ketika musim kembali cocok.
  - Jika disetujui, klarifikasi ini menggantikan bagian D-056 yang menyatakan Greenhouse dapat mengakhiri Rest aktif. Bagian lain D-056 tetap berlaku.
- Dampak:
  - GDD dan PRD musim menggunakan aturan yang sama.
  - Tidak ada perubahan kapasitas atau fungsi perlindungan cuaca Greenhouse.
  - Tidak ada spec yang dinaikkan menjadi READY.

### D-064 · Roster 20 tanaman reguler
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk roster konsep; detail ekonomi dan implementasi belum ditetapkan
- Konteks: Garden Life memerlukan roster tanaman reguler yang memberi variasi bentuk, warna, dan tier koleksi tanpa mengubah fokus utama game sebagai cozy garden simulator.
- Keputusan:
  - Roster reguler berisi 20 tanaman dengan pembagian tier berikut:
    - **Common (4):** Carrot, Daisy, Strawberry, Lettuce.
    - **Uncommon (4):** Tulip, Blueberry, Bell Pepper, Mint.
    - **Rare (4):** Sunflower, Watermelon, Lavender, Peony.
    - **Epic (3):** Orchid, Dragonfruit, Firefly Mushroom.
    - **Legendary (2):** Wisteria, Sakura.
    - **Mystic (3):** Starflower, Aurora Rose, Stardust Willow.
  - Roster D-064 hanya mencakup 20 tanaman reguler yang tercantum di atas; tanaman event berada di luar daftar keputusan ini.
  - D-064 menetapkan roster dan tier saja. Harga benih/jual, waktu tumbuh, yield, ukuran, season affinity, kebutuhan air/panas/dingin, cara memperoleh, serta detail visual final tetap dibahas terpisah.
  - Baseline harga tier yang telah tercatat di D-052 tidak diubah oleh keputusan ini.
  - Roster ini tidak dengan sendirinya menetapkan scope Vertical Slice atau status implementasi.
- Dampak:
  - Roster memberi 20 tanaman reguler dengan progres rarity Common hingga Mystic.
  - Tanaman Mystic memiliki variasi siluet bunga (Starflower dan Aurora Rose) serta pohon dekoratif (Stardust Willow).
  - Balancing ekonomi belum dapat disimpulkan sebelum harga dan parameter pertumbuhan/hasil ditentukan.
  - Tidak ada spec yang dinaikkan menjadi READY.
- Hal yang masih BELUM DIPUTUSKAN:
  - Harga benih, harga jual, waktu tumbuh, yield, dan parameter tanaman lainnya.
  - Season affinity, klasifikasi water/heat/cold, serta kompatibilitas cuaca.
  - Metode perolehan tier di atas Rare dan apakah seluruh tanaman masuk toko atau sumber lain.
  - Detail visual/aset final serta scope implementasi per fase.


### D-065 · Balancing awal tanaman Common dan harga bibit individual
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; belum menjadi spec implementasi
- Konteks: Tanaman dalam tier yang sama boleh memiliki harga bibit dan harga jual berbeda, serta pola produksi berbeda. Balancing harus mempertimbangkan total siklus hidup tanaman, bukan hanya harga per buah.
- Keputusan:
  - Harga bibit dapat ditetapkan secara individual per tanaman. Baseline harga tier D-052 tetap menjadi acuan ekonomi rarity, tetapi bukan harga wajib yang seragam untuk setiap tanaman. Harga individual yang tercantum di balancing tanaman menjadi nilai yang digunakan untuk tanaman tersebut.
  - Balancing Common awal:
    - **Carrot:** Single Harvest; bibit 100 LC; pertumbuhan awal 1 menit; hasil 1 carrot; harga jual 150 LC.
    - **Daisy:** Single Harvest; bibit 150 LC; pertumbuhan awal 3 menit; hasil 1 bunga; harga jual 200 LC.
    - **Strawberry:** Repeat Harvest; bibit 300 LC; pertumbuhan awal 4 menit; hasil 6 buah per panen; harga jual 45 LC per buah; 10 panen total; regrow 3 menit di antara panen.
    - **Lettuce:** Single Harvest; bibit 120 LC; pertumbuhan awal 2 menit; hasil 1 kepala lettuce; harga jual 200 LC.
  - Untuk Strawberry, 10 panen total mencakup panen pertama dan 9 panen ulang. Dengan pertumbuhan awal 4 menit dan 9 regrow × 3 menit, waktu sampai panen ke-10 adalah 31 menit.
  - Hasil Strawberry 8 buah per panen tetap menjadi opsi balancing yang belum dipilih; baseline yang disetujui saat ini adalah 6 buah per panen.
- Dampak ekonomi awal (belum memasukkan biaya perawatan, Mutation, Variant, atau bonus cuaca):
  - Carrot: pendapatan 150 LC; modal bibit 100 LC; keuntungan 50 LC.
  - Daisy: pendapatan 200 LC; modal bibit 150 LC; keuntungan 50 LC.
  - Strawberry: 60 buah total; pendapatan 2.700 LC; modal bibit 300 LC; keuntungan 2.400 LC.
  - Lettuce: pendapatan 200 LC; modal bibit 120 LC; keuntungan 80 LC.
- Dampak desain: Carrot menjadi panen awal cepat; Daisy dan Lettuce menjadi pilihan Single Harvest dengan profil waktu/hasil berbeda; Strawberry menjadi investasi tanaman berulang untuk pemain yang ingin mempertahankan tanaman dalam jangka lebih panjang.
- Batasan: D-065 tidak menetapkan scope Vertical Slice, tidak menyetujui spec implementasi, dan tidak mengubah status spec apa pun menjadi READY. Parameter tanaman Common lainnya dan seluruh tier lain masih perlu balancing.

### D-066 · Balancing awal tanaman Uncommon
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Parameter konsep yang ditandai DIPUTUSKAN disetujui; angka ASUMSI masih provisional dan bukan aturan final
- Konteks: Setelah balancing Common D-065, roster Uncommon perlu mulai dibalance. Multi Harvest harus memiliki batas jumlah panen yang jelas agar pemain dapat memahami siklus hidup tanaman dan ekonomi tidak bergantung pada produksi tanpa batas.
- Keputusan:
  - **Tulip:** Single Harvest.
  - **Blueberry:** Multi Harvest; 8 buah per panen; 10 panen total.
  - **Bell Pepper:** Multi Harvest; 6 buah per panen; 8 panen total.
  - **Mint:** Single Harvest; harga bibit 300 LC.
  - Harga bibit selain Mint, waktu tumbuh, hasil Tulip/Mint, waktu regrow, serta harga jual pada tabel balancing Uncommon di GDD dan Concept Backlog tetap **ASUMSI sementara** dari usulan balancing, sampai dikonfirmasi pemilik.
  - Multi Harvest pada balancing ini bersifat finite: jumlah panen total mencakup panen pertama dan panen ulang.
- Dampak ekonomi awal berdasarkan ASUMSI sementara:
  - Blueberry: 80 buah sepanjang 10 panen; dengan harga jual sementara 120 LC/buah, pendapatan 9.600 LC, modal bibit 700 LC, keuntungan kotor 8.900 LC.
  - Bell Pepper: 48 buah sepanjang 8 panen; dengan harga jual sementara 250 LC/buah, pendapatan 12.000 LC, modal bibit 1.200 LC, keuntungan kotor 10.800 LC.
  - Tulip dan Mint masing-masing menghasilkan simulasi keuntungan kotor 300 LC berdasarkan harga jual dan yield sementara.
  - Simulasi belum memasukkan biaya perawatan, Mutation, Variant, atau bonus cuaca; angka tersebut tidak menjadi target ekonomi final.
- Batasan: D-066 tidak menetapkan scope Vertical Slice, tidak menyetujui spec implementasi, dan tidak mengubah status spec menjadi READY. D-052 tidak diubah.
- Hal yang masih BELUM DIPUTUSKAN:
  - Konfirmasi harga bibit selain Mint, waktu tumbuh awal, yield Tulip dan Mint, regrow Blueberry/Bell Pepper, serta harga jual semua tanaman Uncommon.
  - Balancing profit-per-minute setelah semua parameter Uncommon dikonfirmasi dan dibandingkan dengan Common.

### D-067 · Audit Konsistensi Variant (Update dari D-062)
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif; Menggantikan aturan roll harian pada D-062
- Konteks: Aturan "3 roll per hari" pada D-062 tidak konsisten dengan mekanik "Variant muncul saat buah spawn". Audit ini menyelaraskan waktu roll, peluang, dan interaksi aura.
- Keputusan Final Roll:
  - **Waktu Roll:** Variant ditentukan **hanya satu kali** tepat saat buah pertama kali muncul (*spawn*). Buah yang sudah ada tidak melakukan roll ulang.
  - **Peluang Dasar:** 95,0% Normal / 5,0% Variant (plus Pity).
  - **Distribusi Tier (jika sukses Variant):**
    - Silver (Uncommon): 50%
    - Gold (Rare): 30%
    - Rainbow (Epic): 15%
    - Seasonal (Legendary): 5%
  - **Pity:** Pity naik **+0,05 poin persentase** per kegagalan roll pada plot yang memiliki buah eligible (*spawn* baru). Pity reset saat musim berganti.
- Aturan Aura & Efek Area:
  - **No Stacking:** Efek aura dari tipe Variant yang sama (misal 2 buah Heat) **tidak menumpuk**. Hanya satu sumber terdekat/terkuat yang diambil. Efek tipe berbeda (misal Bloom + Heat) boleh aktif bersamaan.
  - **Bloom Snapshot:** Multiplier berat buah (1,5x) dikunci saat buah tersebut *spawn* di dalam radius aura Bloom. Perubahan posisi buah Bloom setelah itu tidak mengubah berat buah yang sudah jadi.
  - **Heat Cap:** Total pengurangan WaterLevel pasif dari seluruh aura Heat dibatasi maksimal **-0,01 per tick** per tanaman.
  - **Cristal Smart Trigger:** Radius 30 studs. Mengonsumsi **satu buah Cristal terdekat** tepat sebelum tanaman dalam radius mati akibat efek lingkungan (Frost, Frozen, Overheat, Overwatered, atau Musim). Memberi status **Crystalrest** (1 hari in-game) dan peluang 50% Mutation **Crystal Dew** (Epic) pada buah yang dihasilkan selama status aktif.
  - **Aura Ornamen Hidup:** Efek area hanya aktif selama buah Variant masih menempel pada tanaman. Buah di tas/rak tidak memancarkan aura.
- Nama Mutation Area (Seasonal):
  - Spring (Bloom) -> **Bloomshine** (Rare, 0,1%/tick)
  - Summer (Heat) -> **Heatstrike** (Rare, 0,1%/tick)
  - Autumn (Amber) -> **Honeyveil** (Rare, 0,2%/tick)
  - Winter (Cristal) -> **Crystal Dew** (Epic, 50% yield saat Crystalrest)
- Dampak: Menghilangkan eksploitasi penumpukan aura dan menyederhanakan logika server (roll hanya saat spawn).

### D-068 · Klasifikasi lingkungan tanaman Common
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; efek gameplay tiap kategori dibahas terpisah
- Roster: Carrot, Daisy, Strawberry, Lettuce.
- Setiap tanaman memiliki lima klasifikasi lingkungan:
  - **Matahari:** Sun love / Normal / Sun sensitive.
  - **Panas:** Heat Love / Normal / Heat sensitive.
  - **Dingin:** Cold Love / Normal / Cold sensitive.
  - **Air:** Water love / Normal / Water sensitive.
  - **Udara:** Air love / Normal. Air love berarti tanaman menyukai ruang kosong di sekitarnya agar lebih mudah bernapas.
- Klasifikasi Common:
  - **Carrot:** Matahari Normal; Panas Heat sensitive; Dingin Cold love; Air Water normal; Udara Air normal; WaterLevel maksimum 1.000.
  - **Daisy:** Matahari Sun love; Panas Heat normal; Dingin Cold normal; Air Water normal; Udara Air normal; WaterLevel maksimum 2.000.
  - **Strawberry:** Matahari Normal; Panas Heat normal; Dingin Cold love; Air Water love; Udara Air normal; WaterLevel maksimum 4.000.
  - **Lettuce:** Matahari Sun sensitive; Panas Heat sensitive; Dingin Cold love; Air Water love; Udara Air love; WaterLevel maksimum 3.000.
- **Overwatered:** Jika WaterLevel tanaman berada di luar toleransi maksimum kategori Air/tanaman, tanaman masuk status Overwatered. Pemulihan terjadi jika WaterLevel turun kembali ke atau di bawah toleransi sebelum timer kematian berakhir, mengikuti D-013.
- Efek pertumbuhan, ukuran buah, yield, dan interaksi cuaca untuk setiap klasifikasi **BELUM DIPUTUSKAN** dan tidak ditetapkan oleh D-068.
- D-068 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-069 · Efek gameplay klasifikasi Matahari
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Kategori Matahari:
  - **Sun love:** Saat Sunny, pertumbuhan menjadi **1,15×** dan memiliki peluang kecil untuk menghasilkan buah dengan ukuran lebih besar. Saat Cloudy/Misty, pertumbuhan melambat menjadi **0,85×**.
  - **Normal:** Tumbuh stabil pada **1,0×** tanpa bonus atau penalti khusus dari intensitas cahaya.
  - **Sun sensitive:**
    - Efek dasar saat Sunny: pertumbuhan **0,85×**, ukuran buah baru **0,85×**, dan jumlah buah per panen **0,85×** (dibulatkan ke bawah, minimum 1).
    - Status **Sunbleached:** Terjadi setelah tanaman terpapar Sunny selama **10 menit berturut-turut**. Pertumbuhan turun menjadi **0,65×**, ukuran buah baru **0,70×**, dan jumlah buah per panen **0,70×** (minimum 1).
    - Pemulihan: Status Sunbleached pulih setelah 10 menit dalam kondisi tidak terik (Cloudy, Misty, Drizzle, Rainy) atau berada di Greenhouse.
    - Efek ukuran dan jumlah buah dikunci saat buah tersebut lahir (*spawn*); status tidak mengubah buah yang sudah ada secara retroaktif.
- Durasi pemicu, durasi pemulihan, dan multiplier di atas adalah baseline balancing konsep.
- D-069 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-070 · Efek gameplay klasifikasi Panas
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Kategori Panas:
  - **Heat love:** Saat kondisi panas (Heatwave atau aura Heat), pertumbuhan menjadi **1,25×**, ukuran buah baru **1,10×**, dan jumlah buah saat panen **1,10×**.
  - **Normal:** Pertumbuhan stabil pada **1,0×** tanpa bonus atau penalti khusus dari suhu panas.
  - **Heat sensitive:** Pertumbuhan **0,75×**, ukuran buah baru **0,90×**, dan mulai timer Overheat setelah **5 menit** paparan panas berturut-turut.
  - **Extremely heat sensitive:** Pertumbuhan **0,50×**, ukuran buah baru **0,75×**, dan mulai timer Overheat setelah **3 menit** paparan panas berturut-turut.
- Status **Overheat** khusus dipicu oleh cuaca **Heatwave** (bukan aura Heat biasa). Risiko kematian Heat sensitive 20%, Extremely heat sensitive 40%. Pemulihan via lingkungan sejuk/hujan (30 menit) atau Cooling Balm.
- Variant Heat memicu Mutation Heatstrike (Rare, 0,1%/tick) dan efek pengurangan air, bukan status Overheat.
- Multiplier ukuran dikunci saat buah lahir (*spawn*); yield dihitung saat panen.
- D-070 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-071 · Efek gameplay klasifikasi Dingin
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Kategori Dingin:
  - **Cold love:** Saat kondisi dingin (Frost, Blizzard, atau suhu Winter), pertumbuhan menjadi **1,25×**, ukuran buah baru **1,10×**, dan jumlah buah saat panen **1,10×**.
  - **Normal:** Pertumbuhan stabil pada **1,0×** tanpa bonus atau penalti khusus dari suhu dingin.
  - **Cold sensitive:** Pertumbuhan **0,50×**, ukuran buah baru **0,75×**. Setelah terpapar kondisi dingin selama **5 menit** berturut-turut, tanaman masuk status **Rest** (fase beku). Jika kondisi dingin terus berlanjut tanpa perlindungan (Greenhouse/Heater), tanaman dapat mengalami status lebih parah yang berisiko menyebabkan kematian (Frozen/Frost-death mechanic).
- **Rest:** Kondisi freeze total; pertumbuhan berhenti, kebal mutasi/cuaca. Pulih melalui Season Pill, pindah ke Greenhouse, atau pergantian musim.
- **Suhu Dingin:** Klasifikasi mencakup cuaca Frost, Blizzard, dan suhu dasar musim Winter.
- Multiplier ukuran dikunci saat buah lahir (*spawn*); yield dihitung saat panen.
- D-071 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-072 · Efek gameplay klasifikasi Air
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Kategori Air:
  - **Water love:** Sangat toleran air. Tumbuh **1,25×** saat WaterLevel tinggi. Status **Overwatered** hanya muncul jika WaterLevel melebihi **+20%** dari WaterLevel Max.
  - **Normal:** Tumbuh stabil pada **1,0×**. Status **Overwatered** muncul saat WaterLevel melebihi WaterLevel Max.
  - **Water sensitive:** Rentan pembusukan akar. Status **Overwatered** muncul segera setelah WaterLevel melebihi WaterLevel Max. Durasi kematian saat Overwatered lebih singkat dibanding kategori lain. Saat Overwatered, pertumbuhan menjadi **0,50×** dan ukuran buah baru **0,80×**.
- **Overwatered:**
  - Pertumbuhan **0,50×**.
  - Tanaman akan mati jika WaterLevel tidak segera turun (evaporasi atau Soil Aerator) sebelum durasi kematian habis.
  - Tanaman Water sensitive memiliki durasi kematian yang lebih singkat.
- D-072 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-073 · Efek gameplay klasifikasi Udara
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Kategori Udara:
  - **Air love:** Butuh ruang kosong di sekitarnya. Radius efek **2 studs**. Objek yang memengaruhi: tanaman lain dan bangunan. Dekorasi tidak dihitung.
    - Saat ruang kosong di sekitar: jumlah buah **1,15×**, ukuran buah baru **1,10×**.
    - Saat area sempit (ada minimal 1 objek dalam radius): jumlah buah **0,80×** (ukuran buah tidak terpengaruh).
    - Efek berlaku dari fase **semi-dewasa sampai dewasa**. Ukuran dikunci saat buah lahir (*spawn*); jumlah dihitung saat panen.
    - Tidak ada status baru. Efek pulih langsung saat objek di sekitar dipindahkan atau dijual.
  - **Normal:** Tidak terpengaruh kepadatan objek di sekitar.
- **Greenhouse:** Efek Air love dimatikan total di dalam Greenhouse untuk menghindari bug kepadatan.
- D-073 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-074 · Audit integrasi Common dan koreksi D-071
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Aktif untuk balancing konsep
- **Koreksi D-071:** Status **Rest** hanya dipicu oleh ketidakcocokan musim. Tanaman **Cold sensitive** yang terkena Frost, Blizzard, atau suhu Winter selama 5 menit berturut-turut masuk status **Frozen**, bukan Rest.
  - Frozen menghentikan pertumbuhan dan produksi. Frozen tidak hilang saat salju dibersihkan; hanya Heater yang dapat memulihkannya.
  - Frozen mempunyai timer kematian. Greenhouse mencegah Frozen akibat cuaca dingin.
- WaterLevel dan Overwatered:
  - Water love menjadi Overwatered hanya di atas **120% WaterLevel Max**; Water normal dan Water sensitive di atas 100% Max.
  - Threshold Common: Carrot 1.000; Daisy 2.000; Strawberry 4.800 (120% dari 4.000); Lettuce 3.600 (120% dari 3.000).
- Urutan multiplier:
  - Pertumbuhan: `Base Growth × Weather Modifier × Environmental Modifier`.
  - Ukuran buah: `Base Size × Sun × Heat × Cold × Air × Bloom`. Ukuran dikunci saat buah lahir (*spawn*).
  - Jumlah panen: `Base Yield × Heat × Air × Overwatered`. Jumlah dihitung saat panen.
  - Bonus jenis berbeda dapat menumpuk. Ukuran akhir dibatasi maksimum **2,0× Base Size**.
  - Hasil panen dibulatkan **ke bawah**, dengan hasil minimum 1.
- Aura Heat Variant tidak memicu Overheat; hanya Heatwave yang memicu status Overheat. Sunny tetap sistem Matahari, bukan Panas.
- D-074 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-076 · Balancing ekonomi tanaman Uncommon
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Balancing Ekonomi:
  - **Tulip:** Single Harvest; Bibit 500 LC; Tumbuh 8 min; Hasil 1 bunga; Jual 800 LC.
  - **Blueberry:** Multi Harvest; Bibit 800 LC; Tumbuh 10 min; Hasil 8 buah; Total 10 panen; Regrow 6 min; Jual 130 LC/buah.
  - **Bell Pepper:** Multi Harvest; Bibit 1.500 LC; Tumbuh 12 min; Hasil 6 buah; Total 8 panen; Regrow 8 min; Jual 280 LC/buah.
  - **Mint:** Single Harvest; Bibit 400 LC; Tumbuh 6 min; Hasil 3 daun; Jual 300 LC/daun.
- Multi Harvest bersifat finite (jumlah panen total mencakup panen pertama dan ulang).
- D-076 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-077 · Klasifikasi lingkungan dan balancing ekonomi tanaman Rare
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Roster Rare: Sunflower, Watermelon, Lavender, Peony.
- Klasifikasi Lingkungan:
  - **Sunflower:** Matahari Sun love; Panas Heat love; Dingin Cold normal; Air Water normal; Udara Air love; WaterLevel maksimum 3.000.
  - **Watermelon:** Matahari Normal; Panas Heat love; Dingin Cold sensitive; Air Water love; Udara Air normal; WaterLevel maksimum 5.000.
  - **Lavender:** Matahari Sun love; Panas Heat normal; Dingin Cold love; Air Water normal; Udara Air love; WaterLevel maksimum 2.000.
  - **Peony:** Matahari Normal; Panas Heat sensitive; Dingin Cold love; Air Water love; Udara Air love; WaterLevel maksimum 4.000.
- Balancing Ekonomi:
  - **Sunflower:** Single Harvest; Bibit 2.500 LC; Tumbuh 15 min; Hasil 1 bunga; Total 1 panen; Jual 4.000 LC.
  - **Watermelon:** Multi Harvest; Bibit 3.000 LC; Tumbuh 18 min; Hasil 3 buah; Total 10 panen; Regrow 10 min; Jual 1.500 LC/buah.
  - **Lavender:** Multi Harvest; Bibit 2.000 LC; Tumbuh 12 min; Hasil 5 daun; Total 6 panen; Regrow 8 min; Jual 600 LC/daun.
  - **Peony:** Multi Harvest; Bibit 3.500 LC; Tumbuh 20 min; Hasil 2 bunga; Total 8 panen; Regrow 12 min; Jual 3.000 LC/bunga.
- Multi Harvest bersifat finite (jumlah panen total mencakup panen pertama dan ulang).
- D-077 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-078 · Klasifikasi dan balancing ekonomi tanaman Epic
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Roster Epic:
  - **Orchid**: Multi | 4.500 LC | 25 min | 1 bunga | 10 panen | 15 min | 8.000 LC
  - **Dragonfruit**: Multi | 6.000 LC | 30 min | 6 buah | 10 panen | 12 min | 1,000 LC |
  - **Firefly Mushroom**: Multi | 3.200 LC | 20 min | 2 buah | 8 | 12 min | 2.000 LC
- Balancing Ekonomi:
  - **Orchid**: Multi Harvest, Bibit 4.500 LC, Tumbuh 25 min, Hasil 1 bunga per panen, Total 10 panen, Jual 8.000 LC.
  - **Dragonfruit**: Single | 6.000 LC | 30 min | 1 buah | 10 panen | 12 min | 1,000 LC |
  - **Firefly Mushroom**: Multi | 3.200 LC | 20 min | 2 buah | 8 | 12 min | 2.000 LC
- Multi Harvest bersifat finite (jumlah panen total mencakup panen pertama dan ulang).
- D-078 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.
- Tabel ini mencakup harga, waktu tumbuh, hasil, dan regulasi ekonomi tanpa mengubah ekosistem yang sudah ada.

### D-079 · Koreksi balancing tanaman Epic
- Tanggal: 2026-11-22
- Konteks: Koreksi append-only atas D-078 setelah verifikasi tabel.
- Koreksi disetujui:
  - **Orchid:** Multi Harvest; total **6 panen**; 1 bunga per panen; regrow 15 menit; harga jual 8.000 LC/bunga.
  - **Dragonfruit:** **Multi Harvest**; total **10 panen**; **6 buah per panen**; regrow **12 menit (ASUMSI, menunggu konfirmasi)**; harga jual 10.000 LC/buah dari draft awal.
  - **Firefly Mushroom:** Multi Harvest; total 8 panen; 2 buah per panen; regrow 12 menit; harga jual 2.000 LC/buah.
- D-079 tidak mengubah klasifikasi lingkungan Epic atau status spec.

### D-080 · Audit & penyesuaian harga jual tanaman Rare
- Tanggal: 2026-11-22
- Konteks: Menyelaraskan harga jual Rare agar progresi ekonomi sesuai tier (Rare < Epic).
- Keputusan Penyesuaian Harga Rare:
  - **Sunflower:** 3.500 LC/bunga.
  - **Watermelon:** 800 LC/buah.
  - **Lavender:** 400 LC/daun.
  - **Peony:** 1.800 LC/bunga.
- Keputusan Harga Epic (Final): 
  - **Orchid:** 4.500 LC/bunga (10 panen).
  - **Dragonfruit:** 900 LC/buah.
  - **Firefly Mushroom:** 2.000 LC/buah.
- Dampak: Progresi laba/menit terjaga: Rare (150-240 LC/min) < Epic (250-350 LC/min).

### D-081 · Legendary Roster: Wisteria, Sakura, Starfruit
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; detail implementasi belum ditetapkan.
- Konteks: Menambahkan Starfruit ke Legendary. Wisteria & Sakura sudah ada. Legendary rancangan: 
  - **Wisteria:** Multi Harvest; Bibit 10.000 LC; Tumbuh 45 min; Hasil 2 bunga; Total 8 panen; Regrow 15 min; Jual 15.000 LC/bunga.
  - **Sakura:** Multi Harvest; Bibit 5.000 LC; Tumbuh 60 min; Hasil 50 daun; Total 8 panen; Regrow 20 min; Jual 200 LC/daun.
  - **Starfruit:** Multi Harvest; Bibit 8.000 LC; Tumbuh 40 min; Hasil 8 buah; Total 10 panen; Regrow 12 min; Jual 3.000 LC/buah.
- Distribusi Tier (jika sukses Variant): Seasonal (Legendary) 5% → Bloom/Heat/Amber/Cristal chance. Aura tidak stack.
- Dampak ekonomi: Wisteria laba/menit ~1.533 LC, Sakura ~375 LC, Starfruit ~1.589 LC.

### D-082 · Audit harga Legendary dan koreksi hasil panen
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep; detail implementasi belum ditetapkan.
- Koreksi D-081:
  - **Wisteria:** 10 bunga per panen, 8 panen total.
  - **Sakura:** 50 bunga per panen, 8 panen total; bukan daun.
  - **Starfruit:** 8 buah per panen, 10 panen total.
- Harga jual final hasil audit Legendary:
  - **Wisteria:** 1.000 LC/bunga.
  - **Sakura:** 250 LC/bunga.
  - **Starfruit:** 1.000 LC/buah.
- Proyeksi laba/menit: Wisteria ~467 LC/min, Sakura ~475 LC/min, Starfruit ~486 LC/min.
- Target progresi ekonomi: Legendary ~450-600 LC/min, di atas Epic ~253-348 LC/min.
- D-082 tidak menaikkan spec menjadi READY.

### D-083 · Finalisasi harga jual dan balancing tanaman Mystic
- Tanggal: 2026-11-22
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep.
- Roster Mystic:
  - **Starflower:** Multi Harvest; Bibit 250.000 LC; Tumbuh 90 min; Hasil 1 bunga; Total 12 panen; Regrow 25 min; Jual 40.000 LC/bunga.
  - **Aurora Rose:** Multi Harvest; Bibit 300.000 LC; Tumbuh 100 min; Hasil 1 bunga; Total 12 panen; Regrow 30 min; Jual 52.000 LC/bunga.
  - **Stardust Willow:** Multi Harvest; Bibit 350.000 LC; Tumbuh 120 min; Hasil 120 daun; Total 6 panen; Regrow 20 min; Jual 750 LC/daun.
- Dampak ekonomi: Target progresi laba/menit tercapai (630 - 850 LC/min).


### D-091 · Identitas Mutation Foggy
- Tanggal: 2026-11-23
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk desain konsep
- **Foggy** menggambarkan buah yang **tertutup kabut tebal**. Identitas visual Mutation adalah kabut tebal yang menyelimuti buah.
- Foggy merupakan evolusi dari Misty sesuai aturan evolusi yang sudah tercatat; detail peluang, multiplier, dan balancing tetap ditunda sampai audit seluruh Mutation Spring selesai.
- D-091 tidak menetapkan peluang Mutation, multiplier harga, atau status spec READY.


### D-093 · Identitas Mutation Shocked dan Charged
- Tanggal: 2026-11-26
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk identitas konsep; peluang dan multiplier belum final
- Konteks: Shocked dan Charged sama-sama berasal dari sambaran petir Thunderstorm, sehingga identitas keduanya perlu dibedakan.
- Keputusan:
  - **Shocked** menggambarkan buah yang terkena dampak listrik secara langsung dari sambaran petir.
  - **Charged** menggambarkan buah yang menyimpan energi listrik.
  - Shocked dan Charged merupakan identitas Mutation yang berbeda dan dapat dimiliki bersamaan pada buah yang sama, mengikuti aturan yang telah tercatat.
  - D-093 hanya menetapkan identitas konsep. Tidak mengubah sumber, peluang roll, aturan sambaran, multiplier harga, tampilan spesifik, atau efek gameplay.
  - Peluang dan multiplier tetap ditunda sampai audit seluruh Mutation Spring selesai.
- Dampak: GDD, PRD Spring, dan README diperbarui agar menggunakan pemisahan identitas Shocked dan Charged.
- D-093 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.

### D-094 · Aturan urutan evaluasi, peluang baseline, dan multiplier Mutation Spring
- Tanggal: 2026-11-27
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk baseline simulasi balancing Mutation Spring
- Konteks: Menuntaskan audit Mutation Spring mengenai urutan roll Wet dan evolusi Flooded pada tick yang sama, menetapkan peluang baseline per tick, serta multiplier harga jual buah Mutation Spring dan Variant.
- Keputusan:
  - **Urutan evaluasi Wet dan Flooded pada tick yang sama:**
    - Evaluasi kondisi buah dilakukan pada awal tick cuaca basah (Rainy).
    - Buah yang belum memiliki Wet atau Flooded melakukan roll perolehan Mutation Wet.
    - Buah yang SUDAH memiliki Mutation Wet sebelum tick berjalan melakukan roll evolusi menjadi Flooded (hanya selama Rainy).
    - Buah yang baru memperoleh Wet pada tick berjalan TIDAK melakukan roll evolusi Flooded pada tick yang sama (harus menunggu tick Rainy berikutnya jika masih eligible).
    - Jika evolusi berhasil, Flooded menggantikan Wet (Wet dihapus dan tidak lagi tercatat, sesuai D-088).
  - **Peluang baseline Mutation per tick (selama buah eligible dan plot aktif):**
    - **Wet:** 2,5% per tick pada semua cuaca basah Spring (Drizzle, Rainy, Misty, Thunderstorm).
    - **Flooded (evolusi dari Wet):** 1,0% per tick selama Rainy.
    - **Hazy:** 3,0% per tick selama Misty (buah belum memiliki Hazy atau Foggy).
    - **Foggy (evolusi dari Hazy):** 1,0% per tick selama Misty bagi buah yang sudah memiliki Hazy. Evolusi berhasil menggantikan Hazy (Hazy dihapus, sesuai D-091/D-092).
    - **Shocked:** 100% pada semua buah tanaman yang terkena sambaran petir Thunderstorm (radius 8 studs).
    - **Charged:** 15% roll independen per buah pada tanaman yang terkena sambaran petir Thunderstorm.
  - **Multiplier harga jual buah:**
    - **Mutation Spring:**
      - Wet: 1,25×
      - Flooded: 1,5× (menggantikan Wet)
      - Hazy: 1,5×
      - Foggy: 2,0× (menggantikan Hazy)
      - Shocked: 1,5×
      - Charged: 2,0× (dapat bersamaan dengan Shocked, menghasilkan total multiplier Mutation 3,5×)
    - **Variant (penegasan D-022):**
      - Silver: 1,5×
      - Gold: 3,0×
      - Rainbow: 4,0×
      - Seasonal / Cristal: 5,0×
    - **Rumus perhitungan harga akhir (D-022):** `Harga Dasar × Multiplier Variant × Jumlah Multiplier Mutation`. Multiplier Mutation dijumlahkan terlebih dahulu. Jika buah tidak memiliki Variant atau Mutation, faktor terkait bernilai 1,0× (netral).
  - Angka peluang dan multiplier ini disetujui sebagai baseline resmi untuk pemodelan simulasi ekonomi dan audit source/sink.
- Dampak: GDD diperbarui ke v3.45, PRD Spring, README, DECISIONS, dan HANDOFF diselaraskan.
- D-094 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.


### D-095 · Codex menggantikan Claude sebagai Engineer Garden Life
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Aktif
- Konteks: Workflow awal Garden Life menetapkan ChatGPT sebagai Perancang dan Claude sebagai Engineer (D-001). Pemilik memilih Codex sebagai pengganti Claude untuk peran Engineer agar implementasi Roblox/Luau dilakukan melalui Codex dalam workflow kolaboratif baru.
- Keputusan:
  - Codex menjadi satu-satunya Engineer aktif untuk proyek Garden Life.
  - Tanggung jawab Engineer meliputi implementasi Luau, debugging, refactoring, code review, pengujian teknis, dan laporan hambatan.
  - Claude tidak lagi menjadi bagian dari workflow aktif Garden Life dan tidak memiliki penugasan implementasi dalam workflow ini.
  - ChatGPT Website tetap bertanggung jawab atas desain game, GDD, balancing, feature spec, analisis, dan review desain; tidak menulis kode Luau final.
  - ChatGPT Work bertanggung jawab atas analisis repository dan workflow dokumentasi/lintas file sesuai izin yang diberikan; bukan Engineer Roblox dan tidak menggantikan Codex.
  - Pemilik proyek tetap menjadi otoritas akhir untuk persetujuan desain, status READY, scope, akses, merge, pengujian di Roblox Studio, dan rilis.
  - D-095 menggantikan hanya penetapan peran Engineer Claude pada D-001 untuk workflow Garden Life. Bagian D-001 tentang GitHub sebagai sumber kebenaran dan keputusan lain yang tidak bertentangan tetap berlaku.
- Dampak: README, workflow, instruksi ChatGPT Designer, dan instruksi Engineer diperbarui untuk menggunakan Codex. Instruksi Claude dipertahankan sebagai arsip historis dan ditandai tidak berlaku untuk workflow aktif Garden Life.


### D-096 · Pondasi plot identik dan scenery kosmetik
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Garden Life menyediakan empat plot persisten. Pemilik menginginkan variasi pemandangan kecil antarplot, tetapi pondasi dan batas plot harus sama agar layout dekorasi pemain konsisten ketika berpindah plot dan untuk mengurangi risiko konflik placement/collision.
- Keputusan:
  - Seluruh plot wajib memakai template pondasi yang identik: ukuran/bentuk lahan, kontur dan elevasi area yang dapat dibangun, batas Build, entrance, titik spawn, posisi elemen lingkungan permanen, dan struktur ekspansi.
  - Variasi antarplot hanya boleh berupa scenery kosmetik di luar batas Build.
  - Scenery luar batas Build bersifat statis dan tidak dapat ditempatkan, dipindahkan, dihapus, atau diedit pemain.
  - Scenery tidak boleh memiliki collision atau interaksi yang mengubah placement, navigasi, farming, pertumbuhan tanaman, cuaca, Mutation, atau ekonomi.
  - Variasi scenery tidak boleh memberi keuntungan atau kerugian gameplay. Seluruh plot setara secara fungsional.
  - Layout objek pemain harus tetap konsisten berdasarkan template plot yang sama; perpindahan plot atau pergantian sesi tidak boleh menggeser, menghapus, atau mengubah objek.
  - Jumlah variasi, tema scenery tiap plot, dan aset visual belum diputuskan.
- Dampak: GDD bagian Dunia/Map, README, dan Game prompt diselaraskan. Tidak mengubah ukuran plot, aturan ekspansi, atau hak Build yang sudah ada.
- D-096 tidak menetapkan jumlah/tema scenery final, tidak mengubah scope Vertical Slice, dan tidak menaikkan spec menjadi READY.


### D-097 · Target pemain, game referensi, dan durasi sesi
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Menetapkan sasaran pengalaman utama, daftar game referensi untuk dipelajari, dan filosofi durasi sesi Garden Life sebagai bagian dari tahap identitas game.
- Keputusan:
  - **Target pengalaman utama: Creative Cozy Player.** Garden Life terutama melayani pemain yang ingin menciptakan dan mengembangkan kebun impiannya dalam suasana santai.
  - Pemain menikmati kebebasan berkreasi, mengoleksi tanaman, dan merawat kebun tanpa tekanan.
  - Bermain bersama teman merupakan pengalaman tambahan yang menyenangkan, bukan kewajiban.
  - **Game referensi yang disetujui untuk dipelajari:** Stardew Valley, Horizons (map Roblox; identitas/judul lengkap perlu dikonfirmasi), dan Grow a Garden.
  - Persetujuan daftar referensi tidak berarti seluruh mekanik atau sistem dari game tersebut harus ditiru atau masuk scope Garden Life.
  - **Durasi sesi bebas/fleksibel**, mengikuti pendekatan sesi bebas seperti Grow a Garden. Pemain boleh bermain sebentar atau lama; tidak ditetapkan target durasi numerik.
  - Prinsip pengalaman sesi singkat yang tetap bermakna dan tidak menghukum pemain yang pergi tetap berlaku.
- Dampak: GDD bagian identitas, target pemain, game referensi, dan panjang sesi diperbarui ke v3.47; README diselaraskan.
- Hal yang belum diputuskan:
  - Aspek spesifik yang akan dipelajari dari setiap game referensi.
  - Identitas/judul lengkap map Roblox Horizons.
  - Prioritas perangkat untuk playtest (PC atau perangkat sentuh).
  - Metrik playtest dan baseline keberhasilan.
- D-097 tidak menetapkan scope fitur First Release, tidak menambahkan mekanik baru, dan tidak menaikkan spec menjadi READY.


### D-098 · Tile sebagai area penempatan berdasarkan kategori objek
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Memperjelas fungsi Farm Tile dan Build Tile. Keduanya merupakan item tile yang sudah ditetapkan sebelumnya, tetapi aturan lama D-004 keliru menyatakan bahwa tanaman dan bangunan tidak membutuhkan tile sebagai area penempatan.
- Keputusan:
  - Farm Tile dan Build Tile tetap merupakan dua item berbeda yang dibeli/diterima ke inventori sebelum ditempatkan, menggunakan grid placement dan ukuran sesuai D-003/D-007.
  - **Tanaman wajib ditempatkan di area Farm Tile** dan menggunakan free placement di dalam area tersebut.
  - **Bangunan wajib ditempatkan di area Build Tile** dan menggunakan free placement di dalam area tersebut.
  - **Dekorasi dapat ditempatkan secara bebas di seluruh area plot** dengan free placement dan tidak membutuhkan Farm Tile atau Build Tile.
  - Satu Farm Tile dapat menampung banyak tanaman; satu Build Tile dapat menampung banyak bangunan. Tile adalah area penempatan berdasarkan kategori, bukan slot satu objek.
  - Grid placement berlaku untuk tile. Objek yang ditempatkan pada area tile tetap menggunakan free placement; Snap to Grid tetap merupakan bantuan opsional sesuai D-004.
  - D-098 menggantikan bagian D-004 yang menyatakan bahwa tanaman dan bangunan tidak memerlukan tile sebagai area penempatan. Bagian D-004 lainnya tetap berlaku, termasuk grid placement tile, free placement objek, Snap to Grid opsional, dan rotasi 90°.
  - Aturan Hybrid Collision pada D-005 tetap berlaku dan terpisah dari validasi bahwa objek berada pada area tile yang sesuai.
- Dampak: README, GDD, FEAT-001, dan HANDOFF diselaraskan. GDD diperbarui ke v3.48. FEAT-001 tetap DRAFT.
- Hal yang belum diputuskan: aturan rinci untuk objek yang footprint-nya melintasi batas dua tile atau berada sebagian di luar area tile yang sesuai perlu dirinci pada FEAT-001 sebelum spec disetujui.
- D-098 tidak mengubah ukuran tile/grid, hak Build, aturan collision D-005, scope Vertical Slice, dan tidak menaikkan spec menjadi READY.


### D-099 · Ukuran tile dan kapasitas Stage 1
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Menggantikan: Bagian keputusan D-003 yang menyebut ukuran Farm Tile dan Build Tile 5×5, serta aturan footprint tile 5×5 sel / 20×20 studs pada D-007. Ketentuan D-003 dan D-007 lainnya tetap berlaku.
- Konteks: Plot Stage 1 berukuran 80×80 studs dan dirancang memiliki 25 posisi tile. Ukuran tile sebelumnya 20×20 studs hanya memungkinkan susunan 4×4, sehingga tidak sesuai dengan kapasitas yang diinginkan.
- Keputusan:
  - Satu sel grid dasar tetap berukuran **4×4 studs**.
  - Satu Farm Tile atau Build Tile memiliki footprint **4×4 sel grid**, sehingga ukuran dunia tile adalah **16×16 studs**.
  - Plot Stage 1 berukuran **80×80 studs** menyediakan **25 posisi tile**, tersusun **5×5**.
  - Kapasitas maksimal 25 merupakan jumlah gabungan Farm Tile dan Build Tile dalam plot Stage 1. Bukan 25 Farm Tile ditambah 25 Build Tile.
  - Pemain bebas menentukan komposisi Farm Tile dan Build Tile selama jumlah gabungannya tidak melebihi 25.
  - Farm Tile dan Build Tile tetap merupakan area penempatan berdasarkan kategori sesuai D-098. Satu tile dapat menampung banyak objek dari kategori yang sesuai.
  - Ukuran grid dasar 4 studs, aturan free placement objek, Snap to Grid opsional, rotasi, dan Hybrid Collision tetap berlaku sesuai keputusan terkait.
- Dampak:
  - README dan GDD diperbarui; GDD menjadi v3.49.
  - FEAT-001 diperbarui ke v1.4 dan tetap DRAFT.
  - D-003 dan D-007 tetap menjadi riwayat keputusan; hanya ketentuan ukuran tile/footprint yang disebut di atas digantikan.
- Hal yang belum diputuskan:
  - Apakah stage plot berikutnya mempertahankan pola kapasitas tile berdasarkan luas geometris yang tersedia atau memiliki batas khusus.
  - Detail origin grid, pivot asset, dan toleransi snapping tetap mengikuti perincian teknis FEAT-001.
- D-099 tidak mengubah ukuran plot tiap stage, aturan ekspansi, Starter Kit, hak Build, Hybrid Collision, atau scope Vertical Slice; tidak menaikkan spec menjadi READY.


### D-100 · Kapasitas tile proporsional untuk seluruh stage plot
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Melanjutkan D-099 yang menetapkan footprint tile 16×16 studs dan kapasitas gabungan Stage 1 sebanyak 25 tile. Kapasitas stage berikutnya perlu mengikuti pertambahan luas plot secara proporsional.
- Keputusan:
  - Kapasitas maksimum tile mengikuti luas geometris plot berdasarkan footprint satu tile **16×16 studs**.
  - Kapasitas maksimum gabungan Farm Tile dan Build Tile ditetapkan:
    - **Stage 1:** plot 80×80 studs, susunan 5×5, maksimum **25 tile**.
    - **Stage 2:** plot 160×160 studs, susunan 10×10, maksimum **100 tile**.
    - **Stage 3:** plot 240×240 studs, susunan 15×15, maksimum **225 tile**.
    - **Stage 4:** plot 320×320 studs, susunan 20×20, maksimum **400 tile**.
  - Kapasitas berlaku untuk gabungan Farm Tile dan Build Tile, bukan kuota terpisah. Pemain bebas menentukan komposisi kedua jenis tile.
  - Tidak ada hard cap tambahan di bawah kapasitas geometris. Penempatan tetap harus memenuhi batas plot, grid placement, dan Hybrid Collision.
  - Kapasitas adalah batas maksimum, bukan kewajiban pemain untuk mengisi seluruh posisi.
  - D-100 melengkapi D-099 dan tidak mengganti keputusan sebelumnya. Ketentuan ukuran tile 16×16 studs dan kapasitas Stage 1 pada D-099 tetap berlaku.
- Dampak:
  - README dan GDD diperbarui; GDD menjadi v3.50.
  - FEAT-001 diperbarui ke v1.5 dan tetap DRAFT.
  - HANDOFF diperbarui untuk mencatat kapasitas seluruh stage.
- Hal yang belum diputuskan:
  - Detail teknis origin grid, pivot asset, dan toleransi snapping tetap mengikuti perincian FEAT-001.
  - Aturan objek yang footprint-nya melintasi batas tile atau berada sebagian di luar area tile yang sesuai masih perlu dirinci.
- D-100 tidak mengubah ukuran plot, aturan ekspansi, Starter Kit, hak Build, Hybrid Collision, atau scope Vertical Slice; tidak menaikkan spec menjadi READY.


### D-101 · Sistem Mutation Value aditif dan evolusi Mutation Spring
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk baseline balancing harga Mutation Spring
- Menggantikan:
  - Rumus dan model multiplier Mutation individual pada D-022 dan nilai multiplier Mutation Spring pada D-094.
  - Ketentuan D-093 dan D-094 yang menyatakan Shocked dan Charged dapat dimiliki bersamaan. Identitas konsep Shocked dan Charged pada D-093 tetap berlaku.
- Konteks: Pemilik memilih nilai Mutation aditif agar kontribusi tiap Mutation dijumlahkan sebelum diterapkan pada Base Price dan Variant. Mutation evolusi menggantikan Mutation asalnya.
- Keputusan:
  - Nilai ekonomi Mutation menggunakan **Mutation Value aditif**, bukan multiplier individual.
  - Rumus harga jual: **Base Price × Variant Factor × Total Mutation Value**.
  - Total Mutation Value adalah penjumlahan nilai seluruh Mutation yang tercatat pada buah.
  - Jika buah tidak memiliki Mutation, faktor Mutation menggunakan nilai netral **1,0**.
  - Jika buah tidak memiliki Variant, Variant Factor menggunakan nilai netral **1,0**. Jika memiliki Variant, gunakan faktor Variant sesuai D-022: Silver 1,5×, Gold 3,0×, Rainbow 4,0×, dan Seasonal/Cristal 5,0×.
  - Nilai Mutation Spring yang disetujui:
    | Mutation | Mutation Value |
    |---|---:|
    | Wet | +1,5 |
    | Hazy | +2,5 |
    | Flooded | +3,0 |
    | Shocked | +4,0 |
    | Charged | +5,0 |
  - **Foggy** belum memiliki Mutation Value; nilainya tetap BELUM DIPUTUSKAN dan tidak boleh diasumsikan dari multiplier lama.
  - Evolusi Mutation menggantikan Mutation asal, bukan menumpuknya: Wet → Flooded, Hazy → Foggy, dan Shocked → Charged. Setelah evolusi berhasil, Mutation asal dihapus dari daftar Mutation buah dan nilainya tidak lagi dihitung.
  - Shocked diberikan 100% pada buah tanaman yang terkena sambaran petir. Setiap buah tersebut melakukan roll Charged 15%; jika berhasil, Charged menggantikan Shocked. Jika gagal, buah tetap Shocked.
  - Mutation berbeda yang bukan pasangan evolusi tetap dapat dimiliki bersamaan sesuai aturan D-022 dan batas Mutation yang berlaku.
  - Contoh: Base Price 100, Variant Gold (3,0×), dan buah memiliki Wet + Hazy menghasilkan 100 × 3 × (1,5 + 2,5) = 1.200.
  - Contoh netral: Base Price 100 tanpa Variant dan tanpa Mutation menghasilkan 100 × 1 × 1 = 100.
- Dampak:
  - Harga buah harus menjumlahkan Mutation Value, bukan menjumlahkan multiplier Mutation lama.
  - Evolusi Wet/Flooded, Hazy/Foggy, dan Shocked/Charged tidak boleh menghitung nilai Mutation asal setelah evolusi berhasil.
  - D-022 tetap berlaku untuk pemisahan Variant dan Mutation, satu Variant per buah, keunikan Mutation, prioritas visual, dan faktor Variant; hanya model harga Mutation yang digantikan oleh D-101.
  - D-094 tetap berlaku untuk peluang baseline per tick dan urutan roll Wet/Flooded serta Hazy/Foggy, kecuali ketentuan Shocked/Charged yang digantikan oleh aturan evolusi pada D-101.
  - D-093 tetap berlaku untuk identitas visual/konsep Shocked dan Charged, tetapi aturan kepemilikan bersamaan digantikan oleh D-101.
- Hal yang masih BELUM DIPUTUSKAN:
  - Mutation Value Foggy.
  - Pembulatan akhir harga jual jika hasil rumus mengandung pecahan.
  - Apakah seluruh Mutation di musim selain Spring akan memakai skema Mutation Value yang sama dan berapa nilainya.
- D-101 menetapkan baseline balancing harga dan aturan evolusi Shocked/Charged; tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.


### D-102 · Finalisasi Mutation Value Spring: Flooded dan Foggy
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Nilai Mutation Spring pada D-101. D-101 tetap menjadi keputusan dasar untuk model Mutation Value aditif, rumus harga, nilai Mutation lainnya, dan aturan evolusi.
- Konteks: Pemilik menilai nilai Flooded +3,0 terlalu tinggi dan meminta penyesuaian. Nilai Foggy yang sebelumnya belum ditetapkan juga perlu difinalisasi agar seluruh Mutation Spring memiliki nilai.
- Keputusan:
  - Mutation Value **Flooded diubah dari +3,0 menjadi +2,5**.
  - Mutation Value **Foggy ditetapkan +3,5**.
  - Nilai Mutation Spring final:

    | Mutation | Mutation Value |
    |---|---:|
    | Wet | +1,5 |
    | Flooded | +2,5 |
    | Hazy | +2,5 |
    | Foggy | +3,5 |
    | Shocked | +4,0 |
    | Charged | +5,0 |

  - Evolusi tetap menggantikan Mutation asal: Wet → Flooded, Hazy → Foggy, dan Shocked → Charged. Nilai Mutation asal tidak lagi dihitung setelah evolusi berhasil.
  - Rumus harga, faktor netral, dan Variant Factor tetap mengikuti D-101.
- Dampak:
  - D-101 tetap berlaku kecuali dua nilai yang diperbarui oleh D-102.
  - GDD diperbarui ke v3.53 dan PRD Spring serta README diselaraskan.
  - Tidak ada perubahan peluang Mutation, urutan roll, atau aturan cuaca.
- D-102 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.


### D-103 · Penyesuaian Mutation Value Charged
- Tanggal: 2026-12-03
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Nilai Mutation Spring pada D-101/D-102. D-101 tetap menjadi keputusan dasar untuk model Mutation Value aditif, rumus harga, faktor netral, Variant Factor, dan aturan evolusi.
- Konteks: Pemilik menilai Mutation Value Charged +5,0 masih perlu dinaikkan agar nilai ekonomi Mutation evolusi Shocked → Charged lebih mencerminkan status akhirnya.
- Keputusan:
  - Mutation Value **Charged diubah dari +5,0 menjadi +6,0**.
  - Nilai Mutation Spring final setelah D-102 dan D-103:

    | Mutation | Mutation Value |
    |---|---:|
    | Wet | +1,5 |
    | Flooded | +2,5 |
    | Hazy | +2,5 |
    | Foggy | +3,5 |
    | Shocked | +4,0 |
    | Charged | +6,0 |
  - Charged tetap menggantikan Shocked setelah evolusi berhasil; nilai Shocked tidak lagi dihitung.
  - Rumus harga, faktor netral, peluang roll Charged 15%, dan aturan cuaca tetap mengikuti D-101/D-094 serta keputusan terkait.
- Dampak:
  - D-103 hanya mengubah Mutation Value Charged; nilai Mutation Spring lainnya tidak berubah.
  - GDD diperbarui ke v3.54 dan README, PRD Spring, serta HANDOFF diselaraskan.
  - Tidak ada perubahan peluang Mutation, urutan roll, aturan cuaca, atau scope Vertical Slice.
- D-103 tidak menaikkan spec menjadi READY.


### D-109 · Koreksi hasil per panen tanaman reguler
- Tanggal: 2026-12-06
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui untuk balancing konsep
- Memperbarui: Parameter hasil per panen pada balancing tanaman yang sebelumnya dicatat di D-065, D-077/D-080, D-079/D-080, D-082, dan D-083. Keputusan harga bibit, waktu tumbuh, total panen, waktu regrow, dan harga jual dasar tidak diubah oleh D-109.
- Keputusan hasil per panen:
  | Tanaman | Hasil sebelumnya | Hasil baru | Satuan hasil |
  |---|---:|---:|---|
  | Mint | 3 | 6 | daun |
  | Lavender | 5 | 5 | bunga (sebelumnya daun) |
  | Peony | 2 | 3 | bunga |
  | Firefly Mushroom | 2 | 3 | buah |
  | Wisteria | 10 | 6 | bunga |
  | Sakura | 50 | 10 | bunga |
  | Stardust Willow | 120 | 6 | bunga (sebelumnya daun) |
- Nilai baru pada tabel GDD menjadi acuan hasil per panen untuk tujuh tanaman tersebut. Nilai sebelumnya dipertahankan hanya sebagai riwayat keputusan.
- Pola panen, total panen, waktu tumbuh, dan waktu regrow tidak berubah.
- Harga jual dasar sengaja tidak diaudit atau diubah melalui D-109. Audit harga jual dasar dilakukan terpisah setelah pembaruan hasil panen ini.
- Perubahan satuan hasil Lavender dan Stardust Willow tidak otomatis mengubah satuan atau nominal harga jual lama; konsistensi harga per unit akan diperiksa pada audit harga jual dasar.
- D-109 tidak mengubah harga bibit, klasifikasi lingkungan, Mutation, Variant, atau scope Vertical Slice.
- D-109 tidak menaikkan spec menjadi READY dan tidak menetapkan status implementasi.


### D-110 · Mutation Value Summer
- Tanggal: 2026-12-06
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Menetapkan Mutation Value untuk roster Mutation Summer. Model Mutation Value aditif, rumus harga, dan faktor Variant tetap mengikuti D-101; keputusan ini memperluas penetapan nilai ekonomi ke Mutation Summer.
- Konteks: Setelah audit peluang baseline Mutation Summer, pemilik menyetujui nilai ekonomi yang membedakan tingkat Mutation tanpa mengubah peluang perolehannya.
- Keputusan:
  - Mutation Value Summer ditetapkan sebagai berikut:

    | Mutation | Mutation Value |
    |---|---:|
    | Wet | +1,5 |
    | Sunburnt | +2,5 |
    | Blazing | +4,0 |
    | Verdant | +3,5 |
    | Flooded | +2,5 |
    | Lush | +2,5 |
    | Whirlwind | +4,0 |
    | Tempest | +6,0 |

  - Wet dan Flooded mempertahankan nilai yang konsisten dengan Mutation Spring.
  - Evolusi tetap mengikuti prinsip D-101: Mutation tujuan menggantikan Mutation asal, sehingga nilai Mutation asal tidak lagi dihitung setelah evolusi berhasil.
  - Rumus harga tetap `Base Price × Variant Factor × Total Mutation Value`. Total Mutation Value adalah penjumlahan nilai seluruh Mutation yang dimiliki buah.
- Dampak:
  - D-110 hanya menetapkan Mutation Value Summer. D-110 **tidak mengubah** peluang baseline, sumber, cadence, trigger, eligibility, aturan evolusi, atau efek gameplay Mutation.
  - Peluang baseline Summer yang menjadi konteks balancing tetap: Sunburnt 2,945%/tick; Blazing 0,5254%/tick; Verdant 2%/tick; Wet 2,5%/tick; Flooded 1%/tick; Lush 1,5%/tick; Whirlwind 35% per buah per dampak Tornado; Tempest 8% per buah per dampak Tornado.
  - Nilai bersifat aditif. Contoh: Wet + Verdant menghasilkan Total Mutation Value +5,0; Whirlwind + Tempest menghasilkan +10,0 jika keduanya dimiliki satu buah.
  - Kombinasi Mutation bernilai tinggi dapat meningkatkan harga jual secara tajam sesuai rumus D-101. Audit expected value dan ekonomi tanaman tetap menjadi pekerjaan balancing lanjutan; D-110 tidak mengubah harga jual dasar tanaman.
  - GDD diperbarui ke v3.60; PRD Summer dan Mutation Database diselaraskan.
  - D-110 tidak menaikkan spec menjadi READY dan tidak menetapkan scope Vertical Slice.


### D-111 · Evolusi Mutation Tempest dari Whirlwind
- Tanggal: 2026-12-06
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Aturan perolehan Mutation Tempest pada roster Summer yang sebelumnya tercatat sebagai Event Trigger langsung di D-110 dan dokumen Summer terkait.
- Konteks: Pemilik menetapkan bahwa Tempest bukan Mutation terpisah yang dapat diperoleh langsung dari Tornado, melainkan evolusi lanjutan dari Whirlwind.
- Keputusan:
  - **Tempest adalah evolusi dari Whirlwind**.
  - Saat evolusi berhasil, Tempest **menggantikan Whirlwind** pada instance buah yang sama. Whirlwind dihapus dari daftar Mutation buah dan Mutation Value Whirlwind tidak lagi dihitung; hanya Mutation Value Tempest **+6,0** yang berlaku.
  - Peluang evolusi tetap **8% per buah per dampak Tornado**.
  - **ASUMSI operasional yang perlu dikonfirmasi:** evaluasi Tempest hanya dilakukan jika buah sudah memiliki Whirlwind sebelum dampak Tornado yang sedang dievaluasi. Buah yang baru memperoleh Whirlwind dari dampak yang sama tidak langsung melakukan roll Tempest pada dampak tersebut.
  - Peluang Whirlwind tetap **35% per buah per dampak Tornado**, mengikuti baseline Summer yang sudah dicatat.
  - **ASUMSI operasional yang perlu dikonfirmasi:** buah yang sudah memiliki Tempest tidak dapat memperoleh kembali Whirlwind; evolusi tidak berjalan mundur.
  - Karena Tempest menggantikan Whirlwind, Whirlwind dan Tempest tidak dapat dihitung bersamaan pada satu buah. Contoh kombinasi +10,0 pada D-110 tidak berlaku untuk pasangan ini dan secara khusus digantikan oleh D-111.
- Dampak:
  - Whirlwind tetap menggunakan **Event Trigger** 35% per buah per dampak Tornado; Tempest menggunakan **Evolution** dengan evaluasi per dampak Tornado 8% per buah.
  - Mutation Value Whirlwind +4,0 dan Tempest +6,0 tetap mengikuti D-110; rumus harga dan model aditif tetap mengikuti D-101.
  - D-111 menetapkan hubungan evolusi Tempest dan operasi penggantian Whirlwind. Peluang baseline dan sumber Tornado tidak berubah. Dua interpretasi operasional yang ditandai ASUMSI di atas belum boleh dianggap sebagai aturan implementasi final sebelum dikonfirmasi.
  - GDD, Mutation Database, PRD Summer, README, dan HANDOFF diselaraskan.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.



### D-112 · Revisi roster cuaca dan Mutation Autumn
- Tanggal: 2026-12-06
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui sebagai arah desain; detail yang belum memiliki angka tetap BELUM DIPUTUSKAN
- Menggantikan: Bagian roster cuaca, Frost akhir musim, dan Mutation Autumn pada D-054. D-054 tetap berlaku untuk durasi Autumn dan sistem Leaf Accumulation yang tidak diubah.
- Konteks: Pemilik merombak roster Autumn untuk menghilangkan Frost sebagai cuaca Autumn dan memberi identitas baru melalui Golden Hour serta Rainbow.
- Keputusan:
  - Durasi Autumn tetap **30 hari in-game**.
  - Roster cuaca Autumn yang berlaku sebagai arah desain baru:

    | Cuaca | Mutation | Peluang baseline |
    |---|---|---:|
    | Sunny | Tidak ada | - |
    | Cloudy | Tidak ada | - |
    | Windy | Tidak ada | - |
    | Rainy | Wet | BELUM DIPUTUSKAN untuk Autumn |
    | Rainy | Flooded | BELUM DIPUTUSKAN |
    | Leaffall | Fall | **0,5%/tick** |
    | Golden Hour | Shiny | BELUM DIPUTUSKAN |
    | Rainbow | Prismatic | BELUM DIPUTUSKAN |

  - **Drizzle, Misty, dan Frost dihapus dari roster Autumn.** Drizzle dan Misty tetap dapat digunakan sebagai definisi shared weather untuk musim lain; penghapusan ini hanya berlaku pada roster Autumn.
  - Event Frost hari 25–27, peluang Frost 10% per pemilihan cuaca, durasi Frost 10 menit, dan jalur Mutation Chill dari Frost tidak lagi menjadi bagian desain Autumn.
  - Golden Hour menjadi sumber Mutation Shiny; Rainbow menjadi sumber Mutation Prismatic. Peluang, rarity, Mutation Value, efek gameplay, visual identity, dan detail evaluasi keduanya belum ditetapkan.
  - Fall dari Leaffall memiliki peluang baseline **0,5% per buah eligible per tick**. Rarity dan Mutation Value Fall belum ditetapkan dalam revisi ini.
  - Bobot pemilihan cuaca dan durasi episode untuk seluruh roster Autumn baru belum ditetapkan. Bobot lama D-054 tidak boleh dipakai karena roster telah berubah; durasi lama tidak otomatis diwariskan kepada Golden Hour dan Rainbow.
  - Peluang Wet dan Flooded pada Rainy Autumn tetap BELUM DIPUTUSKAN. Aturan shared/global Wet dan tabel Shared Weather yang lebih lama harus direkonsiliasi secara eksplisit; jangan menurunkan angka Autumn dari tabel lama secara otomatis. Flooded 2,5% pada tabel Shared Weather lama juga tidak otomatis menjadi peluang Autumn.
  - Identitas Mutation Prismatic harus dibedakan dari Variant Rainbow yang sudah ada pada D-022/D-101. Prismatic tidak boleh diperlakukan sebagai Variant atau memakai Variant Factor Rainbow tanpa keputusan baru.
  - Durasi Autumn 30 hari dan sistem Leaf Accumulation/cleanup dari D-054 tetap berlaku sejauh tidak bertentangan dengan keputusan lebih baru. Penghapusan Frost tidak menghapus klasifikasi toleransi dingin global yang masih relevan untuk Winter (D-071).
  - Chill tidak lagi menjadi Mutation Autumn. Keputusan ini tidak menghapus kemungkinan penggunaan Mutation bernama Chill di musim lain; sumber dan status lintas musim harus diaudit sebelum dipakai kembali.
- Dampak:
  - GDD dan PRD Autumn harus menggunakan roster baru dan tidak boleh lagi menampilkan Drizzle, Misty, atau Frost sebagai cuaca Autumn.
  - Dokumen Autumn tidak boleh menggunakan Frosted sebagai status aktif Autumn. Status Frosted terpisah sudah digabungkan ke jalur Frozen sesuai D-104; tidak dibuat ulang melalui D-112.
  - Shared Weather tetap menjadi referensi mekanik lintas musim, bukan daftar cuaca yang wajib muncul pada setiap musim.
  - Mutation Database mencatat Shiny, Prismatic, dan Fall sebagai roster Autumn dengan status parameter yang belum lengkap.
  - Tidak ada perubahan pada sistem daun, Garden Rake, Leaf Basket, atau Leafy Compost Bin selain penghapusan sumber bahan dari tanaman mati yang sudah tidak valid berdasarkan D-104.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Bobot cuaca Autumn baru dan durasi setiap episode.
  - Peluang Wet dan Flooded pada Rainy Autumn.
  - Peluang Shiny pada Golden Hour dan Prismatic pada Rainbow.
  - Rarity, Mutation Value, efek gameplay, visual identity, serta cadence/eligibility khusus Shiny dan Prismatic.
  - Perbedaan visual dan mekanis Prismatic dari Variant Rainbow.
  - Rarity dan Mutation Value Fall.



### D-113 · Peluang baseline dan Mutation Value Autumn
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter peluang baseline dan Mutation Value Autumn yang masih terbuka pada D-112.
- Konteks: Setelah roster Autumn direvisi melalui D-112, pemilik menyetujui parameter peluang dan nilai ekonomi untuk Mutation Autumn. Keputusan ini melengkapi D-112 tanpa mengubah roster, durasi musim, maupun keputusan peluang Spring dan Summer.
- Keputusan:
  - **Rainy → Wet:** Continuous Roll sebesar **2,5% per buah eligible per tick**. Mutation Value Wet tetap **+1,5** sesuai model universal D-101–D-103.
  - **Rainy → Flooded:** Evolution Wet → Flooded sebesar **2,5% per buah eligible per tick**, hanya jika buah sudah memiliki Wet sebelum tick yang sedang dievaluasi. Jika berhasil, Flooded menggantikan Wet, bukan menambah Mutation kedua. Mutation Value Flooded tetap **+2,5**.
  - **Leaffall → Fall:** Continuous Roll sebesar **0,5% per buah eligible per tick**. Mutation Value Fall ditetapkan **+3,5**.
  - **Golden Hour → Shiny:** Continuous Roll sebesar **1,0% per buah eligible per tick**. Mutation Value Shiny ditetapkan **+4,0**.
  - **Rainbow → Prismatic:** Continuous Roll sebesar **0,25% per buah eligible per tick**. Mutation Value Prismatic ditetapkan **+6,0**.
  - Semua Mutation Value bersifat aditif mengikuti D-101. Evolusi menggantikan Mutation asal dan hanya nilai Mutation tujuan yang dihitung.
  - Prismatic tetap merupakan Mutation, bukan Variant Rainbow, dan tidak menggunakan Variant Factor Rainbow.
  - Aturan urutan evaluasi D-094 tetap berlaku: Wet diperiksa/diperoleh pada tick berjalan; buah yang baru memperoleh Wet pada tick itu tidak boleh langsung melakukan roll evolusi Flooded pada tick yang sama.
  - D-113 hanya menetapkan peluang baseline dan Mutation Value Autumn. D-112 tetap berlaku untuk roster Autumn, durasi 30 hari, dan penghapusan Drizzle/Misty/Frost dari roster.
- Dampak:
  - Tabel Autumn pada GDD, Mutation Database, dan PRD Autumn diperbarui.
  - Peluang kumulatif tidak ditetapkan karena durasi episode tiap cuaca Autumn masih BELUM DIPUTUSKAN. 1 tick tetap 30 detik sesuai sistem waktu yang berlaku.
  - Rarity, visual identity, efek gameplay, eligibility khusus Shiny/Prismatic, bobot cuaca, dan durasi episode tetap BELUM DIPUTUSKAN.
  - D-113 tidak mengubah peluang Flooded Spring (D-094) atau Summer (D-110), dan tidak mengubah nilai Mutation universal Wet/Flooded.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Bobot pemilihan cuaca Autumn dan durasi episode masing-masing cuaca.
  - Rarity, visual identity, efek gameplay, dan eligibility khusus Shiny serta Prismatic.
  - Rarity Fall serta detail visual dan efek Mutation Autumn.


### D-114 · Cadence Mutation Winter dan peluang Glacial
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter mekanisme perolehan Mutation Winter yang sebelumnya belum ditetapkan. Keputusan ini tidak menetapkan ulang roster cuaca Winter, bobot cuaca, durasi episode, atau Mutation Value.
- Konteks: Pemilik mengonfirmasi bahwa Mutation Snow, Rosy, Chill, Icicle, dan Glacial mengikuti pola perolehan seperti Mutation cuaca musim lain, yaitu roll berulang setiap tick selama cuaca sumber aktif. Glacial ditetapkan sebagai Mutation langka dengan peluang lebih rendah.
- Keputusan:
  - Snow dari Snowfall menggunakan **Continuous Roll setiap tick** untuk setiap buah eligible.
  - Rosy dari Alpenglow menggunakan **Continuous Roll setiap tick** untuk setiap buah eligible.
  - Chill dari Frost menggunakan **Continuous Roll setiap tick** untuk setiap buah eligible.
  - Icicle dari Freezing Rain menggunakan **Continuous Roll setiap tick** untuk setiap buah eligible.
  - Glacial dari Blizzard menggunakan **Continuous Roll setiap tick** untuk setiap buah eligible, dengan peluang baseline **0,1% per buah per tick**.
  - Glacial adalah Mutation langka yang berdiri sendiri; D-114 tidak menetapkannya sebagai evolusi Icicle atau Mutation lain.
  - Peluang baseline Snow, Rosy, Chill, dan Icicle selain catatan asumsi di bawah tetap BELUM DIPUTUSKAN.
  - **ASUMSI yang belum disetujui:** peluang Chill 1%/tick berasal dari usulan awal dan belum dikonfirmasi sebagai angka final.
  - Mutation Value, rarity tier formal, visual identity terperinci, efek gameplay, bobot cuaca, dan durasi episode Winter tetap BELUM DIPUTUSKAN.
- Dampak:
  - Continuous Roll Winter mengikuti fondasi evaluasi per buah eligible setiap tick; 1 tick = 30 detik.
  - Dengan asumsi roll independen dan buah belum memiliki Glacial, peluang kumulatif Glacial dalam 20 tick adalah sekitar **1,98%**. Angka kumulatif ini merupakan hasil matematika dari baseline 0,1%/tick, bukan peluang baru yang berdiri sendiri.
  - D-114 tidak mengubah aturan status Frozen, klasifikasi toleransi dingin, aturan Greenhouse, atau kebijakan bahwa tanaman tidak dapat mati akibat cuaca/status.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Peluang baseline Snow, Rosy, Chill, dan Icicle.
  - Mutation Value seluruh Mutation Winter.
  - Rarity tier formal, visual identity, dan efek gameplay masing-masing Mutation Winter.
  - Bobot pemilihan cuaca dan durasi episode Winter.


### D-115 · Peluang baseline dan rarity tier Mutation Winter
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter peluang baseline dan rarity tier Mutation Winter yang masih terbuka pada D-114. D-114 tetap berlaku untuk Continuous Roll, eligibilitas per buah per tick, dan Glacial sebagai Mutation mandiri.
- Konteks: Setelah cadence seluruh Mutation Winter ditetapkan melalui D-114, pemilik menyetujui peluang baseline dan rarity tier untuk membedakan tingkat kelangkaan Mutation dari Snow hingga Glacial.
- Keputusan:
  | Cuaca sumber | Mutation | Peluang baseline | Rarity tier |
  |---|---|---:|---|
  | Snowfall | Snow | **2,5%/tick** | Common |
  | Alpenglow | Rosy | **0,75%/tick** | Rare |
  | Frost | Chill | **1,0%/tick** | Uncommon |
  | Freezing Rain | Icicle | **0,5%/tick** | Epic |
  | Blizzard | Glacial | **0,1%/tick** | Legendary |
  - Seluruh peluang merupakan Continuous Roll per buah eligible pada setiap tick selama cuaca sumber aktif. Satu tick tetap 30 detik.
  - Angka Chill 1,0%/tick yang sebelumnya hanya ASUMSI pada D-114 kini disetujui sebagai peluang baseline final.
  - Rarity tier adalah klasifikasi kelangkaan Mutation; tier ini tidak mengubah peluang roll selain angka eksplisit pada tabel.
  - Glacial tetap Mutation mandiri, bukan evolusi Icicle atau Mutation lain, dan peluangnya tetap 0,1%/tick.
- Dampak:
  - D-115 melengkapi peluang baseline Snow, Rosy, Chill, Icicle, dan Glacial serta rarity tier formal kelimanya.
  - Dengan asumsi 20 roll independen pada buah yang belum memiliki Mutation terkait, peluang kumulatif ilustratif adalah: Snow **39,73%**, Rosy **13,99%**, Chill **18,21%**, Icicle **9,54%**, dan Glacial **1,98%**. Ini bukan aturan durasi cuaca atau target peluang kumulatif; 20 tick hanya contoh perbandingan.
  - D-115 tidak menetapkan Mutation Value, visual identity, efek gameplay, bobot pemilihan cuaca, durasi episode, maupun roster cuaca Winter.
  - D-115 tidak mengubah aturan Greenhouse, eligibilitas buah, aturan Frozen, atau kebijakan bahwa tanaman tidak dapat mati akibat cuaca/status.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Mutation Value Snow, Rosy, Chill, Icicle, dan Glacial.
  - Visual identity dan efek gameplay masing-masing Mutation.
  - Bobot pemilihan cuaca dan durasi episode Winter.
  - Rekonsiliasi roster cuaca Winter pada PRD dengan roster terbaru yang memuat Alpenglow.


### D-116 · Mutation Value Winter
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter ekonomi Mutation Winter yang masih terbuka pada D-114 dan D-115. D-101 tetap menjadi dasar model Mutation Value aditif dan rumus harga; D-114/D-115 tetap berlaku untuk sumber, Continuous Roll, peluang baseline, dan rarity tier.
- Konteks: Setelah peluang baseline dan rarity tier Winter ditetapkan, pemilik menyetujui nilai ekonomi kelima Mutation Winter agar selaras dengan skala nilai Mutation musim lain.
- Keputusan:
  | Mutation | Rarity tier | Peluang baseline | Mutation Value |
  |---|---|---:|---:|
  | Snow | Common | 2,5%/tick | **+1,5** |
  | Chill | Uncommon | 1,0%/tick | **+2,5** |
  | Rosy | Rare | 0,75%/tick | **+3,5** |
  | Icicle | Epic | 0,5%/tick | **+4,5** |
  | Glacial | Legendary | 0,1%/tick | **+6,0** |
  - Seluruh Mutation Value bersifat aditif dan dijumlahkan dengan Mutation lain yang dimiliki buah, sesuai D-101.
  - Peluang baseline dan rarity tier pada tabel merupakan referensi D-115; D-116 tidak mengubah parameter perolehan tersebut.
  - Glacial tetap Mutation mandiri, bukan evolusi Icicle atau Mutation lain.
- Dampak:
  - Harga jual buah tetap dihitung dengan rumus D-101: `Base Price × Variant Factor × Total Mutation Value`.
  - Jika satu buah memiliki kelima Mutation Winter sekaligus, total Mutation Value Winter adalah **+18,0** sebelum Variant Factor. Nilai ini merupakan hasil penjumlahan lima Mutation terpisah, bukan multiplier tambahan.
  - Akumulasi lintas musim tetap mengikuti aturan universal bahwa Mutation non-evolusi dapat tersimpan bersama; dampak total terhadap inflasi Life Coin perlu diaudit bersama seluruh roster Mutation dan durasi cuaca sebelum ekonomi jual dikunci.
  - D-116 hanya menetapkan Mutation Value Winter. Keputusan ini tidak mengubah peluang, sumber, cadence, rarity, visual identity, efek gameplay, eligibility, roster cuaca, bobot, atau durasi episode.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Visual identity dan efek gameplay masing-masing Mutation Winter.
  - Bobot pemilihan cuaca dan durasi episode Winter.
  - Rekonsiliasi roster cuaca Winter pada PRD dengan roster terbaru yang memuat Alpenglow.
  - Audit ekonomi gabungan Mutation lintas musim dan potensi inflasi Life Coin.


### D-117 · Bobot dan durasi episode cuaca Autumn
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter bobot pemilihan dan durasi episode Autumn yang masih terbuka pada D-112/D-113.
- Konteks: Setelah roster Autumn ditetapkan melalui D-112 dan peluang baseline/Mutation Value Autumn ditetapkan melalui D-113, pemilik menyetujui distribusi bobot serta durasi seragam untuk setiap episode cuaca Autumn.
- Keputusan:
  | Cuaca Autumn | Bobot | Persentase | Durasi episode |
  |---|---:|---:|---:|
  | Sunny | 30 | 30% | 10 menit |
  | Cloudy | 20 | 20% | 10 menit |
  | Windy | 15 | 15% | 10 menit |
  | Rainy | 15 | 15% | 10 menit |
  | Leaffall | 10 | 10% | 10 menit |
  | Golden Hour | 7 | 7% | 10 menit |
  | Rainbow | 3 | 3% | 10 menit |
  | **Total** | **100** | **100%** | — |
  - Dengan durasi tick 30 detik, setiap episode Autumn memiliki 20 tick.
  - Bobot lama D-054 tidak berlaku untuk roster Autumn yang direvisi melalui D-112; tabel di atas menggantikannya hanya untuk distribusi dan durasi Autumn.
  - D-117 tidak mengubah roster D-112, peluang baseline atau Mutation Value D-113, maupun eligibility universal D-084 dan keputusan terkait.
  - D-117 hanya menetapkan parameter Autumn. Keputusan ini **tidak** menetapkan algoritme scheduler global, penerapan bobot pada setiap pemilihan episode, aturan cuaca sama berturut-turut, cuaca awal, aturan event, atau transisi musim/Soft Transition. Aturan Spring dalam D-048 tidak otomatis berlaku ke Autumn.
- Dampak:
  - Untuk buah eligible yang berada dalam cuaca sumber selama 20 tick, peluang ilustratif setidaknya satu roll berhasil memakai rumus 1 - (1-p)^20: Wet 39,73%; Fall 9,54%; Shiny 18,21%; Prismatic 4,88%. Flooded 39,73% hanya berlaku dalam ilustrasi dengan Wet sudah dimiliki sebelum semua evaluasi dan buah tetap eligible.
  - Peluang kumulatif tersebut mengasumsikan satu episode penuh dan bukan peluang universal per buah atau peluang cuaca terpilih. Bobot cuaca mengatur komposisi episode; roll Mutation berlangsung per buah eligible tiap tick ketika cuaca sumber aktif.
  - Parameter rarity, efek gameplay, visual identity, dan eligibility Shiny/Prismatic dilengkapi melalui D-118.
  - Tidak ada spec yang dinaikkan menjadi READY dan tidak ada perubahan scope Vertical Slice.
- Hal yang belum diputuskan:
  - Algoritme scheduler global, aturan no-repeat, cuaca awal, event, serta transisi musim/Soft Transition untuk Autumn.
  - Dampak ekonomi gabungan akumulasi Mutation lintas musim dan potensi inflasi Life Coin.


### D-118 · Rarity, visual identity, efek, dan eligibility Mutation Autumn
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Parameter rarity, efek gameplay, visual identity, dan eligibility Fall, Shiny, serta Prismatic yang masih terbuka setelah D-112, D-113, dan D-117.
- Konteks: Setelah sumber, peluang baseline, Mutation Value, bobot, dan durasi episode Autumn ditetapkan, pemilik menyetujui identitas serta aturan penerimaan tiga Mutation khusus Autumn.
- Keputusan:
  | Mutation | Rarity tier | Peluang baseline | Mutation Value | Efek gameplay | Identitas visual |
  |---|---|---:|---:|---|---|
  | Fall | **Epic** | 0,5%/tick | +3,5 | Tidak ada | Detail daun musim gugur berwarna tembaga dan amber pada buah |
  | Shiny | **Uncommon** | 1,0%/tick | +4,0 | Tidak ada | Kilau keemasan hangat pada permukaan buah |
  | Prismatic | **Legendary** | 0,25%/tick | +6,0 | Tidak ada | Spektrum warna bergerak pada buah; harus berbeda secara visual dari Variant Rainbow |
  - Rarity tier merupakan klasifikasi kelangkaan/prestise Mutation. Rarity tidak mengubah peluang roll, Mutation Value, atau rumus harga jual.
  - Ketiga Mutation tidak memberikan modifier gameplay, pertumbuhan, produksi, ukuran, atau atribut tanaman/buah lainnya. Dampak ekonomi hanya melalui Mutation Value dan rumus harga jual yang sudah berlaku pada D-101.
  - Fall, Shiny, dan Prismatic mengikuti eligibility universal D-084 tanpa syarat khusus berdasarkan jenis tanaman, ukuran buah, atau Mutation lain yang sudah dimiliki.
  - Buah eligible mengikuti periode roll alami D-084: mulai saat instance buah spawn dan berhenti ketika dipanen atau dihapus. Plot kosong tetap tidak melakukan catch-up roll.
  - Greenhouse tetap kebal terhadap Mutation yang bersumber dari cuaca. Aturan umum batas 15 Mutation unik per buah, larangan duplikasi, dan pemisahan Mutation/Variant tetap berlaku.
  - Prismatic tetap merupakan Mutation, bukan Variant Rainbow, dan tidak menggunakan Variant Factor Rainbow.
  - D-118 melengkapi D-112/D-113/D-117 tanpa mengubah roster, peluang baseline, Mutation Value, bobot cuaca, atau durasi episode Autumn.
- Dampak:
  - Ketiga Mutation memberikan tujuan koleksi dan diferensiasi visual tanpa menambah kompleksitas modifier gameplay.
  - Tidak ada source atau sink Life Coin baru. Nilai jual tetap mengikuti Mutation Value aditif D-101; audit dampak ekonomi gabungan Mutation lintas musim tetap diperlukan.
  - Visual Prismatic harus menghindari penggunaan identitas/penyajian yang membuatnya disalahartikan sebagai Variant Rainbow.
  - Tidak ada perubahan scope Vertical Slice dan tidak ada spec yang dinaikkan menjadi READY.
- Hal yang belum diputuskan:
  - Algoritme scheduler global untuk Autumn, termasuk penerapan bobot pada pemilihan episode, pengulangan cuaca berturut-turut, cuaca awal, event, dan transisi musim/Soft Transition.


### D-119 · Weighted Random scheduler cuaca Autumn
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Algoritme pemilihan episode Autumn dan aturan pengulangan cuaca yang belum ditetapkan pada D-117. D-117 tetap berlaku untuk roster, bobot, persentase, dan durasi episode.
- Konteks: Pemilik menyetujui metode Weighted Random independen pada setiap pemilihan episode Autumn, tanpa larangan cuaca yang sama muncul berturut-turut.
- Keputusan:
  - Setiap kali episode cuaca Autumn yang sedang berjalan selesai, scheduler melakukan satu pemilihan baru menggunakan Weighted Random berdasarkan bobot D-117.
  - Pemilihan setiap episode bersifat independen. Hasil pemilihan episode sebelumnya tidak mengubah bobot atau peluang pada pemilihan berikutnya.
  - Implementasi konseptual: ambil satu bilangan bulat acak seragam dari 1 sampai 100, lalu petakan rentang berikut:
    | Rentang hasil | Cuaca | Peluang |
    |---|---|---:|
    | 1–30 | Sunny | 30% |
    | 31–50 | Cloudy | 20% |
    | 51–65 | Windy | 15% |
    | 66–80 | Rainy | 15% |
    | 81–90 | Leaffall | 10% |
    | 91–97 | Golden Hour | 7% |
    | 98–100 | Rainbow | 3% |
  - Tidak ada filter atau reroll berdasarkan cuaca yang baru saja selesai. Karena itu, cuaca yang sama **boleh muncul pada dua episode atau lebih secara berturut-turut**.
  - Durasi setiap episode tetap 10 menit atau 20 tick sesuai D-117. Pemilihan baru dilakukan setelah episode aktif selesai; pemilihan tidak mengubah durasi episode.
  - Cuaca tetap shared untuk seluruh plot dalam satu server, mengikuti fondasi Shared Weather yang sudah berlaku.
  - D-119 hanya menetapkan scheduler untuk roster Autumn. Keputusan ini tidak otomatis mengubah scheduler Spring, Summer, Winter, atau menetapkan algoritme global lintas musim.
- Dampak:
  - Bobot D-117 menjadi peluang langsung pada setiap pemilihan episode Autumn, bukan target urutan atau kuota yang harus dipenuhi dalam rentang waktu tertentu.
  - Dalam jumlah episode yang panjang, frekuensi aktual dapat berbeda dari persentase bobot karena hasil acak; tidak ada jaminan setiap cuaca muncul dalam sejumlah episode tertentu.
  - Pengulangan cuaca yang sama tidak memerlukan pengecualian, kompensasi peluang, atau pemilihan ulang.
  - D-119 tidak menetapkan cuaca pertama saat Autumn dimulai, aturan event, atau transisi musim/Soft Transition.
  - Tidak ada perubahan pada peluang Mutation, Mutation Value, ekonomi, scope Vertical Slice, atau status spec. FEAT-001 dan FEAT-002 tetap DRAFT; tidak ada spec READY.
- Hal yang belum diputuskan:
  - Apakah event cuaca khusus akan ditambahkan ke Autumn; belum ada event khusus yang ditetapkan.
  - Bagaimana pemilihan cuaca pada batas transisi musim/Soft Transition.
  - Apakah scheduler musim lain akan menggunakan algoritme yang sama; D-119 hanya berlaku untuk Autumn.


### D-120 · Cuaca awal Autumn adalah Sunny
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Cuaca awal Autumn yang belum ditetapkan pada D-119. Seluruh bobot, peluang, dan durasi episode D-117 serta scheduler episode berikutnya D-119 tetap berlaku.
- Konteks: Autumn membutuhkan kondisi cuaca awal yang deterministik agar awal musim memiliki keadaan yang konsisten pada seluruh server.
- Keputusan:
  - Saat kalender memasuki musim Autumn, cuaca aktif pertama ditetapkan sebagai **Sunny**.
  - Episode Sunny pertama berlangsung selama **10 menit atau 20 tick**, sama seperti durasi episode Autumn lainnya pada D-117.
  - Setelah episode Sunny pertama selesai, scheduler memilih cuaca berikutnya menggunakan Weighted Random independen sesuai D-119.
  - Pemilihan episode setelah Sunny pertama tetap menggunakan rentang 1–100 D-119 tanpa filter atau reroll; Sunny dapat terpilih kembali, termasuk muncul berturut-turut.
  - D-120 hanya menetapkan cuaca pembuka Autumn. Keputusan ini tidak menetapkan event khusus, perilaku scheduler pada transisi Autumn ke Winter/Soft Transition, atau algoritme scheduler musim lain.
- Dampak:
  - Semua server memulai Autumn dengan kondisi cuaca yang sama, yaitu Sunny, selama satu episode penuh.
  - Setelah episode pembuka, variasi cuaca mengikuti distribusi bobot D-117 melalui scheduler D-119.
  - Tidak ada perubahan peluang Mutation, Mutation Value, ekonomi, scope Vertical Slice, atau status spec. FEAT-001 dan FEAT-002 tetap DRAFT; tidak ada spec READY.
- Hal yang belum diputuskan:
  - Apakah Autumn memiliki event cuaca khusus.
  - Bagaimana pemilihan cuaca pada transisi musim/Soft Transition, termasuk akhir Autumn menuju Winter.
  - Apakah scheduler musim lain menggunakan algoritme yang sama.


### D-121 · Tidak ada event cuaca khusus Autumn pada First Release
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Memperbarui: Pertanyaan terbuka pada D-119 dan D-120 mengenai kemungkinan event cuaca khusus Autumn.
- Konteks: Pemilik menyetujui agar identitas cuaca Autumn pada First Release tetap berfokus pada roster reguler dan aktivitas khas musim, tanpa menambah event cuaca khusus.
- Keputusan:
  - Autumn **tidak memiliki event cuaca khusus** di luar tujuh cuaca reguler pada First Release.
  - Roster cuaca Autumn tetap mengikuti D-112 dan parameter bobot/durasi D-117: Sunny, Cloudy, Windy, Rainy, Leaffall, Golden Hour, dan Rainbow.
  - Scheduler serta cuaca pembuka Autumn tetap mengikuti D-119 dan D-120.
  - Leaffall dan sistem Leaf Accumulation tetap dipertahankan sebagai bagian identitas gameplay Autumn; keputusan ini tidak menghapus aktivitas tersebut atau efek reguler cuaca Leaffall.
  - D-121 hanya menetapkan ketiadaan event cuaca khusus Autumn pada First Release. Keputusan ini tidak mengubah roster, bobot, durasi, peluang Mutation, Mutation Value, scheduler, cuaca pembuka, maupun aturan Soft Transition.
- Dampak:
  - Identitas Autumn tetap dibentuk oleh tujuh cuaca reguler, Leaf Accumulation, serta Mutation Fall, Shiny, dan Prismatic.
  - Tidak ada rantai event, event cuaca tambahan, atau pemicu event khusus Autumn yang perlu ditambahkan ke scope First Release.
  - Scope dan kompleksitas cuaca Autumn tetap lebih sederhana tanpa mengurangi aktivitas khas Leaffall.
  - Tidak ada sumber atau sink Life Coin baru, perubahan ekonomi, atau perubahan scope Vertical Slice.
  - FEAT-001 dan FEAT-002 tetap DRAFT; tidak ada spec yang dinaikkan menjadi READY.
- Hal yang belum diputuskan:
  - Pemilihan cuaca pada transisi musim/Soft Transition.
  - Apakah scheduler musim lain menggunakan algoritme yang sama dengan Autumn.


### D-122 · Rarity, visual identity, dan efek gameplay Mutation Wet
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Audit Mutation Spring dimulai dari Wet. Sumber, peluang baseline, Mutation Value, dan aturan universal Wet telah tercatat pada D-086, D-094, D-101, serta D-084. Identitas visual, rarity, dan efek gameplay perlu dipastikan agar data Mutation lengkap.
- Keputusan:
  - Rarity Mutation **Wet** adalah **Common**.
  - Wet **tidak memiliki efek gameplay**. Wet tidak mengubah pertumbuhan, produksi buah, ukuran buah, WaterLevel, atau atribut gameplay tanaman/buah lainnya.
  - Visual identity Wet adalah **droplets**: tetesan air bening berukuran kecil yang menempel pada permukaan buah.
  - Tetesan air bersifat **statis**. Tidak ada animasi gerakan/mengalir, animasi tambahan, atau partikel yang terus-menerus dipancarkan.
  - Pantulan cahaya lembut pada tetesan boleh digunakan sebagai bagian tampilan statis untuk memberi kesan segar; tidak boleh berubah menjadi aura atau efek gameplay.
  - Keputusan ini tidak mengubah sumber Wet (D-086), peluang baseline 2,5% per buah per tick (D-094), Mutation Value +1,5 (D-101), eligibility universal (D-084), maupun evolusi Wet → Flooded (D-088/D-090).
- Dampak:
  - GDD dan Mutation Database mencatat Wet sebagai Common, tanpa efek gameplay, dengan droplets statis tanpa animasi.
  - PRD Spring tetap DRAFT; keputusan ini tidak menaikkan status PRD atau spec fitur menjadi READY.
  - Tidak ada perubahan pada peluang, ekonomi, sumber Mutation, atau aturan evolusi.
- Hal yang belum diputuskan:
  - Detail teknis implementasi visual seperti ukuran/penempatan droplet per model buah dan kebutuhan optimasi aset; ditentukan saat art/technical implementation tanpa mengubah identitas visual yang disetujui.


### D-123 · Rarity, visual identity, dan efek gameplay Mutation Flooded
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Audit identitas Mutation Spring dilanjutkan dari Wet ke Flooded. Pemilik menyetujui arah visual Water Coating yang menutupi seluruh permukaan buah.
- Keputusan:
  - Rarity Mutation **Flooded** adalah **Uncommon**.
  - Flooded **tidak memiliki efek gameplay**. Flooded tidak mengubah pertumbuhan, produksi buah, ukuran buah, WaterLevel, atau atribut gameplay tanaman/buah lainnya.
  - Visual identity Flooded adalah **Water Coating**: lapisan air bening/transparan yang menutupi **seluruh permukaan buah**.
  - Lapisan harus tetap transparan sehingga warna dan tekstur asli buah terlihat jelas.
  - Lapisan memiliki pantulan/cahaya basah yang lebih kuat daripada droplets Mutation Wet, tetapi tidak boleh membuat buah terlihat berlendir, busuk, atau berubah material menjadi gel.
  - Visual bersifat **statis**. Tidak ada gerakan mengalir, tetesan jatuh, ripple, animasi, atau partikel tambahan.
  - Keputusan ini tidak mengubah sumber Flooded yang aktif, peluang baseline, eligibility, aturan evolusi Wet → Flooded, atau Mutation Value +2,5. Parameter tersebut tetap mengikuti D-084, D-087, D-088, D-094, dan D-101.
- Dampak:
  - GDD dan Mutation Database mencatat Flooded sebagai Uncommon, tanpa efek gameplay, dengan lapisan air transparan statis pada seluruh permukaan buah.
  - PRD Spring tetap DRAFT; keputusan ini tidak menaikkan status PRD atau spec fitur menjadi READY.
  - Tidak ada perubahan pada peluang, ekonomi, sumber Mutation, atau aturan evolusi.
- Hal yang belum diputuskan:
  - Detail teknis implementasi material, intensitas refleksi, dan optimasi visual per model buah; ditentukan saat art/technical implementation tanpa mengubah identitas visual yang disetujui.

### D-124 · Rarity, visual identity, dan efek gameplay Mutation Hazy
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Audit identitas Mutation Spring dilanjutkan ke Hazy. Sumber, peluang baseline, Mutation Value, dan evolusi Hazy → Foggy telah tercatat pada D-092, D-094, D-101, dan D-102. Rarity, detail visual, efek gameplay, serta animasi Hazy perlu dipastikan.
- Keputusan:
  - Rarity Mutation **Hazy** adalah **Uncommon**.
  - Hazy **tidak memiliki efek gameplay**. Hazy tidak mengubah pertumbuhan, produksi buah, ukuran buah, WaterLevel, atau atribut gameplay tanaman/buah lainnya.
  - Visual identity Hazy adalah **Thin Mist**: kabut putih tipis transparan yang menyelimuti buah.
  - Bentuk, warna, dan tekstur asli buah harus tetap terlihat jelas melalui kabut.
  - Intensitas visual Hazy lebih ringan daripada Foggy. Hazy tidak menggunakan lapisan air atau droplets seperti Wet/Flooded.
  - Visual bersifat **statis**. Tidak ada animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan.
  - Keputusan ini tidak mengubah sumber Hazy (Misty), peluang baseline 3,0% per buah per tick, eligibility universal, evolusi Hazy → Foggy dengan peluang baseline 1,0% per buah per tick, atau Mutation Value +2,5. Parameter tersebut tetap mengikuti D-084, D-092, D-094, dan D-101/D-102.
- Dampak:
  - GDD, PRD Spring, dan Mutation Database mencatat Hazy sebagai Uncommon, tanpa efek gameplay, dengan Thin Mist statis tanpa animasi.
  - PRD Spring tetap DRAFT; keputusan ini tidak menaikkan status PRD atau spec fitur menjadi READY.
  - Tidak ada perubahan pada peluang, ekonomi, sumber Mutation, eligibility, atau aturan evolusi.
- Hal yang belum diputuskan:
  - Detail teknis implementasi seperti material kabut, transparansi, intensitas visual per model buah, dan optimasi aset; ditentukan saat art/technical implementation tanpa mengubah identitas visual yang disetujui.


### D-125 · Rarity, visual identity, dan efek gameplay Mutation Foggy
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Audit identitas Mutation Spring dilanjutkan ke Foggy sebagai evolusi Hazy. Sumber, peluang evolusi, dan Mutation Value Foggy telah tercatat pada D-091, D-094, dan D-102. Rarity, detail visual, efek gameplay, serta animasi Foggy perlu dipastikan.
- Keputusan:
  - Rarity Mutation **Foggy** adalah **Rare**.
  - Foggy **tidak memiliki efek gameplay**. Foggy tidak mengubah pertumbuhan, produksi buah, ukuran buah, WaterLevel, atau atribut gameplay tanaman/buah lainnya.
  - Visual identity Foggy adalah **Dense Mist**: kabut putih/abu-abu tebal yang menyelimuti seluruh buah.
  - Siluet atau bentuk dasar buah harus tetap dapat dikenali, tetapi warna dan tekstur aslinya tampak samar/teredam oleh kepadatan kabut.
  - Dense Mist harus tampak jauh lebih pekat daripada Thin Mist milik Hazy.
  - Foggy tidak menggunakan lapisan air, droplets, atau pantulan basah seperti Wet/Flooded.
  - Visual bersifat **statis**. Tidak ada animasi gerakan kabut, partikel, efek berkedip, atau gerakan tambahan.
  - Keputusan ini tidak mengubah sumber Foggy (evolusi Hazy selama Misty), peluang evolusi 1,0% per buah per tick, aturan penggantian Hazy oleh Foggy, eligibility universal, atau Mutation Value +3,5. Parameter tersebut tetap mengikuti D-084, D-091, D-094, dan D-102.
- Dampak:
  - GDD, PRD Spring, dan Mutation Database mencatat Foggy sebagai Rare, tanpa efek gameplay, dengan Dense Mist statis tanpa animasi.
  - PRD Spring tetap DRAFT; keputusan ini tidak menaikkan status PRD atau spec fitur menjadi READY.
  - Tidak ada perubahan pada peluang, ekonomi, sumber Mutation, eligibility, atau aturan evolusi.
- Hal yang belum diputuskan:
  - Detail teknis implementasi material kabut, tingkat transparansi, intensitas visual per model buah, dan optimasi aset; ditentukan saat art/technical implementation tanpa mengubah identitas visual yang disetujui.

### D-126 · Rarity, visual identity, dan efek gameplay Mutation Shocked
- Tanggal: 2026-12-08
- Diputuskan oleh: Pemilik proyek
- Status: Disetujui
- Konteks: Audit identitas Mutation Spring dilanjutkan ke Shocked. Sumber Shocked berasal dari sambaran petir Thunderstorm dan identitas konseptualnya sebagai dampak listrik langsung telah dicatat pada D-093. Rarity, efek gameplay, bentuk visual, dan animasi perlu dipastikan.
- Keputusan:
  - Rarity Mutation **Shocked** adalah **Epic**.
  - Shocked **tidak memiliki efek gameplay**. Shocked tidak mengubah pertumbuhan, produksi buah, ukuran buah, WaterLevel, atau atribut gameplay tanaman/buah lainnya.
  - Visual identity Shocked adalah **Yellow Electric Arcs**: beberapa garis kilatan listrik kecil bercabang berwarna kuning yang menempel pada permukaan buah.
  - Kilatan listrik menggunakan warna kuning terang; bagian pusat kilatan boleh mendekati putih untuk memberi kontras, selama identitas utamanya tetap kuning.
  - Garis kilatan dibuat kecil dan tersebar pada permukaan buah, bukan satu bentuk petir besar yang menutupi buah. Bentuk dasar buah harus tetap mudah dikenali.
  - Visual bersifat **statis**. Tidak ada animasi gerakan, kedipan, partikel, atau efek listrik tambahan.
  - Keputusan ini tidak mengubah sumber Shocked dari sambaran Thunderstorm, pemberian Shocked 100% pada buah di tanaman yang terkena sambaran, eligibility universal, atau Mutation Value +4,0. Parameter tersebut tetap mengikuti D-084, D-093, D-094, dan D-101.
  - Keputusan ini tidak merekonsiliasi atau mengubah aturan evolusi Shocked → Charged. Aturan dan konflik interpretasi yang sudah tercatat pada D-094 serta catatan draft PRD/Mutation Database tetap terbuka untuk audit terpisah.
- Dampak:
  - GDD, PRD Spring, dan Mutation Database mencatat Shocked sebagai Epic, tanpa efek gameplay, dengan beberapa garis kilatan listrik kecil bercabang berwarna kuning yang statis.
  - PRD Spring dan Mutation Database tetap DRAFT; keputusan ini tidak menaikkan status PRD atau spec fitur menjadi READY.
  - Tidak ada perubahan pada peluang, ekonomi, sumber Mutation, eligibility, atau aturan evolusi.
- Hal yang belum diputuskan:
  - Detail teknis implementasi seperti material/ketebalan garis kilat, penempatan per model buah, intensitas warna, dan optimasi aset; ditentukan saat art/technical implementation tanpa mengubah identitas visual yang disetujui.
  - Rekonsiliasi aturan evaluasi Charged dari Shocked tetap memerlukan keputusan terpisah.
