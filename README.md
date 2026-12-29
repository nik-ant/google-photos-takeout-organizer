<div align="center">
  <h1>Google Photos Takeout Organizer</h1>
  <p><strong>From a messy export to a tidy library.</strong></p>
  <p>A Python script that turns a Google Photos Takeout into folders by year and keeps your albums.</p>
  <p>
    <img alt="Python: 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square" />
    <img alt="platforms: macOS | Linux | Windows" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-2878e8?style=flat-square" />
    <img alt="ExifTool: optional" src="https://img.shields.io/badge/ExifTool-optional-2b8a66?style=flat-square" />
    <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-8b5cf6?style=flat-square" /></a>
  </p>
  <p>
    <a href="#features">Features</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="#output">Output</a> ·
    <a href="#documentation">Documentation</a> ·
    <a href="#license">License</a>
  </p>
</div>

---

## Features

| Feature | What it does |
| --- | --- |
| 📅 **Sorted by year** | Uses Takeout dates first, embedded timestamps second |
| 🖼️ **Albums preserved** | Recreated in their own folders |
| 📱 **Live Photos stay together** | Detected image and video pairs are kept as pairs |
| 📍 **Dates and GPS** | Can be written into the copies with ExifTool |
| 🌍 **Localized exports** | Recognizes translated Google Photos folder names |
| 🛟 **Originals untouched** | Works on copies, with a dry run to preview the result |

## Quick start

Requires Python 3.10 or newer. ExifTool is optional; install it to read embedded timestamps and embed metadata.

Preview a ZIP export first:

```bash
python3 organize_google_photos_takeout.py \
  -i "/path/to/takeout.zip" \
  -o "/path/to/organized-photos" \
  --dry-run
```

Then run without `--dry-run` to copy the files. Windows users can use `py` in place of `python3`. See [Quick Start](docs/quick-start.md) for installation and platform-specific commands.

## Output

```text
organized-photos/
├── Fotos/YYYY/                  # Chronological library
├── Albums/<album name>/         # Recreated albums
├── Files Without Metadata/      # No usable Takeout or embedded date
└── metadata-report.txt          # Created after a real run
```

## Documentation

- [Quick Start](docs/quick-start.md): requirements, installation, and commands for macOS, Linux, and Windows.
- [Options and workflows](docs/options-and-workflows.md): command-line options, multiple inputs, ZIP extraction, and Live Photos.
- [Metadata and localization](docs/metadata-and-localization.md): date and GPS handling, report details, and recognized folder names.
- [Troubleshooting](docs/troubleshooting.md): common input, extraction, and media metadata issues.

## License

Released under the [MIT License](LICENSE).
