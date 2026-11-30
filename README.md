# One-Shot Forge

A browser-based adventure workshop for original D&D 5e one-shots, designed for modular 5 × 5 dry-erase dungeon tiles (one square = five feet).

## Launch

Open `index.html` locally or use GitHub Pages once enabled: https://mattsimoto.github.io/one-shot-forge/

## Features

- 60-, 120-, and 180-minute adventures, party details and character-sheet intake.
- Adventure narration, encounters, original homebrew stat blocks, puzzles, traps and pacing.
- DM and player maps, physical tile drawing guides, printable maps and foldable standees.
- Offline procedural generation, optional local Ollama generation, and structured prompt/import workflow.
- Local browser storage, project export/import and browser printing.

## GitHub Pages

In repository Settings → Pages, select **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save. No build step is required. The `.nojekyll` marker disables Jekyll processing.

## Notes

The offline generator is procedural, not a hosted AI service. Local Ollama requires a separately configured local server and compatible browser permissions/CORS; HTTPS hosting may affect access. PDF text extraction requires the external PDF.js library; scanned sheets need manual transcription. Encounter balance is approximate and should be reviewed by the DM. Do not commit API keys, character sheets or personal campaign data. Uploaded reference adventures and their artwork are not included in this repository.
