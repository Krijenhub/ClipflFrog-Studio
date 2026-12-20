# ClipForge Studio

A local-first short-form video editing starter project. This is the first UI milestone, not a finished video editor.

## Current features
- Import and preview a local video in the browser.
- Portrait (9:16), landscape (16:9), and square preview layouts.
- Editable caption text and start/end timing.
- Caption overlay preview with three basic styles.
- Timeline visualization for video and caption clips.
- Export caption tracks as `.srt`.

## Run locally
1. Install Node.js LTS.
2. Extract this folder.
3. Open a terminal in this folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL printed by Vite.

Build check:

```bash
npm run build
```

## GitHub
Create a new empty GitHub repository named `clipforge-studio`, then run:

```bash
git init
git add .
git commit -m "Initial ClipForge Studio starter"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/clipforge-studio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Desktop direction
See `desktop/README.md`. The intended desktop shell is Tauri 2, sharing the React UI. Native FFmpeg and whisper.cpp should be integrated as local desktop capabilities in a later milestone.

## Planned milestones
1. UI and caption editing (current starter).
2. Local Whisper transcription with language selection.
3. FFmpeg media processing and MP4 export.
4. Silence detection/removal and audio tracks.
5. Caption presets, animation and reusable templates.
6. Local TTS, background removal and smart reframing.
7. Tauri desktop packaging and Windows installer.

## Important limits
- Automatic transcription, MP4 rendering, silence removal, AI voice generation, and background removal are not connected in this starter yet.
- Browser video processing can be memory-intensive. Native desktop FFmpeg is the preferred route for longer videos and 4K exports.
- Model weights and sound assets have their own licenses and must be checked individually before redistribution.
