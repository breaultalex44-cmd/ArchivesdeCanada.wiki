# Architecture & Design Principles

## 🏗 Architectural Overview

**Archives de Canada** is built following the **Single-File Web Application (SFWA)** paradigm. Everything—including structure (HTML), design/tokens (Tailwind CSS + Google Fonts), and interactivity (Vanilla JavaScript)—resides inside a single `index.html` file.

```
┌────────────────────────────────────────────────────────┐
│                      browser                           │
│  ┌──────────────────────────────────────────────────┐  │
│  │                  index.html                      │  │
│  │ ┌───────────────┐ ┌──────────────┐ ┌───────────┐ │  │
│  │ │ Archival CSS  │ │ i18n Engine  │ │ Direct Hub│ │  │
│  │ └───────────────┘ └──────────────┘ └───────────┘ │  │
│  │ ┌──────────────────────────────────────────────┐ │  │
│  │ │           localStorage Data Layer            │ │  │
│  │ └──────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### Why SFWA?
* **Zero Build Overhead:** No Node.js, Webpack, Vite, or NPM install steps required.
* **Instant Portability:** Can be run offline from a local drive, hosted on GitHub Pages, or served over IPFS/USB drives.
* **Resilience:** Unsusceptible to broken external NPM dependencies or build-pipeline rot.

---

## 🎨 Visual Identity & Archival Tokens

The visual theme draws inspiration from traditional Canadian national archives, high-grade linen paper, and editorial typography.

| Token | Class / Hex | Purpose |
| :--- | :--- | :--- |
| **Paper Light** | `#fcfbfa` | Primary background canvas |
| **Dark Paper** | `#141619` | Dark mode background canvas |
| **Archival Accent** | `#8b2626` | Canadian classic archival burgundy |
| **Gold Foil** | `#b89742` | Star badges, indicators, and accents |
| **Editorial Serif** | `Newsreader` | Body summaries and subheadings |
| **Header Serif** | `Cinzel` | Brand headers, section titles |
| **Interface Sans** | `Inter` | Buttons, navigation, and badges |

---

## 🔒 Security & Privacy Architecture

1. **Zero External Tracking:** No analytics scripts, cookies, or external ping telemetry.
2. **Client-Side Storage:** User bookmarks and language choices never leave the client's browser.
3. **Sandboxed Framing:** World Direct Hub uses restricted iframe sandboxing (`allow-scripts allow-same-origin allow-forms allow-popups`) to contain external news execution safely.
