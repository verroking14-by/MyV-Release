# MyV-Release
Repo aset rilis publik MyV Tools (brand/developer: MyVerronica-by). Hanya installer Windows (.exe) dan APK Android (.apk) per tag rilis; source code, ZIP ekstensi, dan kunci tidak disimpan di sini. Situs, ekstensi, dan manifest pembaruan disajikan lewat Cloudflare Worker.

# MyV Tools — Aset Rilis

Brand/developer: **MyVerronica**.

Repo publik ini khusus menyimpan aset biner rilis **MyV Tools**: installer Windows (`.exe`) dan APK Android (`.apk`). Source code, ZIP ekstensi, dan berkas kunci tidak disimpan di sini.

## Rilis 0.1.0

| Platform | Berkas | Keterangan |
| --- | --- | --- |
| Windows 10/11 x64 | [`MyV-Tools-Setup-0.1.0-x64.exe`](../../releases/download/v0.1.0/MyV-Tools-Setup-0.1.0-x64.exe) | Installer NSIS. Belum bertanda tangan Authenticode; SmartScreen dapat menampilkan peringatan. Pembaruan dalam aplikasi memakai paket bertanda tangan minisign. |
| Android 7.0+ (ARM64) | [`MyV-Tools-0.1.0-arm64.apk`](../../releases/download/v0.1.0/MyV-Tools-0.1.0-arm64.apk) | APK rilis bertanda tangan (APK Signature Scheme v2), arsitektur `arm64-v8a`. |

SHA-256 tiap aset tercantum di [catatan rilis](../../releases/latest). Hanya dua aset tersebut yang diunggah ke GitHub Releases.

## Situs, ekstensi, dan pembaruan

- Situs web dan halaman unduhan: <https://myv-tools.verronica826.workers.dev/#/download>
- Ekstensi Chrome/Edge (ZIP, di luar GitHub Releases): <https://myv-tools.verronica826.workers.dev/downloads/MyV-Tools-Extension-0.1.0.zip>
- Manifest pembaruan:
  - Windows: <https://myv-tools.verronica826.workers.dev/updates/desktop/latest.json>
  - Android: <https://myv-tools.verronica826.workers.dev/updates/android.json>

## Catatan

- Repo ini hanya untuk distribusi aset rilis resmi. Jangan menaruh source code, ZIP ekstensi, keystore, private key, token, atau kredensial lain di sini.
- Nama produk tetap **MyV Tools**; **MyVerronica** adalah brand/developer.
- © 2026 MyVerronica.

## Lisensi dan merek

- Kode sumber MyV Tools dilisensikan di bawah MIT License, Copyright (c) 2026 MyVerronica.
- Repo ini hanya mendistribusikan biner rilis resmi; source code tidak disimpan di sini.
- MyV Tools dan MyVerronica adalah merek/identitas proyek. Nama dan logo tidak boleh dipakai untuk mengesankan afiliasi atau dukungan tanpa izin.
- Komponen pihak ketiga di dalam biner mengikuti lisensi masing-masing.
