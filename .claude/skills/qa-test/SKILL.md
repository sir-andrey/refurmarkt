---
name: qa-test
description: Dipakai saat ingin menyusun, memperbarui, atau menjalankan bank test case QA untuk fitur di project ini - skenario uji dari sisi pengguna yang tersimpan di repo dan bisa dijalankan ulang, misalnya "bikinin bank test buat fitur checkout", "susun test case QA modul voucher", "update bank test setelah fitur ini berubah", "jalanin regression test QA di staging", "cek semua skenario login masih lolos". TIDAK dipakai untuk menulis test otomatis di kode seperti PHPUnit atau Pest (write-tests), memperbaiki skenario yang gagal (fix-bug), atau mencari celah keamanan secara mendalam (security-audit). Ciri khas - skenario diturunkan dari aturan bisnis, bukan dari hasil kode sekarang; tiap skenario punya ID, langkah, data uji, dan hasil yang diharapkan; hanya file bank test yang berubah; skenario yang gagal dilaporkan dengan bukti dan tidak diperbaiki di sini; commit hanya setelah disetujui.
---

Target: $ARGUMENTS

Aturan di CLAUDE.md berlaku. Skill ini hanya mengatur urutan kerja.

Bank test adalah daftar skenario uji manual per fitur. Bedanya dengan test otomatis: bank test ditulis dari sudut pandang pengguna atau QA, bisa dijalankan siapa saja lewat aplikasi atau API, dan dipakai ulang setiap kali fitur dirilis.

## Referensi project

Kalau project ini punya folder `docs/`, jadikan itu referensi utama sebelum masuk ke gate. Lihat daftar isinya dulu, lalu baca hanya yang terkait target. Kontrak API, alur bisnis, dan catatan rilis adalah sumber skenario terbaik.

`docs/` menjelaskan yang seharusnya, sedangkan kode menunjukkan yang berjalan sekarang. Kalau keduanya berbeda, bisa jadi kodenya salah atau catatannya sudah usang. Sebutkan bedanya, dan tanyakan mana yang benar bila itu memengaruhi hasil yang diharapkan.

## 0. Gate

- Target kosong dan tidak terlihat dari percakapan → tanya dulu fitur mana dan mau disusun, diperbarui, atau dijalankan.
- Yang diminta test otomatis di kode (PHPUnit, Pest, test file) → `write-tests`.
- Skenario sudah diketahui gagal dan diminta diperbaiki → `fix-bug`.
- Ingin audit keamanan mendalam → `security-audit`. Skenario akses dan validasi dasar tetap masuk bank test di sini.
- Fiturnya belum ada di kode → bank test boleh disusun dari spesifikasi bila pengguna memintanya, tapi tandai semua skenario "belum bisa dijalankan".

Kalau ditolak, sebutkan alasannya dan skill yang tepat, lalu berhenti tanpa mengubah file. Kalau skill itu belum tersedia, katakan begitu dan tanyakan apakah mau dikerjakan tanpa skill.

## 1. Klarifikasi

Baca fitur dan bank test yang sudah ada secukupnya, lalu tanyakan sekaligus dalam satu kali tanya (`AskUserQuestion` bila tersedia):

- Mode: menyusun bank baru, memperbarui yang ada, menjalankan, atau menyusun lalu menjalankan?
- Siapa saja pemakai fitur ini (peran), dan apa aturan bisnis yang paling penting kalau sampai salah?
- Kalau dijalankan: di lingkungan mana (lokal atau staging), lewat apa (browser, API, atau aplikasi mobile), dan akun uji mana yang boleh dipakai?
- Format yang dipakai tim QA: Markdown di repo (default), atau perlu ekspor CSV/spreadsheet juga?

Sertakan usulan jawabanmu supaya mudah dipilih. Lewati yang sudah terjawab. Kalau semuanya jelas, cukup satu konfirmasi berisi daftar judul skenario yang akan dibuat.

Jangan lanjut sebelum dijawab. Pengecualiannya bila pengguna sudah meminta langsung dikerjakan: tulis asumsimu, susun bank-nya, dan jangan menjalankan apa pun ke staging tanpa konfirmasi lingkungan dan akun uji.

## 2. Rencana

Buat todo list per kelompok skenario, atau per skenario saat menjalankan, dan update statusnya saat berjalan.

## 3. Investigasi

- Cari bank test yang sudah ada (`docs/qa/`). Perbarui file itu, jangan membuat salinan baru. Pertahankan ID yang sudah ada; skenario yang tidak berlaku lagi ditandai `usang`, tidak dihapus.
- Kumpulkan aturan dari sumber yang menjelaskan rancangan: `docs/`, kontrak API, route dan middleware, FormRequest atau validasi, policy dan peran, pesan error untuk pengguna, dan test yang sudah ada.
- Hasil yang diharapkan ditulis dari aturan itu, bukan dari menjalankan kode sekarang. Bank yang menyalin perilaku kode ikut mengunci bug-nya.
- Kalau aturan bisnisnya tidak jelas dari mana pun, jangan menebak: masukkan ke daftar pertanyaan di penutup dan tandai skenarionya `perlu konfirmasi`.

Turunkan skenario dengan pola berikut, sejauh relevan:

| Jenis | Isi |
|---|---|
| Positif | Alur utama berhasil untuk tiap peran yang berhak |
| Negatif | Input kosong, format salah, data tidak ada, duplikat, status tidak sesuai (misalnya order sudah dibayar) |
| Batas | Tepat di batas, satu di bawah, satu di atas: nominal minimum, panjang teks, tanggal kedaluwarsa, kuota |
| Akses | Tamu, pengguna lain, peran yang tidak berhak, token kedaluwarsa |
| Alur | Urutan langkah yang berbeda, kembali di tengah jalan, submit dua kali, dua pengguna bersamaan |
| Integrasi | Notifikasi, email, pembayaran, dan efek ke modul lain; sebutkan cara memeriksanya |
| Regresi | Bug yang pernah terjadi, dengan rujukan ke commit atau catatan bila ada |

## 4. Eksekusi

### Menyusun atau memperbarui bank

Satu file per fitur di `docs/qa/<fitur>.md`, ditambah indeks di `docs/qa/README.md` berisi daftar file, jumlah skenario, dan tanggal terakhir dijalankan.

Format tiap file:

```markdown
# Bank test: <Fitur>

Sumber aturan: <dokumen, kontrak API, atau file kode yang dipakai>
Peran: <daftar peran>
Data uji: <cara menyiapkan; akun uji disebut perannya saja, tanpa password>

| ID | Judul | Jenis | Prioritas | Prasyarat | Langkah | Data uji | Hasil yang diharapkan | Status |
|---|---|---|---|---|---|---|---|---|
| QA-VCR-001 | ... | Positif | P1 | ... | 1. ... 2. ... | ... | ... | aktif |

## Riwayat eksekusi

| Tanggal | Lingkungan | Versi/commit | Lulus | Gagal | Dilewati | Catatan |
|---|---|---|---|---|---|---|
```

- ID memakai singkatan fitur yang tetap dan nomor berurutan. Satu skenario menguji satu hal.
- Prioritas: **P1** bila gagal berarti uang, data, atau akses salah; **P2** alur utama terganggu; **P3** tampilan atau kenyamanan.
- Langkah dan hasil yang diharapkan harus bisa diikuti orang lain tanpa bertanya: sebutkan endpoint atau halaman, nilai yang diisi, dan apa persisnya yang dicek (kode status, pesan, perubahan data).
- Jangan menulis password, token, API key, atau data pribadi asli. Sebut perannya ("akun uji admin") dan di mana kredensialnya disimpan tim.
- Kalau `.gitignore` project mengabaikan `*.md` atau `docs/`, sebutkan di penutup bahwa file ini tidak akan ikut ter-commit tanpa pengecualian.
- Ekspor CSV hanya bila diminta, dari tabel yang sama, supaya tidak ada dua sumber yang berbeda isi.

### Menjalankan bank

- Hanya di lingkungan yang disepakati di langkah 1. Production tidak dijalankan kecuali pengguna memintanya secara eksplisit, dan itu pun hanya skenario yang tidak mengubah data.
- Pakai akun dan data uji. Jangan melakukan pembayaran sungguhan, mengirim pesan ke orang sungguhan, atau menghapus data yang bukan buatanmu. Data yang kamu buat diberi penanda (misalnya awalan `QA-`) dan dibersihkan atau disebutkan di penutup.
- Jalankan dari prioritas tertinggi. Untuk API pakai HTTP client; untuk web pakai browser bila tersedia. Skenario yang butuh aplikasi mobile atau perangkat lain ditandai `manual` dan dilewati.
- Catat hasil tiap skenario: **lulus**, **gagal**, atau **dilewati** beserta alasannya. Untuk yang gagal, simpan bukti: request dan response (tanpa token), pesan di layar, atau data sebelum dan sesudah.
- Skenario yang gagal tidak diperbaiki di sini, dan hasil yang diharapkan tidak diubah supaya lulus. Kalau ternyata bank-nya yang salah (aturan berubah), tandai `perlu konfirmasi` dan tanyakan.

Batas scope: hanya file di `docs/qa/` (dan ekspor yang diminta) yang boleh berubah. Kode aplikasi, test otomatis, dan data di luar data uji tidak disentuh.

## 5. Verifikasi

- Setiap aturan bisnis yang ditemukan di langkah 3 punya minimal satu skenario, dan setiap skenario menyebut sumber aturannya atau ditandai `perlu konfirmasi`.
- Ada skenario negatif dan akses untuk setiap aksi yang mengubah data.
- Baca ulang beberapa skenario seolah kamu QA yang baru datang: bisakah dijalankan tanpa bertanya?
- Tidak ada password, token, atau data pribadi di file.
- Kalau dijalankan: jumlah lulus, gagal, dan dilewati di riwayat eksekusi cocok dengan tabel.
- `git status` hanya menunjukkan file di `docs/qa/` dan ekspor yang diminta.

## 6. Penutup

Ringkasan dalam bahasa pengguna:

- **Bank test**: file yang dibuat atau diubah, jumlah skenario per jenis dan prioritas.
- **Hasil eksekusi** (bila dijalankan): lingkungan, versi, jumlah lulus/gagal/dilewati, dan data uji yang dibuat.
- **Gagal**: tiap skenario dengan ID, langkah singkat, hasil yang diharapkan dan yang terjadi, serta buktinya. Sebutkan bahwa perbaikannya lewat `fix-bug`.
- **Perlu konfirmasi**: aturan bisnis yang belum jelas, sebagai daftar pertanyaan.
- **Asumsi**: keputusan yang kamu ambil sendiri, kalau klarifikasi dilewati.

Terakhir, tawarkan commit beserta usulan pesannya, dan jangan commit tanpa persetujuan.
