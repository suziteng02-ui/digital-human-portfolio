# Digital Human Portfolio

An English-language personal portfolio for digital human memorial services, product design and international exploration. The site has a 12-sentence professional introduction, an implemented collaboration case, technology research directions, a film gallery, and a proposed roadmap.

## Preview
Open `index.html` in any modern browser. No installation, framework or build command is required.

## Before publishing
- Confirm the display name `Ziteng` and the 12-sentence introduction.
- Confirm the wording and disclosure permissions for the Xiangtan collaboration. Do not publish a partner's name, logo or private client information without permission.
- Replace video placeholders with permission-cleared videos. Do not present synthetic concept films as genuine client work.
- Technology cards describe research directions; replace them with verified technical details only when confirmed.

## Add films
Create a `videos` folder alongside `index.html`, add an approved compressed MP4, and edit the `films` array near the end of `index.html`. Set `src:'videos/memorial.mp4'` (matching the exact filename and capitalization) and update the title and description. Duplicate an object to add more films. If using a hosted video, use a direct HTTPS MP4 URL, or link to a permission-cleared external video page separately. Avoid publishing original family photographs and private recordings.

## Publish on GitHub Pages
1. Sign in at https://github.com/new and create a public repository named `digital-human-portfolio`.
2. Upload `index.html`, `README.md`, and any approved `videos/` assets to the repository root on the `main` branch. Do not upload the ZIP itself.
3. Open Settings → Pages → Build and deployment → Source → Deploy from a branch. Select `main` and `/ (root)`, then Save.
4. Open the published URL shown in Pages. Its usual format is `https://YOUR-USERNAME.github.io/digital-human-portfolio/`.
5. Check the site without signing in and submit the working public URL to Canvas.

Official documentation: https://docs.github.com/en/pages/quickstart
