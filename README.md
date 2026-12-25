# AWD OS 🚀

**Mengubah Perangkat Android Root Menjadi Router, Transparent Proxy & Edge Server Mandiri**

**AWD OS** adalah modifikasi sistem berbentuk modul **Magisk / KernelSU / APatch** dengan *backend* tunggal berbasis **Go (`awdos`)** yang ringan, cepat, dan berjalan otomatis saat perangkat menyala (*boot*). Seluruh fungsi router, modem seluler, *transparent proxy*, *screen mirroring*, hingga manajemen file dan terminal dikendalikan penuh melalui **WebUI modern** (Tailwind CSS + Glassmorphic Adaptive Dark/Light Theme) langsung dari peramban perangkat mana pun di jaringan lokal maupun jarak jauh.

---

## 📸 Pratinjau Antarmuka & Fitur Unggulan

### 1. Adaptive Glassmorphic Dashboard & Real-Time Telemetry
Pemantauan menyeluruh kondisi perangkat secara *real-time*: beban per-core CPU, penggunaan RAM & ZRAM/Swap, penyimpanan & pembersih *junk/cache*, suhu & voltase baterai, hingga kualitas sinyal seluler 4G/5G (**RSRP, RSRQ, SINR, RSSI**) lengkap dengan dukungan penuh tema **Dark Mode** & **Light Mode**.

| Dark Mode | Light Mode |
| :---: | :---: |
| ![AWD OS Overview Dark](docs/screenshots/dashboard-overview-dark.png) | ![AWD OS Overview Light](docs/screenshots/dashboard-overview-light.png) |

---

### 2. ZenGoBox & Box For Root — Built-in Transparent Proxy Engine
Manajer *tunneling* terintegrasi yang mendukung core **sing-box** dan **Mihomo/Clash** dengan pemilihan mode *routing* otomatis (**Hybrid eBPF cgroup2 / TPROXY / Redirect**), konverter akun instan (VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC) ke grup multi-region, *per-app proxy* (blacklist/whitelist), editor YAML/JSON bawaan, serta terminal log langsung.

![ZenGoBox Transparent Proxy](docs/screenshots/zengobox-proxy.png)

---

### 3. Scrcpy Web Mirroring (Hardware-Accelerated WebCodecs)
*Screen & audio mirroring* latensi rendah langsung di browser **tanpa instalasi aplikasi tambahan di PC/klien**, ditenagai `scrcpy-server` v5.0.1 di atas *single-origin WebSocket bridge* (`/ws/scrcpy`):
- **WebCodecs Native H.264 Decoder** (otomatis aktif melalui listener HTTPS `:443` *self-signed* bawaan) dengan *fallback* otomatis ke JMuxer/MSE.
- Kontrol sentuh, *mouse wheel scroll*, input *keyboard* PC, *clipboard paste* teks ke HP, dan overlay statistik nyata (FPS, bitrate, resolusi, *frame drop*).
- Mode **Layar HP Mati** (*physical panel power-off* via `SurfaceControl`) untuk menghemat baterai & menjaga suhu perangkat tetap dingin saat *mirroring* panjang.

![Scrcpy Web Mirroring](docs/screenshots/scrcpy-mirroring.jpg)

---

### 4. Wireless Hotspot Manager & AWD SoftAp (QoS Limiter)
Terintegrasi dengan modul pendamping LSPosed **AWD SoftAp** untuk memodifikasi jaringan *tethering* Android secara dinamis **tanpa reboot**:
- Ubah **SSID & Password Hotspot** serta kustomisasi **IP Gateway** per antarmuka (`WiFi 192.168.8.1`, USB, Bluetooth, Ethernet) secara instan.
- **Data & Bandwidth Limiter (`tc` HTB QoS)**: batasi kecepatan *download/upload* secara global maupun spesifik per perangkat klien yang terhubung.

![Wireless Hotspot & Bandwidth Limiter](docs/screenshots/wireless-hotspot.png)

---

### 5. Dual-Pane Advanced File Manager & Web Terminal
Pengelola berkas sistem (*root* & penyimpanan internal) berpanel ganda (*dual-pane*) dengan navigasi *breadcrumb*, manajemen izin berkas (`chmod`), ekstraksi arsip (`.zip`, `.tar.gz`), **CodeMirror Editor** terintegrasi, serta **Web Terminal (`xterm.js` PTY + `tmux`)** penuh langsung di browser.

![Dual-Pane File Manager](docs/screenshots/file-manager.png)

| CPU & Thermal Telemetry | Web Terminal (`xterm.js` PTY) |
| :---: | :---: |
| ![CPU & Thermal Monitor](docs/screenshots/cpu-monitor.png) | ![Web Terminal](docs/screenshots/web-terminal.png) |

---

## 🧩 Daftar Modul & Peralatan Lengkap

| Kategori | Fitur yang Tersedia |
| :--- | :--- |
| **VPN & Proxies** | **ZenGoBox** (`sing-box` / `Mihomo`, Hybrid eBPF & TPROXY), **Box For Root (BFR)**, **Tailscale Mesh VPN** (kontrol daemon & login QR/URL langsung dari WebUI). |
| **Network & Modem** | **Wireless & Hotspot Manager**, **SIM Configuration & Data Switcher**, **TTL Tweaks** (`iptables` mangle), **IP Hunter & Airplane Mode Auto-Toggle**, **Interface Monitor**, **Traffic Analytics (`vnStat`)**. |
| **Device & System Tools** | **Scrcpy Web Mirroring**, **Dual-Pane File Manager**, **Web Terminal** (`xterm.js` PTY WebSocket), **SMS Viewer**, **APK Manager**, **Startup & Daemon Controller**, **Power Manager** (Reboot, Shutdown, Recovery, Fastboot). |
| **Root & Ekstensi** | **Magisk Manager** & **KernelSU Manager** (kelola modul, SU Profile, log, dan pasang `.zip` dari browser), **External Plugin Manager** (instalasi paket plugin `.awpk` saat *runtime*), serta **In-App OTA Updater**. |

---

## ⚙️ Arsitektur Ringkas

- **Single Binary Backend (`awdos`)**: Ditulis dalam **Go**, melayani HTTP + HTTPS (`:443` dengan sertifikat TLS *self-signed* yang beregenerasi otomatis mengikuti IP perangkat), WebSocket PTY Terminal (`/ws/terminal`), dan WebSocket Scrcpy Bridge (`/ws/scrcpy`) di balik autentikasi sesi terenkripsi.
- **Embedded Native Helpers**: Helper Java CLI Android (`app_process` DEX untuk Sinyal, SMS, Hotspot/WiFi, Senter, SIM Data Switch, APK Manager, dan `scrcpy-server`) di-*embed* langsung ke dalam biner Go dan diekstrak secara dinamis saat daemon berjalan.
- **Unified Front-End**: Seluruh halaman antarmuka diseragamkan di atas `/assets/js/tailwind.js` lokal dan `/assets/css/theme-base.css` (termasuk font `Material Symbols` & `JetBrains Mono` lokal) sehingga tetap cepat dan berfungsi penuh meski perangkat sedang tanpa akses internet (*offline LAN*).

---

## 📦 Cara Instalasi (Pengguna Akhir)

### Prasyarat
- Perangkat Android (ARM64) dengan akses **Root** melalui **Magisk**, **KernelSU**, atau **APatch**.
- *(Opsional)* **LSPosed** bila ingin mengaktifkan fitur ubah IP Gateway & SSID/Password Hotspot tanpa reboot menggunakan **AWD SoftAp**.

### Langkah Pemasangan
1. Unduh paket rilis *flashable* dari repositori resmi [AWDOS-release](https://github.com/arewedaks/AWDOS-release): [`AWDOS-Release.zip`](https://github.com/arewedaks/AWDOS-release/blob/main/AWDOS-Release.zip) untuk versi stabil atau [`AWDOS-Beta.zip`](https://github.com/arewedaks/AWDOS-release/blob/main/AWDOS-Beta.zip) untuk versi beta.
2. Buka aplikasi **Magisk / KernelSU / APatch**, pilih menu **Modules → Install from storage**, lalu pilih berkas ZIP tersebut.
3. *(Opsional — Fitur Hotspot Dinamis)* Pasang APK `app-release.apk` (**AWD SoftAp**), aktifkan modulnya di **LSPosed** dengan cakupan (*scope*): `System Framework (android)`, `com.android.wifi`, dan `Network Stack Tethering`.
4. **Reboot** perangkat Android Anda.
5. Hubungkan PC/ponsel lain ke Hotspot atau jaringan LAN yang sama, lalu buka alamat IP gateway perangkat di browser (misalnya `https://192.168.8.1` atau sesuai IP LAN perangkat) dan buat akun administrator pada layar *Initial Setup*.

---

## 📦 Repositori Rilis

Repositori ini adalah hosting rilis OTA AWD OS. Paket yang tersedia:

- [`AWDOS-Release.zip`](AWDOS-Release.zip) — versi stabil
- [`AWDOS-Beta.zip`](AWDOS-Beta.zip) — versi beta

Kode sumber dan dokumentasi pengembang berada di repositori WebUI-Go.

> *Dikembangkan oleh AreweDaks.*
