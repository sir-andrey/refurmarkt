---
name: new-skill
description: Dipakai saat ingin membuat skill Claude baru untuk project ini, terutama dari catatan di folder docs, misalnya "bikin skill dari docs", "jadikan alur rilis di docs/release.md skill", "skill apa yang cocok buat project ini". Juga untuk menyesuaikan skill yang ada dengan isi docs. TIDAK dipakai untuk mengerjakan tugasnya langsung (pakai skill tugas itu), membuat fitur aplikasi (new-feature), atau mencatat aturan coding, yang tempatnya di CLAUDE.md. Ciri khas - docs dibaca dulu sebagai sumber utama, usulan skill disetujui sebelum ditulis, isinya merujuk ke docs dan bukan menyalinnya, dan commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

## 0. Gate

- Yang diminta sebenarnya mengerjakan tugasnya, bukan membuat skill → pakai skill untuk tugas itu.
- Isinya aturan yang selalu berlaku, seperti gaya kode atau format commit → usulkan masuk ke `CLAUDE.md`.
- Sudah ada skill yang mencakupnya → usulkan mengubah skill itu. Dua skill yang tumpang tindih membuat Claude salah pilih.
- Tugasnya hanya sekali → tidak perlu skill.

Kalau ditolak, sebutkan alasannya dan tempat yang tepat, lalu berhenti tanpa mengubah file.

## 1. Baca sumbernya

- Lihat daftar isi `docs/`, lalu baca yang terkait target. Kalau targetnya kosong, baca secukupnya untuk menemukan alur kerja yang berulang.
- Baca `CLAUDE.md` serta `name` dan `description` semua skill yang ada.
- Cocokkan isi docs dengan kode: perintah, path, dan nama yang disebut masih ada atau tidak. Skill dari catatan yang usang akan mengulang kesalahan yang sama setiap kali dipakai.

Kalau tidak ada `docs/`, katakan begitu dan pakai kode, `README`, serta jawaban pengguna sebagai sumbernya.

## 2. Klarifikasi

Ajukan usulan dalam satu kali tanya (`AskUserQuestion` bila tersedia). Untuk tiap skill, sebutkan nama, kapan dipakai, kapan tidak, dan file docs sumbernya. Tanyakan juga:

- Mana yang dibuat dulu? Sarankan satu, yaitu yang paling sering dikerjakan.
- Bagian docs yang usang atau bertentangan dengan kode: mana yang benar?
- Di langkah mana Claude harus berhenti dan meminta persetujuan?

Jangan menulis skill sebelum dijawab. Pengecualiannya bila pengguna sudah menyebut skill yang diinginkan dan meminta langsung dikerjakan.

## 3. Rencana

Buat todo list dan update statusnya saat berjalan.

## 4. Eksekusi

Tulis `.claude/skills/<nama>/SKILL.md` dengan bentuk yang sama seperti skill lain di folder itu: gate, klarifikasi, rencana, investigasi, eksekusi, verifikasi, dan penutup. Skill read-only tidak punya langkah eksekusi.

- `description` menyebut kapan dipakai, kapan tidak dan ke mana arahnya, serta contoh kalimat pengguna. Bagian ini yang dibaca Claude untuk memilih skill.
- Rujuk file docs-nya, misalnya "ikuti langkah di `docs/release.md`", jangan menyalin isinya. Dengan begitu cukup docs yang diperbarui saat alurnya berubah.
- Kalau batasnya bersinggungan dengan skill lain, perbarui juga gate skill itu supaya saling menunjuk.
- Jangan memasukkan path absolut, credential, atau data sensitif, walaupun tertulis di docs.

## 5. Verifikasi

- `name` sama dengan nama foldernya, dan frontmatter-nya valid.
- Semua file docs, perintah, dan skill yang dirujuk memang ada.
- Coba dua permintaan di atas kertas: satu yang harus diterima dan satu yang mirip tetapi harus ditolak. Pastikan gate mengarahkan keduanya dengan benar.
- Ada langkah verifikasi yang konkret, dan commit selalu lewat persetujuan.

## 6. Penutup

Ringkasan dalam bahasa pengguna: skill yang dibuat, contoh kalimat untuk memakainya, file docs sumbernya, dan bagian docs yang perlu diperbarui. Sarankan memakainya di tugas nyata sebelum membuat skill berikutnya.

Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
