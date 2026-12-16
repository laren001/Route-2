# Route

A small installable web app (PWA) for tracking IELTS preparation, study-abroad funds, application planning, and supporting study resources.

## Included

- **IELTS practice:** reading, listening, writing and speaking practice, mock-score logging, weak-spot tags, and daily True/False/Not Given drills.
- **Funds and plan:** set a savings target, log deposits, see the monthly amount needed, and tick off a checklist of steps.
- **Offline resource library:** 259 accessible files from the supplied Google Drive folder are copied into `resources/drive`, including PDFs, Office files, images, text files and exported Google Docs. The Resources tab opens these local copies without internet access.
- **Drive status:** the Resources tab marks folders and files that could not be copied because they were shortcuts or unavailable to the connected Drive account. Those items are still identified and linked to Drive for use when online.
- **Backups:** download and restore the browser-only Route data as JSON.

No Route account, server or tracking is used. Route data is stored in your own browser. The offline library is a snapshot made when the package was built; it does not automatically sync later Drive changes.

## Offline use on an iPhone

1. Deploy the complete folder over HTTPS and open it once while online, or serve the folder locally.
2. Open the **Resources** tab. The copied documents use relative local paths and do not need Google Drive.
3. Add the site to the Home Screen from Safari if you want it as an installed PWA.
4. Keep the downloaded package as the authoritative offline copy. The resource snapshot is approximately 523 MB before ZIP compression.

## Use it on an iPhone

1. Open the live link in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Open the **Resources** tab and choose an item marked **Available offline**.

## Your data

Route data lives in browser local storage on one device. Clearing Safari data or reinstalling the app erases it. Use **Plan → Download backup** regularly, and **Restore from pasted backup** to load it on another device.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

The service worker only works over `https` or `localhost`. The offline library itself is available from the relative `resources/drive` paths.

## Deploy with GitHub Pages

1. Push these files to the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open `https://<username>.github.io/<repo>/`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Dashboard, funds tracker, checklist, backups and offline Resources tab |
| `practice.html` | Reading practice |
| `listening.html` | Listening practice |
| `writing.html` | Writing practice |
| `speaking.html` | Speaking practice |
| `resources/drive/` | Local snapshot of accessible Drive resources |
| `resources/drive/manifest.json` | Offline-library metadata and availability status |
| `manifest.webmanifest` | PWA name, colours and icons |
| `sw.js` | Service worker for offline shell and visited resources |
| `icon-180.png`, `icon-512.png` | App icons |

## Notes

The default figures in the Funds tab are examples. Check current requirements with the relevant immigration authority before relying on them. The IELTS practice material is original challenge material, not official IELTS papers.

## License

MIT, see `LICENSE`.
