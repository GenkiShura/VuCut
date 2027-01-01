# VuCut

Editor video Android dan Windows berbahasa Indonesia, tanpa watermark dan
tanpa wajib login. Fokus pertama: APK Android.

VuCut adalah fork dari [CanCut](https://github.com/thumanggors/cancut)
karya Vexana Digital, dilisensikan GPL-3.0 — sama seperti aslinya.
Lihat [FORK.md](FORK.md) untuk asal-usul dan perubahan fork ini,
serta [LICENSE](LICENSE) dan [LISENSI.md](LISENSI.md) untuk lisensinya.

## Fitur (dari CanCut)

- Timeline multi-track, keyframe, kurva kecepatan, pelacakan objek
- 120 efek, 118 filter, 106 transisi, color wheels, HSL, LUT `.cube`
- Subtitle otomatis di perangkat, 52 gaya, impor/ekspor SRT
- Hapus latar tanpa green screen, retouch wajah, auto-reframing
- 72 musik dan 71 efek suara bawaan
- Agent AI opsional dengan layanan pilihan pengguna sendiri
- Ekspor 480p sampai 8K, MP4/MOV, H.264/HEVC

## Build APK

Workflow **Build APK VuCut** di tab Actions membangun APK Android
(arm64, Android 10 ke atas) dan menyimpannya sebagai artefak `vucut-apk`.
Bahan binary (FFmpeg, whisper, model) dan aset gambar diambil dari rilis
CanCut asli saat build, karena file binary tidak ada di repo ini.

## Status

Baru fork, masih tahap awal: kunci tanda
tangan APK masih sementara (update berikutnya perlu uninstall dulu).
