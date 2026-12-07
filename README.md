# PID Water Heater Dashboard — One Page

Dashboard satu halaman (desktop & mobile) untuk alat pemanas air PID ESP32 lewat broker iotku.org (WebSocket Secure).

## Deploy GitHub Pages
1. Unggah `index.html` ke root repository, commit ke branch `main`.
2. Settings → Pages → branch `main`, folder `/(root)`.
3. Buka URL GitHub Pages, isi **Passkey**, klik **Hubungkan**. (Passkey tidak disimpan di kode.)

## Protokol (harus sama dengan IoT.h di firmware)
- Telemetri `00848` (dashboard hanya membaca): `D#n;suhu;sp;err;out;on;kp;ki;kd;ts;rssi;uptime;alarm`
  (field `alarm` opsional: 0 normal, 1 sensor tidak terbaca, 2 suhu berlebih)
- Perintah `00849`: `C#n:PWR=1|0`, `C#n:SP=65.5`, `C#n:PID=kp,ki,kd,ts`
  → alat membalas `S#<perintah>` (ACK) atau `N#<perintah>` (ditolak)

## Fitur
- Perintah QoS 1: ACK dicocokkan dengan perintah aktif, timeout 3 detik, retry maksimal 3 kali, latensi ACK (ms) dicatat.
- Telemetri QoS 0: celah nomor `D#n` dihitung sebagai data hilang (uji putus WiFi).
- Status alat ONLINE/OFFLINE (tanpa telemetri > 4 detik), koneksi ulang otomatis, banner alarm pengaman.
- Grafik, ekspor CSV, tombol reset statistik untuk tiap percobaan uji.
