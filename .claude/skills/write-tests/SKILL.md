---
name: write-tests
description: Dipakai saat ingin menambah atau melengkapi test untuk perilaku yang sudah ada di project ini tanpa mengubah kode aplikasinya, misalnya "buatin test untuk checkout", "service ini belum ada test-nya", "naikin coverage modul order", "kunci dulu perilakunya sebelum direfactor". TIDAK dipakai untuk test yang gagal atau perilaku yang salah (fix-bug), mengubah perilaku (update-feature), atau fitur yang belum ada (new-feature), karena ketiganya sudah menulis test sendiri. Ciri khas - hanya file test yang berubah, perilaku yang ternyata salah dilaporkan dan tidak dikunci, setiap test dibuktikan bisa gagal, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil. Kalau foldernya tidak ada, lanjut saja tanpa membuatnya.

## 0. Gate

- Target kosong dan tidak terlihat dari percakapan → tanya dulu bagian mana yang mau dites.
- Kode yang mau dites belum ada → `new-feature`.
- Test yang ada gagal, atau perilakunya sudah diketahui salah → `fix-bug`.
- Perilakunya ingin diubah, atau kodenya harus diubah supaya bisa dites → `update-feature`.
- Yang diminta skenario uji manual untuk QA, bukan test di kode → `qa-test`.

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill. Kalau permintaannya campuran, misalnya "tulis test sekalian ubah batasnya", pisahkan dan tanyakan mana yang dikerjakan dulu.

## 1. Klarifikasi

Baca kode targetnya secukupnya, lalu tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Bagian mana yang dites, dan mana yang paling penting kalau sampai rusak?
- Tujuannya apa: menjaga sebelum refactor, melengkapi kasus yang kurang, atau lainnya?
- Perilaku yang tampak janggal atau ambigu di kode: memang disengaja?

Sertakan usulan daftar kasusnya supaya mudah disetujui. Lewati yang sudah terjawab. Kalau semuanya sudah jelas, cukup satu konfirmasi atas daftar kasus itu.

Jangan lanjut sebelum dijawab. Pengecualiannya bila pengguna sudah meminta langsung dikerjakan: tulis asumsimu, lalu lanjut.

## 2. Rencana

Buat todo list berisi kasus yang akan dites dan update statusnya saat berjalan. Urutkan dari yang paling merugikan kalau rusak.

## 3. Investigasi

- Baca hanya kode target, pemanggilnya, dan test yang sudah ada. Pakai gaya, factory, dan helper yang sama, dan jangan menulis ulang kasus yang sudah dites.
- Tentukan perilaku yang **seharusnya** dari nama, komentar, dokumentasi, dan pemakaiannya, bukan hanya dari hasil kode sekarang. Test yang sekadar menyalin hasil kode akan ikut mengunci bug-nya.
- Daftar kasusnya: alur normal, batas (tepat di batas, sedikit di bawah, sedikit di atas), input kosong atau tidak valid, dan akses yang ditolak, sejauh relevan.
- Jalankan test yang ada sebagai baseline.
- Untuk project Laravel, lihat `references/laravel-testing.md` di folder skill ini untuk pola factory, login, assert, dan fake.

## 4. Eksekusi

Tulis test per kasus, lalu jalankan. Satu test menjaga satu perilaku, dengan nama yang menjelaskan perilaku itu.

- Uji hasil yang terlihat dari luar, bukan cara kerjanya di dalam. Test yang terikat ke detail internal akan rusak saat refactor padahal perilakunya sama.
- Nilai yang diharapkan ditulis langsung, bukan dihitung ulang dengan rumus yang sama seperti kodenya.
- Mock hanya batas luar seperti HTTP, email, dan waktu. Semakin banyak bagian sendiri yang di-mock, semakin sedikit yang benar-benar diuji.
- Waktu, angka acak, dan urutan data dibuat tetap supaya hasilnya konsisten.

Batas scope: hanya file test dan pendukungnya, seperti factory, yang boleh berubah. Kode aplikasi tidak disentuh.

Kalau hasil kode berbeda dari yang seharusnya, jangan ubah kodenya, jangan sesuaikan test supaya hijau, dan jangan tinggalkan test yang gagal atau di-skip diam-diam. Keluarkan kasus itu, lanjutkan kasus lain, lalu laporkan sebagai temuan untuk `fix-bug`. Kasus di sekitarnya yang benar tetap dites, asalkan hasilnya sama sebelum dan sesudah bug diperbaiki.

## 5. Verifikasi

- Semua test baru lulus, juga saat dijalankan sendiri-sendiri.
- Buktikan test bisa gagal: rusak perilaku pentingnya satu per satu di salinan sementara di luar repo, misalnya `>=` menjadi `>`, dan pastikan ada test yang menangkapnya. Test yang tetap hijau saat kodenya rusak tidak menjaga apa pun.
- Kalau ada temuan bug, jalankan juga test baru di salinan sementara yang bug-nya sudah diperbaiki. Semuanya harus tetap lulus, supaya terbukti tidak ada yang mengunci bug itu.
- Seluruh test dijalankan. Kalau ada yang gagal, bandingkan dengan baseline.
- Formatter dijalankan pada file test.
- `git status` hanya menunjukkan file test dan pendukungnya.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Yang dijaga**: daftar perilaku yang sekarang punya test.
- **Temuan**: perilaku yang tampak salah, dengan `file:baris` dan contoh inputnya. Sebutkan bahwa perbaikannya lewat `fix-bug`.
- **Asumsi**: keputusan yang kamu ambil sendiri, kalau klarifikasi dilewati.
- **Belum dites**: kasus yang dilewati dan alasannya.
- **Bukti**: hasil test, perusakan yang berhasil ditangkap, serta apa yang belum bisa dijalankan.

Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
