# Firmware BAYU

| Perangkat | Sketch acuan | Fungsi |
| --- | --- | --- |
| ESP32 pengirim | [BAYU_Pengirim_Web](BAYU_Pengirim_Web/BAYU_Pengirim_Web.ino) | Membaca Hall effect, AS5600, dan GPS. Mengirim telemetri dan menjalankan alarm lokal. |
| ESP32 penerima | [BAYU_Penerima_Web](BAYU_Penerima_Web/BAYU_Penerima_Web.ino) | Menerima telemetri, menampilkan LCD, dan mengendalikan LED serta buzzer. |

Gunakan DOIT ESP32 DEVKIT V1 di Arduino IDE. Instal ArduinoJson dan TinyGPSPlus untuk pengirim serta ArduinoJson dan LiquidCrystal I2C untuk penerima. Wi-Fi, WebServer, Preferences, dan klien MQTT ESP-IDF mengikuti paket board ESP32.

Salin sketch yang akan dipakai ke `firmware/local/` dan pertahankan nama folder yang sama dengan nama file `.ino`. Isi `StationId`, broker, dan kredensial MQTT di bagian konfigurasi sketch. Kedua alat memakai ID stasiun yang sama. Folder lokal diabaikan Git.

Upload sketch ke perangkat yang sesuai. Tahan tombol Mute sekitar empat detik untuk membuka hotspot setup. Nama hotspot dan password tampil di Serial Monitor pada 115200 baud. Sambungkan HP ke hotspot lalu buka alamat yang tertera, biasanya `http://192.168.4.1/`. ESP32 menyimpan konfigurasi baru setelah berhasil tersambung.

Kedua perangkat berkomunikasi melalui EMQX lewat MQTT TLS. Awalan topiknya `bayu/stations/{stationId}/`. Pengirim memublikasikan `telemetry`, menerima konfigurasi dan arah terkoreksi dari `config` serta `processed`, dan menerima kontrol dari `cmd`. Perangkat mengirim konfirmasi perintah ke `ack`.

## 🔌 Pemetaan Pin Hardware (Pinout)

### Node 1: Sensor Luar (Outdoor Station)
| Komponen | Pin ESP32 | Keterangan |
|---|---|---|
| **Anemometer (Kecepatan)** | GPIO 4 | Hardware Interrupt FALLING (Debounce 10 ms) |
| **AS5600 SDA (Arah Angin)** | GPIO 21 | Bus I2C Data (Alamat 0x36) |
| **AS5600 SCL (Arah Angin)** | GPIO 22 | Bus I2C Clock (Alamat 0x36) |
| **AS5600 OUT (Analog Fallback)**| GPIO 34 | ADC1 Analog Input (Jika I2C terputus) |
| **GPS TX -> RX2 ESP32** | GPIO 16 | UART2 Hardware Serial (9600 bps) |
| **GPS RX <- TX2 ESP32** | GPIO 17 | UART2 Hardware Serial |
| **Buzzer Alarm 1** | GPIO 18 | Active-HIGH (0V=Mati, 3.3V=Bunyi) |
| **Buzzer Alarm 2** | GPIO 19 | Active-HIGH (0V=Mati, 3.3V=Bunyi) |
| **LED RGB (Merah)** | GPIO 25 | Indikator Status Bahaya |
| **LED RGB (Hijau)** | GPIO 26 | Indikator Status Aman |
| **LED RGB (Biru)** | GPIO 27 | Indikator Standby |
| **Push Button (Mute)** | GPIO 13 | INPUT_PULLUP ke GND (Snooze 5 Menit) |

### Node 2: Display Dalam (Indoor Station)
| Komponen | Pin ESP32 | Keterangan |
|---|---|---|
| **LCD 16x2 I2C SDA** | GPIO 21 | Bus I2C Data (Auto-detect 0x27 / 0x3F) |
| **LCD 16x2 I2C SCL** | GPIO 22 | Bus I2C Clock |
| **LCD 16x2 VCC & GND** | 5V & GND | Daya modul LCD I2C |
| **Buzzer Alarm 1** | GPIO 18 | Active-HIGH (0V=Mati, 3.3V=Bunyi) |
| **Buzzer Alarm 2** | GPIO 19 | Active-HIGH (0V=Mati, 3.3V=Bunyi) |
| **LED RGB (Merah)** | GPIO 25 | Indikator Bahaya |
| **LED RGB (Hijau)** | GPIO 26 | Indikator Aman |
| **LED RGB (Biru)** | GPIO 27 | Indikator Mencari Sinyal Cloud |
| **Push Button (Mute)** | GPIO 13 | INPUT_PULLUP ke GND (Snooze 5 Menit) |
