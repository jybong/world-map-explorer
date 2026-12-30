# 🌍 World Map Explorer

An interactive, single-page web app to learn the locations, crisp SVG flags, and capital cities of all **195 UN-recognized countries**.

🔗 **Live Demo:** [https://jybong.github.io/world-map-explorer/](https://jybong.github.io/world-map-explorer/)

---

## ✨ Features

- **All 195 UN-Recognized Countries:** Covers all 193 UN member states plus Vatican City and Palestine.
- **Hover-to-Explore & Click-to-Pin:** Point at any country to highlight its borders, drop a labeled pin on its capital city, and view its flag, continent, and coordinates.
- **Microstates & Small Islands:** Enlarged golden markers make small nations (e.g., Singapore, Vatican City, Monaco, Malta, Maldives, Caribbean & Pacific islands) easy to hover and click.
- **Smooth Navigation:** Zoom and pan controls paired with a searchable sidebar for countries and capitals.
- **Continent Filters:** Practice one region at a time (Africa, Asia, Europe, North America, Oceania, South America).
- **4-Mode Quiz:** Test your memory with live score and streak tracking:
  1. **Country → Click Map**
  2. **Flag → Click Map**
  3. **Capital → Country**
  4. **Flag → Capital**

---

## 🛠️ Tech Stack & Data Sources

- **Frontend:** Vanilla HTML, CSS, and JavaScript (single self-contained `index.html` file)
- **Map Rendering:** [D3.js v7](https://d3js.org/) & [TopoJSON](https://github.com/topojson/topojson-client) using `world-atlas` (`countries-110m.json`)
- **Flags:** SVG flags served via [FlagCDN](https://flagcdn.com/)

---

## 🚀 Running Locally

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (internet connection required for map borders and SVG flags).

---

## 🗺️ Roadmap

- [ ] Add light/dark theme toggle
- [ ] Add timed quiz challenge mode
- [ ] Save best quiz streaks in browser `localStorage`
- [ ] Add extra country facts (population, currency, languages)
