# PopBone

**URL aplikasi:** https://keyyjuya.github.io/Tubes-STM-Popbone/

> Game pemecah gelembung dengan rangka neon tangan (MediaPipe Hand Landmarker). Berjalan di browser, tanpa login.

![GIF demo](assets/demo.gif)

## Anggota dan pembagian tugas

| Nama | NIM | ID GitHub | Tugas |
|------|-----|-----------|-------|
| Kezia Adelina Tamba | 124140046 | keyyjuya | Implementasi inti (deteksi tangan, logika game), efek audio-visual, optimasi performa, pengujian, laporan & dokumentasi |
| Dintani Metha Hamdi | 124140116 | dinthamdi | Fitur jeda & keluar, pembatas kecepatan gerak tangan, review kode, pengujian |
| Naura Aziza Nurhanifa | 124140072 | (isi ID GitHub) | Desain UI/UX & palet warna, pengujian gestur, dokumentasi |

## Cara pakai

1. Buka URL aplikasi, lalu klik **Mulai Bermain**.
2. Izinkan akses **kamera** (dan **mikrofon** bila muncul permintaan). Mikrofon dipakai untuk mendeteksi tepuk; bila ditolak, game tetap jalan tanpa bonus tepuk.
3. Berdiri ±1 meter dari kamera dengan telapak tangan terlihat.
4. Sentuhkan telapak ke gelembung untuk memecahkannya. Tahan kepalan ±0,5 detik untuk skor ×2, tepuk tangan **keras** untuk combo (satu-satunya sumber combo) + gelombang emas dengan jeda 18 detik, dan buka telapak lebar dengan **jari direntangkan lalu ditahan ±0,35 detik** untuk bom. Gelembung makin cepat turun dan makin rapat seiring naiknya level (tiap 500 poin).
5. Tekan **● Rekam** untuk merekam sesi (canvas + audio) lalu **■ Stop & Unduh** untuk menyimpan file video.

Cadangan pemicu lewat keyboard (mis. mikrofon tidak tersedia): **B** = gelombang bonus, **X** = bom. Gunakan headphone agar suara musik tidak ikut terdeteksi sebagai tepuk.

## Cara menjalankan lokal

Aplikasi memakai ES module dan `getUserMedia`, jadi harus dibuka lewat server lokal (bukan `file://`):

```bash
# pilihan 1 (Python)
python -m http.server 8000

# pilihan 2 (Node)
npx serve .
```

Lalu buka `http://localhost:8000`. Koneksi internet dibutuhkan saat pertama kali memuat MediaPipe Tasks Vision, model Hand Landmarker, dan font dari CDN.

## Tabel efek dan pemicunya

| Efek | Jenis | Pemicu |
|------|-------|--------|
| Rangka neon tangan | Visual landmark | Kamera mendeteksi tangan (MediaPipe Hand Landmarker) |
| Pecah gelembung + partikel + SFX pop | Visual + audio | Telapak/tangan menyentuh gelembung |
| Bonus tepuk + combo + gelombang emas | Visual + audio | Tepuk tangan keras terdeteksi mikrofon (jeda 18 detik, combo hanya dari tepuk) |
| Skor ×2 + beat makin ramai | Visual + audio | Kepalan tangan ditahan ±0,5 detik |
| Bom memecahkan semua gelembung | Visual + audio | Telapak dibuka lebar dengan jari direntangkan & ditahan ±0,35 detik |
| Level naik, gelembung makin cepat | Visual | Setiap kelipatan 500 poin |
| Denyut tepi layar reaktif volume | Visual (audio) | Level mikrofon (AnalyserNode RMS) |


## Rancangan pipeline

```
Kamera + Mikrofon (getUserMedia)
        │
        ├──► <video> tersembunyi ──► MediaPipe Hand Landmarker (GPU, fallback CPU)
        │                                   │ 21 titik tangan / frame
        │                                   ▼
        │                          proyeksi ke koordinat canvas (cermin)
        │                                   │
        │                                   ▼
        │                    klasifikasi gestur (kepalan, telapak terbuka,
        │                    jumlah jari, rentang jari) + saringan gerak
        │                                   │
        │                                   ▼
        │                    logika game: tabrakan gelembung, skor, level,
        │                    combo, bom, pengali ×2
        │                                   │
        └──► AudioContext ──► AnalyserNode ─┴──► deteksi tepuk (RMS + onset +
                 │                                rasio frekuensi tinggi)
                 │                                   │
                 ▼                                   ▼
          synth SFX + beat musik            efek visual reaktif volume
                 │                                   │
                 └──────────────┬────────────────────┘
                                ▼
                     render canvas 2D (video + neon + partikel + HUD)
                                │
                                ├──► tampil ke layar
                                └──► MediaRecorder (canvas.captureStream + audio)
                                          │
                                          ▼
                                   unduh video bersuara
```

Alasan tiap tahap:

1. **getUserMedia dulu, sebelum memuat model.** Izin kamera/mikrofon diminta saat
   tombol Mulai diklik (bukan saat halaman dibuka) supaya browser tidak memblokir
   permintaan otomatis dan pengguna tahu konteksnya. Resolusi diminta 960×540 @30fps
   agar deteksi tangan ringan; mikrofon memakai `echoCancellation` agar musik tidak
   memicu tepuk palsu.
2. **Deteksi hanya saat ada frame video baru, diperkecil, dan dibatasi lajunya.**
   `detectForVideo` dipanggil ketika `video.currentTime` berubah, pada frame yang
   sudah diperkecil ke 480 px dan paling cepat tiap ~60 ms (`DETECT_MIN_INTERVAL_MS`),
   sehingga model tidak membebani main thread tiap frame kamera. Hasilnya
   diproyeksikan ke koordinat canvas yang sudah dicerminkan agar gerakan tangan
   terasa natural (kiri-kanan tidak terbalik).
3. **Gestur diubah menjadi sinyal boolean, bukan langsung efek.** Kepalan dan
   telapak terbuka harus *ditahan* (0,5 dtk / 0,35 dtk) dan tangan harus relatif
   diam (`motion < STABLE_MOTION_RATE`, dalam piksel/detik). Ini mencegah lambaian
   tangan memicu bom/combo secara tidak sengaja dan membuat interaksi terasa disengaja.
4. **Audio diproses di dua jalur.** `AnalyserNode` dipakai untuk mendeteksi tepuk
   (transien tajam + energi frekuensi tinggi dominan, ditolak jika banyak energi
   rendah seperti suara "whoosh") sekaligus memberi level volume untuk efek visual
   berdenyut. Semua suara disintesis Web Audio (tanpa file audio).
5. **Satu canvas menjadi sumber tampilan dan rekaman.** `canvas.captureStream(30)`
   digabung dengan `MediaStreamDestination` dari audio engine, lalu direkam
   `MediaRecorder`. Karena gambar dan suara berasal dari pipeline yang sama,
   hasil rekaman sinkron.

## Evaluasi FPS dan latensi

Angka FPS dan latensi ditampilkan langsung di kanan atas aplikasi
(`NN FPS · NN ms`). FPS dihitung dari selisih waktu antar-frame asli; latensi adalah
rata-rata waktu proses satu frame (deteksi tangan + logika + render).

| Perangkat | Browser | FPS rata-rata | Latensi |
|-----------|---------|---------------|---------|
| Windows 10/11, uji otomatis (webcam 960×540@30) | Chrome 158 | 30–40 FPS (median 32,6) | ~40–70 ms |

Target tugas = 15 FPS; hasil uji otomatis di Chrome sudah di atas target. Latensi yang
dimaksud adalah waktu proses per frame (deteksi tangan + logika + render), bukan
latensi kamera ke layar. Angka diukur otomatis (Playwright) di Chrome; pada perangkat
atau browser lain (mis. Edge) hasil dapat berbeda dan bisa dicek langsung lewat chip
`NN FPS · NN ms` di kanan atas saat bermain.

**Catatan optimasi performa.** Profiling menunjukkan deteksi tangan MediaPipe
(~21–30 ms/frame) jauh lebih mahal daripada render canvas (~4–14 ms), dan angka FPS
sempat tertahan ~21 karena deteksi dijalankan pada tiap frame kamera 960×540. Perbaikan
yang dipakai:

- Frame untuk deteksi diperkecil ke 480 px (model lebih ringan; akurasi tetap cukup
  karena landmark dinormalisasi 0..1).
- Deteksi dibatasi ~16 Hz (`DETECT_MIN_INTERVAL_MS`), bukan tiap frame kamera, sehingga
  main thread punya ruang untuk render.
- Ambang gerak diubah dari piksel/frame menjadi piksel/detik agar tidak berubah arti saat
  interval deteksi berubah.
- Gradient vignette di-cache (dibuat sekali per ukuran canvas, bukan tiap frame).

Hasil uji A/B 3 ronde: median **21 → 32,6 FPS** (~+55%) tanpa menurunkan fungsi gestur
(kepalan ×2 dan bom telapak tetap terpicu). Jika perangkat masih terasa berat, naikkan
`DETECT_MIN_INTERVAL_MS` ke 90–120 ms atau turunkan `DETECT_WIDTH` ke 384.

## Logbook mingguan

- **Minggu 1 (25–27 Nov):** menyusun kerangka proyek, memindahkan aplikasi ke root
  repo, membuat README awal, lalu mengimplementasikan inti game: capture kamera,
  deteksi tangan MediaPipe, gelembung + partikel neon, audio sintesis, dan rekaman.
- **Minggu 2 (28 Nov):** menambah combo tepuk, densitas gelembung, dan optimasi
  performa (sprite gelembung di-cache); menambah fitur jeda/keluar serta pembatas
  kecepatan tangan agar lambaian tidak memicu efek.
- **Minggu 3 (29–30 Nov):** memperbaiki pengukuran FPS, menambah pengukuran latensi dan
  efek visual reaktif volume mikrofon, melengkapi dokumentasi README, membereskan bug
  (cooldown bom via keyboard, kebocoran kamera/audio saat start gagal, key repeat), lalu
  mengoptimalkan performa deteksi (downscale 480 px + throttle ~16 Hz) dari ~21 ke ~33 FPS.

## Keterbatasan

- Membutuhkan koneksi internet saat pertama kali memuat MediaPipe Tasks Vision,
  model Hand Landmarker, dan font dari CDN.
- Deteksi tangan menurun saat cahaya redup, tangan keluar frame, atau terlalu jauh
  dari kamera; disarankan berdiri ±1 meter dengan telapak terlihat.
- Deteksi tepuk sensitif terhadap lingkungan bising; gunakan headphone agar musik
  tidak terdeteksi sebagai tepuk. Bila mikrofon ditolak, combo tepuk tidak tersedia
  (fallback tombol **B** / **X**).
- Maksimal dua tangan terdeteksi (batas `numHands: 2`), sehingga lebih dari dua orang
  tidak semuanya ikut berinteraksi.
- Format rekaman mengikuti dukungan browser (umumnya WebM; sebagian browser MP4).

## Bagian yang dibantu AI

Kerangka kode, penulisan modul, dan penyusunan teks README dibantu AI (asisten
koding). Ide interaksi, pemilihan gestur (kepalan, tepuk, telapak terbuka), aturan
combo/bom/pengali, serta rancangan pipeline ditentukan dan diverifikasi oleh kelompok.

## Sumber aset dan kode pihak lain

- MediaPipe Tasks Vision (`@mediapipe/tasks-vision`) + model Hand Landmarker dari Google MediaPipe.
- Font Orbitron & Space Grotesk dari Google Fonts.
- Seluruh suara (SFX pop, bom, bonus, beat) disintesis dengan Web Audio API, tanpa file audio eksternal.
- Palet warna antarmuka dan canvas: `#fff7e6`, `#f7c8d3`, `#b46a72`, `#a8b58a`, `#a9b7c6`, `#2d3a47` (lihat `src/palette.js`).


## Privasi

Semua pemrosesan video berjalan di browser pengguna. Video tidak diunggah ke server.
