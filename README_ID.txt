SUPREME STICKMAN DUELIST - PROYEK ANDROID

HTML game sudah dimasukkan sebagai app/src/main/assets/index.html dan dibungkus
menggunakan Android WebView. Proyek ini belum berupa APK/XAPK karena lingkungan
pembuatan ini tidak memiliki Android SDK/Gradle untuk mengompilasi dan
menandatangani APK.

CARA MEMBUAT APK:
1. Ekstrak ZIP proyek ini.
2. Buka folder Supreme_Stickman_Duelist_Android_Project melalui Android Studio.
3. Tunggu Gradle Sync dan instal Android SDK Platform 35 jika diminta.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Untuk distribusi, buat signed APK melalui Build > Generate Signed Bundle / APK.

CARA MEMBUAT XAPK:
XAPK pada dasarnya arsip ZIP yang berisi APK dan manifest.json (serta OBB bila ada).
Setelah memperoleh APK bertanda tangan, buat folder dengan base.apk dan manifest.json.
Contoh manifest minimal:
{
  "xapk_version": 2,
  "package_name": "com.supreme.duelist",
  "name": "Supreme Stickman Duelist",
  "version_code": 27,
  "version_name": "27.0",
  "min_sdk_version": 23,
  "target_sdk_version": 35,
  " total_size": 0,
  "icon": ""
}
Ganti total_size dengan ukuran base.apk dalam byte, lalu ZIP isi folder tersebut
(base.apk dan manifest.json) dan ubah ekstensi ZIP menjadi .xapk.

Catatan: game memakai Tailwind CSS dan Google Fonts dari internet, sehingga
koneksi internet diperlukan agar sumber daya eksternal tersebut dapat dimuat.
