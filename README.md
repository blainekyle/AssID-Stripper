<img src="assid-256.png" alt="CSV AssID Stripper Logo" width="120" align="right" />

# AssID-Stripper

[![Live Utility](https://img.shields.io/badge/Live_App-GitHub_Pages-0077bb?style=flat-square&logo=github)](https://blainekyle.github.io/AssID-Stripper/)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)](LICENSE)

**Client-side CSV header cleaner that strips trailing 7-digit LMS assignment IDs (`(1234567)`) from gradebook exports.**

Launch in browser: **[blainekyle.github.io/AssID-Stripper](https://blainekyle.github.io/AssID-Stripper/)**

<br clear="right" />

---

## Overview

Gradebook CSV exports (such as Canvas LMS) append 7-digit assignment identifiers in parentheses to the end of column headers — for example, `"Quiz 1: Chapters 1, 2 & 3 (3146667)"` — which can break downstream spreadsheet formulas, mail merges, or reporting imports.

**AssID-Stripper** removes trailing ` (#######)` suffixes from CSV column headers in a single click while keeping quoted fields and all row data intact.

## Features

- **RFC-Compliant CSV Parsing**: Uses a two-pass [PapaParse](https://www.papaparse.com/) pipeline to safely handle assignment titles containing commas, quotes, or hidden characters (`\u200B`, `\r`, `\n`) without corrupting columns.
- **100% Browser-Local Privacy**: Processes files directly in your browser tab via the HTML5 `FileReader` and `Blob` APIs (with automatic `ObjectURL` cleanup) — student or gradebook CSV files are never uploaded to any server.
- **Non-Destructive Export**: Generates a clean `<filename>_AssIDStripped.csv` download while leaving your original file untouched.
- **Zero Setup**: Static web app hosted on GitHub Pages (or run locally with `index.html`, `assid3.svg`, and `assid-256.png`).

---

## License

Released under the [MIT License](LICENSE).
