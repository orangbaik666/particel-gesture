# Gesture-Based Real-Time Interactive 3D Particle System v4.0 (Saturn Update)

Aplikasi web satu halaman (Single-Page Application) super interaktif yang menggabungkan deteksi gestur dua tangan (Dual-Hand Tracking) secara real-time dengan komputasi rendering partikel 3D berbasis GPU. Sistem ini mampu merender dan menganimasikan hingga **100.000 partikel** secara *smooth* pada 60 FPS murni langsung di dalam browser.

## 🚀 Fitur Utama & Pembaruan v4.0

- **Dual-Hand Kinetic Control (Baru!):** Sistem kini melacak kedua tangan secara terpisah. Tangan kanan berfungsi sebagai sakelar pengubah geometri (Shape Switcher), sementara tangan kiri bertindak sebagai pengendali rotasi ruang 3D (Kinetic Rotation).
- **7-Shape GPU Morphing (Diperbarui!):** Penambahan bentuk matematis baru (Planet Saturnus beserta sabuk cincinnya) serta generator rasterisasi Canvas 2D untuk memetakan teks dan emoji ke dalam bentuk partikel. Interpolasi perubahan bentuk dihitung murni di sisi GPU menggunakan Custom Vertex Shader.
- **Dynamic Scaling & Expansions:** Interaksi ukuran yang responsif berdasarkan jarak Euclidean dari kerangka tangan kanan. Jarak jari yang melebar akan memicu ekspansi partikel, dan mencubit akan memicu kontraksi.
- **Glassmorphism HUD UI:** Antarmuka panel kontrol modern dan futuristik berbasis Tailwind CSS lengkap dengan indikator status webcam real-time dan Color Picker dinamis.
- **Custom Shader Anti-Aliasing:** Titik partikel diubah menjadi lingkaran *glow* kosmik yang halus sempurna menggunakan perhitungan matematis di Fragment Shader tanpa memuat aset gambar/tekstur eksternal.

## 🛠️ Tech Stack

- **Core:** HTML5, CSS3, JavaScript (ES6+)
- **3D Engine:** [Three.js](https://threejs.org/) (WebGL)
- **Computer Vision:** [Google MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via CDN)

## 🖐️ Panduan Gestur Tangan (Dual-Hand Framework)

Sistem membaca pola jari tangan Anda secara spesifik untuk memicu transformasi partikel dan rotasi:

### 1. Tangan Kanan (Geometri & Ukuran)
| Gestur Tangan | Pola 3D Aktif | Deskripsi Visual |
| :--- | :--- | :--- |
| **Hanya Telunjuk Tegak** (☝️) | `Cosmic Sphere` | Bola kosmik standar (Default) |
| **Pose V / Peace** (✌️) | `Torus Geometry` | Cincin donat 3D yang melingkar |
| **Semua Jari Terbuka** (🖐️) | `Flow Field Wave` | Gelombang sinus dinamis berombak |
| **Mengepal (Fist)** (✊) | `Cube Grid Matrix` | Struktur kotak matriks kaku dan teratur |
| **Bentuk C / Oke** (👌) | `I ♥ YOU` | Teks tipografis romantis dengan ukuran proporsional |
| **Hanya Jari Tengah** (🖕) | `The Rebel` | Bentuk emoji ikonik berukuran besar nan estetik |
| **Jempol Mendongak** (👍) | `Lord Saturn Rings` |  Bola planet padat yang dikelilingi sabuk cincin kosmik |
| **pose metal** (🤘) | `partikel atom` | **(Baru!)** Kumpulan partikel padat di tengah yang bergetar sedikit (efek kuantum). |

> 💡 **Pinch to Scale (Kontrol Ukuran):** Gunakan jarak antara ujung **Ibu Jari** dan **Jari Telunjuk** tangan kanan untuk memperbesar atau memperkecil skala geometris partikel di ruang 3D secara langsung.

### 2. Tangan Kiri (Rotasi Kinetik)
* **Cubit & Geser (Pinch & Drag):** Tempelkan ujung ibu jari dan telunjuk tangan kiri Anda untuk mengunci (*LOCK*) sumbu rotasi, lalu geser ke segala arah untuk memutar objek partikel 3D secara bebas di ruang hampa.

## 💻 Cara Menjalankan Proyek (Local Development)

Karena aplikasi ini memerlukan akses Webcam (dan menggunakan modul ES6/WebGL), browser modern mensyaratkan aplikasi berjalan di atas server lokal (HTTP/HTTPS), bukan melalui protokol file lokal (`file:///`).

### Menggunakan Visual Studio Code (Rekomendasi)
1. Buka folder proyek ini di VS Code.
2. Instal ekstensi **Live Server** (oleh Ritwick Dey).
3. Buka file `index.html`.
4. Klik tombol **"Go Live"** di pojok kanan bawah editor.
5. Browser akan terbuka otomatis di alamat `http://127.0.0.1:5500`.
6. Izinkan (*Allow*) akses kamera pada pop-up browser.

### Menggunakan Python Terminal
Jika Anda telah menginstal Python di perangkat Anda, buka terminal/command prompt di dalam direktori proyek ini dan jalankan:
```bash
# Untuk Python 3.x
python -m http.server 8000