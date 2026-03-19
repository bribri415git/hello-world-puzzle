# Hello World Puzzle

A single-page drag-and-drop letter puzzle game where the player unscrambles "hello world".

## Live URL

https://elegant-semifreddo-f7e414.netlify.app

## Tech stack

- Pure vanilla HTML, CSS, and JavaScript — no frameworks, no build step, no dependencies
- Web Audio API for all sound (no audio files)
- HTML5 Drag and Drop API for interaction
- Single file: `index.html`

## How it works

- The 10 letters of "hello world" (space excluded) are shuffled into a pool at the bottom
- The player drags letters into 10 answer slots at the top (a visual gap separates the two words)
- When a tile lands in the correct slot it locks in place (green), plays a tone, and cannot be moved again
- Any unlocked tile can be dragged freely between slots or back to the pool; dropping onto an occupied slot displaces the existing tile to the pool
- Correctness is letter-based, not tile-based: any 'l' tile in any 'l' slot counts as correct (friendlier UX given duplicate letters)
- When all 10 slots are correctly filled, a celebratory arpeggio plays and a congratulations message animates in

## Audio design

All audio is synthesised via Web Audio API (no files):
- Each correct placement plays a sine-wave tone from an ascending pentatonic-ish scale (`SLOT_TONES` array), so pitch rises left to right as the puzzle fills in
- Completion plays a C-major arpeggio (C5→E5→G5→C6→E6) followed by a high sparkle note at C7
- `AudioContext` is created lazily on first interaction to satisfy browser autoplay policies

## Key implementation decisions

- **Space handled as a visual gap, not a tile** — the gap div is inserted before slot index 5 (`SPACE_BEFORE = 5`), keeping the draggable set to exactly 10 letters
- **Tile IDs === array indices** — `tiles[id]` works as a direct lookup; the array is never reordered
- **Pool order is preserved** — `poolOrder` tracks the display sequence so tiles don't jump around when others are moved in/out
- **`dragId` is cleared at the top of each drop handler** (not in `dragend`) — avoids stale-state bugs when the source element is removed from the DOM during a re-render
- **Full re-render on every state change** — `render()` tears down and rebuilds both slot and pool areas; simple and correct given the small scale
- **No `netlify.toml`** — deploy is plain static; the `--dir .` flag points Netlify at the repo root

## Deployment

Deployed with the Netlify CLI (installed globally via npm):

```bash
npm install -g netlify-cli
netlify login
netlify deploy --create-site --dir . --prod
```

To redeploy after changes:

```bash
netlify deploy --dir . --prod
```

The site is linked via the Netlify CLI's local state. If that state is lost, re-link with `netlify link` before deploying.

## Browser compatibility

- **Desktop:** works in all modern browsers (Chrome, Firefox, Safari, Edge)
- **Mobile/touch: not supported** — HTML5 Drag and Drop API has no touch event support, so the puzzle is non-interactive on phones and tablets. This is a known limitation, not a bug. Adding touch support would require either the Pointer Events API or a touch-to-mouse shim
- Web Audio API and HTML5 DnD are both baseline-available in every modern desktop browser; no polyfills needed

## Things to know before modifying

- All game logic lives in the `<script>` block at the bottom of `index.html` — there are no other JS files
- The puzzle phrase is set by the `PHRASE` constant at the top of the script; changing it requires updating `SPACE_BEFORE` to match the new word boundary
- `SLOT_TONES` has exactly 10 entries; if the phrase length changes, add/remove tones accordingly
- Styles are in a single `<style>` block in `<head>` — no external CSS
- The app has no state persistence; refreshing resets and reshuffles the puzzle
- The `.netlify/` directory in the project root stores the site link (site ID + team) used by the CLI. It is auto-created on first deploy. It is intentionally listed in `.gitignore` and not committed. If it is missing (e.g. after a fresh clone), run `netlify link` to reconnect to the existing site before redeploying — otherwise `netlify deploy --prod` will create a second site
