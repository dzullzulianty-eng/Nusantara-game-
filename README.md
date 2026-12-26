# Nusantara: Zaman Kerajaan

Game strategi real-time (RTS) bertema kerajaan Nusantara untuk Android. Proyek ini menggunakan Godot 4.4.1.

## Mode permainan
- Tutorial
- Kampanye dengan 4 skenario rekaan
- Pertempuran Bebas
- Survival Zombie
- Bertahan
- Pembangunan

Kontrol sentuh: geser untuk menggerakkan kamera dan cubit untuk zoom.

## Build APK melalui GitHub Actions

Workflow `.github/workflows/android-apk.yml` akan:
1. Menerima arsip proyek ZIP yang diunggah ke repository.
2. Mengekstrak isi proyek ke root repository dan menyimpan source sebagai file Git.
3. Menjalankan pemeriksaan statis, audit keseimbangan, dan tes Godot.
4. Mengekspor APK debug untuk perangkat Android dan mengunggahnya sebagai artifact GitHub Actions.

**Untuk memasukkan tahap proyek:** unggah file `nusantara_tahap26.zip` ke root repository melalui **Add file → Upload files** lalu commit ke branch `main`. Workflow akan berjalan otomatis. Setelah selesai, buka tab **Actions**, pilih run terbaru, lalu unduh artifact **Nusantara-Android-APK**.

APK yang dihasilkan ditujukan untuk instalasi dan pengujian langsung. APK debug bukan paket rilis Play Store; publikasi Play Store memerlukan AAB dan keystore rilis milik pengembang.

## Build lokal

Buka folder proyek yang berisi `project.godot` dengan Godot 4.4.1. Untuk mengekspor APK debug, Android SDK, JDK 17, dan export templates Godot yang cocok harus sudah dikonfigurasi.

## Struktur utama
| Lokasi | Isi |
|---|---|
| `scripts/data.gd` | Angka keseimbangan unit, bangunan, gelombang, AI, dan biaya |
| `scripts/factions.gd` | Bonus kerajaan, tokoh, dan teknologi |
| `scripts/economy`, `military`, `ai` | Ekonomi, pembangunan, pasukan, dan musuh |
| `scripts/world`, `ui` | Peta, survival, dan antarmuka |
| `scripts/save.gd` | Simpan dan muat permainan |
| `tests`, `tools` | Tes otomatis dan pemeriksaan proyek |

Catatan sejarah: periode bersifat perkiraan; beberapa nama unit dan efek teknologi merupakan rekaan gameplay. Lihat `LISENSI_ASET.md` untuk catatan lisensi aset.
