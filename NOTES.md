# rioodwyer.fyi — project notes

Personal portfolio for Rio O'Dwyer. Drop this in the repo root as `NOTES.md` or fold it into `README.md`.

**Live domain:** [rioodwyer.fyi](https://rioodwyer.fyi) (registered via Cloudflare).
**GitHub:** [rioodwyer1611](https://github.com/rioodwyer1611) · **LinkedIn:** [rio-o-dwyer](https://www.linkedin.com/in/rio-o-dwyer)
**Rule:** no logins, no backend accounts. Cool animations plus a playable game.

---

## Vision and vibe

A Nintendo 3DS-inspired site: a retro CRT boot that lands on a dual-screen home menu, with a small playable Pokémon Emerald-style battle behind one of the tiles.

The boot is in the same family as [gaster-chiang.com](https://www.gaster-chiang.com) ("Gaster OS" — a CRT startup into a desktop-like UI), but it is not a copy. This one is Rio's: BIOS-style typed text, a 3DS-style logo animation, "Press A to start" with a boot chime, then a 3DS home menu with app tiles.

Tone: playful and a bit handheld-console, still readable as a professional portfolio. The game is a **fan project, not affiliated with Nintendo** — that notice must be visible.

---

## Experience flow

1. **First visit.** A CRT overlay is already on (scanlines, flicker, vignette, glow).
2. **BIOS stage.** Typed, monospaced "POST" text (system check flavour, not a real BIOS dump).
3. **Logo stage.** A 3DS-style logo animation, then a fade.
4. **"Press A to start".** Required so the boot chime can play after a user gesture (browsers block autoplay with sound). A or click/tap both count.
5. **Home menu.** Dual-screen 3DS layout: a top "showcase" screen and a bottom tile grid (About, Projects, Awards, Contact, Battle, and later a dashboard panel if the SQL work has a story).
6. **Tiles.** Opening a tile is like opening a 3DS app. Back returns to the menu, not a full reload of the boot.
7. **Return visits.** If `sessionStorage` has the skip-boot flag, jump straight to the home menu. Honour `prefers-reduced-motion` and offer an explicit skip.

---

## Pages and content

Content lives in data files or ordinary Svelte pages, not hard-coded into layout components.

| Tile | What goes here |
|---|---|
| **About** | A short professional story: who Rio is, what he is working toward (data science / Atlassian internship interest), and that this site is a 3DS-inspired portfolio with a playable fan-game. Write this in his voice when the page is built — do not invent a bio here. |
| **Projects** | Work he wants to show, including in-progress board projects: A/B test analysis, product analytics in SQL, dashboard (as a panel inside this site, not a second site), options pricer, Optiver volatility Kaggle, two-node homelab, DIY smart glasses, and the ML battle agent. **Nuaxion** is finished (two games, already on his resume) and can sit here as a shipped item. |
| **Awards** | UQCS GameJam — 1st. UQCS Hackathon — Best Presentation for Fraude. Tanda hackathon — Nov 2026. Keep wording tight; do not invent placements that are not listed. |
| **Contact** | GitHub [rioodwyer1611](https://github.com/rioodwyer1611) and LinkedIn [rio-o-dwyer](https://www.linkedin.com/in/rio-o-dwyer). **Do not put an email address on the site.** |
| **Battle** | The Emerald-style game (see below), plus the fan-project notice. |

No account walls, comments, or visitor logins.

---

## Tech stack

| Piece | Choice |
|---|---|
| Framework | **SvelteKit**, **Svelte 5 runes**, TypeScript |
| Output | `@sveltejs/adapter-static` → `build/`. `fallback: '404.html'`. `prerender = true` in `src/routes/+layout.ts` |
| CSS | **Tailwind**, with `@tailwindcss/typography` only (no forms plugin) |
| Font | `@fontsource/press-start-2p` |
| Motion | Svelte transitions, `tweened`, and `spring` |
| Game | **Phaser 3** inside a Svelte component; battle **engine is pure TypeScript** (no Phaser imports) |
| Runtime / package manager | **Bun** (`bunx`, `bun install`, `bun run dev`, `bun run build`) |
| Quality | Prettier and ESLint |
| Later | `onnxruntime-web` for an in-browser opponent model |

No Next.js, no Vite-only SPA scaffold, no auth provider.

---

## Setup commands

```bash
bunx sv create rioodwyer-site
# SvelteKit, Svelte 5, TypeScript, Tailwind, ESLint, Prettier.
# Do not add the Tailwind forms plugin. Add typography after the scaffold if sv does not.

cd rioodwyer-site
bun install
bun add @sveltejs/adapter-static phaser @fontsource/press-start-2p
bun add -d @tailwindcss/typography

# svelte.config.js — adapter-static with fallback: '404.html'
# src/routes/+layout.ts — export const prerender = true

bun run dev
bun run build    # writes build/
```

Push the repo to GitHub from day one under `rioodwyer1611`.

`onnxruntime-web` is added later, when a trained model exists — not on day one.

---

## Folder structure

```
src/lib/components/    BootScreen, HomeMenu, CrtOverlay
src/lib/engine/        Pure TypeScript battle engine — no Phaser imports
src/lib/game/          Phaser scenes (battle UI, sprites, input)
src/routes/            SvelteKit pages (home menu + About / Projects / Awards / Contact)
static/sprites/        Gen 3 sprites (local copies)
static/sounds/         Boot chime, battle SFX
static/data/           Roster JSON (6–12 Pokémon)
```

Keep content (copy, roster, links) out of the visual components where you can.

---

## Design system

### Palette (open — pick and lock one)

Ideas, not a final choice:

- **Classic home menu:** off-white / light grey shell, slightly darker bottom screen, soft blue selection glow.
- **Cosmo Black / Aqua Blue:** dark glossy body, teal-aqua highlights, pale status text.
- **Face-button accents:** A red, B yellow/gold, X blue, Y green — for status, progress, and the "Press A" prompt, not for body text.

Stay high-contrast enough to read on a desktop wallpaper and through the CRT overlay. Lock hex values in a Tailwind theme once you choose.

### Type

- UI / boot / battle text: **Press Start 2P** via `@fontsource/press-start-2p`.
- Longer About / Projects / Awards copy: a readable sans (system or a Tailwind default) so paragraph text is not all pixel font.
- Keep typography plugin styles for markdown-like project writeups.

### CRT overlay

`CrtOverlay` sits above the whole experience (pointer-events none except where needed):

- Scanlines: `repeating-linear-gradient`
- Subtle flicker (low-opacity pulse, not a strobe)
- Vignette and a soft phosphor glow
- Optional slight curvature is fine; sharpness of the 240×160 game canvas comes first

### Motion

- Boot stages and home-menu tiles: Svelte transitions plus `tweened` / `spring` (not a pile of ad-hoc CSS keyframes).
- HP bars in battle: a tweened drain, not an instant snap.
- Battle dialogue: character-by-character typed text, skippable on button / click.
- One motion language, slightly snappy, like a handheld UI.

### Accessibility

- Honour `prefers-reduced-motion`: shorten or skip the boot animation, cut flicker, keep fades small, still land on the home menu.
- **Skip boot:** a visible control, and a `sessionStorage` flag so a refresh in the same tab does not replay the whole startup.
- "Press A to start" must work with keyboard (A / Enter) and pointer.
- CRT effects must not hide text; contrast has to hold with the overlay on.
- Do not rely on colour alone for type effectiveness or HP (labels or patterns as well).

---

## Battle game spec

A small-scale **Pokémon Emerald-style** battle, original enough to be "his own game" in feel, using Gen 3 sprites and data.

| Topic | Decision |
|---|---|
| Render | Phaser 3 in a Svelte component |
| Resolution | **240×160** pixel-perfect, integer-scaled up (no blurry stretching) |
| Roster | 6–12 Pokémon. Gen 3 sprites and stats from [PokéAPI](https://pokeapi.co/), saved to `static/data` as local JSON. Do not hit PokéAPI at runtime on the public site. |
| Team | **Decided later** — keep the player and opponent teams in a config file, not hard-coded in the scene. |
| UI | Emerald command menu: **FIGHT / BAG / POKÉMON / RUN**. HP bars drain with a tween. Battle text types out. |
| Engine | Pure TypeScript in `src/lib/engine`, no Phaser imports. Simplified Gen 3 damage formula, type chart, speed order, a few statuses. |
| Modes | Ship **1v1** first, then **2v2 doubles** (targeting and spread moves). |
| Notice | Visible **"fan project, not affiliated with Nintendo"** copy, because the site uses Nintendo sprites. |

Start the opponent as a simple scripted or random policy. The trained model hooks in later (below).

---

## ML hook

The battle engine must be runnable **headless** (no Phaser, no DOM) in **Bun or Node**, so thousands of simulated battles can be used for training. A Python port of the same rules is an option, not a requirement.

Training lives in the separate "ML Pokémon battle agent" project: random baseline → type-effective heuristic → doubles heuristic → shallow minimax or MCTS → trained policy, scored with Elo and win rate.

Shipping the opponent, once a model exists:

- In the browser with **`onnxruntime-web`**, or
- As a **FastAPI** container on the homelab at **`api.rioodwyer.fyi`**, reached through the Cloudflare Tunnel.

Still no user accounts. The API is only for the agent, if the in-browser path is not enough.

---

## Deployment

Two-node homelab, plus a hosted fallback:

| Piece | Where |
|---|---|
| Site origin | **Inspiron 14 7420 2-in-1**, Ubuntu Desktop 26.04.1 LTS — **Caddy** container serving `build/` |
| Public tunnel | **Latitude 5490**, Ubuntu Server 26.04.1 LTS — **cloudflared** Cloudflare Tunnel (optional replica on the Inspiron) |
| Fallback primary | **Cloudflare Pages** or **GitHub Pages** (more reliable than a used laptop). Homelab then becomes staging and/or the API. |
| API (later) | FastAPI on the Inspiron, hostname `api.rioodwyer.fyi`, same tunnel |
| DNS | Already on Cloudflare. A 29 Nov 2026 RDAP lookup listed the registrar as Cloudflare, Inc — nameservers should already be set if it was bought through Cloudflare Registrar. Confirm in that account; if another registrar holds it, turn DNSSEC off there first, then point at Cloudflare's two nameservers and wait until the zone is Active. |

Do not port-forward the share-house router. Do not expose the home IP in DNS.

Deploy ideas: `git pull` + build on the Inspiron, or GitHub Actions over Tailscale, or a webhook reachable only via Tailscale / the tunnel. Automate so a push updates the site.

---

## Milestones

Matches the project-board widget. Tick these in order.

**Site shell**

1. Scaffold with `bunx sv create`, SvelteKit + Svelte 5 runes + TypeScript, `adapter-static`, `bun run dev`.
2. Confirm `bun run build` writes `build/` (`fallback: '404.html'`, `prerender = true`).
3. Boot sequence: BIOS typed text → 3DS-style logo → fade to the home menu. Drive it with Svelte transitions, `tweened` and `spring`. Set a `sessionStorage` skip flag.
4. CRT overlay: scanlines, flicker, vignette, glow, Press Start 2P.
5. Home-menu tiles and folder layout, plus **"Press A to start"** so the boot chime can play after a gesture.
6. Push to GitHub from day one.
7. Fill About, Projects, Awards, and Contact. No logins.

**Game**

8. Pure TypeScript engine: simplified Gen 3 damage, type chart, speed order, a few statuses. Roster of 6–12 in local JSON (PokéAPI as the data source, saved locally).
9. Phaser 3 in a Svelte component: 240×160 integer-scaled canvas, Emerald UI, 1v1 against a simple opponent.
10. Extend engine and UI to 2v2 doubles (targeting, spread moves).
11. Visible "fan project, not affiliated with Nintendo" notice.

**Ship**

12. Confirm Cloudflare DNS for `rioodwyer.fyi` (likely already done).
13. Deploy `build/` through the homelab Caddy + `cloudflared` stack, or Cloudflare Pages / GitHub Pages as the public primary.

**Opponent (separate project, hooks in here)**

14. Headless engine in Bun or Node; random agents can finish a battle.
15. 1v1 heuristic, then doubles heuristic; Elo vs random.
16. Shallow, time-capped minimax or MCTS.
17. Train on thousands of headless battles (1v1 first, then doubles). Evaluate against random, heuristic, and search.
18. Ship the model as the in-game opponent: `onnxruntime-web` or FastAPI at `api.rioodwyer.fyi`.

---

## Open questions

- **Pokémon team** — player and opponent rosters are still TBD. Keep them in config / `static/data`, not in the scene.
- **Art and sound sources** — Gen 3 sprites and PokéAPI data are the starting plan; confirm licences and how they will be credited. Boot chime and battle SFX need a source (original, or clearly licensed). Prefer original or clearly licensed audio.
- **Palette** — classic light home menu vs a darker Cosmo-style shell is still open. Lock it before the boot and tiles are half-themed in two directions.

When those are decided, update this file and the widget in the same pass.
