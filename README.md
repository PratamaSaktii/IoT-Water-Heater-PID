# PID Water Heater — Application Layer Dashboard

Dashboard statis untuk GitHub Pages, disesuaikan dengan `IoT.h` pada proyek `KONTROL_SUHU_PID_IoT`.

## Berkas
- `index.html`: dashboard lengkap; tidak memerlukan build step atau library eksternal.

## Protokol yang dipakai
Dari firmware `IoT.h`:
- Broker: `iotku.org`, TLS/WSS port 443.
- Telemetri ESP32: ID `00848`, firmware menghubungkan WSS dengan `is_device=1` dan mengirim payload teks `D#seq;suhu;sp;err;out;on;kp;ki;kd;ts;rssi;uptime`.
- Perintah ESP32: ID `00849`, firmware menghubungkan WSS dengan `is_device=0`, menerima JSON broker berisi `idsensor` dan `nilai`, lalu memproses `C#seq:PWR=1`, `C#seq:PWR=0`, `C#seq:SP=65.5`, atau `C#seq:PID=kp,ki,kd,ts`. Firmware mengirim balasan `S#...` atau `N#...`.
- Dashboard menggunakan asumsi peran kebalikan: menerima telemetri ID `00848` dengan `is_device=0`; mengirim perintah pada ID `00849` dengan `is_device=1`. Asumsi inversi peran ini mengikuti komentar pola publish/subscribe pada firmware, tetapi harus diverifikasi pada broker iotku.org karena file proyek tidak menyertakan spesifikasi server.

## Deploy ke GitHub Pages
1. Buat repository GitHub baru, misalnya `pid-water-heater-dashboard`.
2. Unggah `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/(root)`, lalu **Save**.
6. Tunggu proses publikasi selesai dan buka URL Pages yang ditampilkan GitHub.
7. Masukkan host `iotku.org`, port `443`, dan passkey broker di dashboard, lalu tekan **Hubungkan**.

## Pengujian
1. Pastikan ESP32 menyala, terhubung Wi-Fi, dan log Serial Monitor menunjukkan telemetri dikirim.
2. Buka dashboard melalui HTTPS. Masukkan passkey lalu tekan Hubungkan.
3. Periksa kedua status WSS. Telemetri seharusnya diperbarui kira-kira setiap 2 detik.
4. Uji ON dan OFF, kemudian periksa ACK/NACK di log dashboard dan Serial Monitor. Pastikan status berubah di telemetri.
5. Ubah setpoint dengan nilai valid, misalnya 45.0 °C; cek nilai yang dilaporkan balik oleh telemetri.
6. Uji parameter PID dalam rentang yang diterima firmware: Kp/Ki/Kd 0–999 dan Ts 20–9999 ms.
7. Uji nilai di luar batas; dashboard harus menolak sebelum mengirim.
8. Jika WSS tidak tersambung, periksa Console/Network browser, endpoint/path, validitas TLS, passkey, serta apakah broker mengizinkan koneksi browser dari origin GitHub Pages.

## Catatan keamanan dan batasan
- Jangan menaruh passkey di kode sumber/repository. Dashboard meminta passkey saat dijalankan, tetapi kredensial yang dimasukkan tetap dapat terlihat oleh pengguna browser dan dikirim sebagai query URL ke broker.
- GitHub Pages hanya meng-host file statis. Ia tidak menyediakan proxy rahasia. Untuk passkey yang harus dirahasiakan dari pengguna, dibutuhkan backend/proxy yang dikendalikan sendiri dan konfigurasi broker yang sesuai.
- Browser tidak dapat memaksa broker mendukung WebSocket subprotocol atau format tertentu. Jika role `is_device` berbeda dari asumsi di atas, sesuaikan berdasarkan dokumentasi broker.
- Kendali pemanas bertegangan listrik harus tetap memakai proteksi fisik dan diawasi; dashboard bukan fitur keselamatan.
