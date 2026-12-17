---
name: fix-bug
description: Dipakai saat ada perilaku yang salah di project ini, walaupun kata "bug" tidak disebut - error, exception, stack trace, tes gagal, "API balikin 500", "kok hasilnya salah", "tadi jalan sekarang nggak", termasuk yang hanya minta dicari penyebabnya. TIDAK dipakai untuk perilaku baru atau yang ingin diubah (update-feature), fitur yang belum ada (new-feature), hasil sudah benar tetapi lambat (optimize), atau mencari celah keamanan (security-audit). Bug = hasilnya menyimpang dari yang seharusnya, bukan permintaan perilaku baru. Ciri khas - klarifikasi sekali di awal, reproduksi dulu, tes regresi gagal sebelum perbaikan, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Target kosong dan tidak terlihat dari percakapan → tanya dulu bug mana yang dimaksud.
- Fiturnya belum ada → `new-feature`.
- Kode bekerja sesuai rancangan, tetapi pengguna ingin perilaku lain → `update-feature`.
- Hasilnya benar dan hanya ingin lebih cepat → `optimize`.
- Ingin mencari celah keamanan → `security-audit`. Memperbaiki celah yang sudah ditemukan tetap di sini.

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill.

Boleh membaca sekilas kode yang disebut untuk memutuskan gate ini. Kalau batasnya tetap kabur, jadikan pertanyaan di langkah 1.

## 1. Klarifikasi

Tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Apa yang terjadi, dan apa yang seharusnya terjadi?
- Bagaimana memunculkannya: langkah, input, atau log?
- Sejak kapan dan di lingkungan mana (lokal, staging, production)?
- Adakah yang tidak boleh disentuh?

Yang sudah terjawab di laporan tidak perlu ditanyakan ulang. Kalau semuanya sudah jelas, cukup satu konfirmasi: "Yang saya tangkap: ..., seharusnya .... Benar?"

Jangan lanjut sebelum dijawab, karena "seharusnya" yang salah tebak menghasilkan perbaikan yang salah. Dua pengecualian:

- Pengguna sudah meminta langsung dikerjakan. Tulis asumsimu, lalu lanjut. Kalau perilaku yang seharusnya masih ambigu, tetap tanyakan.
- Pengguna hanya minta penyebabnya dan laporannya jelas. Tidak ada yang akan diubah, jadi langsung lanjut.

## 2. Rencana

Buat todo list dari langkah 3 sampai 6 dan update statusnya saat berjalan.

Untuk diagnosis saja, isinya langkah 3 dan ringkasan penyebab. Langkah 4, 5, dan tawaran commit dilewati, dan tidak ada file repo yang dibuat atau diubah.

## 3. Investigasi

- Baca hanya file yang terkait target. Mulai dari log dan stack trace, dan pakai `git log -p -- <path>` bila "tadi masih jalan".
- Reproduksi bug dan catat hasilnya sebagai kondisi "before". Kalau tidak bisa, laporkan apa yang sudah dicoba dan data apa yang kurang, jangan menebak perbaikan.
- Telusuri mundur dari gejala, satu hipotesis pada satu waktu. Tempat error muncul belum tentu tempat error berasal: null di sebuah view bisa berasal dari query yang keliru, dan `?->` di view hanya menyembunyikannya.
- Akar masalah ketemu bila kalimat "Bug terjadi karena ___, sehingga ketika ___ hasilnya ___" menjelaskan semua gejala.
- Cari pola yang sama di tempat lain.

Kalau ternyata perilakunya memang sesuai rancangan, kembali ke gate.

## 4. Eksekusi

1. Tulis tes regresi, jalankan, dan pastikan gagal karena bug-nya, bukan karena salah setup. Kalau bug tidak bisa dites otomatis, tentukan cara verifikasi lain sebelum memperbaiki.
2. Perbaiki sesedikit mungkin di akar masalahnya.

Batas scope:

- Kerjakan hanya yang disepakati di langkah 1. Refactor, perapian, dan bug lain cukup dicatat untuk ringkasan. Penyebab yang persis sama di tempat lain boleh ikut diperbaiki.
- Jangan melemahkan assertion, melewati tes, atau menelan exception supaya hijau.
- Kalau tes lama mengharapkan perilaku yang salah, atau perbaikannya perlu mengubah data, skema, atau kontrak API, tanyakan dulu.
- Kalau environment yang rusak, laporkan. Jangan diperbaiki diam-diam.

## 5. Verifikasi

- Tes regresi yang tadi gagal sekarang lulus.
- Seluruh tes dijalankan. Kalau ada yang gagal, cek apakah sudah gagal sebelum perubahanmu.
- Formatter dijalankan pada file yang diubah.
- Kalau project memakainya, jalankan juga analisis statis (PHPStan atau Larastan) pada file yang diubah. Migration baru dicek dulu dengan `php artisan migrate --pretend`.
- Kalau perubahan menyentuh login, izin akses, pembayaran, upload, atau data pribadi, baca ulang diff-nya dengan sudut pandang `security-audit`: siapa yang bisa memanggilnya, dan apa yang bisa ia dapat.
- Baca ulang `git diff`: tidak ada kode debug sementara atau perubahan di luar scope.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Penyebab**: akar masalah, dengan `file:baris`.
- **Solusi**: apa yang diubah dan kenapa di situ.
- **Before/after**: hasil reproduksi dan tes sebelum dan sesudah, serta apa yang belum bisa dijalankan.
- **Asumsi**: keputusan yang kamu ambil sendiri, kalau klarifikasi dilewati.
- **Catatan**: hanya bila ada, misalnya pola serupa atau data lama yang telanjur salah.

Update dokumentasi yang menjelaskan perilaku itu, termasuk catatan di `docs/`, kalau ada. Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
