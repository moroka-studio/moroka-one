# MOROKA ONE

**ONE APP. MANY TOOLS.**

MOROKA ONE is a responsive browser-based utility toolkit by MOROKA STUDIO. This edition is intended as a convenient personal toolkit for members of the Grand Mobile community. It is an independent, unofficial project and is not affiliated with or endorsed by Grand Mobile.

## Current foundation

- Responsive glassmorphism interface for desktop and mobile
- QR generator: URL, text, Wi-Fi, email and phone payloads
- QR styling: colors, gradients, dot styles, center logo, caption and transparent background
- PNG, SVG and PDF export
- QR scanning with camera or uploaded image
- Local QR history and favorites
- Image compression and format conversion
- ZIP archive creation
- Experimental browser-based video recoding (support varies by browser/device)
- PWA manifest, app icon and service worker

## Deploy

1. Open repository **Settings → Pages**.
2. Set source to **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`.
4. Save and wait for GitHub Pages to publish the site.

Camera access requires HTTPS or localhost.

## Privacy

Files are processed in the browser. QR history and favorites are stored in local browser storage. Third-party libraries are currently loaded from public CDNs, so an internet connection is required for those modules.

## Known limitations

- Video recoding depends on MediaRecorder, canvas capture and browser codec support. Audio preservation is not guaranteed on every device.
- Some mobile browsers may not support video capture/re-encoding.
- GitHub Pages serves static files only; no backend or cloud file storage is included.
- Before a public release, test on real Android, iOS and desktop browsers and add PNG app icons if required by target platforms.

## License

Add a project license before public redistribution.
