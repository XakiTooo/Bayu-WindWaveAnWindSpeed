# BAYU Smart Wind

BAYU mengukur kecepatan dan arah angin di satu titik pemasangan. Dua ESP32 menghubungkan sensor luar ruangan dengan panel LCD dan alarm di dalam ruangan. Dashboard web menampilkan pembacaan terakhir dan riwayat stasiun.

[Demo dashboard](https://bayu-windwave-and-windspeed.vercel.app) · [Firmware ESP32](firmware/README.md) · [Panduan deployment](DEPLOYMENT.md)

![Prototipe BAYU dengan anemometer, penunjuk arah, dan kotak ESP32](docs/images/prototype.png)

## Dari sensor ke dashboard

```mermaid
flowchart LR
    TX["ESP32 pengirim<br/>Hall effect, AS5600, GPS"] -->|MQTT TLS| MQ["EMQX Cloud"]
    MQ -->|Telemetri MQTT| RX["ESP32 penerima<br/>LCD, LED, buzzer"]
    MQ -->|Webhook HTTPS| API["API Next.js di Vercel"]
    API -->|Simpan dan baca| DB["Firebase RTDB dan Firestore"]
    WEB["Dashboard Leaflet"] <-->|HTTPS| API
    API -->|Perintah dan koreksi arah| MQ
    MQ --> TX
```

Kedua ESP32 memakai ID stasiun yang sama dan dapat memakai Wi-Fi berbeda selama keduanya dapat menjangkau EMQX. Pengirim tetap mengukur angin dan menjalankan alarm lokal saat koneksi terputus. Penerima menunggu telemetri baru ketika data kedaluwarsa.

Firebase Realtime Database menyimpan pembacaan terbaru. Cloud Firestore menyimpan riwayat, registri stasiun, dan konfigurasi. Backend mengoreksi pembacaan AS5600 melalui interpolasi berdasarkan empat patokan arah yang direkam dari dashboard.

![Peta dan panel Ringkasan Stasiun Bayu dengan pembacaan kecepatan dan arah](docs/images/dashboard.png)

## Fitur

- Peta stasiun, kompas arah asal angin, status alat, dan waktu pembaruan.
- Riwayat pembacaan, statistik kecepatan, distribusi arah angin, dan ekspor CSV.
- Akses tamu untuk stasiun publik dan kontrol alat bagi pemilik atau admin.
- Pengaturan ambang alarm, mute, serta kalibrasi arah dari dashboard.
- Setup Wi-Fi lokal dari HP pada kedua ESP32.

## Menjalankan secara lokal

Siapkan Node.js 24 dan proyek Firebase dengan Realtime Database serta Firestore. Salin [contoh environment](.env.example) ke `.env.local` dan isi konfigurasi Firebase. Jika mengaktifkan login Google, isi konfigurasi Firebase Web dan izinkan domain pengembangan di Firebase Authentication.

```bash
npm ci
npm run dev
```

Buka http://127.0.0.1:3000. Untuk memproses telemetri langsung dari broker di laptop, isi konfigurasi MQTT dan path sertifikat CA di `.env.local`, set `BAYU_LOCAL_WORKER=1`, lalu jalankan `npm run worker:local` di terminal lain. Gunakan ID stasiun yang sama pada dashboard dan kedua ESP32. Simpan kredensial dan sketch yang sudah diisi di luar Git.

```bash
npm test
npm run build
```

| Lokasi | Isi |
| --- | --- |
| [src/app](src/app) | Halaman Next.js dan API |
| [src/components](src/components) | Peta, statistik, dan kontrol stasiun |
| [firmware](firmware) | Sketch pengirim dan penerima |
| [worker](worker) | Pemrosesan MQTT untuk pengembangan lokal |
| [tests](tests) | Tes telemetri, kontrol, autentikasi, dan konfigurasi |

## Ruang lingkup prototipe

Proyek didemonstrasikan dengan satu stasiun fisik. Akurasi pengukuran masih perlu dibandingkan dengan alat acuan. Baterai 18650 berfungsi sebagai catu daya unit luar.

**Kelompok 53 · Praktikum IoT · UPN “Veteran” Yogyakarta**
Oktavian Prasetya Adi, Adhafa Joan Putranto, Mirwan Qolyubi, dan Dzaki Ghatfaan Abhipraya.
