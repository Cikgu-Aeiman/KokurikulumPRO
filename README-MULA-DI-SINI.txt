# KOKURIKULUM PRO – Pakej Portal PWA

Pakej ini mengandungi portal utama dan empat fail HTML asal yang disalin tanpa mengubah kandungan fail modul.

## Kandungan
- `index.html` – dashboard/pintu masuk.
- `modules/carian-murid.html` – sistem carian asal.
- `modules/kehadiran.html` – sistem kehadiran asal.
- `modules/laporan-mingguan.html` – sistem laporan asal.
- `modules/pajsk.html` – sistem PAJSK asal.
- `manifest.json`, `service-worker.js`, `icons/` – fail PWA.
- `firebase.json` – konfigurasi Firebase Hosting.

## Penting sebelum penerbitan
1. Buat salinan sandaran semua Google Sheets dan Apps Script.
2. Uji setiap modul dan semua fungsi baca/simpan/cetak/muat naik gambar.
3. Semak akses CSV Google Sheets, kebenaran Apps Script dan perkongsian Google Drive. Jangan anggap pautan CSV atau Web App sebagai sistem log masuk.
4. Portal ini belum mempunyai log masuk berpusat. Jangan edarkan kepada semua pengguna sehingga akses data murid disemak dan dikawal.
5. PWA tidak menyimpan data Google Sheets secara offline. Modul dan panggilan Google/API dikecualikan daripada cache supaya data tidak tersangkut pada salinan lama.

## Uji secara setempat
PWA memerlukan HTTPS atau localhost. Dari folder projek, jalankan pelayan web tempatan, contohnya:
`python -m http.server 8000`
Kemudian buka `http://localhost:8000`.

## Terbitkan ke Firebase Hosting
1. Pasang Firebase CLI: `npm install -g firebase-tools`
2. Log masuk: `firebase login`
3. Dari folder projek, jalankan `firebase init hosting`
   - Pilih projek Firebase yang betul.
   - Public directory: `.` (titik)
   - Configure as single-page app: `No`
   - Overwrite `index.html`: `No`
   - Jika CLI meminta menulis `firebase.json`, kekalkan konfigurasi sedia ada atau gabungkan tetapan.
4. Jalankan `firebase deploy --only hosting`
5. Buka URL Hosting yang diberikan dan uji semua empat modul.

Nota: `firebase.json` dalam pakej ini telah disediakan untuk hosting fail statik. Firebase project ID dan akaun Google perlu ditetapkan oleh pemilik projek sendiri.
\n\nLOGO RASMI SEKOLAH\nDashboard dan ikon aplikasi kini menggunakan logo rasmi SK Serkam yang dibekalkan.\n