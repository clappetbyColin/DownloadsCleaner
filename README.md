# Download-Cleaner

A small command-line tool for Windows that tidies up a folder by sorting files into folders based on their type — and finds duplicate files along the way.

By default, it cleans up your **Downloads** folder, including all of its subfolders. If you specify a different folder when starting the program, that folder is cleaned up instead.

## Features

- Sorts files into **Documents**, **Pictures**, **Videos**, **Music**, **Archives**, **Installers** and **Junk**
- Also sorts the files in **subfolders**
- **Finds duplicate files** by their content and moves them to a separate folder or deletes them
- Shows a **preview** of every move and asks for confirmation before anything happens
- **Dry-run mode** to see where files would go without moving a single file
- Never overwrites anything: if a file name already exists at the destination, it becomes `file (1).ext`, `file (2).ext`, …
- Leaves **unfinished downloads**, **hidden files and folders** and **its own folders** alone
- Writes a **log file** for every run, so you can always see what was moved, deleted or skipped
- **Undo**: puts all files from the last run back where they came from
- A short **intro guide** for first-time users

## Download

Grab the latest `DL-Cleaner.exe` from the [Releases](../../releases/latest) page. No installation and no Java required.

Or download it from the command line:

```
curl -L -O https://github.com/clappetbyColin/DownloadsCleaner/releases/latest/download/DL-Cleaner.exe
```

The file is saved in the folder your command prompt is currently in.

> **Windows warning:** The `.exe` is not digitally signed, so Windows may show a SmartScreen warning ("Windows protected your PC"). Click **More info → Run anyway**.
>
> If *Smart App Control* is enabled on your PC, the `.exe` will be blocked entirely. In that case, use `DL-Cleaner.jar` from the release instead. It requires **Java 25 or newer**:
> ```
> java -jar DL-Cleaner.jar
> ```

## Usage

### Double-click

Just start `DL-Cleaner.exe`. The tool will walk you through these steps:

1. Ask whether you want to enable **safeRun** (see [Duplicates](#duplicates))
2. Ask whether you want to skip the **intro guide**
3. Search your **Downloads** folder for **duplicates** and ask what to do with them
4. Offer to enable **dry-run** (only if you didn't skip the intro guide)
5. Show a **preview** of all planned moves and ask for confirmation
6. Sort the files
7. Offer to open the **Trash** folder with the duplicates (only with safeRun enabled)

### Command line

```
DL-Cleaner.exe [folder] [--dry-run]
DL-Cleaner.exe --undo
DL-Cleaner.exe --help
```

| Argument | Description |
|---|---|
| `folder` | The folder to clean up. Defaults to your Downloads folder. |
| `--dry-run` | Only show where files *would* be moved. No files are sorted. **Does not affect duplicates**, see below. |
| `--undo` | Moves the files from the last run back to where they were. Nothing else is done. See [Undo](#undo). |
| `--help` | Shows an overview of all options. |

The order of the arguments doesn't matter. Put paths containing spaces in quotes.

**Examples:**

```
DL-Cleaner.exe
DL-Cleaner.exe --dry-run
DL-Cleaner.exe "D:\My Files" --dry-run
DL-Cleaner.exe --undo
```

**Which folder gets cleaned up?**

| You start the program … | Cleaned up folder |
|---|---|
| without a folder (e.g. by double-click) | your Downloads folder |
| with a folder that exists | that folder |
| with a folder that doesn't exist | your Downloads folder |
| with the path to a file instead of a folder | nothing — the program stops |

## Subfolders

Download-Cleaner goes through the chosen folder **and every folder inside it**. A file in `Downloads\Holiday\photo.jpg` is sorted just like one directly in `Downloads`.

Some folders are always skipped, including everything inside them:

- **Hidden folders**
- **Every folder named `DL-Cleaner`.** All of Download-Cleaner's own folders (Junk, Trash, logs and the destination folders) are called `DL-Cleaner` or sit inside one, so files that were already sorted are never sorted a second time.

> ⚠️ **Unzipped programs:** If your Downloads folder contains an unpacked program (a folder with an `.exe`, `.dll` files, pictures and so on), its files are sorted into different folders as well — and the program won't work anymore afterwards. Move such folders somewhere else first, or check the preview carefully before you confirm.

The subfolders themselves are not deleted. After a run they may be left empty.

## Where do my files go?

`<user>` stands for your user folder (e.g. `C:\Users\YourName`), `<drive>` for the drive your user folder is on (usually `C:\`).

| Category | Extensions | Destination |
|---|---|---|
| Documents | pdf, doc, docx, odt, rtf, txt, md, xls, xlsx, ods, csv, ppt, pptx, odp, epub, mobi, pages, numbers, key, tex | `<user>\Documents\DL-Cleaner` |
| Pictures | jpg, jpeg, png, gif, bmp, webp, svg, tif, tiff, ico, heic, heif, avif, raw, cr2, cr3, nef, arw, dng, psd, xcf | `<user>\Pictures\DL-Cleaner` |
| Videos | mp4, mkv, avi, mov, wmv, flv, webm, m4v, mpg, mpeg, 3gp, ts, m2ts, vob, ogv | `<user>\Videos\DL-Cleaner` |
| Music | mp3, wav, flac, aac, m4a, ogg, opus, wma, aiff, aif, alac, ape, wv, dsf, dff, mka, amr, mid, midi | `<user>\Music` |
| Archives | zip, rar, 7z, tar, gz, tgz, bz2, xz, zst, cab, iso, img, dmg | `<drive>\Archive\DL-Cleaner` |
| Installers | exe, msi, msix, appx, appxbundle | `<drive>\Installer\DL-Cleaner` |
| Junk | everything else | `<user>\Downloads\Junk\DL-Cleaner` |

Extensions are matched case-insensitively, so `PHOTO.JPG` counts as a picture.

## Duplicates

Before sorting, Download-Cleaner looks for files with **identical content** — no matter what they are called. `photo.jpg` and `photo - Copy.jpg` are detected as duplicates if they contain exactly the same data.

**How it works:** Files are first compared by size. Only files of the same size are then compared by their content (using a SHA-256 hash). So two files of the same size but with different content are never mistaken for duplicates.

Duplicates are found across all subfolders, so `Downloads\photo.jpg` and `Downloads\Holiday\photo.jpg` count as duplicates if their content is identical.

**Which file is kept?** Of every group of identical files, the one with the **shortest file name** is kept, because that's usually the original (`photo.jpg` instead of `photo (1).jpg` or `photo - Copy.jpg`). All others are treated as duplicates. Only the file name counts, not the folder it is in.

A file whose extension was changed by hand is still the same file: `report.docx` and a copy renamed to `report.zip` are duplicates. In that case the shorter name wins, even if its extension is the "wrong" one.

**What happens to the duplicates?** That depends on whether you enabled **safeRun** at the start:

| | safeRun **enabled** | safeRun **disabled** |
|---|---|---|
| Duplicates are … | **moved** to `<user>\Downloads\DL-Cleaner\Trash` | **permanently deleted** |
| Can be undone? | Yes — with `--undo` or by moving them back yourself | **No.** They do **not** go to the Recycle Bin, and `--undo` cannot bring them back. |
| Asks before doing it? | Yes | Yes |

> ⚠️ **Important:** `--dry-run` does **not** apply to duplicates. Even in dry-run mode, duplicates are moved or deleted once you confirm. If you are unsure, enable **safeRun**.

The `Trash` folder is always inside your Downloads folder, even if you clean up a different folder. With safeRun enabled, Download-Cleaner offers to open it in Explorer at the end of the run.

**Note:** Empty files (0 bytes) all have the same content, so they count as duplicates of each other.

## Undo

Not happy with the result? Start the program with `--undo` and it puts the files from your **last run** back where they came from:

```
DL-Cleaner.exe --undo
```

**What happens:**

1. Download-Cleaner reads the log file of the most recent run
2. It shows you a list of every file and where it will be moved back to
3. After you confirm, the files are moved back — both the **sorted files** and the **duplicates that were moved to Trash**

**Good to know:**

- **Nothing is overwritten.** If a different file is now sitting at the original location, the restored file gets a number: `photo (1).jpg`.
- If the original folder doesn't exist anymore, it is created again. This also works for files that came from subfolders.
- If a file is no longer where Download-Cleaner put it (because you moved or deleted it in the meantime), it is reported as missing and skipped. All other files are still moved back.
- **Deleted duplicates cannot be restored.** If you ran without safeRun and let the program delete duplicates, they are gone for good.
- Each `--undo` reverts **one** run. Afterwards the log of that run is moved to `<user>\DL-Cleaner\usedLogs`, so it can't be undone twice. Run `--undo` again to go one more run back.
- **If some files could not be moved back** (for example because one was open in another program), the log is still moved to `usedLogs`. You can open it in a text editor to see where each file belongs, or move the log file back into `<user>\DL-Cleaner\logs` and run `--undo` again. Files that are already back in place are then simply reported as missing and skipped.
- Undo always looks at the **most recent** log. If your last run didn't move any files (for example a dry-run or `--help`), Download-Cleaner reports "Nothing to undo from the last run" and stops. To undo the run before that, move or delete that newest log file from `<user>\DL-Cleaner\logs` and start `--undo` again.
- Empty folders that are left behind (such as `Documents\DL-Cleaner`) are not removed.

## Logs

Every time you run Download-Cleaner, it writes a log file that records what happened — so you can always check later where a file went. These logs are also what makes `--undo` possible.

**Where?** In `<user>\DL-Cleaner\logs`. Each run gets its own file, named after the date and time it was started, e.g. `2026-11-12-14-05-31 logs.log`.

**What's in it?**

- the choices you made (safeRun, dry-run, intro, confirmations)
- every file that was **sorted**, with its old and its new location
- every duplicate that was **moved to Trash** or **deleted**
- every **error**, with the file it happened to and the reason

Each line starts with the time. The columns are separated by tabs, so you can open the file in Excel and every entry is split into neat columns. Otherwise any text editor works too.

The log folder is outside of your Downloads folder on purpose, so Download-Cleaner never sorts its own logs.

Logs of runs that have been undone are moved to `<user>\DL-Cleaner\usedLogs`. Old log files are not deleted automatically. You can remove them whenever you like — but keep in mind that a run can only be undone as long as its log is still in the `logs` folder.

## What is never touched

- **Unfinished downloads:** `.crdownload`, `.part`, `.partial`, `.download`, `.tmp`, `.opdownload`
- **Hidden files**, such as `desktop.ini`, and **hidden folders** with everything inside them
- **Download-Cleaner's own folders and files:** every folder named `DL-Cleaner` is skipped, including everything inside it. That covers the Junk and Trash folders, the logs and all destination folders, so files that were already sorted, duplicates in Trash and log files are never moved again. See [Subfolders](#subfolders).

## Notes

- Files are **really moved**. If you're unsure, run with `--dry-run` first — and if you don't like the result, `--undo` moves everything back.
- **Administrator rights** may be needed, because the Archive and Installer folders are created directly on your drive (e.g. `C:\Archive`). If moving fails with an "access denied" error, start the program as administrator.
- If a single file can't be moved (e.g. because it's open in another program), it is reported, written to the log and skipped; all other files are still processed.
- File extensions are normalized to lowercase when moved (`PHOTO.JPG` → `PHOTO.jpg`).
- **OneDrive:** If your Documents or Pictures folder is synced with OneDrive, Windows may store it in a different location (e.g. `C:\Users\YourName\OneDrive\Documents`). Download-Cleaner always uses the folders inside your user folder, so check where your files end up after the first run.

## Building from source

**Requirements:**

- JDK 25 or newer
- [GraalVM](https://www.graalvm.org/) and the Visual Studio Build Tools (only for building the `.exe`)

**Build the `.jar`:**

```
gradlew jar
```

The result is in `build\libs`.

**Build the native `.exe`:**

```
native-image -jar build\libs\DownloadsCleaner-1.0-SNAPSHOT.jar DL-Cleaner
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.