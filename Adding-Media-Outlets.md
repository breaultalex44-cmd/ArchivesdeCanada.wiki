# Adding Media Outlets

Contributions to expand the global media index are encouraged! This guide outlines how to submit or append new news organizations to the directory.

---

## 📋 Outlet Data Schema

All media items reside within the `mediaOutlets` JavaScript array inside `index.html`.

```javascript
{
    id: "cbc-news",            // Unique string identifier (slug)
    name: "CBC News",          // Official brand name
    region: "Canada",          // One of: Canada, United States, Europe, North America, South America, Africa, Asia, Oceania, International
    country: "Canada",         // Sovereign nation or territory name
    language: "EN",            // Broadcast code: EN, FR, ES, PT, AR, NL, Multi, etc.
    description: "Canada's national public broadcaster delivering national news.", // Short summary
    url: "https://www.cbc.ca/news", // Verified HTTPS home URL
    iconClass: "fa-solid fa-radio"  // FontAwesome 6 icon class
}
```

---

## 🛠 Recommended FontAwesome Icons

Select an icon that accurately represents the primary delivery medium of the publisher:

* 📰 `fa-solid fa-newspaper` — Daily Print / Digital Newspapers
* 📻 `fa-solid fa-radio` — Audio Broadcasting / Radio
* 📺 `fa-solid fa-tv` — Television Networks
* 📡 `fa-solid fa-satellite-dish` — International News Wires
* 🏛 `fa-solid fa-landmark` — Government / Parliamentary Bulletins
* 🖊 `fa-solid fa-pen-nib` — Independent Opinion / Literary Journals

---

## 📝 Submission Checklist

1. **HTTPS Enforcement:** Ensure the `url` uses `https://` rather than `http://`.
2. **Unique ID:** Verify that `id` does not conflict with existing entries.
3. **Bilingual Accuracy:** Ensure the publisher summary is concise and neutral.