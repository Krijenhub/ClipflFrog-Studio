# ClipFrog Studio

A starter web workspace for short-form videos (Reels, Shorts).

## Features in this starter
- Import and preview a local video.
- Caption list with editable text and start/end times.
- Basic caption styles.
- Export captions as an SRT subtitle file.
- Responsive layout.
- GitHub Actions workflow for GitHub Pages.

## Not built yet
This is not a complete video editor. It does not render a finished video. AI transcription, silence removal, multi-track timeline, music/sound effects, AI voice, background removal, automatic zoom, templates, and Windows desktop packaging are future development tasks.

## Run locally
Install Node.js 20+, then run:
```bash
npm install
npm run dev
```
Open the local Vite address, normally http://localhost:5173.

Build test:
```bash
npm run build
```

## Upload to GitHub
1. Open https://github.com/Krijenhub/ClipflFrog-Studio
2. Select **Add file → Upload files**.
3. Extract this ZIP on your computer.
4. Open the extracted `ClipflFrog-Studio` folder.
5. Select everything inside it, including `src` and `.github`, and drag it into GitHub.
6. Commit changes to the `main` branch.
7. In repository **Settings → Pages**, select **GitHub Actions** as the deployment source.

Expected website address:
https://krijenhub.github.io/ClipflFrog-Studio/

If the repository name changes, update the `base` setting in `vite.config.ts`.
