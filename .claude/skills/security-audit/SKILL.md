---
name: security-audit
description: Dipakai saat ingin mencari celah keamanan di kode atau konfigurasi project ini dan mendapat laporan temuannya, misalnya "audit keamanan modul order", "endpoint ini aman nggak", "cek ada SQL injection atau nggak", "siapa saja yang bisa akses data ini", "cek sebelum rilis". Hanya membaca dan melapor. TIDAK dipakai untuk memperbaiki celah (fix-bug), menambah aturan akses baru (update-feature), membuat fitur keamanan baru seperti 2FA (new-feature), atau review kode umum. Audit = mencari dan membuktikan, bukan mengubah. Ciri khas - scope disepakati di awal, setiap temuan punya bukti dan skenario, rahasia tidak ditampilkan, dan tidak ada file yang diubah.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja, dan read-only: tidak ada file repo, data, atau konfigurasi yang diubah.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Celahnya sudah diketahui dan diminta diperbaiki → `fix-bug`.
- Ingin aturan akses yang berbeda dari rancangan sekarang → `update-feature`.
- Ingin membuat fitur keamanan yang belum ada → `new-feature`.
- Targetnya sistem milik orang lain atau di luar project ini → tolak. Skill ini hanya untuk kode di repo ini.

Kalau ditolak, sebutkan alasannya dan skill yang tepat bila ada, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill. Untuk permintaan "audit lalu perbaiki", kerjakan auditnya dulu. Perbaikannya dilanjutkan lewat `fix-bug` setelah pengguna memilih temuan mana yang dikerjakan.

## 1. Klarifikasi

Tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Bagian mana yang diaudit: satu modul, endpoint tertentu, perubahan terakhir, atau semuanya?
- Siapa saja pemakainya, dan siapa yang seharusnya boleh mengakses apa?
- Data apa yang paling sensitif di situ?
- Ada kekhawatiran atau kejadian tertentu yang memicu audit ini?

Lewati yang sudah terjawab. Kalau target dan aturan aksesnya sudah jelas, langsung lanjut, karena tidak ada yang akan diubah. Untuk target "semuanya", usulkan urutan mulai dari yang paling berisiko.

## 2. Rencana

Buat todo list per area yang diperiksa dan update statusnya saat berjalan.

## 3. Investigasi

Mulai dari titik masuk, lalu ikuti data yang bisa dikendalikan pengguna sampai ke tempat data itu dipakai. Cara ini menemukan lebih banyak daripada mencari fungsi berbahaya satu per satu.

| Area | Yang diperiksa |
|---|---|
| Akses | Endpoint tanpa login, data milik orang lain yang bisa dibuka dengan mengganti id, aksi admin tanpa cek peran |
| Input | Query mentah, perintah shell, path file, URL yang diambil server, unserialize |
| Output | Data yang ditampilkan tanpa escape, field sensitif di respons, detail error yang bocor |
| Data masuk massal | Field yang tidak boleh diisi pengguna, misalnya peran atau saldo |
| Sesi dan token | Masa berlaku, pencabutan, CSRF, batas percobaan login |
| File | Jenis dan ukuran upload, letak penyimpanan, akses publik |
| Rahasia dan konfigurasi | Credential di kode atau riwayat git, mode debug, CORS, port dan dashboard yang terbuka |
| Dependensi | Versi dengan celah yang sudah diketahui, dari alat audit bawaan package manager |

Periksa hanya area yang relevan dengan target, dan catat mana yang tidak diperiksa.

Untuk project Laravel, lengkapi tabel di atas dengan `references/laravel-checklist.md` di folder skill ini. Cek dulu versi Laravel-nya, karena sebagian saran hanya berlaku untuk versi tertentu.

Batasan saat memeriksa:

- Jangan mencoba celah ke staging, production, atau layanan luar. Pembuktian cukup dengan membaca alurnya atau reproduksi lokal dengan data buatan di luar repo.
- Rahasia yang ditemukan tidak ditampilkan. Sebutkan letak dan jenisnya saja, dan jangan mencoba memakainya.

## 4. Verifikasi temuan

Uji setiap dugaan sebelum masuk laporan, karena laporan yang penuh alarm palsu tidak akan dibaca:

- Apakah pengguna benar-benar bisa mengendalikan data itu sampai ke titik berbahayanya?
- Apakah sudah ada pelindung di tempat lain: middleware, policy, validasi, binding, atau escape bawaan framework?
- Bisakah skenarionya ditulis konkret: siapa, mengirim apa, mendapat apa?

Yang lolos menjadi **temuan**. Yang masuk akal tetapi belum bisa dipastikan ditulis terpisah sebagai **perlu dicek**, beserta cara memastikannya. Yang sudah terlindungi dibuang.

Tentukan tingkatnya dari dampak dan kemudahannya:

- **Kritis**: tanpa login atau dengan akun biasa bisa mengambil alih sistem atau data banyak orang.
- **Tinggi**: akun biasa bisa membaca atau mengubah data milik orang lain.
- **Sedang**: perlu syarat khusus, atau dampaknya terbatas.
- **Rendah**: memperkuat pertahanan, tidak bisa dimanfaatkan sendirian.

## 5. Penutup

Laporan dalam bahasa pengguna, di percakapan. Simpan ke file hanya bila diminta, dan ingatkan bahwa laporan celah yang belum diperbaiki tidak sebaiknya ikut di-commit.

Mulai dengan satu kalimat kesimpulan dan jumlah temuan per tingkat. Lalu, dari yang paling parah:

- **[Tingkat] Judul**, dengan `file:baris`
- **Skenario**: siapa melakukan apa, dan akibatnya.
- **Bukti**: potongan kode atau hasil reproduksi lokal.
- **Saran**: arah perbaikannya, tanpa menerapkannya.

Tutup dengan:

- **Perlu dicek**: dugaan yang belum pasti.
- **Cakupan**: apa yang diperiksa dan apa yang tidak. Kalau tidak ada temuan, katakan "tidak ditemukan di bagian yang diperiksa", bukan "aman".
- **Rahasia yang bocor**: kalau ada, sarankan menggantinya segera, karena menghapusnya dari kode tidak cukup bila sudah pernah di-commit.

Terakhir, tanyakan temuan mana yang mau diperbaiki lewat `fix-bug`. Pastikan juga `git status` sama seperti sebelum audit.
