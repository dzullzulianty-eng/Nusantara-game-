# Aset Manual Tahap 26

Aset berikut tidak dibuat oleh generator proyek dan harus tersedia dengan path persis seperti di bawah sebelum ekspor APK:

| File pada ZIP aset manual | Lokasi di repository |
|---|---|
| `icon.png` | `icon.png` (root) |
| `audio/zombie.wav` | `audio/zombie.wav` |
| `art/tokoh/majapahit.png` | `art/tokoh/majapahit.png` |
| `art/tokoh/mataram.png` | `art/tokoh/mataram.png` |
| `art/tokoh/sriwijaya.png` | `art/tokoh/sriwijaya.png` |
| `art/tokoh/sunda.png` | `art/tokoh/sunda.png` |

Jangan unggah ZIP aset manual ini sebagai ZIP ke root repository. Ekstrak terlebih dahulu di perangkat, kemudian unggah setiap file ke folder tujuan. Unggahan `.png` atau `.wav` akan memicu workflow Android secara otomatis.

Aset lain yang dibuat oleh `tools/make_assets.py`, `tools/make_audio.py`, dan `tools/make_menu.py` dibuat otomatis oleh workflow sebelum audit dan build.

Paket sumber `nusantara_tahap26_source_only.zip` harus diunggah ke root repository. Workflow akan mengekstrak folder `nusantara/` dan menyalin isi proyek ke root.
