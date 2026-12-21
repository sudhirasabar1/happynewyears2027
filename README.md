# New Year 2027 Wishing App 🎆

A responsive New Year 2027 wishing page with an animated gift, fireworks, countdown, personal fortune, and shareable name links.

## Live demo with GitHub Pages

After uploading this project to a GitHub repository:

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. Wait for GitHub Pages to publish the site. The URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

## Run locally

Open `index.html` in a modern browser. For best results, use VS Code with the Live Server extension.

## Personal wish links

Once the page is published, enter a name in the form and create a link. The app generates a shareable link for WhatsApp, Facebook, Telegram, X, and the device's native share menu.

## Blogger installation

The Blogger XML theme is included at `blogger/theme.xml`. Follow `blogger/BLOGGER-SETUP.md` to install it on Blogger. **Do not upload the XML theme as the GitHub Pages homepage**; GitHub Pages uses the root `index.html`.

## Advertising

Adsterra placeholders are included in the source. Add your own approved ad snippets only where the comments identify the matching ad slot. Do not add scripts that encourage accidental clicks or make ads a condition for opening the wish.

## Project files

- `index.html` — GitHub Pages / standalone web version.
- `blogger/theme.xml` — Blogger theme version.
- `blogger/BLOGGER-SETUP.md` — Blogger installation and customization notes.

## Notes

- The countdown uses each visitor's local time zone.
- Sound is off by default.
- Reduced-motion preferences are respected.
- This is a static front-end project; no server or database is required.
