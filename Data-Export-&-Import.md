# Data Export & Import

SharedMoments supports full backup and restore of all data and media as a ZIP file.

---

## Export

### How to Export

1. Go to **Settings** and scroll to the **Data** section
2. Click **Export Data**
3. The export runs as an async background job — you can track progress on screen
4. Once complete, download the ZIP file

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot04.png" width="60%"></p>

### What's Included

The exported ZIP contains:

- `data.json` — All settings, users, items, list types, translations, and reminders
- All media files (photos, videos, music, profile pictures)

---

## Import

### How to Import

1. Go to **Settings** and scroll to the **Data** section
2. Click **Import Data** and select your ZIP file

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot06.png" width="60%"></p>

### Import Process

The import goes through three phases:

1. **Extracting** (0–30%) — Unzips the file and validates structure
2. **Importing** (30–60%) — Parses data, updates settings, creates/matches users
3. **Finalizing** (60–100%) — Places media files and refreshes caches

### Version Compatibility

The import checks the `version` field in the export file. The major version must match your current SharedMoments installation.

### What Gets Imported

- Settings
- Users
- All items
- Media files
- Translations
- Reminders

---

## Import During Setup

You can also import data during the [Setup Wizard](Setup-Wizard) instead of filling out the wizard manually. This is useful when migrating to a new server or restoring from backup.

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot05.png" width="60%"></p> 