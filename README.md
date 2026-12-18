# Basket Indexer — v2 (Folder Tree Scanner)

Version 2 of the Basket Indexer series (`escuiduniverse/basket-indexer-2`), evolving the static v1 layout into a live local folder scanner.

## What's New vs. v1
- **Scan Folder** button to pick a local directory and render its tree dynamically
- **Dual browser support:** File System Access API (`showDirectoryPicker`) with a `webkitdirectory` fallback input
- **Alphabetical sorting:** folders listed first, then files, with uppercase extension badges (e.g., `PDF`, `TXT`, `JPG`)
- **Status feedback:** shows scanning progress, completion counts, or error/cancel states

## Usage
1. Open `index.html` in a browser (or serve it via GitHub Pages).
2. Click **Scan Folder** and select a directory.
3. Expand or collapse folders using `+` / `-` toggles.

## How to Use

1. **Open the scanner:** Launch `index.html` in your browser (or open it through your GitHub Pages link).
2. **Pick a folder:** Click **Scan Folder** and choose the directory you want to inspect.
   - *Chromium browsers (Chrome, Edge, Opera):* Uses the read-only directory picker (`showDirectoryPicker`) to walk subfolders and files.
   - *Other browsers (e.g., Firefox, Safari):* Automatically falls back to the folder-upload picker (`webkitdirectory`) so you can still build the tree.
3. **Read the status bar:** Watch the text next to the button for `Scanning "<folder>"...`, the finished folder name (and file count in fallback mode), or a cancellation/error message.
4. **Browse the tree:**
   - Folders are sorted first alphabetically, followed by files alphabetically.
   - Each filename includes a compact extension badge (such as `PDF`, `TXT`, `JPG`, or `FILE`).
   - Click any folder's **`+`** / **`-`** toggle to expand or collapse nested branches; the root folder starts open.
5. **Scan another folder:** Click **Scan Folder** again to replace the current tree with a new directory—no files are uploaded to a server.
```[cite: 3]

If you want to link straight back to your first repo in the same file, you can also drop a one-line footer right beneath it: `Based on the static layout in [basket-indexer-1](https://github.com/escuiduniverse/basket-indexer-1).`[cite: 2, 3]
