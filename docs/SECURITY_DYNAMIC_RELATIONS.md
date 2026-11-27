# Panduan Keamanan: Dynamic Eloquent Relations & CVE-2026-114508

Dokumen ini menjelaskan aturan keamanan dalam menangani eager loading relasi Eloquent di project **brava-cms**, khususnya terkait celah keamanan **CVE-2026-114508** pada Laravel Framework.

---

## 1. Latar Belakang (CVE-2026-114508)

Pada Laravel `12.45.0` – `12.67.x` dan `13.0.0` – `13.26.x`, fitur bawaan `JsonApiResource` memiliki celah keamanan pada pemrosesan query parameter `?include=...` untuk nested relationship (misalnya `?include=comments.truncate`).

- **Akar masalah:** Segmen relasi anak (`truncate`) langsung diteruskan ke `$relatedModels->loadMissing($relations)` tanpa divalidasi ulang terhadap `toRelationships()` milik resource anak.
- **Dampak:** Karena Eloquent menggunakan magic method `__call()`, method yang tidak ada sebagai relasi pada Model akan diteruskan ke **Eloquent Query Builder**. Pemanggilan `truncate()` mengeksekusi query `TRUNCATE TABLE` meskipun request tersebut adalah `GET` read-only dan berakhir dengan HTTP 500.
- **Perbaikan resmi:** Dirilis pada Laravel **`12.68.0`** dan **`13.27.0`** (PR `#61322`).

---

## 2. Aturan Wajib di Project Ini

Walaupun saat ini `brava-cms` menggunakan `JsonResource` standar (bukan `JsonApiResource`), aturan berikut **wajib dipatuhi** untuk mencegah celah serupa di masa depan:

### A. Jangan Pernah Mengoper Input User Langsung ke Eloquent Loader

Dilarang mengoper nilai dari request (`$request->input()`, `$request->query()`, dsb.) langsung ke `->load()`, `->loadMissing()`, atau `->with()`.

**Salah (Rentan):**
```php
// BERBAHAYA: user bisa mengirim ?include=truncate atau ?include=delete
$includes = explode(',', (string) $request->query('include', ''));
$blog->loadMissing($includes);
```

**Benar (Gunakan Strict Allowlist):**
```php
$allowedIncludes = ['author', 'categories', 'media'];

$requested = array_filter(explode(',', (string) $request->query('include', '')));
$safeIncludes = array_values(array_intersect($requested, $allowedIncludes));

if ($safeIncludes !== []) {
    $blog->loadMissing($safeIncludes);
}
```

### B. Validasi Ketat untuk Nested Relations (Dot Notation)

Jika suatu saat endpoint mendukung nested include (misalnya `categories.parent`), **jangan hanya mengecek segmen pertama**. Setiap kombinasi path penuh harus terdaftar eksplisit di allowlist:

```php
$allowedIncludes = [
    'author',
    'categories',
    'categories.parent',
];

$requested = array_filter(explode(',', (string) $request->query('include', '')));
$safeIncludes = array_values(array_filter(
    $requested,
    fn (string $relation): bool => in_array($relation, $allowedIncludes, true),
));
```

### C. Jika Menggunakan `JsonApiResource` di Masa Depan

- Pastikan versi `laravel/framework` minimal `13.27.0` (sudah di-update ke `13.35.0` di `composer.lock`).
- Selalu definisikan `toRelationships(Request $request): array` secara eksplisit di setiap `JsonApiResource` dan child resource-nya.

---

## 3. Verifikasi & Update di Server (Shared Hosting)

Karena `composer.lock` menyimpan versi pasti `laravel/framework` yang sudah diperbarui, langkah update di shared hosting setelah `git pull` adalah:

```bash
git pull origin main
composer install --no-dev --optimize-autoloader
php artisan optimize:clear
php artisan optimize
```

> **Catatan:** Jalankan `composer install` (bukan `composer update`) di server production agar server selalu memakai versi persis yang sudah diuji di `composer.lock`.
