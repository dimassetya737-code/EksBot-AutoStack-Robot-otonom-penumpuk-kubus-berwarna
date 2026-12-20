<div align="center">

<img src="assets/banner.svg" alt="EksBot AutoStack — robot otonom penumpuk kubus berwarna" width="100%"/>

<br/>

[![ROS](https://img.shields.io/badge/ROS-Noetic-22314E?logo=ros&logoColor=white)](http://wiki.ros.org/noetic)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-HSV%20%2B%20CSRT-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![ESP32](https://img.shields.io/badge/ESP32-Wi--Fi%20UDP%20%2B%20OTA-E7352C?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Arduino](https://img.shields.io/badge/Arduino-Nano-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Gazebo](https://img.shields.io/badge/Gazebo-11-FF6F00)](https://gazebosim.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Robot beroda diferensial yang melihat, mengejar, menjepit, dan mengangkat kubus berwarna secara otonom,**<br/>
**dikendalikan lewat Web HMI ala *drone pilot console* — dari laptop, tanpa ROS di robot fisik.**

[Demo](#-demo) · [Fitur](#-fitur-utama) · [Arsitektur](#-arsitektur) · [Mulai Cepat](#-mulai-cepat) · [Dokumentasi](#-dokumentasi-lanjutan)

</div>

---

## 📖 Tentang Proyek

**EksBot AutoStack** adalah proyek *Eksperimen Robotika II* untuk menyelesaikan tantangan **AutoStack Challenge**: sebuah robot harus **mendeteksi → mendekati → mengambil → menumpuk** kubus berwarna (🔴 merah, 🟢 hijau, 🔵 biru) di atas *stacking pad* kuning di dalam arena.

Repo ini berisi **seluruh sistem end-to-end**:

- 🧠 **Software laptop** — computer vision, autopilot, dan Web HMI (Python).
- 🔌 **Firmware robot** — ESP32-CAM, ESP32 kontroler motor, dan Arduino Nano aktuator (C++/Arduino).
- 🎮 **Simulasi Gazebo** — arena, kubus, dan robot dummy untuk uji algoritma tanpa hardware (ROS Noetic).
- 🧪 **Program uji hardware** — kontrol manual, uji kamera + LCD, dan baseline awal.

> **Satu codebase, tiga sumber kamera:** robot fisik (ESP32-CAM), simulasi Gazebo (ROS), atau webcam laptop. Cukup ganti flag `--source`.

---

## 🎬 Demo

<div align="center">

<img src="assets/demo.gif" alt="Demo pipeline vision pada footage uji robot fisik" width="90%"/>

<sub>Pipeline vision (<code>vision.py</code>) berjalan pada footage nyata dari kamera ESP32-CAM saat uji hardware (mode <b>AUTO</b>, robot mengejar objek biru).<br/>
Kiri → kanan: frame kamera · mask HSV · deteksi kontur + titik bidik.</sub>

<br/><br/>

<img src="assets/vision-pipeline.png" alt="Tahapan pipeline vision" width="90%"/>

</div>

---

## ✨ Fitur Utama

### 👁️ Vision
- **Filter warna HSV** untuk **Merah / Hijau / Biru / Kuning** dengan preset yang toleran terhadap bayangan.
- **Masked Canny** memotong celah antar-kubus yang menempel, lalu *morphology* membersihkan noise.
- **Lock-on ala rudal/drone:** klik target di video → **CSRT tracker** mengunci dan tetap mengikuti walau warna/cahaya berubah ringan.
- **Titik bidik (crosshair) yang bisa digeser** untuk mengompensasi *boresight* kamera.
- Estimasi **kecepatan & arah gerak** target untuk prediksi posisi.

### 🤖 Autopilot
- **Continuous Arc Steering** — kecepatan linear & angular dihitung **bersamaan**, sehingga robot menggelinding membentuk kurva mulus dan tidak *stall* karena gesekan statis saat putar di tempat.
- **Lead-pursuit** — mengantisipasi posisi target 0,2 detik ke depan.
- **Mode SEARCHING** — menyapu pelan ke arah terakhir target terlihat saat target hilang dari frame.
- **Auto-pickup** — saat kubus "tenggelam" di blind-spot capit: `stop → lift_down → grip_close → lift_up`.
- **Failsafe 500 ms** di firmware: motor berhenti otomatis bila sinyal putus.

### 🖥️ Web HMI (Pilot Console)
- Video **MJPEG live + HUD Canvas** (braket target, bar heading, crosshair, baterai, status mode/fase).
- **HSV Tuner live** — geser slider kalibrasi cahaya tanpa restart program.
- **Blackbox recorder** — rekam video HUD `.mp4` + telemetri `.csv` per 100 ms.
- **Audio cues** (Web Audio API): chirp saat *lock*, nada turun saat target lepas, alarm E-STOP.
- **1-klik compile & OTA flash** firmware ESP32/Nano langsung dari browser.
- Tema terang/gelap, layar penuh, animasi tombol responsif, telemetri baterai real-time.

### 📡 Komunikasi & Hardware
- **Tanpa ROS di robot fisik** — laptop bicara langsung ke ESP32 lewat **UDP JSON** (Wi-Fi).
- **OTA firmware** nirkabel via `flash_ota.py` (ESP32-CAM, ESP32-Control) + USB untuk Nano.
- Memenuhi batasan lomba: *differential drive* 2 motor, **4 servo** (kamera, 2× gripper, penyapu) + **lift stepper**.

---

## 🧩 Arsitektur

```mermaid
flowchart LR
    subgraph LAPTOP["💻 Laptop (Python)"]
        direction TB
        V["vision.py<br/>HSV + CSRT"] --> C["robot_api.py<br/>Controller + Autopilot"]
        C --> H["hmi/server.py<br/>Web HMI :8000"]
    end

    subgraph ROBOT["🤖 Robot fisik"]
        direction TB
        CAM["ESP32-CAM<br/>SoftAP 192.168.4.1<br/>MJPEG /stream"]
        CTRL["ESP32 Control<br/>192.168.4.10<br/>UDP :8888"]
        NANO["Arduino Nano<br/>4 servo + stepper lift"]
        MOT["Motor DC kiri/kanan<br/>(driver L298N)"]
        CTRL -- "UART2<br/>ACT:cam,lift,grip" --> NANO
        CTRL --> MOT
    end

    CAM -- "Wi-Fi · video" --> V
    C -- "Wi-Fi · UDP JSON" --> CTRL
    H -. "browser" .-> USER(["Operator"])

    SIM["🎮 Gazebo (ROS)<br/>/camera/image_raw · /cmd_vel"] -. "--source sim" .-> V
    C -. "/cmd_vel" .-> SIM
```

| Komponen | Peran | Lokasi |
|---|---|---|
| **`main.py`** | Orkestrator tipis: CLI, merangkai vision ↔ controller ↔ HMI | `catkin_ws/src/eksbot_simulation/scripts/` |
| **`vision.py`** | "Mata": sumber kamera (ESP/ROS/webcam), HSV, kontur, CSRT | idem |
| **`robot_api.py`** | "Tubuh & otak": driver UDP/ROS (`RobotAPI`) + autopilot state machine (`Controller`) | idem |
| **`hmi/`** | Server HTTP lokal, MJPEG streamer, REST API, UI web | `scripts/hmi/` |
| **`firmware_esp32_cam`** | Wi-Fi SoftAP `dimas-cam`, MJPEG stream, OTA | `firmware/` |
| **`firmware_esp32_control`** | Penerima UDP, driver motor PWM, jembatan UART ke Nano, ADC baterai, OTA | `firmware/` |
| **`firmware_nano_actuator`** | Servo kamera/gripper/penyapu + stepper lift | `firmware/` |

### Autopilot state machine

```mermaid
stateDiagram-v2
    [*] --> MANUAL
    MANUAL --> AUTO: tekan M / klik video (lock target)
    AUTO --> MANUAL: tekan M / SPACE (E-STOP)

    state AUTO {
        [*] --> SEARCHING
        SEARCHING --> FOLLOWING: target terkunci
        FOLLOWING --> SEARCHING: target hilang (sapu 1,5 dtk)
        FOLLOWING --> INTAKE: mendekat ke sela capit
        INTAKE --> PICKUP: kubus masuk blind-spot capit
        FOLLOWING --> PICKUP: target tenggelam di dasar frame
        PICKUP --> PICKUP: stop → lift↓ → grip → lift↑
    }
```

---

## 🚀 Mulai Cepat

> **Tidak punya robot?** Tidak masalah. Anda bisa langsung mencoba HMI + vision dengan **webcam laptop** (opsi C).

### Prasyarat

| Kebutuhan | Untuk |
|---|---|
| Python 3.8+, `opencv-contrib-python`, `numpy` | Semua mode (CSRT butuh paket *contrib*) |
| Ubuntu 20.04 + **ROS Noetic** + **Gazebo 11** | Hanya mode simulasi |
| [`arduino-cli`](https://arduino.github.io/arduino-cli/) + core `esp32:esp32` & `arduino:avr` | Hanya jika compile/flash firmware |
| Library Arduino: `ArduinoJson` (+ `ESP32Servo` untuk `hardware_tests/`) | Hanya jika compile/flash firmware |

```bash
git clone https://github.com/<username>/eksbot-autostack.git
cd eksbot-autostack
pip install numpy opencv-contrib-python
```

### C. Coba cepat dengan webcam (tanpa robot & tanpa ROS)

```bash
python3 catkin_ws/src/eksbot_simulation/scripts/main.py --source webcam
```

Browser otomatis membuka **http://localhost:8000** (Web HMI).

### A. Simulasi Gazebo

```bash
# 1) Build workspace (sekali saja)
source /opt/ros/noetic/setup.bash
cd catkin_ws/src && catkin_init_workspace && cd ..
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3 && cd ..

# 2) Terminal 1 — arena + robot + kubus
source setup_env.sh
roslaunch eksbot_simulation arena_simulation.launch

# 3) Terminal 2 — HMI & autopilot
source setup_env.sh
roslaunch eksbot_simulation modular_control.launch
```

Robot di-*spawn* di **base biru** arena; kubus merah/hijau/biru tersebar di area tengah.

### B. Robot fisik

1. **Flash firmware** (lihat [docs/HARDWARE.md](docs/HARDWARE.md) untuk wiring):
   ```bash
   python3 flash_ota.py cam --usb       # ESP32-CAM  (pertama kali via USB)
   python3 flash_ota.py control --usb   # ESP32-Control
   python3 flash_ota.py nano            # Arduino Nano (via USB)
   # setelah terhubung Wi-Fi, update berikutnya cukup nirkabel:
   python3 flash_ota.py control
   ```
2. **Nyalakan robot**, lalu sambungkan Wi-Fi laptop ke SSID **`dimas-cam`** (password default `12345678` — lihat [catatan keamanan](#-keamanan--keselamatan)).
3. **Jalankan program** (mode default = robot fisik, **tanpa ROS**):
   ```bash
   python3 catkin_ws/src/eksbot_simulation/scripts/main.py
   ```
4. Buka **http://localhost:8000**, klik kubus di video untuk *lock*, lalu tekan **`M`** untuk AUTO.

<details>
<summary><b>Opsi CLI <code>main.py</code></b></summary>

| Flag | Default | Fungsi |
|---|---|---|
| `--source {esp,sim,webcam}` | `esp` (`sim` bila dari roslaunch) | Sumber kamera & jalur perintah |
| `--esp-ip` | `192.168.4.1` | IP ESP32-CAM |
| `--control-ip` | `192.168.4.10` | IP ESP32-Control (UDP) |
| `--esp-port` | `8888` | Port UDP kontrol |
| `--stream-url` | `http://<esp-ip>/stream` | Override URL stream MJPEG |
| `--image-topic` | `/camera/image_raw` | Topik kamera ROS (mode sim) |
| `--webcam` | `0` | Indeks webcam |
| `--port` | `8000` | Port Web HMI |
| `--no-browser` | – | Jangan buka browser otomatis |
| `--gui` | – | Tampilkan juga jendela OpenCV |

</details>

---

## 🎮 Kontrol

| Tombol | Fungsi | Tombol | Fungsi |
|---|---|---|---|
| `W` `A` `S` `D` / panah | Maju · belok kiri · mundur · belok kanan | `M` | Ganti mode **MANUAL ↔ AUTO** |
| `W`+`A` dst. | Maju sambil belok (busur) | `Space` | **E-STOP** (stop, lepas lock, kembali MANUAL) |
| `J` / `K` | Gripper jepit / buka | `1` `2` `3` `4` | Target warna Merah / Hijau / Biru / Kuning |
| `U` / `I` | Lift naik / turun | **Klik video** | Lock target (CSRT) & masuk AUTO |
| `Q` / `E` | Kamera naik / turun | `R` | Batalkan target |
| `+` `-` / `]` `[` | Kecepatan 20 – 150 % | `O` | Rekam video HUD + telemetri CSV |
| `C` · `Shift`+panah | Crosshair tampil · geser 1 px | `P` | Audio feedback on/off |
| `T` · `F` | Tema terang/gelap · layar penuh | `H` / `Esc` | Legenda tombol |

---

## 🗂️ Struktur Repo

```
eksbot-autostack/
├── catkin_ws/src/eksbot_simulation/      # Paket ROS + seluruh software utama
│   ├── scripts/
│   │   ├── main.py                       #   Orkestrator (entry point)
│   │   ├── vision.py                     #   HSV + kontur + CSRT + sumber kamera
│   │   ├── robot_api.py                  #   RobotAPI (UDP/ROS) + Controller (autopilot)
│   │   ├── hmi/                          #   Web HMI: server.py + index.html
│   │   ├── generate_arena_texture.py     #   Generator tekstur spanduk arena
│   │   └── legacy/                       #   Versi awal (visionTarget.py, rosserial)
│   ├── firmware/                         #   ESP32-CAM · ESP32-Control · Arduino Nano
│   ├── launch/                           #   arena_simulation · modular_control · vision_control
│   ├── worlds/ models/ urdf/             #   Arena Gazebo, kubus RGB, robot dummy
├── hardware_tests/                       # Program uji di hardware nyata
│   ├── manual_control/                   #   Kontrol WASD langsung via Wi-Fi (tanpa kamera)
│   ├── camera_lcd/                       #   Uji ESP32-CAM + LCD
│   └── baseline_dimas/                   #   Baseline awal yang sudah berjalan
├── docs/
│   ├── HARDWARE.md                       # Wiring, pinout, jaringan, catatan kelistrikan
│   ├── TUNING.md                         # Panduan tuning HSV, EMA, steering, PWM
│   └── DEVELOPMENT_LOG.md                # Riwayat pengembangan lengkap
├── assets/                               # Banner, GIF demo, gambar pipeline
├── flash_ota.py                          # Compile + flash firmware (OTA / USB)
└── setup_env.sh                          # Setup ROS_MASTER_URI / ROS_IP + source workspace
```

---

## 📚 Dokumentasi Lanjutan

| Dokumen | Isi |
|---|---|
| 🔧 [**docs/HARDWARE.md**](docs/HARDWARE.md) | Topologi jaringan, tabel pin, protokol UDP/UART, catatan kelistrikan (UBEC, strapping pin) |
| 🎛️ [**docs/TUNING.md**](docs/TUNING.md) | Cara tuning threshold HSV, smoothing, kemudi, dan deadzone PWM motor |
| 📓 [**docs/DEVELOPMENT_LOG.md**](docs/DEVELOPMENT_LOG.md) | Log pengerjaan, keputusan desain, dan troubleshooting dari awal |
| 🏁 [hardware_tests/manual_control](hardware_tests/manual_control/README.md) | Uji motor & servo langsung tanpa kamera |

---

## 🏁 Spesifikasi Tantangan

<table>
<tr><td valign="top">

**Arena**

| Elemen | Dimensi |
|---|---|
| Spanduk total | 350 × 280 cm |
| Lingkaran luar | Ø 200 cm |
| Lingkaran dalam | Ø 160 cm |
| Lebar gerbang | 45 cm |
| Base tim | 90 × 70 cm |
| Pad stacking (kuning) | 40 × 40 cm |

</td><td valign="top">

**Batasan robot**

| Parameter | Batas |
|---|---|
| Footprint saat start | ≤ 25 × 25 cm |
| Footprint saat beroperasi | ≤ 35 × 35 cm |
| Tinggi maksimum | 45 cm |
| Massa total | ≤ 2,5 kg |
| Penggerak | *differential drive*, 2 motor |
| Servo | maksimum 4 |

</td></tr>
</table>

Kubus yang dimodelkan di simulasi: **50 × 50 × 50 mm, 30 g**, tiga warna.

---

## 🛠️ Troubleshooting Singkat

<details>
<summary><b><code>RLException: Unable to contact my own server</code></b></summary>

`ROS_IP` / `ROS_MASTER_URI` menunjuk ke IP lama. Jalankan `source setup_env.sh` di **setiap terminal** sebelum `roslaunch`.
</details>

<details>
<summary><b>Wi-Fi ESP32 tidak muncul saat terpasang di robot (normal jika dicolok USB)</b></summary>

Hampir pasti masalah daya: tegangan VIN turun setelah dioda onboard sehingga regulator 3,3 V *drop-out*. Naikkan output UBEC ke ~5,3 V atau suplai lewat port micro-USB, dan pasang kapasitor elco 470–1000 µF. Detail di [docs/HARDWARE.md](docs/HARDWARE.md#-catatan-kelistrikan).
</details>

<details>
<summary><b>Stream ESP32-CAM putus / lag / freeze</b></summary>

Pakai QVGA (320×240), `jpeg_quality` 10–12, dan jangan naikkan ke VGA lewat SoftAP (bandwidth AP ESP32 hanya ~1–2 MB/s). **Hanya satu klien** yang bisa menonton `/stream` — tutup tab browser lain sebelum menjalankan `main.py`.
</details>

<details>
<summary><b><code>cv_bridge</code> error di Python 3 (mode simulasi)</b></summary>

`cd catkin_ws && catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3`
</details>

<details>
<summary><b>Robot "mendengung" tapi tidak bergerak</b></summary>

PWM di bawah ambang gerak motor. Naikkan `MIN_PWM` di firmware (lihat [docs/TUNING.md](docs/TUNING.md#4-deadzone-pwm-motor-firmware)).
</details>

---

## 🔐 Keamanan & Keselamatan

- ⚠️ **Selalu uji pertama dengan roda robot diganjal/terangkat.**
- Tombol **`Space`** = E-STOP di HMI; firmware juga menghentikan motor otomatis setelah **500 ms** tanpa perintah.
- Wi-Fi default (`dimas-cam` / `dimas-control`, password `12345678`) hanya untuk pengembangan. **Ganti password** di `AP_PASS` / `STA_PASS` pada firmware sebelum dipakai di tempat umum.

---

## 🗺️ Ide Pengembangan Selanjutnya

- [ ] Navigasi otomatis ke **stacking pad** dan rutinitas penumpukan multi-kubus berurutan.
- [ ] Odometri dengan **wheel encoder** (infrastruktur `update_encoder_ticks` sudah ada di `RobotAPI`).
- [ ] Menambah GIF/screenshot Web HMI dan video uji penumpukan penuh.
- [ ] Unit test otomatis untuk `VisionEngine` & `Controller`.

Kontribusi dan *issue* sangat disambut! 🙌

---

## 👥 Tim

Dikerjakan oleh **Dimas** dan **Fathir** untuk mata kuliah *Eksperimen Robotika II*.

## 📄 Lisensi

Dirilis di bawah [Lisensi MIT](LICENSE).

<div align="center">
<sub>Dibuat dengan ☕, solder, dan banyak percobaan stacking yang gagal. ⭐ Beri bintang jika proyek ini membantu!</sub>
</div>
