# Nagarajan KC — Portfolio Website

This is a GitHub Pages-ready portfolio website built from the supplied portfolio source and updated with the details in the supplied resume.

## Files

- `index.html` — complete website (HTML, CSS and JavaScript).
- `assets/hero-art.svg` — abstract hero banner artwork.
- `assets/nagarajan-photo.webp` — Nagarajan KC profile photograph displayed in the About section.
- `assets/nagarajan-mark.svg` — optional NK monogram artwork.
- `assets/Nagarajan_KC_Digital_Marketing_Resume.pdf` — downloadable resume.

## Publish with GitHub Pages

1. Create a new GitHub repository (or open the repository where you want this portfolio).
2. Upload `index.html` and the complete `assets` folder. Keep the folder structure unchanged.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

## Update contact details

Open `index.html` and search for `const CONFIG` near the bottom of the file. The name, tagline and WhatsApp details are stored there. The visible phone and email links are in the Contact section.

## Important

The page uses relative paths for files in `assets/`. Do not upload only `index.html`; upload the full `assets` folder too. The contact form opens WhatsApp with the visitor's message; it does not store form submissions on a server.
