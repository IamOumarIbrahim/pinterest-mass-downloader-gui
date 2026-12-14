<div align="center">

# Pinterest Mass Downloader

**Bulk download Pinterest media, filter results by visual or color similarity, and browse downloads directly on your phone.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<img src="assets/demo.gif" alt="Pinterest Mass Downloader demonstration" width="800">

</div>

## What it does

- **Automated bulk downloads:** Scrape full-resolution images, videos, and GIFs from search terms, boards, sections, or user profiles.
- **Smart visual matching:** Filter incoming pins against reference images using local AI embeddings or color palette similarity.
- **Local duplicate prevention:** Track downloaded files in a local SQLite database to prevent redundant downloads across folders.
- **Phone gallery streaming:** Stream and share downloaded media across your local Wi-Fi network by scanning a QR code.

## Quick start

```bash
git clone https://github.com/IamOumarIbrahim/pinterest-mass-downloader-gui.git
cd pinterest-mass-downloader-gui
pip install -r requirements.txt
python pinterest_downloader.py
```

## Usage

Run the script without arguments to launch the desktop interface, or pass command-line flags to automate batch tasks.

| Command or Flag | Action | Default |
|---|---|---|
| `--keyword`, `-k` | Search keyword for query-based scraping | n/a |
| `--board`, `-b` | Pinterest URL for board, section, profile, or pin | n/a |
| `--limit`, `-n` | Maximum number of images to download | `50` |
| `--videos` | Maximum number of videos to download | `0` |
| `--gifs` | Maximum number of GIFs to download | `0` |
| `--out`, `-o` | Destination folder path | `./downloads` |
| `--phone` | Share download directory over local Wi-Fi with a QR code | n/a |
| `--reference`, `-r` | Reference image path for similarity filtering | n/a |
| `--similar` | Filter pins by visual similarity to reference image | n/a |
| `--colors` | Filter pins by color palette similarity | n/a |

<details>
<summary>Advanced options and project layout</summary>

### Additional CLI options

The table below lists secondary command-line options for filtering, performance tuning, and account management.

| Flag | Action | Default |
|---|---|---|
| `--tolerance` | Color palette tolerance from 0 to 100 | `50` |
| `--closeness` | Visual similarity strictness from 0 to 100 | `50` |
| `--describe`, `-d` | Filter pins by text prompt using the local vision model | n/a |
| `--classic` | Use edge and shape matching instead of the neural model | n/a |
| `--shape` | Restrict image shape to `tall`, `wide`, or `square` | `any` |
| `--min-size` | Minimum pixel length on the shortest image side | `0` |
| `--threads` | Number of concurrent download workers | `8` |
| `--cookies` | Path to exported browser cookies file for private boards | n/a |
| `--follow` | Save search query and fetch only new pins on future runs | n/a |
| `--check-follows` | Fetch new items for all saved follow queries | n/a |
| `--allow-duplicates` | Bypass local database duplicate checks | n/a |

### Matching and phone gallery

<p align="center">
  <img src="assets/app.png" alt="Reference picture matching interface" width="700">
</p>

- **Visual similarity:** Uses a local Open Neural Network Exchange (ONNX) vision model to match subject matter without uploading data.
- **Color tolerance:** Extracts a palette bar from reference pictures and checks candidate color distributions.
- **Mobile companion:** The local phone server hosts a web gallery with direct sharing for messaging and social media apps.

<p align="center">
  <img src="assets/phone.png" alt="Phone gallery interface" width="400">
</p>

### Repository structure

```
pinterest_downloader.py   Main entry point (GUI or CLI)
pinmass/
  gui.py                  CustomTkinter desktop interface
  worker.py               Search, match, and download pipeline
  scraper.py              Pinterest scraping and authentication
  media.py                Media downloads and format validation
  matching.py             Visual, color, and description matching
  smart.py                Local CLIP vision model runner
  library.py              SQLite database for duplicates and follows
  phone.py                Local Wi-Fi phone server and API
  phone_page.html         Responsive web gallery interface
tools/build_exe.py        PyInstaller standalone build script
```

</details>

## License

Released under the [MIT License](LICENSE).
