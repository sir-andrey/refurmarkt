# Referensi cepat test Laravel

Pelengkap langkah 3 dan 4 di SKILL.md untuk project Laravel. Gaya, base class, dan helper yang sudah ada di project tetap didahulukan. Pakai Pest hanya bila `pestphp/pest` ada di `composer.json`.

Sebagian diadaptasi dari skill `laravel-tdd` di ECC (github.com/affaan-m/ECC, lisensi MIT).

## Letak

- Perilaku lewat HTTP, database, queue, atau integrasi → `tests/Feature`.
- Logika murni tanpa framework → `tests/Unit` (extends `PHPUnit\Framework\TestCase`, bukan `Tests\TestCase`, supaya tidak memuat aplikasi).

## Data

| Pola | Kegunaan |
|---|---|
| `use RefreshDatabase;` | Database bersih untuk setiap test |
| `User::factory()->create([...])` | Isi hanya field yang penting untuk kasusnya |
| `->count(3)->create()`, `->for($user)`, `->has(Post::factory()->count(2))` | Data berelasi tanpa insert manual |
| `->state([...])` atau state di factory (`->suspended()`) | Variasi data yang dipakai berulang |

Kalau factory yang dibutuhkan belum ada, membuatnya termasuk "file pendukung" yang boleh ditambah.

## Login dan akses

| Pola | Kegunaan |
|---|---|
| `$this->actingAs($user)` | Login sesi web |
| `Sanctum::actingAs($user, ['orders:read'])` | Login API Sanctum beserta ability |
| `$this->withToken($token)` | Bearer token |
| `assertUnauthorized()` (401), `assertForbidden()` (403), `assertNotFound()` (404) | Akses yang ditolak; pastikan kode status sesuai rancangan project |

Untuk setiap aksi yang dibatasi, uji minimal tiga orang: tamu, pengguna lain, dan pemilik atau peran yang berhak.

## Response dan database

| Pola | Kegunaan |
|---|---|
| `assertOk()`, `assertCreated()`, `assertNoContent()` | Kode status |
| `assertJsonPath('data.total', 150000)` | Satu nilai di JSON |
| `assertJsonStructure([...])`, `assertJsonCount(3, 'data')` | Bentuk dan jumlah data |
| `assertJsonValidationErrors(['email'])` / `assertSessionHasErrors(['email'])` | Validasi API / web |
| `assertDatabaseHas()`, `assertDatabaseMissing()`, `assertSoftDeleted()`, `assertModelExists()` | Efek ke database |

## Batas luar (fake)

Panggil fake sebelum aksi, lalu assert setelahnya.

| Fake | Assert |
|---|---|
| `Http::fake(['api.example.com/*' => Http::response([...], 200)])` | `Http::assertSent(fn ($r) => ...)`, `Http::preventStrayRequests()` |
| `Mail::fake()` | `Mail::assertSent(OrderShipped::class)`, `assertNothingSent()` |
| `Notification::fake()` | `Notification::assertSentTo($user, Invoice::class)` |
| `Queue::fake()` / `Bus::fake()` | `Queue::assertPushed(SendReport::class)` |
| `Event::fake([OrderPaid::class])` | `Event::assertDispatched(...)`; sebutkan event-nya supaya event lain tetap jalan |
| `Storage::fake('public')` | `Storage::disk('public')->assertExists($path)` |
| `$this->travelTo(now()->setDate(2026, 12, 31))` / `Carbon::setTestNow()` | Waktu yang tetap |

`Http::fake()` tanpa argumen memalsukan semua request; pakai pola URL supaya request yang tidak terduga ketahuan.

## Command dan job

- `$this->artisan('report:send')->expectsOutput('...')->assertExitCode(0);`
- Job dites dengan memanggil `(new SendReport($id))->handle(...)` untuk logikanya, dan `Queue::fake()` untuk memastikan job itu dikirim.

## Menjalankan

- `php artisan test --filter=NamaTest` untuk satu test; tanpa filter untuk seluruh suite.
- Lingkungan test diatur di `phpunit.xml`. Pastikan koneksinya bukan database lokal yang berisi data asli sebelum menjalankan `RefreshDatabase`.
