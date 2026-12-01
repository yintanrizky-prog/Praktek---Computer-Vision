# AI Workout Duel — Multi-Exercise Challenge

Aplikasi web latihan kebugaran real-time berbasis **MediaPipe Pose** dan **PeerJS** untuk mode **Solo** maupun **Multiplayer Room**.

## Fitur Utama
- **5 Jenis Gerakan**: Squat, Push-Up, Jumping Jack, Sit-Up / Crunch, dan Lunge.
- **Pilihan Durasi**: 15, 30, 45, 60, dan 90 detik.
- **Sisi Pantau Fleksibel**: Otomatis, Depan, Kiri, dan Kanan.
- **Multiplayer Room (PeerJS)**: Buat room dengan kode acak, gabung room lawan, sinkronisasi mulai duel, dan pantau skor serta selisih repetisi secara langsung.
- **Panduan & Hitung Mundur**: Animasi panduan gerakan, hitung mundur persiapan 7 detik, visualisasi sudut sendi pada kamera, serta rekap hasil di akhir sesi.

## Struktur Proyek
- `index.html` — Struktur antarmuka kontrol, skor, timer, dan kanvas kamera.
- `style.css` — Tata letak responsif dan tema tampilan aplikasi.
- `script.js` — Logika deteksi pose MediaPipe, perhitungan sudut & repetisi, timer, serta koneksi PeerJS.

## Cara Menjalankan
1. Buka folder proyek di VS Code lalu jalankan lewat **Live Server**, atau *upload* ke *repository* dan aktifkan **GitHub Pages**.
2. Izinkan akses **kamera** di browser saat diminta.
3. Masukkan nama, pilih gerakan, durasi, dan sisi pantau, lalu klik **Mulai Solo (7s)** atau **Buat Room**.

## Catatan Penggunaan
- Memerlukan koneksi internet untuk memuat MediaPipe Tasks Vision, model Pose Landmarker, dan library PeerJS.
- Pastikan pencahayaan cukup dan posisi tubuh terlihat jelas di frame kamera agar deteksi sudut sendi optimal.
