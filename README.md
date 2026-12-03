# Astra's Gif Maker

*By Astra.*

Gif Giraffe looks after **Astra's GIF Maker**, a GIF maker that runs entirely in your browser. Frames you add never leave the page: there is no upload and no server.

Its pixel twin and nine mood frames are in the hub at `art/frames/gif-giraffe/`, and `https://raw.githubusercontent.com/findastra/astras-pet-os/main/art/app-icons/astras-gif-maker/icon.png` is the idle frame.

## How to run it

Open `index.html` in a browser and press **Open Astra's GIF Maker**, or open `astras-gif-maker-20261022.html` directly.

It is also on GitHub Pages: https://findastra.github.io/astras-gif-maker/astras-gif-maker-20261022.html. Gif
Giraffe's pet program page in the hub shows that page inside its own tool box (`gif-maker-tool`), opened with
`?embed`, the way Astra's Window Star sits in Portfolio Puffer's: no title or footer, no background of its own, and the
page tells the box its height so nothing scrolls inside.

## What Astra's GIF Maker does

- **Frames** — drop in or pick images, reorder them, remove them.
- **Seamless blend** — crossfades between frames, including the loop back to the first, so playback is smooth instead of jumpy.
- **Sparkles** — a starfield overlay: fine coloured dust and bright four-point glints with diffraction spikes. Every star is inset from the edge by its own radius, so none is cut off.
- **Pastel rainbow palette** — twelve swatches in spectrum order, six to a row.
- **Randomize** — one press shuffles delay, blend and sparkle settings.
- **Export** — download the GIF, or send it to a Discord channel with a webhook URL you paste in.

Frames are drawn to *cover* the canvas rather than fit inside it, so there is no letterbox border around images that are not square.

GIF encoding uses [gif.js](https://github.com/jnordberg/gif.js) from a CDN. It tries background workers first; if that script is blocked or stalls, it falls back to encoding on the main thread after 6 seconds instead of hanging.

## Limits

- **Not tested in a browser yet.** The frame-sequencing arithmetic and the page's script were checked on their own; nobody has built a GIF with it end to end.
- The Discord webhook is typed in each time and is never saved.
- Status is **growing**.
- Gif Giraffe has no runtime (L2) and no seat (L3): nothing runs on its own.

Desktop appearance draft updated 2026-10-11: see [desktop details](https://raw.githubusercontent.com/findastra/astras-pet-os/main/desktop-art/gif-giraffe/desktop-pet-20261011.json). This changes the desktop pet, not application features.

## Shorts Factory (a tool of Astra's GIF Maker)

`shorts-factory/` turns a topic, or a script you wrote, into a 1080×1920 vertical MP4 for TikTok, Reels or Shorts:
a script of 5 to 8 slides, one picture per slide, narration per slide, burned-in captions, slow Ken Burns motion and
crossfades. Made for Fuzzbois TikToks, Mommy's promos and VR clips. Full how-to: [docs/shorts-factory-how-to-20261026.html](docs/shorts-factory-how-to-20261026.html).

### How to run it

Needs Python 3.10+ and ffmpeg. On Windows, from `shorts-factory\`:

```powershell
.\run-shorts-factory-20261026.ps1 -Install check   # installs only what is missing (winget), then lists providers
.\run-shorts-factory-20261026.ps1 -Sample          # free offline sample, opens the video
.\run-shorts-factory-20261026.ps1 make --offline --script .\my.json --images "$HOME\Pictures\Fuzzbois"
```

Anywhere else: `cd shorts-factory && python -m shorts_factory make --offline --script examples/fuzzbois-dry-run.json`.

| Stage | Free, offline | Paid (only when chosen) |
|---|---|---|
| Script | a script JSON you write (`--script`) | Anthropic API (`ANTHROPIC_API_KEY`) or OpenAI (`OPENAI_API_KEY`) |
| Pictures | your own folder (`--images`), or placeholders | OpenAI Images (`--images-from openai`) |
| Voice | Windows voices (sapi), Piper, espeak-ng, or silent | OpenAI speech (`--tts openai`) |

`--offline` refuses every network provider. Keys are read from environment variables only. Videos go to
`%LOCALAPPDATA%\astras-pet-os\astras-gif-maker\shorts-factory\videos\` unless `--out` says otherwise.

Tests: `cd shorts-factory && python -m unittest discover -s tests` (37 tests; two render real videos when ffmpeg is installed).

### Limits

- Run and checked on Linux only (espeak-ng voice, placeholder and folder pictures). The Windows voice, Piper, the
  PowerShell script and the paid providers have not been run yet.
- Default model names are not checked against the live APIs; set `ANTHROPIC_MODEL`, `OPENAI_MODEL`,
  `OPENAI_IMAGE_MODEL` or `OPENAI_TTS_MODEL` if one is refused.
- Pictures only (no video clips as input), no background music.
