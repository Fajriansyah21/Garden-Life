# Shared Weather & Status Specification (Garden Life)

> **Flooded Spring (D-128):** evolusi Wet → Flooded memiliki peluang 1,0% per buah per tick selama Rainy dan Thunderstorm. Drizzle tidak memenuhi intensitas hujan yang disyaratkan; Misty bukan cuaca hujan. Buah harus sudah memiliki Wet sebelum tick berjalan; Flooded menggantikan Wet saat evolusi berhasil. Jalur WaterLevel tinggi tetap tidak berlaku.

> **Catatan cakupan D-112/D-113/D-117:** dokumen ini mendefinisikan mekanik Shared Weather, bukan roster wajib atau scheduler global untuk setiap musim. Roster Autumn tidak mencakup Drizzle, Misty, atau Frost. Drizzle/Misty tetap definisi shared untuk musim lain. Peluang Autumn Rainy → Wet/Flooded adalah 2,5% per buah eligible per tick sesuai D-113. Bobot cuaca Autumn (30/20/15/15/10/7/3) dan durasi seragam 10 menit (20 tick) ditetapkan melalui D-117. Scheduler Autumn ditetapkan secara khusus melalui D-119: Weighted Random independen pada setiap episode dan cuaca yang sama boleh muncul berturut-turut. D-120 menetapkan Sunny sebagai cuaca pembuka Autumn selama satu episode 10 menit (20 tick); setelahnya scheduler kembali ke Weighted Random D-119. D-121 menetapkan bahwa Autumn tidak memiliki event cuaca khusus di luar roster reguler pada First Release. Aturan ini hanya berlaku untuk Autumn; tidak menetapkan scheduler global lintas musim atau perilaku transisi musim/Soft Transition. Jangan menerapkan aturan scheduler Spring ke Autumn tanpa keputusan.

## 1. Shared Weather Table
| Cuaca | Δ WaterLevel | Modifier Tumbuh | Mutation Main | Special Rules |
|---|---|---:|---|---|
| **Sunny** | 0,000 | 1,0× | — | Base weather |
| **Cloudy** | +0,250 (1×) | 1,0× (Sun-loving 0,85×) | — | Transisi |
| **Windy** | -0,005 (tiap 2t) | 1,5× | — | Angin sepoi |
| **Drizzle** | +0,050 / tick | 0,85× | Wet (2,5%) | Hujan ringan |
| **Rainy** | +0,075 / tick | 0,80× | Wet (2,5%), Flooded (1,0%) | Hujan deras; Flooded berevolusi dari Wet |
| **Thunderstorm** | +0,075 / tick | 0,80× | Wet (2,5%), Flooded (1,0%), Shocked/Charged | Hujan badai; Flooded berevolusi dari Wet; Shocked/Charged mengikuti D-127 |
| **Misty** | +0,250 (1×) | 0,85× | Misty (6,697%), Foggy (0,809%) | Foggy evolusi |

- 1 tick = 30 detik.
- Multiplier Wet global = 2,5%/tick.

## 2. Status Priority
- Urutan berikut dari D-061 bersifat historis dan **tidak dapat dipakai sebagai urutan aktif**: Dead dihapus sebagai kondisi akibat lingkungan (D-104/D-108), Frosted digabung ke Frozen (D-104), dan Overwatered berganti nama menjadi Overwater dengan efek/pemulihan D-107.
- Urutan prioritas lengkap antarstatus setelah perubahan tersebut belum ditemukan dalam keputusan yang dibaca. Jangan menyimpulkan urutan baru dari daftar lama; perlu keputusan atau spec status yang diselaraskan sebelum implementasi.

## 3. Rules Matrix
- **Rest:** WaterLevel freeze, kebal mutasi/cuaca, butuh Season Pill/Greenhouse/musim cocok.
- **Frozen:** Butuh Heater (salju hilang tidak menghapus Frozen).
- **Uprooted:** Menyimpan status sementara yang relevan (Blocked/Frozen/Windblown); prioritas/penanganan konflik antarstatus belum diperbarui di spec ini. Trowel tanam ulang.
- **Greenhouse:** Masih bisa mengalami Overwater. Kebal badai/mutasi/Rest.
- **Meltwater:** 1 Snow Block -> 5 min -> Meltwater Bottle (+1,000 WaterLevel). Dilarang saat Overwater.
