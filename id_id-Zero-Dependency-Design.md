# ⚡ Desain Tanpa Dependensi

| Parameter | Rincian Teknis |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **Fabric API saat Runtime** | **Tidak Diperlukan** (Dihapus di v1.0.2) |
| **Ukuran File JAR** | Jejak minimal (~528 KB) |
| **Jumlah Mod Modpack** | Plug-and-play mandiri |

---

## 🎯 Filosofi Nol Ketergantungan Runtime

Banyak mod peningkatan kualitas hidup yang bergantung pada bundel pustaka runtime berat yang tidak perlu. Bed Chat Hider mencapai fungsionalitas penuh hanya menggunakan kelas GUI Minecraft vanilla dan titik masuk standar Fabric Loader:
1. **Nol Konflik Versi**: Tidak ada kerusakan yang disebabkan oleh ketidakcocokan versi sub-modul Fabric API.
2. **Pemuatan Instan**: Nol keterlambatan resolusi grafik ketergantungan selama inisialisasi klien.
3. **Kesesuaian Modpack Universal**: Dapat dimasukkan ke dalam instans klien mana pun terlepas dari versi kerangka kerja mod yang terpasang.

---

*Halaman Terkait*: [[Beranda|id_id-Home]] | [[Kompatibilitas Versi|id_id-Version-Compatibility]] | [[Pengaturan Pengembang & Kompilasi|id_id-Developer-Setup-and-Building]]
