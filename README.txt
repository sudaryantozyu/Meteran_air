APLIKASI PENCATATAN METERAN AIR

Isi:
- Aplikasi Android offline berbasis WebView.
- Data tersimpan di perangkat (localStorage).
- Mencatat angka awal dan setiap angka terbaru.
- Menghitung pemakaian berdasarkan selisih meteran.
- Riwayat pencatatan, edit, hapus.
- Ekspor/impor cadangan JSON dan ekspor CSV.

CARA MEMBUAT APK DENGAN GITHUB (HP ANDROID):
1. Buat repository baru di GitHub, misalnya: meteran-air.
2. Ekstrak ZIP ini terlebih dahulu. Unggah seluruh ISI folder Aplikasi_Meteran_Air ke repository (termasuk folder .github).
3. Pastikan file .github/workflows/build-apk.yml ikut terunggah.
4. Buka tab Actions pada repository.
5. Pilih workflow "Build APK", lalu tekan "Run workflow" jika belum berjalan otomatis.
6. Tunggu sampai proses selesai dengan tanda hijau.
7. Buka hasil workflow, bagian Artifacts, unduh "Meteran-Air-APK".
8. Ekstrak file hasil unduhan, lalu pasang app-debug.apk di HP. Izinkan pemasangan dari sumber tersebut jika Android meminta.

CATATAN DATA:
Data aplikasi tersimpan lokal di perangkat. Jangan hapus data aplikasi sebelum membuat cadangan JSON.
Pindah HP: di HP lama pilih Cadangkan JSON; kirim file ke HP baru; di HP baru pilih Pulihkan JSON.
Angka meteran harus selalu dimasukkan dalam satuan yang sama (misalnya m³). Aplikasi tidak mengirim data ke internet.
