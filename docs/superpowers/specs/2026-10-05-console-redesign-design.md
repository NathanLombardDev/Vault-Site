# Console Redesign — Design Spec

Date: 2026-10-05
Branch: `redesign/console`
Reference concept: https://claude.ai/artifact/LFZCVHPi2QNPXXAVdH3RUA (private prototype, sample data)

## Goal

Replace Vault's sidebar + glass-card UI with a console-style "10-foot" UI: top-tab
navigation, full-bleed game art behind every page, the accent color tinted from the
focused game, horizontal shelves of cover art. All 20 routes are redesigned before the
redesign ships. It ships as one release.

## Decisions (agreed)

| Topic | Decision |
|---|---|
| Visual direction | Console / 10-foot, per the reference concept |
| Themes | Keep all 13 themes. A theme supplies background, surfaces and text. The per-game tint replaces only the accent. |
| Navigation | Top tabs Home / Library / Trophies / Stats / Discover. Discover hub links the discovery pages. Avatar menu holds social pages. Icons on the right for System, Notifications, Settings. |
| Scope | All 20 pages redesigned before release, built in three phases on one branch |
| Implementation | In-place view rewrite: change each page's `.html` and `.scss`; keep `.ts` logic unless a page needs new data |

## Non-goals

- No new product features beyond the ones listed here (Discover hub, tint, tint toggle).
  Controls that exist only in the concept (library density, idle-time counting, popup
  sound, reduce-motion setting) are not added.
- No changes to sync, providers, session tracking or data shapes, except the one new
  IPC call below.
- No fake data. Where the concept shows sample numbers, the real page shows real data
  or a designed empty state (see `.kiro/steering/product.md` "Known limitations").

## 1. Tokens and themes (`src/styles.scss`)

Keep every `[data-theme]` block and its existing tokens (`--bg-*`, `--text-*`,
`--surface-*`, `--border-*`, `--neon-*`, `--glass-*`). Add:

- **Fonts.** `--f-display` Bricolage Grotesque, `--f-body` Figtree, `--f-mono`
  JetBrains Mono, each with a system fallback stack. Replace the Inter/Outfit
  `@import` with these families.
- **Tint.** `--tint-h` (hue, set by `AmbientService`), `--tint-s` and `--tint-l`
  (saturation, lightness per theme: dark themes about 90% / 62%, light theme about
  75% / 40% so the accent passes 3:1 on light surfaces). `--tint` resolves to
  `hsl(var(--tint-h) var(--tint-s) var(--tint-l))` when tint is on. When tint is off,
  or no game is focused, `--tint` is `var(--neon-cyan)`, the theme's own accent.
- **Backdrop scrim.** `--scrim` (the color the art fades into, normally
  `--bg-primary`), `--scrim-strength` (dark themes about 0.82, light about 0.9).
- **Platform colors.** `--plat-steam #3987e5`, `--plat-epic #d95926`,
  `--plat-xbox #199e70`, `--plat-emulator #c98500`, `--plat-shadps4 #d55181`,
  `--plat-playstation #9085e9`. This order passed the dataviz palette validator on a
  dark surface (CVD ΔE ≥ 8.4, normal-vision ΔE ≥ 19.3). Charts use them in this fixed
  order; color follows the platform, never rank.

Rewrite the shared classes to the concept's look: `.btn` (pill; `.btn-play` solid,
`.btn-ghost` translucent), `.panel`, `.tile` (3:4 cover and `.wide` 16:9), `.rail`
(horizontal shelf), `.shelf-h`, `.chip`, `.ring` (conic progress), `.switch`, `.seg`,
`.stat`, `.page-h`, `.eyebrow`, `.toast`. Delete shared classes nothing uses after
the rewrite.

Every component colors itself through tokens only, so all 13 themes render correctly.

## 2. Shell (`src/app/app.html`, `app.ts`, `app.scss`)

- Remove the sidebar.
- Top bar: wordmark, tabs (Home = `/dashboard`, Library, Trophies =
  `/achievements`, Stats, Discover = `/discover`). On the right: Now Playing pill, sync
  pill (existing `syncLabel`/`syncNow`), System icon, notification bell with unread
  badge, Settings gear, avatar button.
- Avatar menu (popover, closes on outside click and Esc): Accounts, Profile, Rivalry,
  Twitch (only when linked), YouTube (only when linked). Same `twitchLinked` /
  `youtubeLinked` signals as today.
- Backdrop layer: fixed, behind content, shows the art from `AmbientService` with the
  scrim gradient. Accounts, Settings, System and Notifications dim it (`quiet` mode).
- Update, install and auth-expired banners keep their logic and get restyled to the
  new tokens. Replace the emoji in those banners with line icons.
- `pageTitle` is no longer shown in the shell; each page has its own heading.
- Routes: add `/discover`. All existing routes and their paths stay the same.

## 3. Ambient tint and backdrop

**Renderer: `src/app/core/services/ambient.service.ts`** (new, `providedIn: 'root'`).

- Signals: `art` (CSS background-image value or null), `hue` (number or null), `quiet`
  (boolean), `tintOn` (boolean, from settings).
- `set(game)`: sets `art` through the existing `HeroBgPipe` logic, then asks the main
  process for the hue. Writes `--tint-h` on `document.documentElement`. Ignores a
  late answer for a game that is no longer focused.
- `fallbackHue(title)`: deterministic hash of the title to 0–359. Used only when the
  game has no `imageUrl` or the app runs outside Electron. A `null` from `art:color`
  means the theme accent is used.
- `clear()`: no art, theme accent.

**Main: IPC `art:color`** (new; wired through `preload.ts`, `electron-api.d.ts`,
`ElectronService.artColor(url)`).

- Input: an image URL. Accept only `https:` URLs; return null for anything else.
- Fetch with a 5 s timeout and a 5 MB cap. Decode with `nativeImage.createFromBuffer`,
  resize to 16 px wide, average the bitmap pixels, convert to HSL.
- If saturation is under 15% (grey art), return null so the page keeps the theme
  accent.
- Cache results per URL in `art-colors.json` through `cacheManager.readJson` /
  `writeJson`, the same pattern as `fallback-art.json`. Cache grey/undecodable results
  as null. Do not cache network failures.
- Doing this in the main process avoids the canvas cross-origin block on CDN images.

**Setting:** `tintFromArt` (boolean, default true) is added to the `settings:get`
defaults and shown in Settings → Appearance. When off, `--tint` is the theme accent.

**Who calls `ambient.set`:** Home (focused shelf tile), Game Detail (the game),
Library (first visible game), Trophies (game closest to 100%), Stats (most-played
game). Other pages call `clear()` or set quiet mode.

## 4. Pages

All pages: page heading in `--f-display`, content on the backdrop, panels only where
grouping is needed. Each existing page keeps its current data and actions.

### Phase B: concept pages

| Route | New layout |
|---|---|
| `/dashboard` (Home) | Hero for the focused game (eyebrow platform + last played, title, hours, achievements, Resume + Details). "Jump back in" shelf of recent games: ←/→ move focus and re-tint, Enter opens detail. "Closest to 100%" shelf with rings. This week's playtime bars from `getPlaytimeHistory`. Now Playing replaces the hero when a game is running. Backlog-next shelf when the backlog is not empty. |
| `/library` | Heading, platform filter chips with counts, existing search/sort controls restyled, grid of 3:4 cover tiles with hours and completion under each. Keeps every current filter and action. |
| `/game/:platform/:id` | Full-bleed art (ambient), title, Play and backlog actions, stat strip (hours, completion, achievements, last session), achievement list with rarity. Keeps editions, RPCS3 unlock/relock and every other current action. |
| `/achievements` (Trophies) | Tier count tiles, recent-unlocks shelf, "Closest to 100%" and "Rarest unlocks" panels. Keeps current filters. |
| `/stats` | Total hours headline, platform-share stacked bar with legend (platform colors), most-played bars, last-31-days daily bars on one axis with a faint grid (existing `monthlyPlaytime` data). Every chart has hover values. Keeps any stats the page shows today. |
| `/accounts` | One card per provider: status chip (connected / expires soon / not set up), account name, games, hours, last sync, primary action. Twitch and YouTube cards included. Keeps every link/unlink/key flow. |
| `/settings` | Category list on the left built from today's sections (General, Appearance, Notifications, Storage & Caching, Backup & Restore, About), switches and segmented controls on the right. Appearance holds the theme picker (moved out of General) and `tintFromArt`. Only settings that exist today, plus `tintFromArt`. |
| `/discover` (new) | Hub page: large tiles linking Play Next, Roulette, Backlog, Store, Value and Wrapped, each showing one live fact (for example backlog count). |

### Phase C: remaining pages

Backlog, Play Next (`/suggest`), Roulette, Store, Value (`/pricing`), System,
Profile, Rivalry, Wrapped, Twitch, YouTube, Notifications. Each gets the same
treatment: page heading, shelves or grids of cover tiles where the page lists games,
panels for settings-like content, shared classes only. No layout invented per page
beyond what its content needs.

## 5. Error handling and empty states

- Art missing or failing: tiles use the existing `data-art` fallback (RAWG lookup, then
  `logo.png`). The backdrop falls back to no art.
- `art:color` failure of any kind: null, the renderer uses `fallbackHue`.
- Empty library, no achievements, no playtime history: each shelf or panel shows one
  line saying what will appear and a link to Accounts where relevant. Never sample
  data.

## 6. Accessibility and motion

- Visible focus ring (`--tint`) on every interactive element. Shelves are reachable
  with Tab and arrow keys.
- `prefers-reduced-motion` turns off tile zoom, backdrop cross-fade and view
  entrance animation.
- Text contrast is checked in the dark, light and one colored theme.

## 7. Testing

- `ng build` and `npm run test:electron` pass after each phase.
- New unit test: the main-process color-average function (known bitmap → expected
  hue; grey bitmap → null; non-https URL → null).
- New unit test: `AmbientService.fallbackHue` is deterministic and in range.
- Fix the stale `src/app/app.spec.ts` (it expects `'Hello, vault'`).
- Manual click-through of all 20 routes in the dark, light and one colored theme,
  using the checklist in the implementation plan.

## 8. Cleanup

- Remove the unused `@angular/material` and `@angular/cdk` dependencies (no imports
  in `src/`; verify with a build).
- Update `.superdesign/design-system.md` and `.kiro/steering/product.md` "Design
  language" to describe the console look.
