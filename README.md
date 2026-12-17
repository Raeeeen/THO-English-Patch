# The Hidden Ones — English Patch

**Translator Version:** `1.0.12` | **Author:** Raen

Unofficial English translation patch and patching utility for **The Hidden Ones** (Game ID: `2001933`). This repository/release provides the translation JSON mappings and Windows patcher executable only—base game files are not included.

---

## Download

* **Latest Release (v1.0.12):** [Download from GitHub Releases](https://github.com/Raeeeen/THO-English-Patch/releases/tag/1.0.12)

---

## Package Contents

* `TheHiddenOnesEnglishTranslator.exe` — Windows patching utility with automatic backup and restore support
* `translations/translated_source.json` — English translation strings
* `translations/translation_source.json` — Source record mapping required by the patcher

---

## Installation & Usage

1. **Download & Extract:** Download the archive from the [v1.0.12 Release Page](https://github.com/Raeeeen/THO-English-Patch/releases/tag/1.0.12)) and unpack the full package to your Windows PC where the game is installed.
2. **Exit Game:** Ensure *The Hidden Ones* is completely closed before patching.
3. **Launch Patcher:** Run `TheHiddenOnesEnglishTranslator.exe`.
4. **Verify Paths:**
   * Select the game installation directory if it is not auto-detected.
   * Confirm the `translations` folder is detected automatically, or manually select the `translations` folder inside the extracted package.
5. **Patch:** Click **Apply English Patch** and wait until the progress bar reaches **100%**.

### Reverting Changes
The patcher saves backups under `finalPatch/backups`. To roll back the most recent patch, open the app and click **Restore Latest Backup**.

---

## Compatibility & Disclaimer

* **Compatibility:** Built for game ID `2001933` on a compatible game build. Game updates may require an updated patch version.
* **No Game Files Included:** Contains translation data and patching tools only.

> **Disclaimer:** Use at your own risk. Always back up your game directory and save data prior to patching. The creator assumes no responsibility for game issues, corrupted files, data loss, or other damage resulting from using this patch.
