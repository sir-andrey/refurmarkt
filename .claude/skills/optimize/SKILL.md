---
name: optimize
description: Dipakai saat sesuatu di project ini sudah benar hasilnya tetapi lambat atau boros, dan ingin dibuat lebih cepat atau hemat tanpa mengubah hasilnya, misalnya "halaman order lemot", "query-nya kebanyakan", "ada N+1", "job ini makan memori", "API-nya 5 detik baru muncul". TIDAK dipakai kalau hasilnya salah atau error, termasuk timeout yang baru muncul karena kode rusak (fix-bug), kalau hasil, isi respons, atau alurnya ikut berubah (update-feature), atau sekadar merapikan kode. Optimize = hasil sama persis, biaya lebih kecil. Ciri khas - ukur sebelum dan sesudah dengan cara yang sama, perbaiki penyebab terbesar dulu, perubahan tanpa dampak terukur dibatalkan, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Target kosong atau terlalu luas ("optimize aplikasinya") → tanyakan bagian mana yang terasa lambat.
- Hasilnya salah, error, atau baru lambat karena ada yang rusak → `fix-bug`.
- Percepatannya mengubah hasil, misalnya jumlah data dikurangi, field dihapus, atau proses dijadikan antrean → `update-feature`.
- Hanya ingin kode lebih rapi tanpa keluhan performa → di luar skill ini. Katakan begitu, dan tanyakan apakah mau dikerjakan tanpa skill.

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill.

## 1. Klarifikasi

Tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Bagian mana yang lambat, dan dalam kondisi apa: data sebanyak apa, pengguna mana, jam berapa?
- Seberapa lambat sekarang, dan seberapa cepat yang dianggap cukup?
- Bolehkah data sedikit terlambat diperbarui? Ini menentukan apakah cache boleh dipakai.
- Adakah yang tidak boleh ditambah, misalnya index, dependensi, atau layanan baru?

Lewati yang sudah terjawab. Kalau semuanya sudah jelas, cukup satu konfirmasi: "Yang dipercepat ..., targetnya ..., hasilnya tetap sama. Benar?"

Jangan lanjut sebelum dijawab. Pengecualiannya bila pengguna sudah meminta langsung dikerjakan: tulis asumsimu, lalu lanjut dengan anggapan data harus selalu terbaru.

## 2. Rencana

Buat todo list dari langkah 3 sampai 6 dan update statusnya saat berjalan.

## 3. Baseline

- Baca hanya jalur kode yang terkait target.
- **Kunci hasilnya.** Pastikan ada test untuk hasil sekarang, termasuk urutan, data kosong, data ganda, dan data yang hilang, karena itu yang paling sering berubah saat query ditulis ulang. Kalau belum ada, tulis dulu dan pastikan lulus di kode lama.
- **Ukur biayanya** dengan data yang ukurannya realistis. Masalah seperti N+1 tidak terlihat dengan tiga baris data. Pilih ukuran yang sesuai keluhan: jumlah query, waktu, atau memori. Jumlah query lebih stabil daripada waktu. Kalau memakai waktu, ukur beberapa kali dan ambil mediannya.
- **Cari penyebab terbesar dari hasil ukur**, bukan dari dugaan. Tempat yang umum: query di dalam loop, kolom filter tanpa index, data diambil semua padahal dipakai sedikit, dan panggilan HTTP yang berurutan.

Catat cara mengukurnya supaya bisa diulang persis di langkah 5. Kalau tidak bisa diukur di sini, sebutkan alasannya dan data apa yang dibutuhkan, jangan mengklaim angka perkiraan sebagai hasil.

Kalau hasil ukurnya sudah memenuhi target, atau lambatnya berasal dari luar kode ini, laporkan dan berhenti.

## 4. Eksekusi

Perbaiki penyebab terbesar dulu, satu perubahan pada satu waktu, dan ukur setelah tiap perubahan. Berhenti begitu target tercapai, karena percepatan berikutnya hanya menambah kerumitan. Kalau pengguna tidak memberi target, berhenti saat biayanya tidak lagi tumbuh mengikuti jumlah data, atau saat penyebab terbesarnya sudah hilang.

Batas scope:

- Hasilnya harus identik: nilai, urutan, tipe, dan error-nya.
- Perubahan yang tidak memberi dampak terukur dibatalkan. Nilai dampaknya dari ukuran yang dipilih di baseline. Kalau ukuran lain tidak membaik atau memburuk, tetap laporkan angkanya.
- Mulai dari yang sederhana: kurangi kerja yang tidak perlu, baru pertimbangkan cache.
- Cache, index, dependensi, atau layanan baru perlu persetujuan bila belum disepakati. Untuk cache, sebutkan kapan datanya bisa basi dan bagaimana dibersihkan.
- Bug yang ditemukan tidak diperbaiki di sini. Pertahankan hasilnya, lalu catat untuk `fix-bug`, supaya perubahan hasil tidak tersembunyi di dalam optimasi.

## 5. Verifikasi

- Tambahkan test yang menjaga biayanya bila bisa dibuat stabil, misalnya jumlah query. Test ini harus gagal di kode lama.
- Ukur ulang dengan cara, data, dan mesin yang sama seperti baseline.
- Test yang mengunci hasil tetap lulus tanpa diubah.
- Seluruh test dijalankan. Kalau ada yang gagal, bandingkan dengan baseline.
- Coba dengan data lebih besar untuk memastikan biayanya tidak lagi tumbuh seperti sebelumnya.
- Formatter dijalankan pada file yang diubah.
- Baca ulang `git diff`: tidak ada kode pengukuran yang tertinggal.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Before/after**: tabel angka sebelum dan sesudah, dengan ukuran data dan cara mengukurnya.
- **Penyebab**: kenapa lambat, dengan `file:baris`.
- **Perubahan**: apa yang diubah, dan konsekuensinya bila ada, misalnya memori lebih besar.
- **Bukti hasil sama**: test yang dijalankan, serta apa yang belum bisa dijalankan atau diukur.
- **Asumsi**: keputusan yang kamu ambil sendiri, kalau klarifikasi dilewati.
- **Catatan**: bug atau peluang lain yang sengaja tidak dikerjakan.

Update dokumentasi yang terkait, termasuk catatan di `docs/`, kalau ada. Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
