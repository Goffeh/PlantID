# Plant Families of the World ID App

An offline app for identifying plants to family (and genus) level, made by Goffe Hoving. It runs in the browser and can be installed on a phone or laptop. All data comes from one Excel file, your working file, which stays on the device.

## Install

1. Open the app link in Safari (iPhone) or Chrome/Edge (Android, laptop).
2. iPhone: Share → **Add to Home Screen**. Android: ⋮ menu → **Install app**. Laptop: the install icon at the right of the address bar.
3. Open the installed app once with internet. After that it works offline.

On an iPhone, the installed app and Safari keep separate storage, so load your file in the installed app.

## Load your data

Tap **📂 Working file** → **Load your xlsx** and pick `All_plant_families_of_the_world_vNN.xlsx`. The file becomes the working file and stays on the device until you load another one.

The xlsx needs:
- a sheet **All plant families** with a `Family` column and the trait columns (Growth Form, Leaf Characteristics, Flower Characteristics, Stamen Characteristics, Fruit Characteristics, Distribution, Reproductive Strategy, Common Dispersal Type, Uses/other info)
- a sheet **Genera** with `Family`, `Genus` and the same trait columns

## Search

- **🌿 Families | 🌱 Genera** at the top switches between the family sheet and the Genera sheet. The search boxes are the same for both.
- Type in a box to keep plants with that word. Part of a word works (*stipul*, *epiphyt*). Numbers only match whole numbers (*5* does not find 15).
- **+** adds another box for the same trait (up to 10).
- **Show All** lists everything, 150 cards at a time (**Show more** for the rest).
- Tap a card to open it. Words with a dotted line show their meaning when tapped.

## Add data in the field

1. Tap **✏️ Add Data** and choose **Family sheet** or **Genera sheet**.
2. Find the family or genus and tap **✏️** next to a column.
3. Choose **Add to the end** or **Replace all**, type the text and an optional source or note, and tap **💾 Save in working file**.

The text goes straight into the xlsx in red. The note goes into the Changes column, for example `v46 (red, field edit 2026-12-14): Leaf Characteristics added in the field (own observation, Rota)`. **＋ New row** adds a family or genus at the bottom of its sheet. **↩ Undo last change** takes back the most recent change.

## Save

- **💾 Save xlsx to Files** saves the working file under the same name.
  - iPhone: Save to Files → same folder → **Replace**.
  - Laptop (Chrome or Edge): writes straight into the file you loaded.
  - Android and Safari/Firefox on a laptop: downloads the file to Downloads.
- **📄 Save a copy** saves a backup with the date in its name.

Work on one device at a time. To continue on another device, send it the saved file and load it there.

## Looks

The round button at the top right switches between light, dark and clay (soft brown tones). **Aa** is field mode, with bigger text and strong contrast for bright sun.

## Files in this repository

| File | What it is |
|---|---|
| `index.html` | the whole app |
| `sw.js` | makes the app work offline; change `VERSION` when you upload a new `index.html` so phones update |
| `manifest.json` | name and icons for installing |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | app icons |

## Sources

Data compiled by Goffe Hoving. Main sources: Christenhusz, Fay & Chase (2017) *Plants of the World*; Thonner's Key to the Families of Flowering Plants; A Field Guide to Tropical Plant Families; Kubitzki, *The Families and Genera of Vascular Plants*; regional floras; field notes. Family limits follow APG IV, with the APG V (2026) changes added. The traits are a guide: check a plant against a local flora before relying on it.
