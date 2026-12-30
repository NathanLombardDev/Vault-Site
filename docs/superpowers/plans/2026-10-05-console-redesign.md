# Console Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace Vault's sidebar + glass-card UI with the console-style UI (top tabs, full-bleed art backdrop, per-game accent tint, cover-art shelves) across all 20 routes, keeping all 13 themes.

**Architecture:** View-only rewrite of each page's `.html`/`.scss`; component `.ts` logic stays unless a task says otherwise. A new `AmbientService` owns the backdrop art and accent hue; a new main-process IPC `art:color` computes the hue from cover art with `nativeImage`. Global tokens and shared classes in `src/styles.scss` carry the look so every theme works.

**Tech Stack:** Angular 21 (standalone components, signals), Electron 31, SCSS, Vitest via `ng test` (renderer), `node --test` (main process).

**Spec:** `docs/superpowers/specs/2026-10-05-console-redesign-design.md`

**Visual reference:** https://claude.ai/artifact/LFZCVHPi2QNPXXAVdH3RUA (private prototype). Its CSS is the source for the shared classes in Task 5; the plan copies the needed rules so the executor does not need the link.

## Global Constraints

- Keep all 13 `[data-theme]` blocks. Components color themselves through tokens only; no literal colors in component SCSS except the platform tokens and the trophy-tier gradients.
- Fonts: `--f-display` Bricolage Grotesque, `--f-body` Figtree, `--f-mono` JetBrains Mono, each with a system fallback stack.
- Platform colors, fixed order, never re-ordered by rank: `--plat-steam #3987e5`, `--plat-epic #d95926`, `--plat-xbox #199e70`, `--plat-emulator #c98500`, `--plat-shadps4 #d55181`, `--plat-playstation #9085e9`.
- Platform keys in data are `steam | xbox | playstation | epic | emulator | shadps4` (`src/shared/types.ts`).
- No fake data. A missing source shows a designed empty state (one line saying what will appear, plus a link to Accounts where relevant).
- No new product features beyond: Discover hub, ambient tint, `tintFromArt` setting.
- `art:color` accepts only `https:` URLs, 5 s timeout, 5 MB cap.
- All existing routes keep their paths. Add `/discover`.
- Every interactive element has a visible focus ring in `var(--tint)`. `prefers-reduced-motion` disables tile zoom, backdrop cross-fade and view entrance animation.
- No emoji in UI chrome; use line icons (stroke-width 2, 20 px, as in the current sidebar SVGs).
- Commit after each task. Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Spec clarifications made while planning

1. **Null hue rule.** Main returns `null` for grey or undecodable art and for network failure. The renderer treats `null` as "use the theme accent". The title-hash `fallbackHue` is used only when a game has no `imageUrl` or the app runs outside Electron (`ng serve` in a browser). This resolves the spec's two statements about null.
2. **Network failures are not cached** in `art-colors.json` (they are transient); grey/undecodable results are cached as `null`.
3. **Stats time chart** uses the existing last-31-days daily data (`monthlyPlaytime`), not 12 months: history is daily snapshots and may be shorter than a year. Task 1 updates the spec.

## Review Focus

1. Holding ←/→ on Home fires many `ambient.set` calls; late `art:color` answers must not re-tint to a game that is no longer focused. Test: Task 4 "ignores stale answer".
2. A non-https URL (`file:`, `http:`, `data:`, non-string) reaching `art:color` must return `null` without fetching. Test: Task 2 `isArtUrl` cases.
3. Fully transparent or WebP art (`nativeImage` returns empty) must give `null`, not a crash or hue 0. Test: Task 2 transparent bitmap case; Task 3 handler checks `img.isEmpty()`.
4. A brand-new user (no accounts, empty library, no history) must see empty states on Home, Library, Trophies and Stats, never a blank page or console error. Test: Task 7 `dailyHours([])` returns `[]`; manual check in Task 20 with `ng serve` in a browser (no Electron = no data).
5. Turning off "Tint from game art" must persist across restart and immediately restore the theme accent. Test: Task 4 "tintOn false removes tinted class"; manual restart check in Task 20.

---

## File Structure

| File | Responsibility | Task |
|---|---|---|
| `src/electron/services/art-color.ts` (new) | Pure: `isArtUrl`, `rgbToHsl`, `averageHue` | 2 |
| `src/electron/services/art-color.test.ts` (new) | `node --test` for the above | 2 |
| `src/electron/main.ts` | `art:color` handler; `tintFromArt` default in `settings:get` | 3 |
| `src/electron/preload.ts`, `src/electron-api.d.ts`, `src/app/core/services/electron.service.ts` | Wire `artColor(url)` | 3 |
| `src/app/core/services/ambient.service.ts` (new) | Backdrop art, hue, quiet, tintOn; writes `--tint-h` / `.tinted` | 4 |
| `src/app/core/services/ambient.service.spec.ts` (new) | Vitest | 4 |
| `src/styles.scss` | Tokens, fonts, console shared classes | 5 |
| `src/app/app.html`, `app.ts`, `app.scss` | Shell: top bar, tabs, avatar menu, backdrop, banners | 6 |
| `src/app/core/playtime.ts` (new) + `playtime.spec.ts` | Pure `dailyHours(history, days)` shared by Home and Stats | 7 |
| `src/app/features/*/` | Page rewrites | 7–20 |
| `src/app/features/discover/` (new) | Discover hub | 14 |
| `src/app/app.routes.ts` | `/discover` route | 14 |
| `.superdesign/design-system.md`, `.kiro/steering/product.md` | Docs | 21 |

---

## Phase A — Foundation

### Task 1: Baseline

**Files:**
- Modify: `package.json`, `package-lock.json`
- Modify: `src/app/app.spec.ts`
- Modify: `docs/superpowers/specs/2026-10-05-console-redesign-design.md`

- [ ] **Step 1: Confirm Material/CDK are unused**

Run: `grep -rn "@angular/material\|@angular/cdk" src angular.json`
Expected: no output. If anything prints, stop and keep those packages.

- [ ] **Step 2: Remove them**

Run: `npm uninstall @angular/material @angular/cdk`

- [ ] **Step 3: Fix the stale app spec**

Replace `src/app/app.spec.ts` with:

```ts
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { App } from './app';

describe('App', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [App],
      providers: [provideRouter([])],
    }).compileComponents();
  });

  it('should create the app', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });
});
```

- [ ] **Step 4: Run the baseline**

Run: `npx ng build` — Expected: build succeeds.
Run: `npx ng test --watch=false` — Expected: PASS.
Run: `npm run test:electron` — Expected: all pass.

If `ng test` fails for reasons unrelated to `app.spec.ts`, record the failure in the commit message and continue; do not fix unrelated tests.

- [ ] **Step 5: Update the spec with the planning clarifications**

In the spec, section 3, replace the `fallbackHue` bullet with:
"`fallbackHue(title)`: deterministic hash of the title to 0–359. Used only when the game has no `imageUrl` or the app runs outside Electron. A `null` from `art:color` means the theme accent is used."
Replace "Cache null results too." with "Cache grey/undecodable results as null. Do not cache network failures."
In section 4, `/stats` row, replace "12-month bars on one axis with a faint grid" with "last-31-days daily bars on one axis with a faint grid (existing `monthlyPlaytime` data)".

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json src/app/app.spec.ts docs/superpowers/specs/2026-10-05-console-redesign-design.md
git commit -m "chore: drop unused Material/CDK, fix stale app spec, clarify redesign spec"
```

---

### Task 2: Art color math (main process, pure)

**Files:**
- Create: `src/electron/services/art-color.ts`
- Test: `src/electron/services/art-color.test.ts`

**Interfaces:**
- Produces: `isArtUrl(url: unknown): url is string`, `rgbToHsl(r: number, g: number, b: number): [number, number, number]` (h 0–360, s 0–1, l 0–1), `averageHue(bgra: Uint8Array): number | null` (integer 0–359 or null)

- [ ] **Step 1: Write the failing test**

`src/electron/services/art-color.test.ts`:

```ts
// Run: node --test src/electron/services/art-color.test.ts   (Node 22.6+ strips the types)
// Excluded from the Electron tsc build.
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { isArtUrl, rgbToHsl, averageHue } from './art-color.ts';

/** n pixels of one BGRA color — nativeImage.toBitmap() order on Windows. */
const fill = (n: number, b: number, g: number, r: number, a = 255) =>
  Uint8Array.from({ length: n * 4 }, (_, i) => [b, g, r, a][i % 4]);

test('isArtUrl accepts only https strings', () => {
  assert.equal(isArtUrl('https://cdn.example.com/a.jpg'), true);
  assert.equal(isArtUrl('http://cdn.example.com/a.jpg'), false);
  assert.equal(isArtUrl('file:///C:/a.jpg'), false);
  assert.equal(isArtUrl('data:image/png;base64,AAAA'), false);
  assert.equal(isArtUrl('not a url'), false);
  assert.equal(isArtUrl(42), false);
  assert.equal(isArtUrl(undefined), false);
});

test('rgbToHsl on primaries and grey', () => {
  assert.deepEqual(rgbToHsl(255, 0, 0).map(v => +v.toFixed(2)), [0, 1, 0.5]);
  assert.equal(Math.round(rgbToHsl(0, 0, 255)[0]), 240);
  assert.equal(rgbToHsl(128, 128, 128)[1], 0);
});

test('averageHue finds the dominant hue', () => {
  assert.equal(averageHue(fill(16, 0, 0, 255)), 0);     // red
  assert.equal(averageHue(fill(16, 255, 0, 0)), 240);   // blue
  assert.equal(averageHue(fill(16, 0, 200, 0)), 120);   // green
});

test('averageHue ignores grey pixels when colorful ones exist', () => {
  const px = new Uint8Array([...fill(12, 128, 128, 128), ...fill(4, 255, 0, 0)]);
  assert.equal(averageHue(px), 240);
});

test('averageHue returns null for grey, transparent and empty input', () => {
  assert.equal(averageHue(fill(16, 120, 120, 120)), null);
  assert.equal(averageHue(fill(16, 0, 0, 255, 0)), null);
  assert.equal(averageHue(new Uint8Array(0)), null);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test src/electron/services/art-color.test.ts`
Expected: FAIL, cannot find module `./art-color.ts`.

- [ ] **Step 3: Write the implementation**

`src/electron/services/art-color.ts`:

```ts
/** Accent-hue extraction for cover art. Pure, so it runs under node --test. */

export function isArtUrl(url: unknown): url is string {
  if (typeof url !== 'string') return false;
  try { return new URL(url).protocol === 'https:'; } catch { return false; }
}

/** r,g,b 0–255 → [h 0–360, s 0–1, l 0–1]. */
export function rgbToHsl(r: number, g: number, b: number): [number, number, number] {
  r /= 255; g /= 255; b /= 255;
  const max = Math.max(r, g, b), min = Math.min(r, g, b), d = max - min;
  const l = (max + min) / 2;
  if (d === 0) return [0, 0, l];
  const s = d / (1 - Math.abs(2 * l - 1));
  const h = max === r ? ((g - b) / d) % 6 : max === g ? (b - r) / d + 2 : (r - g) / d + 4;
  return [(h * 60 + 360) % 360, s, l];
}

/**
 * Dominant hue of a BGRA bitmap (nativeImage.toBitmap() order). Pixels are
 * weighted by chroma so grey backgrounds don't wash out the art's color.
 * Returns null when the art is effectively grey or fully transparent.
 */
export function averageHue(bgra: Uint8Array): number | null {
  let r = 0, g = 0, b = 0, w = 0;
  for (let i = 0; i + 3 < bgra.length; i += 4) {
    if (bgra[i + 3] < 128) continue;
    const pb = bgra[i], pg = bgra[i + 1], pr = bgra[i + 2];
    const chroma = Math.max(pr, pg, pb) - Math.min(pr, pg, pb);
    r += pr * chroma; g += pg * chroma; b += pb * chroma; w += chroma;
  }
  if (w === 0) return null;
  const [h, s] = rgbToHsl(r / w, g / w, b / w);
  return s < 0.15 ? null : Math.round(h) % 360;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test src/electron/services/art-color.test.ts`
Expected: PASS (5 tests).

- [ ] **Step 5: Commit**

```bash
git add src/electron/services/art-color.ts src/electron/services/art-color.test.ts
git commit -m "feat: add cover-art hue extraction"
```

---

### Task 3: `art:color` IPC and `tintFromArt` default

**Files:**
- Modify: `src/electron/main.ts` (imports line 23 area; `settings:get` at ~line 2400; new handler next to `art:fallback` at ~line 2785)
- Modify: `src/electron/preload.ts` (next to `artFallback`, ~line 96)
- Modify: `src/electron-api.d.ts` (next to `artFallback`, ~line 304)
- Modify: `src/app/core/services/electron.service.ts` (next to `artFallback`, ~line 420)

**Interfaces:**
- Consumes: `isArtUrl`, `averageHue` from Task 2.
- Produces: `ElectronService.artColor(url: string): Promise<number | null>`; `settings:get` result now includes `tintFromArt: boolean` (default `true`).

- [ ] **Step 1: Import the helpers in `main.ts`**

After the `library-merge` import line add:

```ts
import { isArtUrl, averageHue } from './services/art-color';
```

- [ ] **Step 2: Add the default setting**

In the `settings:get` handler, change the defaults object to:

```ts
  return {
    devMode: false,
    theme: 'dark',
    launchOnStartup: false,
    tintFromArt: true,
    ...settings
  };
```

- [ ] **Step 3: Add the handler** directly after the `ipcMain.handle('art:fallback', ...)` line:

```ts
const ART_MAX_BYTES = 5_000_000;
let artColors: Record<string, number | null> | null = null;
/** Accent hue for a cover image, cached per URL. null = keep the theme accent. */
ipcMain.handle('art:color', async (_event, url: unknown): Promise<number | null> => {
  if (!isArtUrl(url)) return null;
  artColors ??= await cacheManager.readJson<Record<string, number | null>>('art-colors.json') || {};
  if (url in artColors) return artColors[url];
  let hue: number | null = null;
  try {
    const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
    if (!res.ok || Number(res.headers.get('content-length') || 0) > ART_MAX_BYTES) return null;
    const buf = Buffer.from(await res.arrayBuffer());
    if (buf.length > ART_MAX_BYTES) return null;
    const img = nativeImage.createFromBuffer(buf);
    // nativeImage decodes PNG/JPEG only; WebP etc. come back empty → theme accent.
    if (!img.isEmpty()) hue = averageHue(img.resize({ width: 16 }).toBitmap());
  } catch {
    return null; // network/timeout: transient, so not cached
  }
  artColors[url] = hue;
  // ponytail: one write per new URL; batch with a debounce if first-run libraries feel slow.
  await cacheManager.writeJson('art-colors.json', artColors);
  return hue;
});
```

- [ ] **Step 4: Wire preload** — after the `artFallback` line in `preload.ts`:

```ts
  artColor: (url: string) => ipcRenderer.invoke('art:color', url),
```

- [ ] **Step 5: Wire the type** — after `artFallback(...)` in `electron-api.d.ts`:

```ts
  /** Accent hue (0–359) from cover art, or null to keep the theme accent. */
  artColor(url: string): Promise<number | null>;
```

- [ ] **Step 6: Wire the service** — after `artFallback()` in `electron.service.ts`:

```ts
  async artColor(url: string): Promise<number | null> {
    return this.isElectron ? window.electronAPI!.artColor(url) : null;
  }
```

- [ ] **Step 7: Build both sides**

Run: `npm run build:electron` — Expected: no errors.
Run: `npx ng build` — Expected: success.
Run: `npm run test:electron` — Expected: all pass.

- [ ] **Step 8: Commit**

```bash
git add src/electron/main.ts src/electron/preload.ts src/electron-api.d.ts src/app/core/services/electron.service.ts
git commit -m "feat: add art:color IPC and tintFromArt setting default"
```

---

### Task 4: AmbientService

**Files:**
- Create: `src/app/core/services/ambient.service.ts`
- Test: `src/app/core/services/ambient.service.spec.ts`

**Interfaces:**
- Consumes: `ElectronService.artColor(url)` (Task 3), `HeroBgPipe` (`src/app/core/hero-bg.pipe.ts`).
- Produces:
  - `fallbackHue(title: string): number`
  - `AmbientService` with signals `art: Signal<string | null>`, `hue: Signal<number | null>`, `quiet: WritableSignal<boolean>`, `tintOn: WritableSignal<boolean>`; methods `set(game: { title?: string; imageUrl?: string } | null): Promise<void>`, `clear(): void`.
  - Side effect: sets `--tint-h` on `document.documentElement` and toggles class `tinted` on it when `tintOn() && hue() !== null`.

- [ ] **Step 1: Write the failing test**

`src/app/core/services/ambient.service.spec.ts`:

```ts
import { TestBed } from '@angular/core/testing';
import { AmbientService, fallbackHue } from './ambient.service';
import { ElectronService } from './electron.service';

describe('fallbackHue', () => {
  it('is deterministic and in range', () => {
    expect(fallbackHue('Elden Ring')).toBe(fallbackHue('Elden Ring'));
    for (const t of ['', 'a', 'Elden Ring', 'Baldur\'s Gate 3', '日本語']) {
      const h = fallbackHue(t);
      expect(h).toBeGreaterThanOrEqual(0);
      expect(h).toBeLessThan(360);
    }
  });
});

describe('AmbientService', () => {
  let answers: Record<string, (h: number | null) => void>;
  let svc: AmbientService;
  const root = document.documentElement;

  beforeEach(() => {
    answers = {};
    TestBed.configureTestingModule({
      providers: [{
        provide: ElectronService,
        useValue: { artColor: (url: string) => new Promise<number | null>(r => (answers[url] = r)) },
      }],
    });
    svc = TestBed.inject(AmbientService);
  });

  it('applies the hue from art:color', async () => {
    const p = svc.set({ title: 'A', imageUrl: 'https://x/a.jpg' });
    answers['https://x/a.jpg'](40);
    await p;
    TestBed.tick();
    expect(svc.hue()).toBe(40);
    expect(root.style.getPropertyValue('--tint-h')).toBe('40');
    expect(root.classList.contains('tinted')).toBe(true);
  });

  it('ignores a stale answer for a game no longer focused', async () => {
    const pa = svc.set({ title: 'A', imageUrl: 'https://x/a.jpg' });
    const pb = svc.set({ title: 'B', imageUrl: 'https://x/b.jpg' });
    answers['https://x/b.jpg'](200);
    await pb;
    answers['https://x/a.jpg'](10);
    await pa;
    expect(svc.hue()).toBe(200);
  });

  it('null from art:color keeps the theme accent', async () => {
    const p = svc.set({ title: 'Grey', imageUrl: 'https://x/g.jpg' });
    answers['https://x/g.jpg'](null);
    await p;
    TestBed.tick();
    expect(svc.hue()).toBeNull();
    expect(root.classList.contains('tinted')).toBe(false);
  });

  it('uses fallbackHue when the game has no art', async () => {
    await svc.set({ title: 'No Art' });
    expect(svc.hue()).toBe(fallbackHue('No Art'));
    expect(svc.art()).toBeNull();
  });

  it('tintOn false removes the tinted class', async () => {
    await svc.set({ title: 'No Art' });
    svc.tintOn.set(false);
    TestBed.tick();
    expect(root.classList.contains('tinted')).toBe(false);
  });

  it('clear() drops art and hue', async () => {
    await svc.set({ title: 'No Art' });
    svc.clear();
    expect(svc.art()).toBeNull();
    expect(svc.hue()).toBeNull();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx ng test --watch=false`
Expected: FAIL, cannot resolve `./ambient.service`.

- [ ] **Step 3: Write the implementation**

`src/app/core/services/ambient.service.ts`:

```ts
import { Injectable, effect, signal } from '@angular/core';
import { ElectronService } from './electron.service';
import { HeroBgPipe } from '../hero-bg.pipe';

/** Stable 0–359 hue from a title, for games without art or outside Electron. */
export function fallbackHue(title: string): number {
  let h = 0;
  for (const c of title) h = (h * 31 + c.codePointAt(0)!) >>> 0;
  return h % 360;
}

/**
 * The page backdrop: which game's art sits behind the UI and which hue tints the
 * accent. Pages call set(game) when focus changes; the shell renders art().
 */
@Injectable({ providedIn: 'root' })
export class AmbientService {
  private readonly _art = signal<string | null>(null);
  private readonly _hue = signal<number | null>(null);
  readonly art = this._art.asReadonly();
  readonly hue = this._hue.asReadonly();
  /** Dims the backdrop on utility pages (Accounts, Settings, System, Notifications). */
  readonly quiet = signal(false);
  /** Settings → Appearance → Tint from game art. */
  readonly tintOn = signal(true);

  private token = 0;
  private readonly heroBg = new HeroBgPipe();

  constructor(private electron: ElectronService) {
    effect(() => {
      const hue = this._hue();
      const root = document.documentElement;
      if (hue !== null) root.style.setProperty('--tint-h', String(hue));
      root.classList.toggle('tinted', this.tintOn() && hue !== null);
    });
  }

  async set(game: { title?: string; imageUrl?: string } | null): Promise<void> {
    if (!game) return this.clear();
    const t = ++this.token;
    this._art.set(this.heroBg.transform(game.imageUrl));
    let hue: number | null;
    if (game.imageUrl && this.electron.isElectron !== false) {
      hue = await this.electron.artColor(game.imageUrl);
    } else {
      hue = fallbackHue(game.title || '');
    }
    if (t !== this.token) return;
    this._hue.set(hue);
  }

  clear(): void {
    this.token++;
    this._art.set(null);
    this._hue.set(null);
  }
}
```

Note: the test's mock has no `isElectron`, so `isElectron !== false` is true and the mock's `artColor` is used. Real `ElectronService` outside Electron has `isElectron === false`, so the browser build uses `fallbackHue`.

- [ ] **Step 4: Run test to verify it passes**

Run: `npx ng test --watch=false`
Expected: PASS. If `TestBed.tick` is not available in this Angular version, replace each `TestBed.tick()` with `TestBed.flushEffects()`.

- [ ] **Step 5: Commit**

```bash
git add src/app/core/services/ambient.service.ts src/app/core/services/ambient.service.spec.ts
git commit -m "feat: add AmbientService for backdrop art and accent tint"
```

---

### Task 5: Tokens, fonts, shared console classes

**Files:**
- Modify: `src/styles.scss`

**Interfaces:**
- Produces (every later task uses these; do not rename): tokens `--f-display --f-body --f-mono --tint --tint-h --tint-s --tint-l --tint-soft --scrim --scrim-strength --plat-*`; classes `.page-h .eyebrow .btn .btn-play .btn-ghost .btn-danger .panel .shelf .shelf-h .rail .tile .tile.wide .tile-plat .tile-name .tile-bar .tile-caption .chip .ring .hunt .switch .seg .stat-grid .stat .empty .toast .live-dot .view`.

- [ ] **Step 1: Replace the font import** (line 1):

```scss
@import url('https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=Figtree:wght@400;500;600;700&family=JetBrains+Mono:wght@500;700&display=swap');
```

- [ ] **Step 2: Add tokens** to the theme-agnostic `:root` block (the one starting `--radius-sm`):

```scss
  --f-display: "Bricolage Grotesque", "Segoe UI", system-ui, sans-serif;
  --f-body: "Figtree", "Segoe UI", system-ui, sans-serif;
  --f-mono: "JetBrains Mono", ui-monospace, Consolas, monospace;

  // Accent tint. AmbientService sets --tint-h and the .tinted class on <html>.
  --tint-h: 190;
  --tint-s: 90%;
  --tint-l: 62%;
  --tint: var(--neon-cyan);
  --tint-soft: color-mix(in srgb, var(--tint) 22%, transparent);

  // Backdrop scrim: the color the art fades into.
  --scrim: var(--bg-primary);
  --scrim-strength: 82%;

  // Platform identity (validated categorical order; color follows platform, never rank).
  --plat-steam: #3987e5;
  --plat-epic: #d95926;
  --plat-xbox: #199e70;
  --plat-emulator: #c98500;
  --plat-shadps4: #d55181;
  --plat-playstation: #9085e9;

  --gold: #e8c26a;
```

Directly after that `:root` block add:

```scss
:root.tinted { --tint: hsl(var(--tint-h) var(--tint-s) var(--tint-l)); }
```

In the `[data-theme="light"]` block add:

```scss
  --tint-s: 75%;
  --tint-l: 40%;
  --scrim-strength: 90%;
  --gold: #a87a1c;
```

- [ ] **Step 3: Set base typography.** In the existing `body` rule (near line 434, the one with `background-color: var(--bg-primary)`), set `font-family: var(--f-body);`. Change every `font-family: 'Outfit'...` in `styles.scss` to `var(--f-display)` and every `'Inter'...` to `var(--f-body)`:

Run: `grep -n "Outfit\|Inter" src/styles.scss` and replace each hit.

- [ ] **Step 4: Append the console layer** at the end of `styles.scss`:

```scss
// ============================================================
// Console layer (redesign). Pages use these; older shared classes
// above are deleted in Task 20 once nothing references them.
// ============================================================
:focus-visible { outline: 2px solid var(--tint); outline-offset: 3px; }

.view { animation: view-in .45s var(--ease-out); }
@keyframes view-in { from { opacity: .4; transform: translateY(8px); } }

.page-h { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 12px 24px; padding-block: 28px 8px; }
.page-h h1 { font: 800 clamp(34px, 5vw, 52px)/1 var(--f-display); letter-spacing: -.02em; margin: 0; color: var(--text-light); text-wrap: balance; }
.page-h p { flex-basis: 100%; color: var(--text-muted); margin: 0; max-width: 60ch; }
.page-h .page-tools { margin-left: auto; display: flex; gap: 10px; flex-wrap: wrap; }

.eyebrow { font: 600 12px var(--f-body); letter-spacing: .18em; text-transform: uppercase; color: var(--tint); }

.btn { display: inline-flex; align-items: center; gap: 10px; padding: 12px 22px; border-radius: var(--radius-pill); border: 0;
  font: 700 14px var(--f-body); cursor: pointer; transition: transform .2s var(--ease-out), background .2s, opacity .2s; }
.btn:active { transform: scale(.97); }
.btn:disabled { opacity: .5; cursor: default; transform: none; }
.btn svg { width: 18px; height: 18px; }
.btn-play { background: var(--text-light); color: var(--bg-primary); }
.btn-play:hover:not(:disabled) { transform: scale(1.04); }
.btn-ghost { background: var(--surface-2); color: var(--text-light); backdrop-filter: blur(12px); }
.btn-ghost:hover:not(:disabled) { background: var(--surface-hover); }
.btn-danger { background: color-mix(in srgb, var(--neon-red) 16%, transparent); color: var(--neon-red); }
.btn-sm { padding: 8px 14px; font-size: 13px; }

.panel { padding: 22px 24px; border-radius: 20px; background: var(--bg-card); border: 1px solid var(--border-color);
  backdrop-filter: blur(16px); min-width: 0; }
.panel > h2, .panel-title { font: 700 18px var(--f-display); margin: 0 0 16px; display: flex; justify-content: space-between; align-items: baseline; gap: 12px; color: var(--text-light); }
.panel > h2 span, .panel-title span { font: 500 13px var(--f-body); color: var(--text-muted-dark); }
.cols { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 380px), 1fr)); gap: 18px; margin-top: 22px; }

.shelf { margin-top: 26px; }
.shelf-h { display: flex; align-items: baseline; gap: 14px; margin-bottom: 12px; }
.shelf-h h2 { font: 700 20px var(--f-display); margin: 0; color: var(--text-light); }
.shelf-h span { color: var(--text-muted-dark); font-size: 13px; }
.shelf-h a { margin-left: auto; color: var(--text-muted); font-size: 13px; font-weight: 600; text-decoration: none; }
.shelf-h a:hover { color: var(--text-light); }
.rail { display: flex; gap: 16px; overflow-x: auto; padding: 10px 4px 18px; margin-inline: -4px; scroll-snap-type: x proximity; scrollbar-width: none; }
.rail::-webkit-scrollbar { display: none; }

.tile { flex: 0 0 auto; width: 168px; aspect-ratio: 3 / 4; border-radius: 14px; position: relative; overflow: hidden; display: block;
  scroll-snap-align: start; background: var(--surface-2); border: 0; padding: 0; cursor: pointer; color: #fff; text-decoration: none;
  box-shadow: 0 10px 30px rgba(0, 0, 0, .45); transition: transform .35s var(--ease-out), box-shadow .35s; }
.tile.wide { width: 300px; aspect-ratio: 16 / 9; }
.tile img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.tile:hover, .tile.is-focus { transform: scale(1.06); box-shadow: 0 0 0 3px var(--text-light), 0 18px 40px rgba(0, 0, 0, .6); z-index: 2; }
.tile-plat { position: absolute; top: 10px; left: 10px; font: 700 10px var(--f-mono); letter-spacing: .08em; padding: 3px 7px;
  border-radius: 5px; background: rgba(0, 0, 0, .6); color: #fff; text-transform: uppercase; }
.tile-name { position: absolute; inset: auto 0 0; padding: 30px 12px 12px; text-align: left; font: 700 15px/1.15 var(--f-display);
  background: linear-gradient(transparent, rgba(0, 0, 0, .78)); color: #fff; }
.tile-bar { position: absolute; left: 0; bottom: 0; height: 3px; background: #fff; }
.tile-caption { margin-top: 10px; font: 500 12px var(--f-mono); color: var(--text-muted); display: flex; justify-content: space-between; gap: 8px; }
.tile-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 22px 18px; }
.tile-grid .tile { width: auto; }

.chip { padding: 7px 14px; border-radius: var(--radius-pill); border: 1px solid var(--border-color); color: var(--text-muted);
  font: 600 13px var(--f-body); background: var(--surface-1); cursor: pointer; }
.chip:hover { color: var(--text-light); }
.chip.active, .chip[aria-pressed="true"] { background: var(--text-light); color: var(--bg-primary); border-color: var(--text-light); }
.chip em { font-style: normal; font-family: var(--f-mono); opacity: .6; margin-left: 4px; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; }

.ring { --p: 0; width: 58px; height: 58px; flex: none; border-radius: 50%; display: grid; place-items: center; color: var(--text-light);
  background: radial-gradient(closest-side, var(--bg-secondary) 78%, transparent 80% 100%),
              conic-gradient(var(--gold) calc(var(--p) * 1%), var(--surface-2) 0);
  font: 700 13px var(--f-mono); }
.hunt { flex: 0 0 auto; width: 280px; display: flex; gap: 14px; align-items: center; padding: 14px; border-radius: 16px; text-align: left;
  background: var(--bg-card); backdrop-filter: blur(16px); border: 1px solid var(--border-color); color: var(--text-light);
  cursor: pointer; text-decoration: none; transition: border-color .2s, transform .3s var(--ease-out); }
.hunt:hover { border-color: var(--tint); transform: translateY(-3px); }
.hunt b { display: block; font: 700 15px var(--f-display); }
.hunt small { color: var(--text-muted); font-size: 12.5px; }

.switch { position: relative; width: 50px; height: 30px; flex: none; display: inline-block; }
.switch input { position: absolute; inset: 0; opacity: 0; cursor: pointer; margin: 0; z-index: 1; }
.switch span { position: absolute; inset: 0; border-radius: 99px; background: var(--surface-hover); transition: .25s var(--ease-out); }
.switch span::after { content: ""; position: absolute; top: 3px; left: 3px; width: 24px; height: 24px; border-radius: 50%;
  background: var(--text-light); transition: transform .25s var(--ease-out); }
.switch input:checked + span { background: var(--tint); }
.switch input:checked + span::after { transform: translateX(20px); background: #fff; }
.switch input:focus-visible + span { outline: 2px solid var(--tint); outline-offset: 3px; }

.seg { display: inline-flex; padding: 3px; border-radius: 99px; background: var(--surface-2); }
.seg button { padding: 6px 14px; border-radius: 99px; border: 0; background: none; font: 600 13px var(--f-body); color: var(--text-muted); cursor: pointer; }
.seg button.active, .seg button[aria-pressed="true"] { background: var(--text-light); color: var(--bg-primary); }

.stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1px; border-radius: 16px; overflow: hidden; background: var(--border-color); }
.stat-grid .stat { background: var(--bg-card); backdrop-filter: blur(14px); padding: 16px 18px; }
.stat-grid .stat b { display: block; font: 800 28px/1.1 var(--f-display); font-variant-numeric: tabular-nums; color: var(--text-light); }
.stat-grid .stat span { font-size: 12px; color: var(--text-muted-dark); text-transform: uppercase; letter-spacing: .12em; }

.empty { padding: 28px; border-radius: 16px; border: 1px dashed var(--border-color); color: var(--text-muted); text-align: center; }
.empty a { color: var(--tint); font-weight: 600; }

.toast { position: fixed; left: 50%; bottom: 28px; transform: translateX(-50%); z-index: 50; padding: 12px 20px; border-radius: 99px;
  background: var(--text-light); color: var(--bg-primary); font-weight: 700; box-shadow: var(--elev-3); }

.live-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--neon-green); box-shadow: 0 0 10px var(--neon-green); animation: live-pulse 2s infinite; display: inline-block; }
@keyframes live-pulse { 50% { opacity: .35; } }

@media (max-width: 720px) {
  .tile { width: 132px; } .tile.wide { width: 240px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
  .tile:hover, .tile.is-focus { transform: none; }
}
```

- [ ] **Step 5: Build**

Run: `npx ng build` — Expected: success (SCSS compiles; existing pages still render with old classes).

- [ ] **Step 6: Commit**

```bash
git add src/styles.scss
git commit -m "feat: add console tokens, fonts and shared classes"
```

---

### Task 6: Shell

**Files:**
- Modify: `src/app/app.html` (full rewrite)
- Modify: `src/app/app.ts`
- Modify: `src/app/app.scss` (full rewrite)

**Interfaces:**
- Consumes: `AmbientService` (Task 4), classes from Task 5.
- Produces: `App.menuOpen: WritableSignal<boolean>`; the shell renders `ambient.art()` as the backdrop and applies `.quiet` from `ambient.quiet()`. Pages never render their own backdrop.

- [ ] **Step 1: Update `app.ts`**

1. Import `AmbientService` and inject it as `protected ambient: AmbientService`.
2. Remove `pageTitle`, `routeTitles`, `updatePageTitle` and the router subscription that called it. Keep the `NavigationEnd` subscription only to close the menu: `.subscribe(() => this.menuOpen.set(false))`.
3. Add:

```ts
  menuOpen = signal(false);

  @HostListener('document:keydown.escape')
  closeMenu() { this.menuOpen.set(false); }

  @HostListener('document:click', ['$event'])
  onDocClick(e: MouseEvent) {
    if (!(e.target as HTMLElement).closest('.avatar-wrap')) this.menuOpen.set(false);
  }
```

(import `HostListener` from `@angular/core`).
4. In `ngOnInit`, where settings load, add after the theme line: `this.ambient.tintOn.set(settings?.tintFromArt !== false);`
5. `platformLabel` stays.

- [ ] **Step 2: Rewrite `app.html`**

```html
<div class="backdrop" [class.quiet]="ambient.quiet()" aria-hidden="true">
  <div class="backdrop-art" [style.background-image]="ambient.art()"></div>
</div>

<div class="shell">
  <header class="top">
    <a routerLink="/dashboard" class="brand" aria-label="Vault home">
      <img src="logo.png" alt="" width="26" height="26" />
      <span>VAUL<b>T</b></span>
    </a>

    <nav class="tabs" aria-label="Main">
      <a routerLink="/dashboard" routerLinkActive="active" class="tab">Home</a>
      <a routerLink="/library" routerLinkActive="active" class="tab">Library <em *ngIf="gameCount() > 0">{{ gameCount() }}</em></a>
      <a routerLink="/achievements" routerLinkActive="active" class="tab">Trophies</a>
      <a routerLink="/stats" routerLinkActive="active" class="tab">Stats</a>
      <a routerLink="/discover" routerLinkActive="active" class="tab">Discover</a>
    </nav>

    <div class="top-r">
      <div class="now" *ngIf="nowPlaying() as np" [title]="np.title">
        <span class="live-dot"></span>
        <span class="now-text">{{ np.title }} <span class="dim">· {{ platformLabel(np.platform) }}</span></span>
      </div>

      <button class="sync" [class.active]="syncing()" (click)="syncNow()" [disabled]="syncing()" title="Sync now">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-2.64-6.36L21 8" /><path d="M21 3v5h-5" /></svg>
        <span>{{ syncLabel() }}</span>
      </button>

      <a routerLink="/system" routerLinkActive="active" class="icon-btn" title="System" aria-label="System">
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="2" /><rect x="9" y="9" width="6" height="6" /><path d="M9 1v3M15 1v3M9 20v3M15 20v3M20 9h3M20 14h3M1 9h3M1 14h3" /></svg>
      </a>
      <a routerLink="/notifications" routerLinkActive="active" class="icon-btn" (click)="clearNotificationBadge()" title="Notifications" aria-label="Notifications">
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9" /><path d="M13.73 21a2 2 0 0 1-3.46 0" /></svg>
        <span class="badge-dot" *ngIf="unreadNotifications() > 0">{{ unreadNotifications() > 99 ? '99+' : unreadNotifications() }}</span>
      </a>
      <a routerLink="/settings" routerLinkActive="active" class="icon-btn" title="Settings" aria-label="Settings">
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3" /><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" /></svg>
      </a>

      <div class="avatar-wrap">
        <button class="avatar" (click)="menuOpen.set(!menuOpen())" [attr.aria-expanded]="menuOpen()" aria-haspopup="menu" aria-label="Account menu">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4" /><path d="M4 21a8 8 0 0 1 16 0" /></svg>
        </button>
        <div class="menu" role="menu" *ngIf="menuOpen()">
          <a role="menuitem" routerLink="/accounts">Accounts</a>
          <a role="menuitem" routerLink="/profile">Profile</a>
          <a role="menuitem" routerLink="/rivalry">Rivalry</a>
          <a role="menuitem" routerLink="/twitch" *ngIf="isTwitchLinked()">Twitch</a>
          <a role="menuitem" routerLink="/youtube" *ngIf="isYouTubeLinked()">YouTube</a>
          <div class="menu-foot">v5.0.3</div>
        </div>
      </div>
    </div>
  </header>

  <!-- Update, install and auth banners: same conditions and handlers as before -->
  <div class="banner" *ngIf="updateStatus() === 'downloading'">
    <span>Downloading update v{{ updateVersion() }} · {{ updateProgress() }}%</span>
    <div class="banner-bar"><i [style.width.%]="updateProgress()"></i></div>
  </div>
  <div class="banner" *ngIf="updateStatus() === 'ready'">
    <div class="banner-info">
      <span>Update v{{ updateVersion() }} is ready to install</span>
      <div class="release-notes" *ngIf="updateNotes()" [innerHTML]="updateNotes()"></div>
    </div>
    <button class="btn btn-play btn-sm" (click)="installUpdate()">Restart and update</button>
  </div>
  <div class="banner warn" *ngIf="expiredPlatforms().length > 0">
    <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 9v4M12 17h.01" /><path d="M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z" /></svg>
    <span>Sign-in expired for {{ expiredPlatforms().join(', ') }}.</span>
    <a routerLink="/accounts" class="btn btn-ghost btn-sm">Open Accounts</a>
    <button class="icon-btn" (click)="expiredPlatforms.set([])" aria-label="Dismiss">
      <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12" /></svg>
    </button>
  </div>

  <div class="install-overlay" *ngIf="updateStatus() === 'installing'">
    <div class="spinner"></div>
    <h2>Installing update v{{ updateVersion() }}</h2>
    <p>Vault restarts automatically.</p>
  </div>

  <main class="content">
    <router-outlet></router-outlet>
  </main>
</div>
```

Note: the version string `v5.0.3` was hard-coded in the old sidebar too; keep it hard-coded (YAGNI).

- [ ] **Step 3: Rewrite `app.scss`**

```scss
:host { display: block; min-height: 100vh; }

.backdrop { position: fixed; inset: 0; z-index: 0; transition: opacity .6s var(--ease-out); }
.backdrop.quiet { opacity: .35; }
.backdrop-art { position: absolute; inset: 0; background-size: cover; background-position: center top; transition: background-image .6s var(--ease-out); }
.backdrop::after { content: ""; position: absolute; inset: 0;
  background:
    linear-gradient(90deg, var(--scrim) 0%, color-mix(in srgb, var(--scrim) var(--scrim-strength), transparent) 38%, color-mix(in srgb, var(--scrim) 25%, transparent) 75%),
    linear-gradient(0deg, var(--scrim) 4%, transparent 55%); }

.shell { position: relative; z-index: 1; min-height: 100vh; padding-inline: clamp(16px, 4vw, 56px); padding-block: 0 48px; }
.content { max-width: 1440px; }

.top { display: flex; align-items: center; gap: 28px; padding-block: 18px; flex-wrap: wrap; position: sticky; top: 0; z-index: 20; }
.brand { display: flex; align-items: center; gap: 10px; text-decoration: none; color: var(--text-light);
  font: 800 19px/1 var(--f-display); letter-spacing: .32em; }
.brand b { color: var(--tint); }
.tabs { display: flex; gap: 4px; overflow-x: auto; scrollbar-width: none; }
.tab { padding: 8px 16px; border-radius: var(--radius-pill); font: 600 14px var(--f-body); color: var(--text-muted); text-decoration: none; white-space: nowrap; transition: .2s; }
.tab:hover { color: var(--text-light); }
.tab.active { background: var(--text-light); color: var(--bg-primary); }
.tab em { font: 500 11px var(--f-mono); font-style: normal; opacity: .6; margin-left: 4px; }

.top-r { margin-left: auto; display: flex; align-items: center; gap: 8px; }
.now { display: flex; align-items: center; gap: 8px; font-size: 13px; color: var(--text-light); max-width: 260px; margin-right: 8px; }
.now-text { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.dim { color: var(--text-muted); }
.sync { display: inline-flex; align-items: center; gap: 6px; padding: 7px 12px; border-radius: var(--radius-pill); border: 0;
  background: var(--surface-1); color: var(--text-muted); font: 500 12px var(--f-body); cursor: pointer; }
.sync:hover:not(:disabled) { color: var(--text-light); background: var(--surface-2); }
.sync.active svg { animation: spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

.icon-btn { position: relative; width: 38px; height: 38px; border-radius: 50%; display: grid; place-items: center; border: 0; background: none;
  color: var(--text-muted); cursor: pointer; text-decoration: none; transition: .2s; }
.icon-btn:hover, .icon-btn.active { background: var(--surface-2); color: var(--text-light); }
.badge-dot { position: absolute; top: 2px; right: 0; min-width: 16px; height: 16px; padding: 0 4px; border-radius: 8px;
  background: var(--neon-red); color: #fff; font: 700 10px/16px var(--f-mono); text-align: center; }

.avatar-wrap { position: relative; }
.avatar { width: 38px; height: 38px; border-radius: 50%; border: 0; cursor: pointer; display: grid; place-items: center;
  background: conic-gradient(from 120deg, var(--tint), var(--surface-hover), var(--tint)); color: var(--bg-primary); transition: box-shadow .2s; }
.avatar:hover, .avatar[aria-expanded="true"] { box-shadow: 0 0 0 3px var(--text-light); }
.menu { position: absolute; right: 0; top: calc(100% + 10px); min-width: 200px; padding: 6px; border-radius: 16px; z-index: 30;
  background: var(--bg-secondary); border: 1px solid var(--border-color); box-shadow: var(--elev-3); display: grid; }
.menu a { padding: 10px 14px; border-radius: 10px; color: var(--text-light); text-decoration: none; font-weight: 600; }
.menu a:hover, .menu a:focus-visible { background: var(--surface-2); }
.menu-foot { padding: 8px 14px 4px; font: 500 11px var(--f-mono); color: var(--text-muted-dark); border-top: 1px solid var(--border-color); margin-top: 4px; }

.banner { display: flex; align-items: center; flex-wrap: wrap; gap: 12px; padding: 12px 18px; margin-block: 4px 12px; border-radius: 16px;
  background: var(--bg-card); border: 1px solid var(--border-color); backdrop-filter: blur(16px); color: var(--text-light); font-size: 14px; }
.banner.warn { border-color: color-mix(in srgb, var(--neon-orange) 50%, transparent); color: var(--neon-orange); }
.banner.warn span { color: var(--text-light); }
.banner-info { flex: 1; min-width: 0; }
.banner-bar { flex: 1; min-width: 120px; height: 4px; border-radius: 2px; background: var(--surface-2); overflow: hidden; }
.banner-bar i { display: block; height: 100%; background: var(--tint); }
.release-notes { color: var(--text-muted); font-size: 13px; margin-top: 4px; }

.install-overlay { position: fixed; inset: 0; z-index: 100; display: grid; place-content: center; justify-items: center; gap: 12px;
  background: color-mix(in srgb, var(--bg-primary) 92%, transparent); color: var(--text-light); text-align: center; }
.install-overlay h2 { font: 800 28px var(--f-display); margin: 0; }
.install-overlay p { color: var(--text-muted); margin: 0; }
.spinner { width: 40px; height: 40px; border-radius: 50%; border: 3px solid var(--surface-2); border-top-color: var(--tint); animation: spin 1s linear infinite; }

@media (max-width: 900px) {
  .now { display: none; }
  .sync span { display: none; }
}
```

- [ ] **Step 4: Verify the shell**

Run: `npx ng build` — Expected: success.
Run: `npx ng test --watch=false` — Expected: PASS (`App` still creates).
Run: `npm start`, then check: tabs navigate and highlight; System, bell and gear icons navigate; avatar menu opens, closes on outside click, Esc and navigation; Twitch/YouTube items appear only when linked; sync button spins while syncing. Old pages render inside the new shell (they will look mixed until their tasks).

- [ ] **Step 5: Commit**

```bash
git add src/app/app.html src/app/app.ts src/app/app.scss
git commit -m "feat: console shell with top tabs, avatar menu and ambient backdrop"
```

---

## Phase B — Concept pages

### Page rewrite rules (apply to every task in Phases B and C)

The executor of a page task must follow all of these. They are repeated by reference because they are identical for every page; each task lists only what is specific to its page.

1. **Read the page's current `.html`, `.scss` and `.ts` fully first.** List every binding, `(event)`, `*ngIf`/`@if`, `*ngFor`/`@for`, `[(ngModel)]` and method call in the current template. The new template must keep every action and every piece of data the old one shows unless the task says to drop it. Write the list in the task's commit message body as "Kept: …".
2. **Template:** wrap the page in `<section class="view">`. Start with `.page-h` (h1 + optional `<p>` + optional `.page-tools`), except Home and Game Detail, which use a hero.
3. **Lists of games** render as `.tile` (3:4) inside `.tile-grid` (grids) or `.rail` (shelves). Each tile:

```html
<a class="tile" [routerLink]="['/game', g.platform, g.id]" [attr.aria-label]="g.title">
  <img [src]="g.imageUrl || 'logo.png'" [alt]="g.title" data-art loading="lazy" (error)="onImgError($event)" />
  <span class="tile-plat">{{ platformLabel(g) }}</span>
  <span class="tile-name">{{ g.title }}</span>
</a>
```

`data-art` keeps the existing RAWG fallback in `app.ts`. If the component has no `onImgError`, add `onImgError(e: Event) { (e.target as HTMLImageElement).src = 'logo.png'; }`. If `platformLabel` takes a platform string in that component, pass `g.platform`.
4. **Grouped content** goes in `.panel` (with `<h2>` title). Use `.cols` for side-by-side panels. Do not wrap every block in a panel.
5. **Controls:** buttons use `.btn .btn-play` (primary action, one per view), `.btn .btn-ghost` (secondary), `.btn .btn-danger` (destructive). Filters use `.chips` + `.chip` with `.active`. Booleans use `.switch`. Small mutually exclusive choices use `.seg`.
6. **Empty states** use `<div class="empty">` with one sentence and, where data comes from accounts, `<a routerLink="/accounts">Link an account</a>`.
7. **Page SCSS** contains only layout specific to the page. Colors only through tokens. Delete selectors the new template no longer uses. Target: page SCSS shrinks.
8. **Ambient:** inject `AmbientService` as `private ambient: AmbientService`. Each task says what to call. Pages that set `ambient.quiet.set(true)` must reset it in `ngOnDestroy` (`this.ambient.quiet.set(false)`); add `OnDestroy` if missing.
9. **Remove the old `HeroBgPipe` hero blocks** from pages; the shell backdrop replaces them. Keep `HeroBgPipe` itself (AmbientService uses it).
10. **Verify per task:** `npx ng build` succeeds; `npm start`, open the page in the dark theme, the light theme and one colored theme (e.g. `vapor`); each action from the "Kept" list still works; nothing overflows at a 1024 px wide window.
11. **Commit** with `feat(<page>): console redesign` and the "Kept: …" body.

---

### Task 7: Shared daily-playtime helper + Home (`/dashboard`)

**Files:**
- Create: `src/app/core/playtime.ts`
- Test: `src/app/core/playtime.spec.ts`
- Modify: `src/app/features/dashboard/dashboard.component.{ts,html,scss}`
- Modify: `src/app/features/stats/stats.component.ts` (use the helper)

**Interfaces:**
- Produces: `dailyHours(history: { date: string; games: Record<string, { minutes?: number }> }[], days: number): { date: string; hours: number }[]` — one entry per consecutive snapshot pair, last `days` entries, hours rounded to 0.1, negative deltas clamped to 0.
- Consumes: `AmbientService.set` (Task 4).

- [ ] **Step 1: Write the failing test** `src/app/core/playtime.spec.ts`:

```ts
import { dailyHours } from './playtime';

const snap = (date: string, games: Record<string, number>) =>
  ({ date, games: Object.fromEntries(Object.entries(games).map(([k, m]) => [k, { minutes: m }])) });

describe('dailyHours', () => {
  it('returns [] for empty or single-snapshot history', () => {
    expect(dailyHours([], 7)).toEqual([]);
    expect(dailyHours([snap('2026-10-01', { a: 60 })], 7)).toEqual([]);
  });

  it('sums per-game deltas between consecutive snapshots', () => {
    const h = [snap('2026-10-01', { a: 60, b: 0 }), snap('2026-10-02', { a: 120, b: 30 })];
    expect(dailyHours(h, 7)).toEqual([{ date: '2026-10-02', hours: 1.5 }]);
  });

  it('counts a game new in the later snapshot and clamps negatives', () => {
    const h = [snap('2026-10-01', { a: 100 }), snap('2026-10-02', { a: 40, c: 60 })];
    expect(dailyHours(h, 7)).toEqual([{ date: '2026-10-02', hours: 1 }]);
  });

  it('keeps only the last N days', () => {
    const h = ['01', '02', '03', '04'].map((d, i) => snap(`2026-10-${d}`, { a: i * 60 }));
    expect(dailyHours(h, 2).map(d => d.date)).toEqual(['2026-10-03', '2026-10-04']);
  });
});
```

- [ ] **Step 2: Run** `npx ng test --watch=false` — Expected: FAIL, cannot resolve `./playtime`.

- [ ] **Step 3: Implement** `src/app/core/playtime.ts`:

```ts
export interface PlaytimeSnapshot { date: string; games: Record<string, { minutes?: number } | undefined>; }

/** Hours played per day from consecutive daily playtime snapshots (last `days` days). */
export function dailyHours(history: PlaytimeSnapshot[], days: number): { date: string; hours: number }[] {
  const out: { date: string; hours: number }[] = [];
  for (let i = Math.max(1, history.length - days); i < history.length; i++) {
    const prev = history[i - 1].games || {}, cur = history[i].games || {};
    let minutes = 0;
    for (const [id, g] of Object.entries(cur)) minutes += Math.max(0, (g?.minutes || 0) - (prev[id]?.minutes || 0));
    out.push({ date: history[i].date, hours: Math.round(minutes / 6) / 10 });
  }
  return out;
}
```

- [ ] **Step 4: Run** `npx ng test --watch=false` — Expected: PASS.

- [ ] **Step 5: Use the helper in Stats.** In `stats.component.ts`, rewrite `weeklyPlaytime` and `monthlyPlaytime` to call `dailyHours(this.history(), 7)` / `dailyHours(this.history(), 30)` and map to the existing `WeeklyDay` / `MonthlyDay` shapes (keep `day` names via `new Date(d.date).getDay()` and `heightPercent` against the max, floor 0.1). Delete `getDailyDelta` if nothing else uses it (`grep -n getDailyDelta src/app`).

- [ ] **Step 6: Home component logic** (`dashboard.component.ts`):

Add:

```ts
  focusIdx = signal(0);
  week = signal<{ label: string; hours: number }[]>([]);
  /** Shelf: most recently played first, max 12. */
  shelf = computed(() => this.games()
    .filter(g => g.lastPlayed)
    .sort((a, b) => new Date(b.lastPlayed!).getTime() - new Date(a.lastPlayed!).getTime())
    .slice(0, 12));
  /** Hero: running game, else focused shelf game, else continueGame. */
  heroGame = computed(() => this.nowPlayingGame() || this.shelf()[this.focusIdx()] || this.continueGame());
  /** Closest to 100%: started, not finished, highest progress first. */
  hunts = computed(() => this.games()
    .filter(g => this.getProgress(g) > 0 && this.getProgress(g) < 100)
    .sort((a, b) => this.getProgress(b) - this.getProgress(a))
    .slice(0, 8));
  weekMax = computed(() => Math.max(0.1, ...this.week().map(d => d.hours)));
  weekTotal = computed(() => Math.round(this.week().reduce((s, d) => s + d.hours, 0) * 10) / 10);
```

Inject `AmbientService`; add `constructor(...) { effect(() => this.ambient.set(this.heroGame())); }` (import `effect`).

Add focus handling:

```ts
  focus(i: number) {
    const n = this.shelf().length;
    if (n) this.focusIdx.set((i + n) % n);
  }

  onShelfKey(e: KeyboardEvent) {
    if (e.key === 'ArrowRight' || e.key === 'ArrowLeft') {
      e.preventDefault();
      this.focus(this.focusIdx() + (e.key === 'ArrowRight' ? 1 : -1));
      (e.currentTarget as HTMLElement).querySelectorAll<HTMLElement>('.tile')[this.focusIdx()]?.focus();
    }
  }
```

In `computeTodayMinutes` (which already loads history), also set the week:

```ts
    const dayNames = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
    this.week.set(dailyHours(history || [], 7).map(d => ({ label: dayNames[new Date(d.date + 'T12:00').getDay()], hours: d.hours })));
```

Move that line before the early `return` in `computeTodayMinutes` so the week renders even when today has no snapshot.

- [ ] **Step 7: Home template** (`dashboard.component.html`), replacing the whole file. Keep the greeting, recent achievements timeline and backlog-next data if the old template showed them (rule 1): render recent achievements as a `.panel` and backlog-next as a shelf.

```html
<section class="view home">
  @if (heroGame(); as g) {
    <div class="hero">
      <div class="eyebrow">
        @if (nowPlayingGame()) { <span class="live-dot"></span> Playing now · }
        {{ platformLabel(g.platform) }} · {{ formatLastPlayed(g.lastPlayed) }}
      </div>
      <h1>{{ g.title }}</h1>
      <div class="meta">
        <span><strong>{{ formatPlaytime(g.playtimeMinutes) }}</strong> played</span>
        @if (getProgress(g) > 0) { <span><strong>{{ getProgress(g) }}%</strong> achievements</span> }
      </div>
      <div class="actions">
        <button class="btn btn-play" (click)="launchGame(g)" [disabled]="!g.installed || !!nowPlayingGame()">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M7 4.5v15l13-7.5z" /></svg>
          {{ nowPlayingGame() ? 'Running' : g.installed ? 'Resume' : 'Not installed' }}
        </button>
        <a class="btn btn-ghost" [routerLink]="['/game', g.platform, g.id]">Details</a>
      </div>
    </div>
  } @else if (!loading()) {
    <div class="hero">
      <div class="eyebrow">{{ greeting() }}</div>
      <h1>Your games, all in one place</h1>
      <div class="empty">Link Steam, PlayStation, Xbox, Epic or an emulator to fill your home screen. <a routerLink="/accounts">Link an account</a></div>
    </div>
  }

  @if (shelf().length) {
    <div class="shelf">
      <div class="shelf-h"><h2>Jump back in</h2><span>Use ← → to browse</span><a routerLink="/library">Library</a></div>
      <div class="rail" (keydown)="onShelfKey($event)">
        @for (g of shelf(); track g.platform + g.id; let i = $index) {
          <a class="tile wide" [class.is-focus]="i === focusIdx()" [routerLink]="['/game', g.platform, g.id]"
             (mouseenter)="focus(i)" (focus)="focus(i)" [attr.aria-label]="g.title">
            <img [src]="g.imageUrl || 'logo.png'" [alt]="g.title" data-art loading="lazy" (error)="onImgError($event)" />
            <span class="tile-plat">{{ platformLabel(g.platform) }}</span>
            <span class="tile-name">{{ g.title }}</span>
            <span class="tile-bar" [style.width.%]="getProgress(g)"></span>
          </a>
        }
      </div>
    </div>
  }

  @if (hunts().length) {
    <div class="shelf">
      <div class="shelf-h"><h2>Closest to 100%</h2><a routerLink="/achievements">Trophies</a></div>
      <div class="rail">
        @for (g of hunts(); track g.platform + g.id) {
          <a class="hunt" [routerLink]="['/game', g.platform, g.id]">
            <span class="ring" [style.--p]="getProgress(g)">{{ getProgress(g) }}%</span>
            <span><b>{{ g.title }}</b><small>{{ platformLabel(g.platform) }}</small></span>
          </a>
        }
      </div>
    </div>
  }

  <!-- Backlog next (keep if backlogNext() was shown before): shelf of 3:4 tiles per rule 3, header "Up next in your backlog" linking /backlog -->
  <!-- Recent achievements (keep achievementGroups()): .panel titled "Recent unlocks", one row per item: achievement name, game title, formatUnlockTime(...) -->

  <div class="cols">
    <div class="panel week">
      <h2>This week <span>{{ weekTotal() }} h · today {{ formatHoursMins(todayMinutes()) }}</span></h2>
      @if (week().length) {
        <div class="bars" role="img" [attr.aria-label]="'Hours played per day this week, ' + weekTotal() + ' hours total'">
          @for (d of week(); track d.label + $index; let last = $last) {
            <div [class.today]="last" [title]="d.label + ' · ' + d.hours + ' h'">
              <i [style.height.%]="d.hours / weekMax() * 100"></i>{{ d.label }}
            </div>
          }
        </div>
      } @else {
        <div class="empty">Daily playtime appears after Vault has run on two different days.</div>
      }
    </div>
  </div>
</section>
```

The two HTML comments mark sections the executor fills from the old template per rule 1, using the shown classes. Remove the comments once filled.

- [ ] **Step 8: Home SCSS** (`dashboard.component.scss`, replace whole file):

```scss
.hero { padding-block: clamp(32px, 9vh, 96px) 28px; max-width: 680px; }
.hero h1 { font: 800 clamp(40px, 7vw, 84px)/.95 var(--f-display); letter-spacing: -.03em; margin: 12px 0 18px; color: var(--text-light); text-wrap: balance; }
.hero .eyebrow { display: flex; align-items: center; gap: 8px; }
.meta { display: flex; flex-wrap: wrap; gap: 8px 22px; color: var(--text-muted); font-size: 14px; }
.meta strong { color: var(--text-light); font: 700 14px var(--f-mono); }
.actions { display: flex; gap: 12px; margin-top: 26px; flex-wrap: wrap; }
.bars { display: grid; grid-template-columns: repeat(7, 1fr); gap: 10px; align-items: end; height: 120px; }
.bars div { display: flex; flex-direction: column; justify-content: flex-end; align-items: center; gap: 6px; height: 100%;
  font: 500 11px var(--f-mono); color: var(--text-muted-dark); }
.bars i { width: 100%; max-width: 38px; min-height: 2px; border-radius: 6px 6px 3px 3px; background: var(--surface-hover); }
.bars .today { color: var(--text-light); }
.bars .today i { background: var(--tint); box-shadow: 0 0 18px var(--tint-soft); }
```

Add any rows needed for the recent-unlocks panel with tokens only.

- [ ] **Step 9: Verify** per rule 10, plus: ←/→ on a focused shelf tile moves focus and the backdrop and accent change; Enter opens detail; launching from Resume works; with no linked accounts (`ng serve` in a browser) the empty hero shows and no console errors appear.

- [ ] **Step 10: Commit**

```bash
git add src/app/core/playtime.ts src/app/core/playtime.spec.ts src/app/features/dashboard src/app/features/stats/stats.component.ts
git commit -m "feat(home): console redesign with focus shelf, trophy hunt and week bars"
```

---

### Task 8: Library (`/library`)

**Files:** `src/app/features/library/library.component.{ts,html,scss}`

**Interfaces:** Consumes `AmbientService.set`; existing signals `filteredGames`, `platformFilter`, `installedFilter`, `sortBy`, `viewMode`, `searchQuery`, `selectedGame` and the drawer/trophy methods.

- [ ] **Step 1:** Read the three files (rule 1). Write the "Kept" list.
- [ ] **Step 2: Logic.** Inject `AmbientService`. In the constructor: `effect(() => this.ambient.set(this.filteredGames()[0] ?? null));`. Add `platformCounts = computed(() => { const m: Record<string, number> = {}; for (const g of this.games()) m[g.platform] = (m[g.platform] || 0) + 1; return m; });`.
- [ ] **Step 3: Template structure:**
  - `.page-h`: `<h1>Library</h1>`, `.page-tools` holding the existing search input (class `search`), sort `<select>` (class `field`), grid/list `.seg` bound to `viewMode`, and the refresh button as `.btn .btn-ghost .btn-sm` bound to `refreshLibrary()` / `refreshing()`.
  - Filter row: `.chips` with "All" plus one `.chip` per platform present in `platformCounts()`, each showing `<em>{{ count }}</em>`; second `.chips` for installed filter (All / Installed / Not installed).
  - Grid mode: `.tile-grid` of tiles per rule 3, each followed by `.tile-caption` with `formatPlaytime(g.playtimeMinutes)` and `getProgress(g)%`. The tile wraps in `<figure style="margin:0">`. Keep the existing click behavior: if the old grid opened the drawer via `selectGame(g)`, the tile is a `<button>` calling `selectGame(g)` instead of a router link; keep Twitch viewer counts if shown (as a small `.tile-plat`-style badge top-right).
  - List mode: rows of 52×32 thumb, title, platform, hours, completion, launch button.
  - Drawer (`selectedGame()`): keep all logic; restyle as a right-side panel using `.panel`, achievement rows like Task 9's list.
  - Empty: `.empty` "No games match these filters." when `filteredGames()` is empty and games exist; the Accounts empty state when `games()` is empty.
- [ ] **Step 4: SCSS:** only `.search`, `.field`, list-row and drawer layout, tokens only.
- [ ] **Step 5:** Verify (rule 10) plus: every filter, sort, search, view toggle, refresh, drawer open/close, RPCS3 mark/undo trophy and launch still work; backdrop follows the first filtered game.
- [ ] **Step 6:** Commit `feat(library): console redesign`.

---

### Task 9: Game Detail (`/game/:platform/:id`)

**Files:** `src/app/features/game-detail/game-detail.component.{ts,html,scss}`

- [ ] **Step 1:** Read files; "Kept" list (editions, notes, collections, pins, Twitch streams/clips, go-live, map, achievement filter, rarity).
- [ ] **Step 2: Logic.** Inject `AmbientService`; `effect(() => this.ambient.set(this.game()));`.
- [ ] **Step 3: Template structure:**
  - Back button (`goBack()`) as text button with a chevron icon.
  - Hero: `.eyebrow` platform label; `<h1>` title (same type as Home hero); actions: `.btn-play` Play (`launchGame()`), edition switcher as `.seg` when more than one edition (`selectEdition`), `.btn-ghost` buttons for collections, map (`openMap()` when `hasMap()`), go live.
  - `.stat-grid`: hours (`formatPlaytime`), completion (`getCompletionPercent()%`), achievements (`getUnlockedCount()/achievements().length`), last played (`formatLastPlayed`).
  - `.cols`: left `.panel` "Achievements" with `.seg` for `achFilter` (All / Unlocked / Locked), rows `grid-template-columns: 44px 1fr auto` (icon, name + description, rarity % with `getRarityLabel`); unlocked rows get a gold icon background `linear-gradient(135deg, var(--gold), color-mix(in srgb, var(--gold) 50%, #000))`; pin toggle per row. Right column: `.panel` Notes (textarea + save), `.panel` Twitch (streams and clips) when `twitchLinked()`.
  - Rarest unlocked (`rarestUnlocked()`) as a highlighted row at the top of the achievements panel.
- [ ] **Step 4: SCSS:** hero, achievement row, notes; tokens only. Delete the old hero/scrim styles.
- [ ] **Step 5:** Verify (rule 10) plus every kept action; RPCS3 game shows its trophies; backdrop shows this game's art.
- [ ] **Step 6:** Commit `feat(game-detail): console redesign`.

---

### Task 10: Trophies (`/achievements`)

**Files:** `src/app/features/achievements/achievements.component.{ts,html,scss}`

- [ ] **Step 1:** Read files; "Kept" list (`tierFilter`, `platformFilter`, `searchQuery`, `filteredCompletions`, `stats`, tier labels/colors).
- [ ] **Step 2: Logic.** Inject `AmbientService`; `effect(() => { const top = [...this.allCompletions()].sort(/* highest completion first, below 100 */)[0]; this.ambient.set(top?.game ?? null); });` — read `GameCompletion`'s fields in the file and use its game and percent property names.
- [ ] **Step 3: Template structure:**
  - `.page-h`: `<h1>Trophies</h1>`, `<p>` "Steam achievements, PlayStation trophies, Xbox and Epic achievements and emulator trophies, counted together."
  - Tier tiles: a 5-column grid (2 columns under 720 px) built from `stats()`; each tile is `.panel`-like with a tier disc (use the existing `/tiers/*.svg` images at 28 px) + count in `--f-display` 34 px + uppercase label.
  - Filters: `.chips` for tier, `.chips` for platform, search input.
  - Completion list as `.cols` of rows: thumb 40 px, title, progress track (6 px, `var(--gold)` fill), percent in `--f-mono`; rows link to game detail.
- [ ] **Step 4:** SCSS for tier grid and rows; tokens only.
- [ ] **Step 5:** Verify (rule 10) plus all filters.
- [ ] **Step 6:** Commit `feat(trophies): console redesign`.

---

### Task 11: Stats (`/stats`)

**Files:** `src/app/features/stats/stats.component.{ts,html,scss}`

- [ ] **Step 1:** Read files; "Kept" list (all computed stats: totals, platform breakdown, PSN sub-platforms, top games, almost there, shame list, abandoned, longest, never-played %, most active platform, streak, weekly, monthly, wrapped teaser).
- [ ] **Step 2: Logic.** Inject `AmbientService`; `effect(() => this.ambient.set(this.topGames()[0] ?? null));`. Change `getPlatformColor(p)` to return `` `var(--plat-${p})` `` for the six known platforms (fallback `var(--text-muted)`).
- [ ] **Step 3: Template structure:**
  - `.page-h`: `<h1>{{ totalPlaytimeHours() }} hours</h1>`, `<p>` "Across N games on M platforms."
  - `.stat-grid`: games, installed, completion rate, perfect games, streak, this week, this month.
  - `.panel` "Where the hours go": stacked bar (flex row, 2 px gap, 28 px tall, 6 px radius, segments colored `getPlatformColor`, each with `[title]` "Platform · X h · Y%"), legend grid below (swatch, name, hours in `--f-mono`).
  - `.cols`: `.panel` "Most played" horizontal bars (name 130 px, track, hours; bar fill `var(--tint)`; each with `[title]`); `.panel` "Last 30 days" daily column chart: y-axis labels at 0 / half max / max (rounded up to a whole hour), faint grid lines at those values, columns `var(--surface-hover)` with today's column `var(--tint)`, each with `[title]` "date · h".
  - `.cols` of `.panel`s for almost there, shame list, abandoned and fun facts (longest, never-played, most active platform).
  - Wrapped teaser in December links to `/wrapped`.
  - Every chart has a single y-scale; no dual axes. Text in charts uses text tokens, never the series color.
  - Empty: if `!hasEnoughHistory()`, the daily chart panel shows `.empty` "Daily playtime appears after a week of use."
- [ ] **Step 4:** SCSS for stack, legend, hbars, column chart; tokens only.
- [ ] **Step 5:** Verify (rule 10) plus hover titles on every bar; light theme legend readable.
- [ ] **Step 6:** Commit `feat(stats): console redesign`.

---

### Task 12: Accounts (`/accounts`)

**Files:** `src/app/features/accounts/accounts.component.{ts,html,scss}`

- [ ] **Step 1:** Read files; "Kept" list (every link/unlink/refresh/sign-in/key flow, `status`, `syncLine`, `syncPlatform`, error/success messages, Steam family, Twitch, YouTube).
- [ ] **Step 2: Logic.** Inject `AmbientService`; in `ngOnInit` `this.ambient.quiet.set(true)`; in `ngOnDestroy` reset (rule 8).
- [ ] **Step 3: Template structure:**
  - `.page-h`: `<h1>Accounts</h1>`, `<p>` "Vault reads your libraries from these sources. Sign-in tokens stay on this PC."
  - Success/error messages as `.banner`-style rows (reuse tokens; green/red tint via `color-mix` on `--neon-green` / `--neon-red`).
  - Grid `repeat(auto-fill, minmax(min(100%, 300px), 1fr))` of cards (`.panel`). Card: 46 px rounded badge colored `var(--plat-<provider>)` (Twitch `#9146ff`, YouTube `#ff0033` as literal brand colors, allowed here), name + username, status chip (`CONNECTED` green / `EXPIRES SOON` or `EXPIRED` gold-orange from `status()[p].expired` / `familyExpired` / `NOT SET UP` muted), `dl` with games (`status()[p].gameCount`), last sync (`syncLine(p)`), then the provider's existing forms/buttons (key inputs, NPSSO input, etc.) and actions: `.btn-play` for link/sign-in, `.btn-ghost` "Sync now" (`syncPlatform`), `.btn-danger` unlink.
- [ ] **Step 4:** SCSS for card grid, badge, status chip, forms; tokens only.
- [ ] **Step 5:** Verify (rule 10) plus every flow listed; backdrop dims on this page and un-dims on leaving.
- [ ] **Step 6:** Commit `feat(accounts): console redesign`.

---

### Task 13: Settings (`/settings`)

**Files:** `src/app/features/settings/settings.component.{ts,html,scss}`

**Interfaces:** Consumes `AmbientService.tintOn`, `settings:get` field `tintFromArt` (Task 3).

- [ ] **Step 1:** Read files; "Kept" list (every setting bound in the template, `saveSettings`, export/import backup, force refresh, cache path, about).
- [ ] **Step 2: Logic.**
  - Add `tintFromArt = true;` field. In `loadSettings` set `this.tintFromArt = config.tintFromArt !== false;`. In `saveSettings` include `tintFromArt: this.tintFromArt` in the saved object and call `this.ambient.tintOn.set(this.tintFromArt)`.
  - Add `section = signal<'general' | 'appearance' | 'notifications' | 'storage' | 'backup' | 'about'>('general');`.
  - Quiet backdrop (rule 8).
- [ ] **Step 3: Template structure:**
  - `.page-h`: `<h1>Settings</h1>`.
  - Two columns (`220px 1fr`, one column under 720 px): left `<nav>` of category buttons (`aria-current` when active; active style = `background: var(--text-light); color: var(--bg-primary)`), right one `.panel` showing the active section.
  - Sections map to the old panels: General Preferences → `general` (minus theme), Appearance (new) → theme `<select>` moved here + "Tint from game art" `.switch` with the description "Color the interface with the focused game. Off uses the theme's accent.", Notifications → `notifications`, Storage & Caching → `storage`, Backup & Restore → `backup`, About Vault → `about`.
  - Each setting row: label (bold) + description (muted) on the left, control on the right; boolean settings become `.switch` with `(change)="saveSettings()"`.
- [ ] **Step 4:** SCSS for the two-column layout and rows; tokens only.
- [ ] **Step 5:** Verify (rule 10) plus: switching theme still applies instantly; toggling tint off restores the theme accent immediately; restart the app and the tint setting persists; backup export/import still work.
- [ ] **Step 6:** Commit `feat(settings): console redesign with Appearance section and tint toggle`.

---

### Task 14: Discover hub (`/discover`)

**Files:**
- Create: `src/app/features/discover/discover.component.ts`, `.html`, `.scss`
- Modify: `src/app/app.routes.ts`

- [ ] **Step 1: Route.** In `app.routes.ts`, after the `dashboard` route:

```ts
  {
    path: 'discover',
    loadComponent: () => import('./features/discover/discover.component').then(m => m.DiscoverComponent)
  },
```

- [ ] **Step 2: Component** `discover.component.ts`:

```ts
import { Component, OnInit, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { ElectronService } from '../../core/services/electron.service';
import { AmbientService } from '../../core/services/ambient.service';

interface Hub { path: string; title: string; blurb: string; fact?: string; }

@Component({
  selector: 'app-discover',
  standalone: true,
  imports: [RouterLink],
  templateUrl: './discover.component.html',
  styleUrl: './discover.component.scss'
})
export class DiscoverComponent implements OnInit {
  hubs = signal<Hub[]>([
    { path: '/suggest', title: 'Play Next', blurb: 'Picks from your library based on what you play.' },
    { path: '/roulette', title: 'Roulette', blurb: 'Can\'t decide? Spin for a game.' },
    { path: '/backlog', title: 'Backlog', blurb: 'Games you plan to play, in order.' },
    { path: '/store', title: 'Store', blurb: 'Deals on games you might like.' },
    { path: '/pricing', title: 'Value', blurb: 'What your library is worth and cost per hour.' },
    { path: '/wrapped', title: 'Wrapped', blurb: 'Your year in games.' },
  ]);

  constructor(private electron: ElectronService, private ambient: AmbientService) {}

  async ngOnInit() {
    this.ambient.clear();
    const [games, backlog] = await Promise.all([
      this.electron.getGames().catch(() => []),
      this.electron.getBacklog().catch(() => ({} as Record<string, unknown>)),
    ]);
    const backlogCount = Object.keys(backlog || {}).length;
    this.hubs.update(h => h.map(x =>
      x.path === '/backlog' ? { ...x, fact: backlogCount ? `${backlogCount} games` : 'Empty' } :
      x.path === '/roulette' ? { ...x, fact: `${games.length} games to spin` } : x));
  }
}
```

Before writing, confirm `getBacklog()` returns a record keyed by game (it is used that way in `dashboard.component.ts`); if it returns an array, use `.length`.

- [ ] **Step 3: Template** `discover.component.html`:

```html
<section class="view">
  <div class="page-h"><h1>Discover</h1><p>Find what to play next and see what your library is worth.</p></div>
  <div class="hubs">
    @for (h of hubs(); track h.path) {
      <a class="hub" [routerLink]="h.path">
        <span class="hub-title">{{ h.title }}</span>
        <span class="hub-blurb">{{ h.blurb }}</span>
        @if (h.fact) { <span class="hub-fact">{{ h.fact }}</span> }
      </a>
    }
  </div>
</section>
```

- [ ] **Step 4: SCSS** `discover.component.scss`:

```scss
.hubs { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 300px), 1fr)); gap: 16px; margin-top: 24px; }
.hub { display: grid; gap: 8px; align-content: end; min-height: 170px; padding: 22px; border-radius: 20px; text-decoration: none;
  background: linear-gradient(160deg, var(--tint-soft), var(--bg-card) 60%); border: 1px solid var(--border-color);
  backdrop-filter: blur(16px); transition: transform .3s var(--ease-out), border-color .2s; }
.hub:hover { transform: translateY(-4px); border-color: var(--tint); }
.hub-title { font: 800 28px/1 var(--f-display); color: var(--text-light); letter-spacing: -.01em; }
.hub-blurb { color: var(--text-muted); font-size: 14px; }
.hub-fact { font: 700 12px var(--f-mono); color: var(--tint); text-transform: uppercase; letter-spacing: .08em; }
```

- [ ] **Step 5:** Verify: `npx ng build`; Discover tab highlights; each hub opens its page; facts show real counts.
- [ ] **Step 6:** Commit:

```bash
git add src/app/features/discover src/app/app.routes.ts
git commit -m "feat(discover): add Discover hub page"
```

---

## Phase C — Remaining pages

Each task applies the page rewrite rules. Ambient: game-centric pages call `ambient.set(...)` with their featured game; utility pages set `quiet`.

### Task 15: Backlog, Play Next, Roulette

**Files:** `src/app/features/backlog/*`, `src/app/features/suggest/*`, `src/app/features/roulette/*`

- [ ] **Step 1: Backlog.** Read files; "Kept" list (ordering, status changes, removal, any drag/reorder). `.page-h` "Backlog" with count. Ordered list as wide rows: position number in `--f-mono` (the order is real information), 16:9 thumb, title, platform, hours, status `.seg`, actions. Up-next item at top as a `.tile.wide` hero-sized card. Ambient: first backlog game. Empty: "Add games from a game's page to plan what to play next."
- [ ] **Step 2: Play Next (`/suggest`).** Read files; "Kept" list. `.page-h` "Play Next". Suggestions as a `.tile-grid`; each tile caption shows the reason text the component already computes. Ambient: first suggestion.
- [ ] **Step 3: Roulette.** Read files; "Kept" list (filters, spin, result actions). `.page-h` "Roulette"; filters as `.chips`; the spinning reel is a `.rail` of `.tile`s animated by the existing logic (restyle only); result shown as a large `.tile.wide` with `.btn-play` Play and `.btn-ghost` Spin again. Ambient: the result game after a spin, else `clear()`. Respect reduced motion (instant result).
- [ ] **Step 4:** Verify rule 10 for all three.
- [ ] **Step 5:** Commit `feat(discover-pages): console redesign of backlog, play next and roulette`.

### Task 16: Store, Value, Wrapped

**Files:** `src/app/features/store/*`, `src/app/features/pricing/*`, `src/app/features/wrapped/*`

- [ ] **Step 1: Store.** Read files; "Kept" list. `.page-h` "Store"; deals as `.tile-grid` with captions for price and discount (`--f-mono`, discount in `var(--neon-green)`); store links open externally as today. Ambient: first deal's art if it has one, else `clear()`.
- [ ] **Step 2: Value (`/pricing`).** Read files; "Kept" list. `.page-h` "Value"; headline figure (library value) in the `.page-h` h1; `.stat-grid` for cost per hour etc.; per-game list as rows. Quiet backdrop.
- [ ] **Step 3: Wrapped.** Read files; "Kept" list (including any image export via `html-to-image`). Keep its slide/story structure; restyle every slide with `--f-display` numbers at 64–96 px, platform colors from `--plat-*`, background from the top game's art via `ambient.set`. The export must still produce an image; check the exported image in the dark theme.
- [ ] **Step 4:** Verify rule 10 for all three.
- [ ] **Step 5:** Commit `feat(discover-pages): console redesign of store, value and wrapped`.

### Task 17: System, Notifications

**Files:** `src/app/features/system/*`, `src/app/features/notifications/*`

- [ ] **Step 1: System.** Read files; "Kept" list (live metrics, polling start/stop). `.page-h` "System"; `.stat-grid` for CPU, GPU, RAM, temps (values in `--f-display`, units muted); usage bars use `var(--tint)` with `var(--neon-orange)` above 80% and `var(--neon-red)` above 95%, each with a text label so color is not the only signal. Quiet backdrop.
- [ ] **Step 2: Notifications.** Read files; "Kept" list (mark read, clear, open). `.page-h` "Notifications" with `.page-tools` "Mark all read". Grouped list rows: icon, title, body, relative time; unread rows get an 8 px `var(--tint)` dot before the title. Empty: "You're all caught up." Quiet backdrop.
- [ ] **Step 3:** Verify rule 10 for both.
- [ ] **Step 4:** Commit `feat(system,notifications): console redesign`.

### Task 18: Profile, Rivalry

**Files:** `src/app/features/profile/*`, `src/app/features/rivalry/*`

- [ ] **Step 1: Profile.** Read files; "Kept" list (public profile publish/unpublish, following, share link, stats). Header: large avatar circle (conic `var(--tint)` gradient), display name in `--f-display` 52 px, linked platform badges using `--plat-*`; `.stat-grid`; favorite/top games as a `.rail` of tiles; social section as `.panel`. Ambient: top game.
- [ ] **Step 2: Rivalry.** Read files; "Kept" list (import/export, comparisons). `.page-h` "Rivalry"; head-to-head layout: two columns (you vs rival) with a center column of compared metrics; each metric row shows both values in `--f-display` and a split bar (you `var(--tint)`, rival `var(--text-muted)`), winner value in `var(--text-light)`, loser in `var(--text-muted)`. Quiet backdrop.
- [ ] **Step 3:** Verify rule 10 for both.
- [ ] **Step 4:** Commit `feat(social): console redesign of profile and rivalry`.

### Task 19: Twitch, YouTube

**Files:** `src/app/features/twitch/*`, `src/app/features/youtube/*`

- [ ] **Step 1: Twitch.** Read files; "Kept" list. `.page-h` "Twitch" with channel name; live status with `.live-dot`; streams and clips as `.rail`s of 16:9 `.tile.wide` with thumbnails; viewer counts in `.tile-plat` badge. Quiet backdrop.
- [ ] **Step 2: YouTube.** Same structure: channel header, `.stat-grid` for subscribers/views, videos as `.rail`s of `.tile.wide`. Quiet backdrop.
- [ ] **Step 3:** Verify rule 10 for both (link a test account if available; otherwise verify the not-linked state).
- [ ] **Step 4:** Commit `feat(social): console redesign of twitch and youtube`.

## Phase D — Cleanup and verification

### Task 20: Remove dead styles, update docs, full verification

**Files:** `src/styles.scss`, `.superdesign/design-system.md`, `.kiro/steering/product.md`

- [ ] **Step 1: Delete unused shared classes.** For each class selector defined in `styles.scss` above the "Console layer" comment (list them with `grep -oE "^\.[a-z][a-z0-9-]*" src/styles.scss | sort -u`), run `grep -rn "<class-name>" src/app --include=*.html --include=*.ts`. Delete the rule when there are no hits. Keep theme blocks, `:root` tokens, scrollbar and `body` rules.
- [ ] **Step 2: Update docs.** In `.kiro/steering/product.md`, replace the "Design language" section with:

```markdown
## Design language
Console / 10-foot: top-tab navigation, the focused game's art as a full-bleed
backdrop, the accent tinted from that art (`AmbientService`, `--tint`), cover-art
shelves. 13 themes supply background, surfaces and text via CSS custom properties
in `styles.scss`; the tint replaces only the accent and falls back to the theme's
`--neon-cyan`. Use tokens (`--tint`, `--surface-*`, `--text-*`, `--f-display`,
`--plat-*`) and the shared console classes (`.tile`, `.rail`, `.panel`, `.btn-play`,
`.chip`, `.switch`) instead of hardcoded colors. System, Notifications and Settings
live in the top bar; social pages live in the avatar menu.
```

Rewrite `.superdesign/design-system.md` sections "Layout structure", "Typography", "Components" to match (top tabs, Bricolage Grotesque / Figtree / JetBrains Mono, the console classes and their sizes from Task 5).

- [ ] **Step 3: Automated checks.**

Run: `npx ng build` — Expected: success, no new warnings about unused imports (fix any `CommonModule`/`HeroBgPipe` imports left unused by rewrites).
Run: `npx ng test --watch=false` — Expected: PASS.
Run: `npm run test:electron` — Expected: PASS (includes `art-color.test.ts`).
Run: `grep -rn "Outfit\|'Inter'" src/app src/styles.scss` — Expected: no output.

- [ ] **Step 4: Manual checklist** (`npm start`). For each theme `dark`, `light`, `vapor`, visit every route and tick:

| Route | Loads, no console error | Text readable | Primary action works | Empty state (browser `ng serve`) |
|---|---|---|---|---|
| /dashboard | | | | |
| /library | | | | |
| /game/:platform/:id | | | | n/a |
| /achievements | | | | |
| /stats | | | | |
| /discover | | | | |
| /suggest | | | | |
| /roulette | | | | |
| /backlog | | | | |
| /store | | | | |
| /pricing | | | | |
| /wrapped | | | | |
| /system | | | | n/a |
| /notifications | | | | |
| /profile | | | | |
| /rivalry | | | | |
| /twitch | | | | n/a |
| /youtube | | | | n/a |
| /accounts | | | | n/a |
| /settings | | | | n/a |

Also: tint off in Settings, restart app, accent stays the theme's; Windows "reduce animations" on, tiles don't zoom; window at 1024 px wide, no horizontal page scroll.

- [ ] **Step 5: Commit**

```bash
git add src/styles.scss .superdesign/design-system.md .kiro/steering/product.md
git commit -m "chore: remove pre-redesign styles and update design docs"
```
