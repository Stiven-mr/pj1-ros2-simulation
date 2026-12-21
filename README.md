# Project 1 – ROS 2 Autonomous Robot Simulation

## 1. Deskripsi Project

Project ini merupakan pengembangan simulasi robot otonom menggunakan ROS 2 Jazzy dan Gazebo Harmonic. Robot dirancang untuk bergerak di lingkungan simulasi, menerima informasi dari sensor kamera, mengenali objek berdasarkan warna dan bentuk, serta menjalankan navigasi secara otomatis.

Project ini dibuat sebagai bagian dari kegiatan pembelajaran dan pengembangan sistem robotika.

## 2. Tujuan Project

1. Mengimplementasikan ROS 2 sebagai middleware komunikasi robot.
2. Membuat model robot menggunakan URDF dan Xacro.
3. Menjalankan simulasi robot pada Gazebo Harmonic.
4. Mengintegrasikan kamera dan IMU pada model robot.
5. Mengembangkan sistem pengolahan citra untuk mengenali objek.
6. Mengimplementasikan odometri dan navigasi robot.

## 3. Teknologi yang Digunakan

- Ubuntu 24.04 LTS
- ROS 2 Jazzy
- Gazebo Harmonic
- Python 3
- RViz2
- URDF / Xacro
- OpenCV
- NumPy
- ROS-Gazebo Bridge

## 4. Lingkungan Simulasi

Robot yang digunakan merupakan robot beroda dengan sistem penggerak differential drive.

Lingkungan simulasi memiliki beberapa objek yang digunakan untuk pengujian deteksi visual, yaitu:

- Bola merah
- Bola hijau
- Kotak biru
- Kotak hijau

Robot dilengkapi dengan kamera dan IMU untuk mendukung proses pengamatan lingkungan dan navigasi.

## 5. Arsitektur Sistem

Sistem terdiri dari beberapa komponen utama:

### A. Robot Description
Berisi model fisik robot, konfigurasi roda, sensor, kamera, IMU, serta parameter simulasi dalam format URDF/Xacro.

### B. Gazebo Simulation
Digunakan untuk menjalankan simulasi robot dan lingkungan pengujian.

### C. Encoder Odometry
Node ROS 2 yang menangani informasi odometri robot.

### D. Vision Node
Node yang menangani pemrosesan citra kamera untuk mendukung pengenalan objek.

### E. Navigator
Node yang menangani proses navigasi robot berdasarkan informasi yang tersedia dari sistem.

## 6. Struktur Repository

```text
pj1/
├── README.md
├── .gitignore
├── camera_view.py
├── jalankan_pj1.sh
└── src/
    ├── pj1_control/
    │   └── pj1_control/
    │       ├── encoder_odometry.py
    │       ├── field_layout.py
    │       ├── follower.py
    │       ├── geometry.py
    │       ├── nav_core.py
    │       ├── navigator.py
    │       └── vision_node.py
    ├── pj1_description/
    │   ├── meshes/
    │   ├── rviz/
    │   └── urdf/
    └── pj1_gazebo/
        ├── launch/
        ├── tools/
        └── worlds/
```

## 7. Dokumentasi Visual

### 7.1 Lingkungan Simulasi Gazebo dan Visualisasi RViz2

Gambar berikut memperlihatkan lingkungan simulasi robot dan objek pengujian pada Gazebo Harmonic serta visualisasi robot melalui RViz2. Hasil pengujian kamera yang berhasil ditampilkan didokumentasikan pada bagian 7.2.

![Simulasi Gazebo, RViz2, dan Kamera](docs/screenshots/simulasi-gazebo-rviz-camera.png)

**Keterangan:**
- Gazebo Harmonic digunakan untuk menjalankan lingkungan simulasi dan objek pengujian.
- RViz2 digunakan untuk memvisualisasikan model robot dan informasi odometri.
- Hasil tampilan kamera yang berhasil dapat dilihat pada bagian 7.2.

### 7.2 Hasil Pengujian Kamera

Berikut merupakan hasil pengujian simulasi Gazebo Harmonic dengan kamera yang berhasil menampilkan objek pada lingkungan simulasi.

![Hasil Pengujian Kamera](docs/screenshots/simulasi-gazebo-kamera-berhasil.png)


---

### 7.3 Hasil Pengujian Pengambilan Objek

Dokumentasi berikut memperlihatkan proses pengambilan objek berdasarkan informasi visual dari kamera.

![Proses Capture Biru](docs/screenshots/hasil-capture-biru.png)

![Hasil Capture Biru dan Hijau](docs/screenshots/hasil-capture-biru-hijau.png)

### 7.4 Video Demonstrasi

Video berikut memperlihatkan proses simulasi robot, navigasi otomatis, pengamatan kamera, dan hasil pengambilan objek.

[▶ Lihat Video Demonstrasi Project 1](videos/demo-pj1.mp4)

### 7.3 Video Demonstrasi

Video berikut memperlihatkan demonstrasi simulasi robot PJ1 menggunakan Gazebo Harmonic, navigasi otomatis, dan pemrosesan kamera.

[▶ Tonton Video Demonstrasi Project 1](docs/videos/demo-pj1.webm)


## 8. Deskripsi File

| File | Fungsi |
|---|---|
| `encoder_odometry.py` | Mengolah joint states dan IMU untuk menghasilkan estimasi odometri. |
| `vision_node.py` | Memproses gambar kamera dan menghasilkan deteksi objek. |
| `navigator.py` | Mengatur navigasi dan menerbitkan perintah gerakan robot. |
| `nav_core.py` | Menangani logika navigasi dan pemetaan landmark. |
| `follower.py` | Menghitung perintah gerakan berdasarkan posisi dan waypoint. |
| `geometry.py` | Menghitung geometri dan proyeksi koordinat kamera. |
| `field_layout.py` | Menyediakan konfigurasi tata letak lapangan dan titik navigasi. |

## 9. Topik ROS 2

| Topic | Publisher | Subscriber |
|---|---|---|
| `/joint_states` | Gazebo Bridge | Encoder Odometry |
| `/imu/data` | Gazebo Bridge | Encoder Odometry, Navigator |
| `/odom` | Encoder Odometry | Navigator, Vision Node |
| `/odom_path` | Encoder Odometry | - |
| `/encoder/ticks` | Encoder Odometry | - |
| `/camera/image_raw` | Gazebo Bridge | Vision Node |
| `/vision/detections` | Vision Node | Navigator |
| `/cmd_vel` | Navigator | Gazebo Bridge |
| `/plan` | Navigator | - |
| `/nav/phase` | Navigator | Vision Node |
| `/capture/request` | Navigator | Vision Node |
| `/capture/targets` | Navigator | Vision Node |
| `/camera/annotated` | Vision Node | - |
| `/capture/last` | Vision Node | - |
| `/capture/status` | Vision Node | - |
| `/capture_markers` | Vision Node | - |

## 10. Instalasi dan Build

**Requirements:** Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic, Python 3, and Colcon.

```bash
source /opt/ros/jazzy/setup.bash
cd ~/pj1
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## 11. Cara Menjalankan

```bash
cd ~/pj1
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch pj1_gazebo sim.launch.py
```

Argumen Peluncuran:

| Argument | Default | Fungsi |
|---|---|---|
| `autonomous` | `true` | Mengaktifkan navigasi otomatis. |
| `rviz` | `true` | Membuka RViz2. |
| `camera_viewer` | `true` | Membuka tampilan kamera. |

## 12. Pemecahan Masalah

| Permasalahan | Pemeriksaan |
|---|---|
| Package tidak ditemukan | Build workspace dan source `install/setup.bash`. |
| Robot tidak muncul | Periksa Gazebo dan proses spawn robot. |
| Kamera tidak tampil | Periksa `/camera/image_raw` dan ROS-Gazebo Bridge. |
| RViz tidak menampilkan robot | Periksa `robot_state_publisher` dan TF. |
| Robot tidak bergerak otomatis | Pastikan `autonomous:=true` dan Navigator berjalan. |

## 13. Batasan Proyek

1. Pengujian dilakukan menggunakan simulasi Gazebo Harmonic.
2. Belum dilakukan implementasi pada robot fisik.
3. Deteksi objek dipengaruhi kondisi visual dan konfigurasi kamera.
4. Pengujian terbatas pada lingkungan simulasi yang digunakan.

## 14. Identitas Pengembang

**Stiven Rain Heart**<br>
Robotics Engineering<br>
Politeknik Negeri Batam

GitHub: [Stiven-mr](https://github.com/Stiven-mr)


## 15. Diagram Arsitektur Sistem

```mermaid
flowchart TD
 A[Gazebo Harmonic] --> B[Robot dan Sensor]
 B --> C[Kamera]
 B --> D[Joint States dan IMU]
 C --> E[Vision Node]
 D --> F[Encoder Odometry]
 E --> G[Deteksi Objek]
 F --> H[Odometri]
 G --> I[Navigator]
 H --> I
 I --> J[cmd_vel]
 J --> K[Gazebo Bridge]
 K --> A
```

## 16. Diagram Alur Kerja Robot

```mermaid
flowchart TD
 A([Mulai]) --> B[Inisialisasi Robot]
 B --> C[Ambil Data Sensor]
 C --> D[Vision Node dan Encoder Odometry]
 D --> E[Navigator Menerima Data]
 E --> F[Hitung Perintah Gerak]
 F --> G[Publikasikan cmd_vel]
 G --> H[Robot Bergerak di Gazebo]
 H --> C
```
