# Fresh Home — Chores, Pantry & Beauty Tracker

A single-file, static HTML app (Frutiger Aero style, mobile friendly) that tracks:

- **Chores** — how often each needs doing, when it was last done, what's overdue.
- **Pantry & supplies** — purchase history per item, last bought, usual restock interval.
- **Beauty & wellness** — product inventory, when each was opened, and the advised use-by date: the earlier of the printed expiry and the months it keeps once open. This tab has its own vaporwave look.

Data is stored in an Excel workbook in OneDrive (sheets: `Chores`, `ChoreLog`, `Items`, `Purchases`, `Beauty`) via Microsoft Graph. Without sign-in it runs locally in the browser, with `.xlsx` import/export in Settings.

## Setup
1. Serve `index.html` over `https://` or `http://localhost` (e.g. GitHub Pages).
2. In Entra, add the page URL as a redirect URI under the **Single-page application** platform. Delegated permissions: `Files.ReadWrite`, `User.Read`.
3. Open the app and sign in with a personal Microsoft account. The client ID and workbook path are set in `DEFAULTS` near the top of the script in `index.html`.

## Bust images
`busts/` holds recolored cutouts of public domain (CC0) photos from The Metropolitan Museum of Art: [248741](https://www.metmuseum.org/art/collection/search/248741), [248803](https://www.metmuseum.org/art/collection/search/248803), [248897](https://www.metmuseum.org/art/collection/search/248897).
