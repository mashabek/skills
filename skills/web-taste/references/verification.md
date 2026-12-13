# Verification & Asset Audit Reference

Use these commands to capture all 4 required views and run automated DOM,
Retina, font, and runtime checks before presenting any web build.

## 1. Serve Locally

Never screenshot `file://` URLs when the site loads relative assets, web fonts,
or scripts. Use the project's dev server, or start a temporary static server
from the site directory:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Stop the temporary server after verification finishes. On unbundled static
HTML/CSS sites (without hashed bundler output), bump `?v=N` query params on
modified CSS/JS/images so browsers do not mix fresh HTML with cached assets.

## 2. Option A — Playwright Capture + Hard-Gate Audit (Recommended)

Write a temporary script (e.g. `/tmp/wc-verify.mjs`) and run it **from your
project root** so `createRequire` resolves `playwright` from the project's
`node_modules` (or `NODE_PATH`). The script exits with `process.exitCode = 1`
and a `FAIL:` summary if any hard automated gate fails (desktop/mobile
overflow, runtime/console/HTTP `>=400` errors, broken images, or failed fonts),
and prints heuristic checks under `WARN / REVIEW:` for visual judgment:

```bash
node /tmp/wc-verify.mjs "http://127.0.0.1:8765" /tmp
```

```js
// /tmp/wc-verify.mjs
import { createRequire } from 'node:module';
import path from 'node:path';

const req = createRequire(path.join(process.cwd(), 'package.json'));
const { chromium } = req('playwright');

const url = process.argv[2] || 'http://127.0.0.1:8765';
const outDir = process.argv[3] || '/tmp';

async function settlePage(page, targetUrl) {
  await page.goto(targetUrl, { waitUntil: 'load', timeout: 30000 });
  // Bounded networkidle avoids hanging on WebSockets, SSE, or live polling
  await page.waitForLoadState('networkidle', { timeout: 2500 }).catch(() => {});
  await page.evaluate(() => document.fonts.ready);
  await page.waitForTimeout(250);
}

async function scrollToTriggerLazy(page) {
  await page.evaluate(async () => {
    const step = Math.max(400, window.innerHeight * 0.75);
    for (let y = 0; y < document.body.scrollHeight; y += step) {
      window.scrollTo(0, y);
      await new Promise((r) => setTimeout(r, 120));
    }
    window.scrollTo(0, 0);
  });
  await page.waitForLoadState('networkidle', { timeout: 2000 }).catch(() => {});
  await page.waitForTimeout(200);
}

const runtime = { pageErrors: [], consoleErrors: [], httpErrors: [] };
function attachRuntimeListeners(page) {
  page.on('pageerror', (err) => {
    if (!runtime.pageErrors.includes(err.message)) runtime.pageErrors.push(err.message);
  });
  page.on('console', (msg) => {
    if (msg.type() === 'error') {
      const text = msg.text();
      if (!runtime.consoleErrors.includes(text)) runtime.consoleErrors.push(text);
    }
  });
  page.on('response', (res) => {
    if (res.status() >= 400) {
      const entry = `${res.status()} ${res.url()}`;
      if (!runtime.httpErrors.includes(entry)) runtime.httpErrors.push(entry);
    }
  });
}

const browser = await chromium.launch();
const report = { runtime };

try {
  // 1) Desktop first fold (1440x900 @ 2x DPR) + runtime/DOM/Retina/font audit
  const desktopCtx = await browser.newContext({
    viewport: { width: 1440, height: 900 },
    deviceScaleFactor: 2,
  });
  const dPage = await desktopCtx.newPage();
  attachRuntimeListeners(dPage);

  await settlePage(dPage, url);
  await dPage.screenshot({ path: `${outDir}/wc-desktop-fold.png` });

  // Capture top-of-page checks BEFORE scrolling
  const desktopTop = await dPage.evaluate(() => {
    const vw = window.innerWidth;
    const vh = window.innerHeight;
    const h1 = document.querySelector('h1');
    const h1Text = h1?.textContent?.trim().replace(/\s+/g, ' ').toLowerCase() || '';
    const h1Rect = h1?.getBoundingClientRect();
    const h1VisibleAtTop = Boolean(h1Rect && h1Rect.width > 0 && h1Rect.top < vh && h1Rect.bottom > 0);

    // Check brand/logo slots in header/nav (exclude nav menu lists to avoid false positives on "About"/"Pricing")
    const brandCandidates = [
      ...document.querySelectorAll('header a, header [class*="brand"], header [class*="logo"], nav [class*="brand"], nav [class*="logo"]'),
    ].filter((el) => !el.closest('nav ul, nav ol') && !el.contains(h1));

    const duplicateTitleMatches = h1VisibleAtTop && h1Text.length > 0
      ? [...new Set(brandCandidates
          .filter((el) => {
            const r = el.getBoundingClientRect();
            const cs = getComputedStyle(el);
            if (r.width === 0 || r.height === 0 || r.bottom <= 0 || r.top >= vh) return false;
            if (cs.visibility === 'hidden' || parseFloat(cs.opacity) === 0) return false;
            return el.textContent?.trim().replace(/\s+/g, ' ').toLowerCase() === h1Text;
          })
          .map((el) => el.textContent.trim()))]
      : [];

    return {
      horizontalOverflow: document.documentElement.scrollWidth > vw + 1,
      duplicateTitleMatches,
      loadedFonts: [...new Set([...document.fonts].filter((f) => f.status === 'loaded').map((f) => f.family))],
      failedFonts: [...new Set([...document.fonts].filter((f) => f.status === 'error').map((f) => f.family))],
    };
  });

  // Trigger lazy-loaded images before auditing image health and Retina ratios
  await scrollToTriggerLazy(dPage);

  const desktopMedia = await dPage.evaluate(() => {
    const visibleImgs = [...document.querySelectorAll('img')].filter((el) => {
      const r = el.getBoundingClientRect();
      return r.width > 0 && r.height > 0 && getComputedStyle(el).visibility !== 'hidden';
    });

    const brokenImages = visibleImgs
      .filter((el) => !el.complete || el.naturalWidth === 0)
      .map((el) => el.currentSrc || el.getAttribute('src') || '<no-src>');

    const subRetinaImages = visibleImgs
      .filter((el) => {
        if (!el.complete || el.naturalWidth === 0) return false;
        const src = (el.currentSrc || el.getAttribute('src') || '').split('?')[0].toLowerCase();
        if (src.endsWith('.svg') || src.startsWith('data:image/svg')) return false;
        const r = el.getBoundingClientRect();
        // 2px tolerance for subpixel rounding
        return el.naturalWidth + 2 < Math.round(r.width * 2) || el.naturalHeight + 2 < Math.round(r.height * 2);
      })
      .map((el) => {
        const r = el.getBoundingClientRect();
        return {
          src: el.currentSrc || el.getAttribute('src') || '<no-src>',
          natural: `${el.naturalWidth}x${el.naturalHeight}`,
          rendered: `${Math.round(r.width)}x${Math.round(r.height)}`,
          ratioX: +(el.naturalWidth / r.width).toFixed(2),
          ratioY: +(el.naturalHeight / r.height).toFixed(2),
        };
      });

    const wideProse = [...document.querySelectorAll('p')]
      .filter((p) => {
        const r = p.getBoundingClientRect();
        const fs = parseFloat(getComputedStyle(p).fontSize) || 16;
        return r.width > 0 && p.textContent.trim().length > 80 && r.width / (fs * 0.52) > 75;
      })
      .map((p) => ({
        text: p.textContent.trim().slice(0, 60),
        widthPx: Math.round(p.getBoundingClientRect().width),
      }));

    return { brokenImages, subRetinaImages, wideProse };
  });

  report.desktop = { ...desktopTop, ...desktopMedia };

  // 2) Full desktop page overview (1440px wide, full scroll height @ 1x DPR)
  const fullCtx = await browser.newContext({
    viewport: { width: 1440, height: 900 },
    deviceScaleFactor: 1,
  });
  const fPage = await fullCtx.newPage();
  await settlePage(fPage, url);
  await scrollToTriggerLazy(fPage);
  await fPage.screenshot({ path: `${outDir}/wc-desktop-full.png`, fullPage: true });

  // 3) Mobile first fold (390x844 @ 2x DPR)
  const mobileCtx = await browser.newContext({
    viewport: { width: 390, height: 844 },
    deviceScaleFactor: 2,
  });
  const mPage = await mobileCtx.newPage();
  attachRuntimeListeners(mPage);
  await settlePage(mPage, url);
  await mPage.screenshot({ path: `${outDir}/wc-mobile-fold.png` });

  const mobileFold = await mPage.evaluate(() => {
    const vw = window.innerWidth;
    const vh = window.innerHeight;

    // Heuristic: interactive touch targets under 44x44px above the fold (skip inline prose links)
    const touchTargetsUnder44 = [
      ...document.querySelectorAll('button, input, select, textarea, [role="button"], a'),
    ]
      .filter((el) => {
        if (el.tagName === 'A' && el.closest('p, li')) return false;
        const r = el.getBoundingClientRect();
        const cs = getComputedStyle(el);
        if (r.width === 0 || r.height === 0 || cs.visibility === 'hidden') return false;
        if (r.top >= vh || r.bottom <= 0) return false;
        return r.width < 44 || r.height < 44;
      })
      .map((el) => {
        const r = el.getBoundingClientRect();
        return {
          tag: el.tagName.toLowerCase(),
          text: (el.textContent || el.getAttribute('aria-label') || '').trim().slice(0, 30),
          size: `${Math.round(r.width)}x${Math.round(r.height)}`,
        };
      });

    // Heuristic: large media straddling the bottom edge of the 844px fold
    const foldEdgeMediaHints = [...document.querySelectorAll('img, video, canvas, figure, svg')]
      .filter((el) => {
        const r = el.getBoundingClientRect();
        return r.width >= 60 && r.height >= 80 && r.top > vh * 0.65 && r.top < vh && r.bottom > vh;
      })
      .map((el) => {
        const r = el.getBoundingClientRect();
        return { tag: el.tagName.toLowerCase(), top: Math.round(r.top), bottom: Math.round(r.bottom) };
      });

    return {
      horizontalOverflow: document.documentElement.scrollWidth > vw + 1,
      touchTargetsUnder44,
      foldEdgeMediaHints,
      failedFonts: [...new Set([...document.fonts].filter((f) => f.status === 'error').map((f) => f.family))],
    };
  });

  await scrollToTriggerLazy(mPage);
  const mobileBrokenImages = await mPage.evaluate(() =>
    [...document.querySelectorAll('img')]
      .filter((el) => {
        const r = el.getBoundingClientRect();
        return r.width > 0 && r.height > 0 && getComputedStyle(el).visibility !== 'hidden'
          && (!el.complete || el.naturalWidth === 0);
      })
      .map((el) => el.currentSrc || el.getAttribute('src') || '<no-src>')
  );

  report.mobile = { ...mobileFold, brokenImages: mobileBrokenImages };

  // Hard automated gates -> non-zero exit
  const hardFailures = [];
  if (report.desktop.horizontalOverflow) hardFailures.push('desktop horizontalOverflow');
  if (report.mobile.horizontalOverflow) hardFailures.push('mobile (390x844) horizontalOverflow');
  if (runtime.pageErrors.length) hardFailures.push(`pageErrors (${runtime.pageErrors.length})`);
  if (runtime.consoleErrors.length) hardFailures.push(`consoleErrors (${runtime.consoleErrors.length})`);
  if (runtime.httpErrors.length) hardFailures.push(`httpErrors >=400 (${runtime.httpErrors.length})`);
  const brokenImages = [...new Set([...report.desktop.brokenImages, ...report.mobile.brokenImages])];
  if (brokenImages.length) hardFailures.push(`brokenImages (${brokenImages.length})`);
  const failedFonts = [...new Set([...report.desktop.failedFonts, ...report.mobile.failedFonts])];
  if (failedFonts.length) hardFailures.push(`failedFonts (${failedFonts.join(', ')})`);

  // Soft/heuristic findings -> visual judgment, never false-fail exit code
  const warnings = [];
  if (report.desktop.subRetinaImages.length) warnings.push(`subRetinaImages (${report.desktop.subRetinaImages.length})`);
  if (report.desktop.duplicateTitleMatches.length) warnings.push(`duplicateTitleMatches (${report.desktop.duplicateTitleMatches.join(', ')})`);
  if (report.desktop.wideProse.length) warnings.push(`wideProse (${report.desktop.wideProse.length})`);
  if (report.mobile.touchTargetsUnder44.length) warnings.push(`touchTargetsUnder44 (${report.mobile.touchTargetsUnder44.length})`);
  if (report.mobile.foldEdgeMediaHints.length) warnings.push(`foldEdgeMediaHints (${report.mobile.foldEdgeMediaHints.length})`);

  console.log(JSON.stringify(report, null, 2));
  if (warnings.length) {
    console.warn(`WARN / REVIEW: ${warnings.join('; ')}`);
  }
  if (hardFailures.length) {
    console.error(`FAIL: ${hardFailures.join('; ')}`);
    process.exitCode = 1;
  } else {
    console.log('PASS: all hard automated gates passed (still inspect all 4 views visually).');
  }
} finally {
  await browser.close();
}
```

To capture a **2× close-up of a specific custom graphic** in Playwright:
`await dPage.locator('<selector>').screenshot({ path: '/tmp/wc-asset-2x.png' });`

## 3. Option B — Headless Chrome CLI (Zero-Dependency Fallback)

Use Chrome directly when Playwright is not installed. Set `CHROME` to your
platform binary:

- **macOS:** `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`
- **Linux:** `google-chrome` (or `chromium`)

```bash
# Desktop first fold (1440x900 @ 2x DPR)
"$CHROME" --headless=new --disable-gpu --hide-scrollbars \
  --virtual-time-budget=3000 --force-device-scale-factor=2 \
  --window-size=1440,900 --screenshot=/tmp/wc-desktop-fold.png \
  "http://127.0.0.1:8765"

# Full desktop overview (note: tall window stretches 100vh/100dvh heroes;
# prefer Playwright fullPage: true whenever the page uses vh/dvh sizing)
"$CHROME" --headless=new --disable-gpu --hide-scrollbars \
  --virtual-time-budget=3000 --window-size=1440,3600 \
  --screenshot=/tmp/wc-desktop-full.png \
  "http://127.0.0.1:8765"

# Mobile first fold (390x844 @ 2x DPR)
"$CHROME" --headless=new --disable-gpu --hide-scrollbars \
  --virtual-time-budget=3000 --force-device-scale-factor=2 \
  --window-size=390,844 --screenshot=/tmp/wc-mobile-fold.png \
  "http://127.0.0.1:8765"
```

Verify raster asset dimensions against CSS render size (`≥2×`):

```bash
# Zero-dependency (macOS & Linux)
file path/to/asset.png

# macOS built-in
sips -g pixelWidth -g pixelHeight path/to/asset.png

# Python (if Pillow is installed)
python3 -c "from PIL import Image; print(Image.open('path/to/asset.png').size)"
```

## 4. Visual Inspection & Asset Quality Checklist

After capturing, visually inspect `/tmp/wc-desktop-fold.png`,
`/tmp/wc-desktop-full.png`, `/tmp/wc-mobile-fold.png`, and any bespoke
raw/cropped assets:

- **Raster assets:** Confirm `naturalWidth >= renderedWidth * 2` and
  `naturalHeight >= renderedHeight * 2`, no JPEG ringing, no matte halo or
  rectangular seam against the page background.
- **Vector `.svg` assets:** Prefer clean filled/stroked Bézier contours with an
  explicit `viewBox` (e.g., traced via `potrace`/`vtracer` for flat/line art
  and cleaned of stray micro-paths). Never wrap a low-resolution base64 raster
  inside an `.svg` to fake vector sharpness. Keep painterly or photographic
  imagery as `≥2×` WebP/PNG rather than auto-tracing it.
- **Automated vs. visual checks:** The DOM script flags mechanical failures
  (console/HTTP errors, failed fonts, overflow, sub-Retina images, small touch
  targets), but **visual inspection is mandatory** to verify contrast, focal
  hierarchy, diacritic rendering, anatomical/physical logic, unified visual
  voice, orphan wraps, and fold framing.
