# One-Shot Forge

A browser-based adventure workshop for original D&D 5e one-shots, designed for modular 5 × 5 dry-erase dungeon tiles (one square = five feet).

## Launch

Open `index.html` locally or use GitHub Pages once enabled: https://mattsimoto.github.io/one-shot-forge/

## Version 1.1

- Two-stage Ollama writer (outline + full adventure), with a validation/repair pass and cancellation. The external prompt/import workflow uses the same authoring contract.
- Terrain-specific illustrated SVG maps, DM/player and ink-saving modes, per-tile atlases with coordinate drawing instructions, and the original PNG/SVG and actual-size tile printing tools.
- Stylized front/rear vector standees plus a local artwork studio for matched uploaded illustrations; custom artwork travels with exported project JSON.
- Print-ready GM booklet with title page, contents, encounter index, numbered scenes and separate bestiary, puzzle, cartography and standee appendices.

### Local AI setup

Install Ollama, pull an instruction-capable model, and configure it to allow the exact website origin `https://mattsimoto.github.io` (see Ollama's `OLLAMA_ORIGINS` setting). Start the local server, select **AI writer (Ollama)** in the app, enter its endpoint and installed model name, and use **Test connection**. Browser restrictions on HTTPS-to-local connections and local network access vary. An appropriately secured HTTPS Ollama endpoint is another option. Never expose an unauthenticated local inference server publicly. The app does not include a hosted AI backend or store provider keys. If connection fails, copy the AI prompt to an AI chat and paste/import its JSON. The local AI path has not been tested against a real running model.

The offline generation, map/atlas and booklet rendering were smoke-tested with a simulated DOM for all three durations. Browser print sizing and real AI quality still require live testing.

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
