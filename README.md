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

## 10. Dokumentasi Visual

### 10.1 Simulasi Gazebo Harmonic, RViz2, dan Kamera

Gambar berikut memperlihatkan lingkungan simulasi robot menggunakan Gazebo Harmonic, visualisasi robot dan odometri menggunakan RViz2, serta hasil tangkapan kamera melalui rqt_image_view.

![Simulasi Gazebo, RViz2, dan Kamera](docs/screenshots/simulasi-gazebo-rviz-camera.webp)

**Keterangan:**
- Gazebo Harmonic digunakan untuk menjalankan lingkungan simulasi dan objek pengujian.
- RViz2 digunakan untuk memvisualisasikan model robot dan informasi odometri.
- rqt_image_view digunakan untuk melihat gambar yang diterima dari kamera robot.

## Dokumentasi Visual

### Simulasi Gazebo Harmonic dan RViz2

Berikut merupakan dokumentasi lingkungan simulasi robot, objek yang digunakan, dan visualisasi melalui Gazebo Harmonic serta RViz2.

![Dokumentasi Simulasi Gazebo dan RViz](docs/screenshots/simulasi-gazebo-rviz-camera.webp)
