# Checklist keamanan Laravel

Pelengkap tabel area di SKILL.md untuk project Laravel. Pakai hanya baris yang relevan dengan target, dan tetap verifikasi setiap dugaan sesuai langkah 4. Satu baris di sini belum tentu celah: cek dulu apakah sudah ada pelindung di tempat lain.

Cek versi Laravel di `composer.json` dulu. Fitur bertanda versi tidak ada di versi yang lebih lama, jadi jangan menyarankannya untuk project Laravel 8.

Sebagian diadaptasi dari skill `laravel-security` di ECC (github.com/affaan-m/ECC, lisensi MIT).

## Akses

| Yang dicari | Kenapa |
|---|---|
| Route tanpa `auth`/`auth:sanctum` di grup yang seharusnya terlindungi | Endpoint terbuka tanpa sengaja |
| `findOrFail($id)` tanpa policy, `authorize()`, atau scope ke pemilik | Data orang lain bisa dibuka dengan mengganti id |
| Route model binding tanpa `scopeBindings()` pada route bersarang | `/users/1/posts/99` bisa membuka post milik user lain |
| Aksi admin yang hanya dicek di frontend atau lewat `if` di view | Request langsung ke API tetap lolos |
| Token Sanctum tanpa ability, atau ability tidak dicek (`tokenCan`) | Token apa pun bisa memakai semua endpoint |

## Input dan Eloquent

| Yang dicari | Kenapa |
|---|---|
| `$guarded = []` atau `$fillable` berisi `role`, `is_admin`, `balance`, `user_id` | Mass assignment mengubah field yang tidak boleh diisi pengguna |
| `Model::create($request->all())` / `update($request->all())` | Field tambahan dari request ikut tersimpan; pakai `validated()` |
| `DB::raw`, `whereRaw`, `orderByRaw`, `selectRaw` dengan input yang digabung string | SQL injection; pakai binding `?` |
| `orderBy($request->sort)` tanpa whitelist kolom | Nama kolom tidak di-escape seperti nilai |
| `unserialize`, `exec`, `shell_exec`, `Process` dengan input pengguna | Eksekusi kode atau perintah |
| `Http::get($request->url)` tanpa whitelist host | SSRF ke layanan internal |

## Output

| Yang dicari | Kenapa |
|---|---|
| `{!! !!}` dengan data dari pengguna | XSS; Blade `{{ }}` sudah meng-escape |
| Data pengguna yang dimasukkan ke `<script>` tanpa `@json` / `Js::from` | XSS di konteks JavaScript |
| Model dikembalikan langsung sebagai JSON tanpa `$hidden` atau API Resource | Field seperti `password`, token, atau data internal ikut keluar |
| Pesan exception mentah di response API | Detail error dan struktur internal bocor |

## Sesi, login, dan token

| Yang dicari | Kenapa |
|---|---|
| Login tanpa `throttle` / `RateLimiter` | Tebak password tanpa batas |
| Login manual tanpa `$request->session()->regenerate()` | Session fixation |
| Route di `VerifyCsrfToken::$except` (Laravel 10 ke bawah) atau `validateCsrfTokens(except:)` (11+) | CSRF mati untuk route itu; webhook boleh, form biasa tidak |
| Reset password / OTP tanpa batas percobaan atau masa berlaku | Bisa ditebak |
| Password disimpan tanpa `Hash::make` (cast `hashed` hanya Laravel 10+) | Password tersimpan polos |

## File

| Yang dicari | Kenapa |
|---|---|
| Validasi upload hanya `file` tanpa `mimes`/`mimetypes` dan `max` | File berbahaya atau sangat besar diterima |
| Nama file dari pengguna dipakai sebagai path (`storeAs(..., $request->name)`) | Path traversal atau menimpa file lain |
| Upload sensitif (KTP, dokumen) di disk `public` | Bisa diakses siapa pun yang tahu URL-nya |

## Konfigurasi dan rahasia

| Yang dicari | Kenapa |
|---|---|
| `APP_DEBUG=true` di `.env` staging/production atau contoh deploy | Stack trace dan env bocor di halaman error |
| `.env` atau key di riwayat git (`git log --all -- .env`) | Rahasia tetap bocor walau sudah dihapus |
| `config/cors.php` dengan `allowed_origins` `*` dan `supports_credentials` true | Situs lain bisa memanggil API dengan sesi pengguna |
| Telescope, Horizon, Log Viewer, atau `/phpinfo` tanpa gate di production | Dashboard internal terbuka |
| Tidak ada header keamanan (CSP, `X-Frame-Options`, `X-Content-Type-Options`) di web server atau middleware | Pertahanan tambahan hilang; biasanya tingkat Rendah |

## Queue, log, dan dependensi

| Yang dicari | Kenapa |
|---|---|
| Job berisi data sensitif tanpa `ShouldBeEncrypted` | Payload tersimpan polos di tabel jobs/Redis |
| Password, token, atau data kartu masuk `Log::` | Rahasia tersimpan di file log |
| Webhook pembayaran tanpa verifikasi signature | Status pembayaran bisa dipalsukan |
| `composer audit` melaporkan celah | Versi paket dengan celah yang sudah diketahui |
