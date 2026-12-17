---
name: update-feature
description: Dipakai saat fitur yang sudah ada di project ini ingin diubah perilakunya - menambah aturan, opsi, field, atau filter, mengganti batas, alur, atau isi respons, misalnya "ubah minimal belanja jadi 150rb", "tambahin filter status di list order", "sekarang harusnya admin juga bisa". TIDAK dipakai untuk fitur yang belum ada sama sekali (new-feature), perilaku yang menyimpang dari rancangan atau error (fix-bug), atau hanya ingin lebih cepat dengan hasil yang sama (optimize). Update = kodenya sudah bekerja sesuai rancangan, tetapi rancangannya yang ingin diganti. Ciri khas - sepakati perilaku lama dan baru di awal, cek semua yang terdampak, perilaku lain tetap terjaga, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Target kosong dan tidak terlihat dari percakapan → tanya dulu fitur mana dan perubahannya apa.
- Fiturnya tidak ditemukan di kode → `new-feature`.
- Kode menyimpang dari yang seharusnya sejak awal, atau muncul error → `fix-bug`.
- Hasilnya tetap sama dan hanya ingin lebih cepat → `optimize`.
- Hanya ingin menambah test untuk perilaku yang sudah ada → `write-tests`.

Cari dulu fiturnya di kode sebelum memutuskan, karena pengguna sering menyebut "ubah" untuk bug, atau "tambah" untuk fitur yang sebenarnya sudah ada. Pembedanya: kalau kode sudah melakukan persis yang dirancang, ini update. Nama method, komentar, test, dan dokumentasi menunjukkan rancangannya.

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill. Kalau satu permintaan berisi beberapa jenis tugas, pisahkan dan tanyakan mana yang dikerjakan dulu.

## 1. Klarifikasi

Baca kode fiturnya secukupnya supaya pertanyaannya konkret, lalu tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Perilaku sekarang seperti apa, dan mau diubah jadi apa? Sertakan kasus batasnya.
- Berlaku untuk siapa atau kondisi apa saja? Apa yang harus tetap sama?
- Data yang sudah ada ikut aturan baru atau tetap aturan lama?
- Adakah pemakai di luar repo ini, misalnya frontend atau mobile, yang bergantung pada perilaku atau respons lama?

Lewati yang sudah terjawab atau tidak relevan. Kalau semuanya sudah jelas, cukup satu konfirmasi: "Sekarang ..., nanti jadi ..., sisanya tetap. Benar?"

Jangan lanjut sebelum dijawab. Pengecualiannya bila pengguna sudah meminta langsung dikerjakan: tulis asumsimu, lalu lanjut. Kalau perilaku barunya masih bisa ditafsirkan lebih dari satu cara, tetap tanyakan.

## 2. Rencana

Buat todo list dari langkah 3 sampai 6 dan update statusnya saat berjalan.

## 3. Investigasi

- Baca hanya file yang terkait target.
- Telusuri semua yang bergantung pada perilaku lama: pemanggil, view, validasi, job, test, dan dokumentasi. Cari juga nilai atau teks yang ditulis ulang di tempat lain, karena angka batas sering muncul lagi di pesan untuk pengguna tanpa terhubung ke kodenya.
- Jalankan test yang terkait sebagai baseline. Kalau perilaku yang harus tetap sama belum punya test, tulis dulu test-nya dan pastikan lulus di kode lama.

Kalau dampaknya lebih luas dari yang dibicarakan di langkah 1, atau ternyata ini bug, berhenti dan sampaikan dulu sebelum mengubah kode.

## 4. Eksekusi

1. Tulis atau sesuaikan test untuk perilaku baru, lalu pastikan gagal di kode lama.
2. Ubah kodenya, termasuk tempat terdampak yang ditemukan di langkah 3.

Batas scope:

- Kerjakan hanya yang disepakati di langkah 1. Refactor dan bug lain yang ditemukan cukup dicatat untuk ringkasan.
- Test lama hanya boleh diubah bila memang menguji perilaku yang sengaja diganti. Kalau test lain ikut gagal, perubahannya merusak sesuatu, jadi perbaiki kodenya, bukan test-nya.
- Kalau perlu mengubah skema, data yang sudah ada, atau kontrak API dan itu belum disepakati, tanyakan dulu.

## 5. Verifikasi

- Test perilaku baru lulus, termasuk kasus batasnya.
- Test perilaku yang harus tetap sama masih lulus tanpa diubah.
- Seluruh test dijalankan. Kalau ada yang gagal, bandingkan dengan baseline.
- Formatter dijalankan pada file yang diubah.
- Cari sekali lagi nilai atau nama lama untuk memastikan tidak ada yang tertinggal.
- Kalau project memakainya, jalankan juga analisis statis (PHPStan atau Larastan) pada file yang diubah. Migration baru dicek dulu dengan `php artisan migrate --pretend`.
- Kalau perubahan menyentuh login, izin akses, pembayaran, upload, atau data pribadi, baca ulang diff-nya dengan sudut pandang `security-audit`: siapa yang bisa memanggilnya, dan apa yang bisa ia dapat.
- Baca ulang `git diff`: setiap perubahan bisa dikaitkan dengan yang disepakati.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Before/after**: perilaku lama dan perilaku baru.
- **Perubahan**: file yang diubah dan alasannya, termasuk test lama yang disesuaikan.
- **Dampak**: yang perlu diketahui pemakai lain, misalnya perubahan respons API atau langkah deploy.
- **Asumsi**: keputusan yang kamu ambil sendiri, kalau klarifikasi dilewati.
- **Bukti**: test yang dijalankan dan hasilnya, serta apa yang belum bisa dijalankan.

Update dokumentasi yang menjelaskan fitur itu, termasuk catatan di `docs/`, kalau ada. Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
