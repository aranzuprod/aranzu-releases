# Fal — unduhan

Halaman ini hanya berisi installer Fal. Unduh versi terbaru di **[Releases](../../releases/latest)**.

| Sistem | File |
|---|---|
| Windows 10/11 (64-bit) | `Fal-Setup-<versi>.exe` (installer) atau `Fal-<versi>-windows-x64.zip` (portabel) |
| macOS | `Fal-<versi>.dmg` |

## Sebelum memakai

Fal memerlukan **FFmpeg** (tidak disertakan):

- Windows: buka PowerShell, jalankan `winget install ffmpeg`, lalu buka ulang Fal.
- macOS: `brew install ffmpeg`.

## Peringatan keamanan saat membuka

Build ini belum ditandatangani (unsigned):

- **Windows**: muncul "Windows protected your PC" → klik **More info** → **Run anyway**.
- **macOS**: klik kanan Fal.app → **Open** → **Open**.

Cek keaslian file dengan `SHA256SUMS.txt` di setiap rilis.
