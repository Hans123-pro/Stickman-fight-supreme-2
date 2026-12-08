CARA MEMBUAT APK DARI HP ANDROID DENGAN GITHUB ACTIONS

1. Ekstrak ZIP proyek ini.
2. Buka github.com di Chrome dan login.
3. Buat repository baru, misalnya: supreme-stickman-duelist.
   Pilih Public atau Private, lalu Create repository.
4. Di halaman repository, pilih Add file > Upload files.
5. Upload SEMUA ISI folder proyek (termasuk folder tersembunyi .github).
   Pastikan file .github/workflows/build-apk.yml ikut ter-upload.
   Jika pemilih file HP tidak menampilkan folder .github, gunakan tampilan situs Desktop atau unggah file workflow secara terpisah dengan membuat path:
   .github/workflows/build-apk.yml
6. Commit changes ke branch main.
7. Buka tab Actions di repository.
8. Pilih workflow "Build Supreme Stickman Duelist APK".
9. Tekan Run workflow > Run workflow.
10. Tunggu sampai selesai (centang hijau).
11. Buka hasil run tersebut, gulir ke Artifacts, lalu unduh
    Supreme-Stickman-Duelist-V27-APK.
12. Ekstrak ZIP artifact; di dalamnya ada app-debug.apk.
13. Buka APK itu di HP untuk memasangnya. Jika diminta, izinkan Chrome/File Manager
    memasang aplikasi dari sumber ini. Hanya lakukan untuk APK dari repository milikmu.

CATATAN:
- Workflow ini membuat APK debug untuk pengujian, bukan XAPK.
- APK debug dapat dipasang langsung; XAPK tidak diperlukan untuk aplikasi tunggal ini.
- Jika build gagal, buka run Actions dan kirimkan pesan error merah agar bisa diperbaiki.
