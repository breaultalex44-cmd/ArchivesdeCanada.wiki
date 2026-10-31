# Favourites Storage & JSON Schema

Archives de Canada uses browser `localStorage` to retain user settings and bookmarked news outlets without requiring remote accounts or server databases.

---

## 💾 LocalStorage Keys

| Key Name | Type | Description |
| :--- | :--- | :--- |
| `archives_lang` | `String` | Selected language code (`"en"` or `"fr"`). |
| `archives_theme` | `String` | Selected visual theme (`"light"` or `"dark"`). |
| `archives_favourites` | `Array<String>` | Array of bookmarked outlet `id` strings. |
| `archives_wd_history` | `Array<String>` | Array of recent World Direct execution URLs (max 8). |

---

## 📤 Export / Import JSON Schema

When users click **Export** in the Favourites Drawer, the application produces a standard JSON file named `archives_de_canada_favourites.json`.

### Schema Example

```json
[
  "cbc-news",
  "radio-canada",
  "globe-and-mail",
  "bbc-news",
  "al-jazeera"
]
```

### Validation Procedure during Import

When importing a file via the UI:
1. The `FileReader` API attempts to parse JSON text.
2. It verifies that the input is a valid JavaScript `Array`.
3. It merges new items with existing favourites using a `Set` to remove duplicates:
   ```javascript
   activeFavourites = Array.from(new Set([...activeFavourites, ...imported]));
   ```
4. The merged result is saved back to `localStorage` and the UI updates immediately.