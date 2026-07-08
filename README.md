# AuraPDF - Compliance & Document Suite

A premium, high-performance, fully client-side offline PDF processing application developed by the **CA Opensource Community**. It is designed to help tax practitioners, Chartered Accountants, lawyers, and corporate compliance departments prepare and package documents for upload to government portals (like GST, Income Tax, and MCA) without compromising confidentiality. All processing runs 100% locally in your browser.

## Features

### 1. 📁 Standard PDF Merger
- **Drag & Drop Workspace**: Drop multiple PDF files and reorder them visually using interactive Up/Down actions.
- **Fast Merge**: Combine hundreds of pages into a single document in seconds.
- **Client-Side Processing**: Files are loaded directly into browser memory (ArrayBuffers) and merged locally using `pdf-lib`.

### 2. ⚖️ Portal-Ready Compliance Engine
- **Pre-configured Portal Profiles**: Automatically validates documents against limits for:
  - **GST Portal Appeals (APL-01)**: Max 5 MB per file
  - **GST Portal General Attachments**: Max 10 MB per file
  - **Income Tax Portal Notices**: Max 5 MB per file
  - **MCA Filing Portal**: Max 2 MB per file
  - **Custom Size limits**: Set any size threshold (e.g. 500 KB for registration proofs).
- **Inline PDF Decryption**: If a loaded file is encrypted (password-protected), the tool displays an input box where you can type the password to unlock it locally before merging.
- **Pre-flight Checks & Warnings**: Highlights oversized files, unsearchable scanned documents (heuristic based), and unsafe filenames (containing special characters like `@`, `#`, `&` which cause upload failures).
- **Safe Filename Auto-cleaning**: Automatically sanitizes filenames to only alphanumeric characters, hyphens, and underscores.
- **Boundary-aware Smart Splitting**: If a combined output exceeds the portal size limit, the engine automatically groups files together and splits them at logical document boundaries. If a single document itself is larger than the limit, it splits the pages of that document.
- **Insert Page 1 Table of Contents Index**: Generates a clean index page dynamically as Page 1 mapping document page ranges (From - To) in the combined PDF.
- **Standalone Document Manifest**: Generates a separate audit receipt PDF detailing files, page counts, sizes, and SHA-256 cryptographic checksum hashes (computed locally using the browser's Web Crypto API).

### 3. 🗜️ PDF Compressor & Scanning Advisor
- **Object Stream Optimizer**: Re-compresses PDF stream structures and strips redundant metadata to reduce file size.
- **Boundary Splitting**: Splits oversized documents into smaller parts if compression alone cannot reach the target size.
- **Scanning Quality Calculator**: Includes an advisor explaining resolution settings (150 DPI Grayscale vs 300 DPI Color) and tips to maximize legibility without compromising text sharpness.

---

## File Contents
- `index.html`: The main web application code.
- `pdf-lib.min.js`: The local, minified PDF processing engine (v1.17.1).
- `README.md`: This documentation.

---

## How to Run Offline
1. Make sure both `index.html` and `pdf-lib.min.js` are in the **same directory** on your machine.
2. Double-click `index.html` to open it in any modern web browser (Google Chrome, Microsoft Edge, Safari, Brave, Firefox).
3. Disconnect your internet connection. All merger, compliance checks, splitting, index/manifest generation, decryption, and compression operations will continue to run perfectly.

---

## Credits
Maintained and updated by the **CA Opensource Community**. No software branding or watermark is embedded inside the generated index or manifest PDFs, ensuring a clean and professional submission for government authorities.
