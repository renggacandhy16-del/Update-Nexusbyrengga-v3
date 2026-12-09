# NEXUS CAM PRO AI — Public Web/PWA Release

Versi ini mempertahankan tampilan aplikasi yang Anda kirim. Perbaikan berfokus pada izin kamera/sensor, alur perekaman, pesan status yang lebih akurat, dan dukungan instalasi PWA.

## Fitur dan batas kemampuan
- Kamera depan/belakang melalui browser pada HTTPS.
- Preview dengan crop stabilisasi digital berbasis orientasi perangkat jika sensor diizinkan. Ini bukan OIS/gimbal dan efektivitasnya bergantung sensor/browser.
- Color grading preview dan hasil tangkapan melalui canvas.
- Pilihan target 24/30/60 FPS. FPS hasil rekaman tidak dapat dijamin: bergantung kamera, refresh layar, browser, dan encoder perangkat.
- Resolusi file hasil kamera web mengikuti resolusi preview/browser; label 4K/10-bit/LOG bukan jaminan sensor merekam format tersebut.
- Penyimpanan dan berbagi file mengikuti dukungan browser/Android.
- PWA dapat dipasang dari Chrome setelah situs diterbitkan melalui HTTPS. Kerangka aplikasi tersimpan offline; akses kamera tetap memerlukan izin dan kamera aktif.

## Uji lokal
Buka melalui server lokal (bukan `file://`) karena kamera memerlukan secure context:
```bash
python -m http.server 8000
```
Untuk kamera pada ponsel, gunakan hosting HTTPS.

## Publikasi gratis melalui GitHub Pages
1. Buat repository GitHub baru, misalnya `nexus-cam-pro-ai`.
2. Unggah seluruh isi folder ZIP ini ke root repository.
3. Buka **Settings → Pages** dan pilih **GitHub Actions** sebagai Build and deployment source.
4. Workflow `Deploy to GitHub Pages` akan menerbitkan situs. Jika workflow tidak berjalan otomatis, buka tab Actions dan jalankan workflow.
5. Setelah selesai, alamat situs berbentuk `https://USERNAME.github.io/REPOSITORY/`.
6. Buka alamat itu di Chrome Android → menu ⋮ → **Install app** atau **Tambahkan ke layar utama**.

## Catatan
Paket ini adalah aplikasi web/PWA, bukan APK Android native. PWA bisa diakses publik melalui tautan HTTPS dan dipasang dari Chrome. APK native membutuhkan proyek Android/Capacitor, pengujian izin kamera pada perangkat, serta proses penandatanganan rilis tersendiri.
