# Ikatan Marshall Indonesia (IMI)

![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20MySQL%20%7C%20PostgreSQL-4479A1?style=for-the-badge)

Website company profile resmi **Ikatan Marshall Indonesia (IMI)** dengan konten publik dinamis, katalog layanan & perlengkapan event olahraga, serta alur permintaan dukungan marshal terintegrasi WhatsApp (`#TreatWithEmpathy`).

---

## Daftar Isi

- [Tampilan Website](#tampilan-website)
- [Teknologi](#teknologi)
- [Fitur Utama](#fitur-utama)
- [Struktur Proyek](#struktur-proyek)
- [Skema Database](#skema-database)
- [Daftar Route Publik](#daftar-route-publik)
- [Pengelolaan Konten & Data Awal](#pengelolaan-konten--data-awal)
- [Keamanan & Privasi](#keamanan--privasi)
- [Pengujian & Kualitas Kode](#pengujian--kualitas-kode)

---

## Tampilan Website

### Halaman Utama (Homepage)

![Homepage IMI](docs/screenshots/home.png)

<details>
<summary>Lihat tampilan penuh Homepage (Full Page)</summary>

![Full Homepage IMI](docs/screenshots/home-full.png)

</details>

### Halaman Publik

| Halaman Tentang Kami (`/about`) | Halaman Layanan (`/services`) |
| :---: | :---: |
| ![Tentang IMI](docs/screenshots/about.png) | ![Layanan Marshall](docs/screenshots/services.png) |

| Halaman Perlengkapan (`/equipment`) | Halaman Kontak (`/contact`) |
| :---: | :---: |
| ![Perlengkapan IMI](docs/screenshots/equipment.png) | ![Kontak IMI](docs/screenshots/contact.png) |

---

## Teknologi

- **Backend Framework**: Laravel 13 (`laravel/framework: ^13.17`)
- **Bahasa**: PHP 8.3+
- **Frontend**: Blade Templates, Vanilla CSS (`styles.css`, `pages.css`), dan JavaScript (`script.js`)
- **Database**: SQLite untuk pengembangan lokal; MySQL atau PostgreSQL direkomendasikan untuk produksi
- **Code Style & Testing**: Laravel Pint & PHPUnit 12

> [!NOTE]
> Node.js tidak diperlukan untuk menjalankan frontend publik saat ini karena seluruh aset publik (`styles.css`, `pages.css`, `script.js`) sudah disajikan langsung dari `public/`.

---

## Fitur Utama

- **Homepage Dinamis (`/`)**: Menampilkan hero section, ringkasan profil IMI, layanan unggulan, area jangkauan, perlengkapan, event didukung, partner, dan CTA kontak.
- **Profil & Layanan**: Halaman `/about`, daftar layanan (`/services`), dan halaman detail layanan berbasis URL slug (`/services/{slug}`).
- **Perlengkapan & Ketersediaan**: Katalog perlengkapan (`/equipment`) lengkap dengan jumlah unit, status ketersediaan, deskripsi, dan detail (`/equipment/{slug}`).
- **Event & Galeri**: Daftar event yang dipublikasikan (`/events`, `/events/{slug}`) serta galeri dokumentasi (`/gallery`). Hanya record berstatus aktif yang tampil di sisi publik.
- **Permintaan Dukungan & Kontak (`/contact`)**: Form permintaan marshal yang menyimpan data lead setelah pengguna memberi persetujuan dan meneruskan pesan ke WhatsApp IMI apabila dikonfigurasi.
- **SEO & Crawling**: `sitemap.xml` dinamis untuk halaman publik dan record aktif, `robots.txt`, metadata halaman, serta layout responsif desktop & mobile.

---

## Struktur Proyek

Aplikasi Laravel berada di folder `imi-marshall/`.

```text
imi-marshall/
├── app/
│   ├── Http/Controllers/
│   │   ├── HomeController.php          # Controller homepage dinamis
│   │   ├── PublicContentController.php # Controller about, services, equipment, events, gallery
│   │   ├── ContactController.php       # Validasi, penyimpanan lead, dan penerusan WhatsApp
│   │   └── SitemapController.php       # Generator sitemap.xml dinamis
│   └── Models/                         # Eloquent models (Service, Equipment, Event, dll.)
├── database/
│   ├── migrations/                     # Skema tabel aplikasi
│   └── seeders/                        # Seeder konten awal
├── docs/
│   └── screenshots/                    # Screenshot halaman web untuk dokumentasi
├── public/
│   ├── styles.css                      # Gaya utama homepage
│   ├── pages.css                       # Gaya halaman dalam (about, services, equipment, contact, dll.)
│   └── script.js                       # Interaksi navigasi mobile & UI
├── resources/views/                    # Layout dan template Blade
├── routes/web.php                      # Definisi route publik, sitemap, dan robots.txt
└── tests/                              # PHPUnit test suite
```

---

## Skema Database

Tabel inti aplikasi meliputi `users`, `services`, `coverage_areas`, `equipment`, `events`, `partners`, `galleries`, `settings`, dan `contact_messages`.

```mermaid
erDiagram
    EVENTS ||--o{ GALLERIES : "has many (nullOnDelete)"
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
- **Upload Gambar**: Mendukung format JPEG, PNG, atau WebP dengan ukuran maksimal **5 MB** pada penyimpanan publik.

---

## Daftar Route Publik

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
| `GET` | `/robots.txt` | - | Instruksi crawler mesin pencari |

---

## Pengelolaan Konten & Data Awal

Seeder konten awal mengisi data default berikut secara idempoten:
- **9 Layanan** termasuk peran marshal dan timing system.
- **6 Area Coverage** operasional.
- **6 Jenis Perlengkapan** awal.
- **Pengaturan Dasar** teks homepage.

Data event, partner, galeri, nomor kontak, serta foto resmi sengaja tidak diisi data fiktif agar hanya konten terverifikasi oleh tim IMI yang dipublikasikan.

---

## Keamanan & Privasi

- **Validasi & Persetujuan**: Form kontak memvalidasi nama, email, nomor telepon, nama/jenis event, kebutuhan dukungan, serta checkbox persetujuan penyimpanan data.
- **Pencatatan Waktu Persetujuan**: Data disimpan di tabel `contact_messages` bersama timestamp `consented_at`.
- **Proteksi Spam**: Endpoint `POST /contact` dibatasi maksimal **5 kiriman per menit** (`throttle:5,1`) dan dilindungi field honeypot sederhana.
- **Integrasi WhatsApp**: Jika nomor WhatsApp dikonfigurasi pada pengaturan, pesan otomatis diteruskan ke WhatsApp setelah tersimpan. Jika belum diatur, pengunjung tetap menerima konfirmasi tindak lanjut.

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
