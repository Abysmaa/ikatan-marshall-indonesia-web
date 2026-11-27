# Ikatan Marshall Indonesia (IMI)

![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-5.x-FDAE4B?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20MySQL%20%7C%20PostgreSQL-4479A1?style=for-the-badge)

Website company profile resmi **Ikatan Marshall Indonesia (IMI)** dengan konten publik dinamis, katalog layanan & perlengkapan event olahraga, panel admin berbasis Filament 5, serta alur permintaan dukungan marshal terintegrasi WhatsApp (`#TreatWithEmpathy`).

---

## Daftar Isi

- [Tampilan Website](#tampilan-website)
- [Teknologi](#teknologi)
- [Fitur Utama](#fitur-utama)
- [Arsitektur & Struktur Proyek](#arsitektur--struktur-proyek)
- [Skema Database](#skema-database)
- [Daftar Route](#daftar-route)
- [Setup Lokal](#setup-lokal)
- [Data Awal](#data-awal)
- [Lead, Keamanan & Privasi](#lead-keamanan--privasi)
- [Pengujian & Kualitas Kode](#pengujian--kualitas-kode)
- [Checklist Produksi](#checklist-produksi)

---

## Tampilan Website

### Halaman Utama (Homepage)

![Homepage IMI](docs/screenshots/home.png)

<details>
<summary>Lihat tampilan penuh Homepage (Full Page)</summary>

![Full Homepage IMI](docs/screenshots/home-full.png)

</details>

### Halaman Publik & Panel Admin

| Halaman Tentang Kami (`/about`) | Halaman Layanan (`/services`) |
| :---: | :---: |
| ![Tentang IMI](docs/screenshots/about.png) | ![Layanan Marshall](docs/screenshots/services.png) |

| Halaman Perlengkapan (`/equipment`) | Halaman Kontak (`/contact`) |
| :---: | :---: |
| ![Perlengkapan IMI](docs/screenshots/equipment.png) | ![Kontak IMI](docs/screenshots/contact.png) |

| Panel Admin Login (`/admin/login`) |
| :---: |
| ![Admin Panel Login](docs/screenshots/admin-login.png) |

---

## Teknologi

- **Backend Framework**: Laravel 13 (`laravel/framework: ^13.17`)
- **Admin CMS**: Filament 5 (`filament/filament: ^5.9`)
- **Bahasa**: PHP 8.3+
- **Frontend**: Blade Templates, Vanilla CSS (`styles.css`, `pages.css`), dan JavaScript (`script.js`)
- **Database**: SQLite untuk pengembangan lokal; MySQL atau PostgreSQL direkomendasikan untuk produksi
- **Code Style & Testing**: Laravel Pint & PHPUnit 12

> [!NOTE]
> Node.js tidak diperlukan untuk menjalankan frontend publik saat ini karena seluruh aset publik (`styles.css`, `pages.css`, `script.js`) sudah disajikan langsung dari `public/`.

---

## Fitur Utama

### 1. Website Publik Dinamis
- **Homepage (`/`)**: Menampilkan hero section, ringkasan profil IMI, layanan unggulan, area jangkauan, perlengkapan, event didukung, partner, dan CTA kontak.
- **Profil & Layanan**: Halaman `/about`, daftar layanan (`/services`), dan halaman detail layanan berbasis URL slug (`/services/{slug}`).
- **Perlengkapan & Ketersediaan**: Katalog perlengkapan (`/equipment`) lengkap dengan jumlah unit, status ketersediaan, deskripsi, dan detail (`/equipment/{slug}`).
- **Event & Galeri**: Daftar event yang dipublikasikan (`/events`, `/events/{slug}`) serta galeri dokumentasi (`/gallery`). Hanya record berstatus aktif yang tampil di sisi publik.
- **Permintaan Dukungan & Kontak (`/contact`)**: Form permintaan marshal yang menyimpan data lead ke database setelah pengguna memberi persetujuan, dan meneruskan pesan ke WhatsApp IMI apabila nomor WhatsApp dikonfigurasi.
- **SEO & Crawling**: `sitemap.xml` dinamis untuk halaman publik dan record aktif, `robots.txt` (mengecualikan `/admin`), metadata halaman, serta layout responsif desktop & mobile.

### 2. Panel Admin CMS (`/admin`)
Panel admin dibangun menggunakan Filament 5 dengan aksen warna merah (`Color::Red`) dan dilengkapi `ContentStatsWidget` pada dashboard. Akses hanya dibuka untuk user ber-role `admin` (registrasi publik dinonaktifkan).

| Menu | Resource | Pengelolaan |
| --- | --- | --- |
| **Layanan** | `ServiceResource` | Peran marshal, timing system, deskripsi, urutan tampil, dan status aktif. |
| **Area Layanan** | `CoverageAreaResource` | Area coverage operasional, deskripsi wilayah, dan koordinat. |
| **Perlengkapan** | `EquipmentResource` | Nama perlengkapan, deskripsi, jumlah unit, ketersediaan, dan foto. |
| **Event Didukung** | `EventResource` | Informasi, tanggal, lokasi, dan dokumentasi event terverifikasi. |
| **Partner** | `PartnerResource` | Informasi dan logo partner/client resmi. |
| **Galeri** | `GalleryResource` | Foto dokumentasi lapangan beserta relasi opsional ke event. |
| **Pengaturan** | `SettingResource` | Teks homepage, slogan, dan informasi kontak (termasuk `contact_whatsapp`). |
| **Pesan Masuk** | `ContactMessageResource` | Daftar lead kontak dari form publik dengan status tindak lanjut (`Baru`, `Ditindaklanjuti`, `Selesai`). |

---

## Arsitektur & Struktur Proyek

Aplikasi Laravel berada di folder `imi-marshall/`.

```text
imi-marshall/
├── app/
│   ├── Filament/
│   │   ├── Resources/              # CRUD Resource Filament (Services, Equipment, Events, dll.)
│   │   └── Widgets/                # ContentStatsWidget untuk dashboard admin
│   ├── Http/Controllers/
│   │   ├── HomeController.php      # Controller homepage dinamis
│   │   ├── PublicContentController.php # Controller about, services, equipment, events, gallery
│   │   ├── ContactController.php   # Validasi, penyimpanan lead, dan redirect WhatsApp
│   │   └── SitemapController.php   # Generator sitemap.xml dinamis
│   ├── Models/                     # Eloquent models (Service, Equipment, Event, dll.)
│   └── Providers/
│       └── Filament/AdminPanelProvider.php # Konfigurasi panel admin /admin
├── database/
│   ├── migrations/                 # Skema tabel aplikasi
│   └── seeders/                    # ContentSeeder & AdminUserSeeder
├── docs/
│   └── screenshots/                # Screenshot halaman web untuk dokumentasi
├── public/
│   ├── styles.css                  # Gaya utama homepage
│   ├── pages.css                   # Gaya halaman dalam (about, services, equipment, contact, dll.)
│   └── script.js                   # Interaksi navigasi mobile & UI
├── resources/views/                # Layout dan template Blade
├── routes/web.php                  # Definisi route publik, sitemap, dan robots.txt
└── tests/                          # PHPUnit test suite
```

---

## Skema Database

Tabel inti aplikasi meliputi `users`, `services`, `coverage_areas`, `equipment`, `events`, `partners`, `galleries`, `settings`, dan `contact_messages`.

```mermaid
erDiagram
    EVENTS ||--o{ GALLERIES : "has many (nullOnDelete)"
    USERS {
        int id PK
        string name
        string email
        string role
    }
    SERVICES {
        int id PK
        string slug UK
        string name
        boolean is_active
    }
    COVERAGE_AREAS {
        int id PK
        string name
        string coordinates
        boolean is_active
    }
    EQUIPMENT {
        int id PK
        string slug UK
        string name
        int quantity
        boolean is_active
    }
    EVENTS {
        int id PK
        string slug UK
        string title
        boolean is_active
    }
    GALLERIES {
        int id PK
        int event_id FK
        string title
        string image_path
        boolean is_active
    }
    PARTNERS {
        int id PK
        string name
        string logo_path
        boolean is_active
    }
    SETTINGS {
        int id PK
        string key UK
        text value
    }
    CONTACT_MESSAGES {
        int id PK
        string name
        string email
        string phone
        string status
        timestamp consented_at
    }
```

- **Relasi Galeri & Event**: Galeri dapat terhubung ke sebuah event. Menghapus event akan melepas relasi pada galeri (`nullOnDelete`), bukan menghapus foto dokumentasinya.
- **Upload File Admin**: Mendukung format JPEG, PNG, atau WebP dengan ukuran maksimal **5 MB**, disimpan pada disk `public` (dapat diakses setelah menjalankan `php artisan storage:link`).

---

## Daftar Route

| Method | URL | Name | Fungsi |
| --- | --- | --- | --- |
| `GET` | `/` | `home` | Homepage utama IMI |
| `GET` | `/about` | `about` | Profil dan nilai Ikatan Marshall Indonesia |
| `GET` | `/services` | `services.index` | Daftar seluruh layanan marshal aktif |
| `GET` | `/services/{slug}` | `services.show` | Detail layanan berdasarkan slug |
| `GET` | `/equipment` | `equipment.index` | Daftar perlengkapan operasional aktif |
| `GET` | `/equipment/{slug}` | `equipment.show` | Detail perlengkapan berdasarkan slug |
| `GET` | `/events` | `events.index` | Daftar event yang dipublikasikan |
| `GET` | `/events/{slug}` | `events.show` | Detail event berdasarkan slug |
| `GET` | `/gallery` | `gallery.index` | Galeri foto dokumentasi |
| `GET` | `/contact` | `contact` | Form permintaan dukungan marshal |
| `POST` | `/contact` | `contact.submit` | Pengiriman lead (rate limit `5` request/menit) |
| `GET` | `/sitemap.xml` | `sitemap` | Sitemap XML dinamis |
| `GET` | `/robots.txt` | - | Instruksi crawler (`/admin` dikecualikan) |
| `GET` | `/admin` | - | Panel Admin Filament (wajib login role `admin`) |

---

## Setup Lokal

### Prasyarat
- PHP `^8.3` (ekstensi SQLite/PDO, Mbstring, OpenSSL, Fileinfo)
- Composer `2.x`

### Windows PowerShell

Jalankan perintah dari folder workspace:

```powershell
Set-Location .\imi-marshall
composer install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
if (-not (Test-Path database/database.sqlite)) { New-Item -ItemType File database/database.sqlite | Out-Null }
php artisan key:generate
```

> [!IMPORTANT]
> Jangan jalankan ulang `php artisan key:generate` setelah aplikasi memiliki key dan data terenkripsi yang sedang digunakan.

Tambahkan konfigurasi akun admin awal di `.env` lokal Anda (jangan commit file `.env` atau nilai nyata):

```dotenv
IMI_ADMIN_NAME="Nama Admin"
IMI_ADMIN_EMAIL=admin@example.com
IMI_ADMIN_PASSWORD="password-kuat-unik"
```

Siapkan database, tautan storage publik, dan jalankan server lokal:

```powershell
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Akses website di `http://127.0.0.1:8000` dan panel admin di `http://127.0.0.1:8000/admin`.

### macOS / Linux

```bash
cd imi-marshall
composer install
cp .env.example .env
touch database/database.sqlite
php artisan key:generate
```

Isi `IMI_ADMIN_NAME`, `IMI_ADMIN_EMAIL`, dan `IMI_ADMIN_PASSWORD` di `.env`, lalu jalankan:

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

> [!TIP]
> `AdminUserSeeder` hanya membuat akun admin apabila ketiga variabel `IMI_ADMIN_*` terisi di `.env`. Untuk memperbarui akun admin menggunakan konfigurasi `.env` terbaru, jalankan:
> `php artisan db:seed --class=AdminUserSeeder`

---

## Data Awal

Menjalankan `php artisan migrate --seed` akan mengeksekusi `ContentSeeder` yang mengisi:
- **9 Layanan** termasuk peran marshal dan timing system.
- **6 Area Coverage** operasional.
- **6 Jenis Perlengkapan** awal.
- **Pengaturan Dasar** teks homepage.

Seeder bersifat idempoten dan dapat dijalankan ulang. Data event, partner, galeri, nomor kontak, serta foto resmi sengaja tidak diisi data fiktif agar dapat dimasukkan langsung oleh admin setelah diverifikasi oleh tim IMI.

---

## Lead, Keamanan & Privasi

- **Validasi & Persetujuan**: Form kontak memvalidasi nama, email, nomor telepon, nama/jenis event, kebutuhan dukungan, serta checkbox persetujuan penyimpanan data.
- **Pencatatan Waktu Persetujuan**: Data disimpan di tabel `contact_messages` bersama timestamp `consented_at`.
- **Proteksi Spam**: Endpoint `POST /contact` dibatasi maksimal **5 kiriman per menit** (`throttle:5,1`) dan dilindungi field honeypot sederhana.
- **Integrasi WhatsApp**: Nomor WhatsApp tujuan dikelola melalui menu **Pengaturan** dengan key `contact_whatsapp` dalam format internasional tanpa `+` (contoh: `6281234567890`). Jika belum diatur, pesan tetap tersimpan di inbox admin dan pengunjung melihat konfirmasi tindak lanjut.
- **Retensi Data**: Pastikan masa retensi dan prosedur penghapusan data kontak ditentukan sebelum rilis produksi.

---

## Pengujian & Kualitas Kode

Jalankan perintah berikut dari dalam folder `imi-marshall`:

```bash
# Menjalankan unit & feature test
php artisan test

# Memeriksa format kode PHP sesuai standar Laravel Pint
vendor/bin/pint --test

# Merapikan format kode PHP secara otomatis
vendor/bin/pint

# Memeriksa status migrasi & daftar route
php artisan migrate:status
php artisan route:list
```

---

## Checklist Produksi

- [ ] Atur `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL` menggunakan HTTPS, serta cookie sesi secure.
- [ ] Gunakan database terkelola (MySQL / PostgreSQL); jangan deploy `database/database.sqlite` lokal.
- [ ] Generate `APP_KEY` satu kali dan simpan seluruh secret pada environment server atau secret manager.
- [ ] Jalankan `php artisan migrate --force` dan `php artisan storage:link` di server produksi.
- [ ] Konfigurasikan backup database, backup folder `storage/app/public`, `contact_whatsapp`, serta kebijakan retensi lead.
- [ ] Uji login admin, CRUD Filament, upload gambar, form kontak, sitemap, tautan navigasi, dan tampilan mobile di staging sebelum rilis.

---

> [!CAUTION]
> Jangan pernah melakukan commit terhadap `.env`, file database lokal (`*.sqlite`), data lead, secret, atau file upload privat ke repository Git.
