# Fish Sightings by Habitat — interactive species chart

A single web page for the "Listening to Tunisia's Posidonia Meadows" StoryMap. It shows the fish sightings chart (established meadow, bare sand, restored plot). Tapping a species name opens its illustration over a dimmed, blurred background, with what to look out for. Tapping anywhere (or pressing Esc) closes it.

## Files
- `index.html`: the whole app (data, layout, interaction)
- `img/*.webp`: the 13 species illustrations (about 1.1 MB total)

## Put it on GitHub Pages
1. Create a new public repository on GitHub, e.g. `fish-sightings`.
2. Upload `index.html` and the `img` folder, keeping the folder structure. Use **Add file → Upload files** and drag both in.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or two the page is live at `https://<your-username>.github.io/fish-sightings/`.

## Embed it in ArcGIS StoryMaps
1. In the story, add a block with **+ → Embed**.
2. Paste the GitHub Pages URL.
3. Choose **Embed** (not "Card"). Set the size to large or full width.
4. A tall embed works best, as the chart has 13 rows. On phones the page scrolls inside the embed.

## Editing
- **Sightings numbers:** `DATA` near the top of the script.
- **Names, "look for" text, sound notes, and drawing sizes:** `SPECIES`. The fourth value is the relative drawing size: 1.0 for the largest, about 0.6 for the smallest.
