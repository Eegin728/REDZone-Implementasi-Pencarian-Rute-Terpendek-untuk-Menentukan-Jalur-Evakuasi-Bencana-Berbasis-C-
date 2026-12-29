# REDZone - Implementasi Pencarian Rute Terpendek Untuk Menentukan Jalur Evakuasi Bencana Berbasis C++

**[REDZone]** Adalah Sistem Pendukung Keputusan Berbasis C++ Menggunakan Algoritma A*. Yang dirancang untuk membantu [masyarakat / tim penyelamat / relawan / pemerintah daerah] dalam menentukan [prioritas evakuasi / rute teraman / lokasi evakuasi terbaik] secara cepat dan terukur saat terjadi bencana [jenis bencana, mis. gunung meletus]

---

## Fitur Utama

* **Analisis & Rekomendasi Prioritas:** Membantu mencari titik kumpul (titik acuan) pada kelurahan untuk mencari rute teraman ke titik evakuasi berdasarkan [tingkat risiko, jarak, dan akses jalan].
* **Pemetaan & Visualisai :** Menapilkan titik acuan pada tiap kelurahan yang terdaftar menuju titik evakuasi.
* **Metode Perhitungan:** Menggunakan metode [Algoritma A*] dalam mencari rute yang objektif.
* **Antarmuka:** Untuk antarmuka untuk sekarang masih menggunakan terminal CLI (belum diintegrasikan dengan gui).

 ---

 ## Teknologi Yang Digunakan

 * **Bahasa Pemograman:** Menggunakan Bahasa C++

---

## Prasyarat & Instalasi

Pastikan Perangkat sudah terpasang compiler bahasa pemograman c++ yaitu g++

 ** Clone repository & Install: **
   ```bash
   git clone https://github.com/Eegin728/REDZone - Implementasi Pencarian Rute Terpendek Untuk Menentukan Jalur Evakuasi Bencana Berbasis C++
   cd REDZone - Implementasi Pencarian Rute Terpendek Untuk Menentukan Jalur Evakuasi Bencana Berbasis C++
   g++ main.cpp evakuasi.cpp data.cpp -o main
   ./main
   ```
---

## Catatan

Sistem ini dibuat sebagai alat pendukung keputusan dan bukan pengganti instruksi resmi. Sistem ini dibuat untuk memenuhi tugas Project mata kuliah Pemograman Terstruktur (prokstur). Jika dalam pengembangan mungkin kami masih ada bug atau belum sempurna mungkin kami mohon maaf. 
