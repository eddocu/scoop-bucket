# Eddocu Scoop Bucket

[![Latest release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Feddocu.com%2Fdownload%2Fwindows%2Fupdates.json&query=%24.releases%5B0%5D.version&label=release)](https://eddocu.com/download)

Official [Scoop](https://scoop.sh) bucket for [Eddocu](https://eddocu.com) — an offline-first editor for PDF, Word (DOCX), PowerPoint (PPTX), Apple Pages/Keynote, LaTeX, and UYAP UDF documents. Free offline editing, no ads.

## Install

```powershell
scoop bucket add eddocu https://github.com/eddocu/scoop-bucket
scoop install eddocu/eddocu
```

## Update & Uninstall

```powershell
scoop update eddocu/eddocu
scoop uninstall eddocu
```

Eddocu installs per-user into `%LOCALAPPDATA%\Programs\Eddocu` and also ships on Microsoft Store / WinGet (`winget install 9N3HQGCVSRCV`). This repository holds only the Scoop manifest; the signed installer is fetched directly from `https://eddocu.com/download/files/`.

## License

Eddocu is proprietary software, free for personal offline use (<https://eddocu.com/terms>). The Scoop manifest in this repository is MIT-licensed; see [LICENSE](LICENSE).
