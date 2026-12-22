# Coal Ridge Memorials

An in-universe fictional memorial archive for Coal Ridge, Ohio. Fully static; no packages or server required.

## Upload to GitHub Pages

1. Extract the zip folder. Open `index.html` to preview (keep the `images` folder beside it).
2. Create a public GitHub repository called `coal-ridge-memorials` under your Coal-Ridge-Archivist account.
3. Upload the extracted contents, including `index.html` and the entire `images` folder, to the repository root.
4. Open Settings → Pages. Select Deploy from a branch, choose main, / (root), and Save.
5. Once deployed, use the public Pages address in the Chronicle's Obituaries link.

## Edit the website later

You only need to edit `index.html` for most changes. Search for these commented sections in GitHub's file editor:

### Add a memorial
Find `memorial-records` near the bottom. Each record occupies one line:
```
Full Name | Birth year | Death year | Age | Surname |
```
Example:
```
Example Resident | 1950 | 2026 | 76 | Resident |
```
Keep the final pipe blank for a general record with an unavailable page. The archive will include new records automatically. The homepage contains 2025 and 2026 records; change `CURRENT_YEAR` in the JavaScript to move the two-year window when the fictional world's calendar moves forward.

### Link a released bot
Find the `bot-links` block. Paste a full HTTPS bot URL after the corresponding pipe, e.g.:
```
frankie | https://janitorai.com/...
margie |
jules |
kal |
```
The directory's name and View obituary link continue to open the memorial. The title inside the memorial will open the bot in a new tab after you provide a URL. Empty destinations show the shared temporary unavailable page. The Contact link also uses this page for now.

### Edit an obituary
Find its `obituary-frankie`, `obituary-margie`, `obituary-jules` or `obituary-kal` text block. Write each paragraph as normal text, separated by a blank line. Keep the surrounding script tags.

### Replace a portrait
Upload a replacement with the same filename in the images folder:
* `frankie.png`
* `margie.webp`
* `jules.png`
* `kal.png`

The four approved portraits are already included. All directory entries use a single neutral silhouette.

## Directory
28 records; 8 recent records, 20 historical records (including Todd's intentional future date), 4 full individual memorials. The archive defaults to surname A–Z; it also supports name search, exact year or year-range filters, alphabetical browsing and chronological sorting.
