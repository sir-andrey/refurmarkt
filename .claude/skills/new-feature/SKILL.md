---
name: new-feature
description: Dipakai saat ingin membuat fitur yang belum ada di project ini - endpoint, halaman, modul, job, command, atau integrasi baru, misalnya "bikin fitur wishlist", "tambahin login pakai Google", "buatin API laporan penjualan", "kita butuh notifikasi email". TIDAK dipakai untuk mengubah atau menambah opsi pada fitur yang sudah ada (update-feature), perilaku yang salah atau error (fix-bug), atau menambah test untuk fitur yang sudah ada (write-tests). Baru = belum ada kode yang melayani kebutuhan itu, bukan sekadar belum punya opsi tertentu. Ciri khas - sepakati kebutuhan dan batas scope di awal, ikuti pola yang sudah ada, kerjakan per bagian yang bisa dites, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Target kosong dan tidak terlihat dari percakapan → tanya dulu fitur apa yang mau dibuat.
- Fiturnya sudah ada, dan permintaannya mengubah atau menambah sesuatu di situ → `update-feature`.
- Fiturnya sudah ada tetapi hasilnya salah atau error → `fix-bug`.
- Hanya butuh test untuk fitur yang sudah ada → `write-tests`.

Cari dulu di kode sebelum memutuskan: route, model, migration, service, dan paket yang terpasang. Coba juga nama lain, karena "wishlist" bisa saja sudah ada sebagai `favorites`. Membuat fitur yang sudah ada menghasilkan dua versi yang lama-lama berbeda perilaku.

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill. Kalau fiturnya baru ada sebagian, sebutkan bagian yang sudah ada dan tanyakan apakah mau dilanjutkan dari situ.

## 1. Klarifikasi

Tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Masalah apa yang diselesaikan, dan siapa yang memakainya? Siapa yang tidak boleh mengakses?
- Alur utamanya seperti apa: input, proses, dan hasilnya?
- Apa yang terjadi di kasus gagal dan kasus batas: data kosong, duplikat, atau tidak valid?
- Data apa yang disimpan, dan terhubung ke data mana?
- Apa yang **tidak** termasuk di versi pertama ini?

Pilih pertanyaan yang jawabannya mengubah hasil, dan sertakan usulan jawabanmu supaya mudah dipilih. Lewati yang sudah terjawab. Kalau semuanya sudah jelas, cukup satu konfirmasi berisi daftar yang akan dibuat dan yang tidak.

Jangan lanjut sebelum dijawab. Pengecualiannya bila pengguna sudah meminta langsung dikerjakan: tulis asumsimu, pilih versi terkecil yang memenuhi permintaan, lalu lanjut. Kalau alur utamanya masih bisa ditafsirkan lebih dari satu cara, tetap tanyakan.

## 2. Rencana

Buat todo list dan update statusnya saat berjalan. Pecah eksekusi menjadi bagian kecil yang masing-masing bisa dites, bukan satu langkah "buat fitur".

## 3. Investigasi

- Cari fitur yang paling mirip di project ini dan ikuti polanya: letak file, penamaan, validasi, otorisasi, dan bentuk respons. Kalau belum ada contohnya, pakai cara bawaan framework.
- Cari helper, service, atau paket yang sudah ada sebelum menulis yang baru.
- Tandai titik sambungnya: file lama mana yang perlu disentuh, dan sesedikit apa.
- Jalankan test yang ada sebagai baseline.

Kalau ternyata butuh tabel atau kolom baru, dependensi baru, layanan luar, atau kontrak API yang belum disepakati di langkah 1, sampaikan rancangannya dan tunggu persetujuan. Hal-hal itu mahal untuk diubah belakangan.

## 4. Eksekusi

Kerjakan per bagian dari todo. Untuk tiap bagian, tulis test untuk perilaku yang disepakati, lalu kodenya, sampai test itu lulus.

Batas scope:

- Buat hanya yang disepakati di langkah 1. Opsi tambahan, konfigurasi, atau lapisan abstraksi "untuk nanti" tidak ikut dibuat. Idenya cukup ditulis di ringkasan.
- Kode lama disentuh seperlunya untuk menyambungkan fitur. Perilaku fitur lain tidak boleh berubah.
- Kalau ada bagian yang belum selesai atau masih tiruan, sebutkan jelas. Jangan dibiarkan terlihat seperti sudah jadi.

## 5. Verifikasi

- Setiap poin yang disepakati di langkah 1 punya test atau bukti lain. Cocokkan satu per satu.
- Kasus gagal ikut dites: input tidak valid, data tidak ada, dan pengguna tanpa akses, sejauh relevan.
- Seluruh test dijalankan. Kalau ada yang gagal, bandingkan dengan baseline.
- Coba alur utamanya dari titik masuk yang dipakai pengguna (request, halaman, atau command), bukan hanya class-nya.
- Formatter dijalankan pada file yang dibuat dan diubah.
- Kalau project memakainya, jalankan juga analisis statis (PHPStan atau Larastan) pada file yang diubah. Migration baru dicek dulu dengan `php artisan migrate --pretend`.
- Kalau perubahan menyentuh login, izin akses, pembayaran, upload, atau data pribadi, baca ulang diff-nya dengan sudut pandang `security-audit`: siapa yang bisa memanggilnya, dan apa yang bisa ia dapat.
- Baca ulang `git diff` dan file baru: tidak ada kode debug, credential, atau bagian di luar scope.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Yang dibuat**: perilakunya, lalu file utamanya.
- **Cara memakai**: contoh request, halaman, atau command, serta langkah yang perlu dijalankan seperti migration atau isian `.env`.
- **Asumsi dan batasan**: keputusan yang kamu ambil sendiri, dan yang sengaja belum dibuat.
- **Bukti**: test yang dijalankan dan hasilnya, serta apa yang belum bisa dijalankan.

Update dokumentasi yang terkait, termasuk catatan di `docs/`, kalau ada. Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
