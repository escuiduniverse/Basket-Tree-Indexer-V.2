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
