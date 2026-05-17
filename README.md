# Keeping Connections Alive

An interactive web zine version of a 2,038-word short story about a Turkish-British family in 2026 deciding whether to retire their grandmother's posthumous AI persona, hosted by a fictional griefbot service called *Memora*. Co-created with a large language model (Claude, Anthropic) as part of the **AI Futures** module, London Interdisciplinary School.

Submitted as the creative artefact for *AI Assignment 3*. The accompanying 500-word reflective write-up is embedded as the final section of the site.

## View the site

Open `index.html` in any modern browser. 

## Navigate

- **Mouse / touch**: click section numbers (`I · II · III · IV · V · VI · ★`) in the header, or scroll. Sections snap as you go.
- **Keyboard**: `←` / `→` (or `↑` / `↓`, `j` / `k`, `Page Up` / `Page Down`) jump between sections. `Home` / `End` go to the cover or the write-up.
- **Hover**: on the bot's transcript lines (Sections II & IV), hover to reveal fake system metadata — model temperature, token count, latency, occasional `confabulation` tag.
- **Type**: at the end of Section VI there is a live prompt. Type a question and press Enter — the persona has been archived.
- **Dismiss**: the floating *Memora* notifications in the bottom-right of the screen can be closed with `×`.

## Site structure

| File | Purpose |
|---|---|
| `index.html` | The whole site — markup, styles, scripts, sprite definitions |
| `README.md` | This file |

`index.html` is organised top-to-bottom as:

1. **`<style>` block** — design tokens, layout, character colours, section tints, animation rules
2. **`<header>` + progress indicator + notifications widget** — fixed UI chrome
3. **`<main>`** — cover, six story sections (I–VI), the reflective write-up
4. **`<footer>`**
5. **`<script>` block** — sprite renderer, keyboard nav, scroll-snap progress, live prompts, support-log replay animation, coda word-by-word reveal, floating notifications

### Sections of the story

| § | Layout | What it does |
|---|---|---|
| I — Mira | Lean-left prose, large aside on right | First-person POV on a train, listening to the bot |
| II — Conversation log | Centred transcript, monospace | The bot in its native UI |
| III — Ekrem | Lean-right prose, aside on left | The skeptic's interior |
| IV — Customer support | Centred transcript + ToS aside | The platform speaks as itself, with animated typing |
| V — The kitchen | Wide canvas, comic-style speech bubbles | The decision scene, with character-coloured bubbles |
| VI — Coda | Centred italic with word-by-word reveal | The bot's final unbroken sentence, cut off mid-thought |

### Character colours

| | Hex | Used in |
|---|---|---|
| Mira (sage) | `#4a5a4a` | bubble border, P.O.V. tag, pixel sprite shirt |
| Ekrem (dusty blue) | `#4a6a8a` | bubble border, P.O.V. tag, pixel sprite shirt |
| Selma (maroon) | `#8b3a3a` | bubble border, P.O.V. tag, pixel sprite top |

The bot deliberately has no colour, no portrait, no character icon. The asymmetry is part of the argument.

## Pixel art

Three 32×32 character sprites (Mira, Ekrem, Selma) and several decorative motifs (cover heart, coffee cup, phone, tile pattern) are defined inside the `<script>` block as ASCII grids with colour palettes. A small renderer turns each into run-length-compressed SVG at load time. The same sprite is reused at 200×200 in the asides and 36×36 inside speech bubbles, with `image-rendering: pixelated` keeping the pixels crisp at every scale.

## Planned, not implemented: voice acting

A future iteration would include recorded human voice for the three human-POV sections (I, III, V) and a deliberately synthesised voice for the bot transcripts and coda — the cloning artefacts left audible. The HTML scaffolding for the audio elements is already in place as commented-out blocks in each section. To enable, uncomment, and drop an `.mp3` into `assets/audio/`. This was descoped from the submission due to time constraints; the design intent is to perform the asymmetry argument by giving the three humans recorded voice in the author's own reading while leaving the bot's voice machine-synthesised.

## Browser support

Tested in Chrome, Firefox and Safari (current versions). Uses CSS grid, CSS custom properties, `scroll-snap-type`, `backdrop-filter`, and standard ES2015+ JavaScript. No IE support.

## Citations referenced in the write-up

- Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the dangers of stochastic parrots: Can language models be too big? 🦜. *Proceedings of FAccT '21*. https://doi.org/10.1145/3442188.3445922
- Hollanek, T., & Nowaczyk-Basińska, K. (2024). Griefbots, deadbots, postmortem avatars. *Philosophy & Technology*, *37*, 63. https://doi.org/10.1007/s13347-024-00744-w
- Öhman, C., & Floridi, L. (2018). An ethical framework for the digital afterlife industry. *Nature Human Behaviour*, *2*(5), 318–320. https://doi.org/10.1038/s41562-018-0335-2
