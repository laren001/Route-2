# Route

A small installable web app (PWA) for tracking two things on the way to studying abroad:

- **IELTS practice:** log mock scores per section, tag where you lost marks, and count daily True/False/Not Given drills.
- **Funds and plan:** set a savings target, log deposits, see the monthly amount needed, and tick off a checklist of steps.

No accounts, no server, no tracking. Everything is stored in your own browser.

## Use it on an iPhone

1. Open the live link in **Safari**.
2. Tap Share, then **Add to Home Screen**.

## Your data

Data lives in the browser's local storage on one device. Clearing Safari data or reinstalling the app erases it.
Use **Plan, then Copy backup** now and then, and **Restore from backup** to load it on another device.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

The service worker only works over `https` or `localhost`.

## Deploy with GitHub Pages

1. Push these files to the repository root.
2. In **Settings, then Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open `https://<username>.github.io/<repo>/`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Name, colours and icons for installing |
| `sw.js` | Service worker for offline use |
| `icon-180.png`, `icon-512.png` | App icons |

## Updating

After you change a file and push, reload the app twice so the service worker picks up the new version.
If changes don't appear, bump the cache name in `sw.js` (`route-v1` to `route-v2`).

## Notes

The default figures in the Funds tab are examples. Check current requirements with the relevant immigration authority before relying on them.

## License

MIT. See `LICENSE`.
