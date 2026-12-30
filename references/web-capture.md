# Web App Capture Runbook (React, Next.js, Vue, Svelte, Vite, Astro)

Exact patterns for capturing genuine rendered screenshots of web applications using a real headless browser (Playwright).

## 1. Choose the Capture Source

1. **Live Production / Staging URL** — Fastest and highest fidelity if publicly accessible without login walls or CAPTCHAs.
2. **Isolated Temp Clone Local Server** — Clone to `D:\Temp\portfolio-capture\<id>`, install dependencies, and run the real dev or production preview server:

```powershell
git clone --depth 1 <repo-url> "D:\Temp\portfolio-capture\<id>"
cd "D:\Temp\portfolio-capture\<id>"
npm ci
# Prefer production preview when fast, otherwise dev server:
npm run dev
```

- Provide placeholder `.env.local` values if the framework validates env vars at startup (never commit secrets).

## 2. Standard Viewports & DPR

Match the target portfolio layout consistently across all 4 shots:

- **Desktop / SaaS / Dashboard:** `1440 × 900` at `deviceScaleFactor: 2` (or `1280 × 800` if the layout is tighter).
- **Mobile-first / PWA:** `390 × 844` at `deviceScaleFactor: 2` (`isMobile: true`, `hasTouch: true`).
- Capture the **above-the-fold viewport** (`fullPage: false`) unless a full-page scroll shot is specifically needed.

## 3. Playwright Capture Script Pattern

Run a temporary capture script outside the target repo (e.g., `D:\Temp\portfolio-capture\capture-web.mjs`) so the app renders unmodified in real Chromium:

```js
import { chromium } from 'playwright';
import fs from 'node:fs';
import path from 'node:path';

const BASE_URL = process.env.BASE_URL || 'http://localhost:3000';
const OUT_DIR = process.env.OUT_DIR || 'D:/Temp/portfolio-capture/web-caps';
fs.mkdirSync(OUT_DIR, { recursive: true });

const SHOTS = [
  { name: '1', path: '/', colorScheme: 'light' },
  { name: '2', path: '/analytics', colorScheme: 'light' },
  { name: '3', path: '/item/demo', colorScheme: 'light' },
  { name: '4', path: '/', colorScheme: 'dark' },
];

const browser = await chromium.launch({ headless: true });

try {
  for (const shot of SHOTS) {
    const context = await browser.newContext({
      viewport: { width: 1440, height: 900 },
      deviceScaleFactor: 2,
      colorScheme: shot.colorScheme,
    });
    const page = await context.newPage();

    // Optional: mock backend API calls with deterministic local JSON (no PII)
    // await page.route('**/api/**', (route) => route.fulfill({ json: mockData }));

    await page.goto(`${BASE_URL}${shot.path}`, { waitUntil: 'networkidle' });

    // Wait for web fonts and images to finish loading
    await page.evaluate(async () => {
      await document.fonts.ready;
      const imgs = Array.from(document.images);
      await Promise.all(
        imgs.map((img) =>
          img.complete
            ? Promise.resolve()
            : new Promise((res) => { img.onload = img.onerror = res; })
        )
      );
    });

    // Let CSS transitions / charts settle
    await page.waitForTimeout(800);

    await page.screenshot({
      path: path.join(OUT_DIR, `shot-${shot.name}.png`),
      type: 'png',
      fullPage: false,
    });

    await context.close();
  }
} finally {
  await browser.close();
}
```

## 4. Handling Auth, Themes & Dynamic Content

- **Auth-gated routes:** Prefer Playwright `page.route('**/api/auth/**', ...)` or setting a mock session cookie/localStorage token in `context.addInitScript(...)` so the real authenticated UI renders cleanly without touching production code.
- **Dark mode:** Set `colorScheme: 'dark'` in `browser.newContext(...)` and, if the app uses a class-based toggle (e.g. Tailwind `dark` class or `data-theme="dark"`), click the app's real theme toggle button before capturing.
- **Charts / Canvas / WebGL:** Wait for the chart container to be visible and give animations `800–1500ms` to finish (`reducedMotion: 'reduce'` in `newContext` also eliminates mid-transition blur).

## 5. Common Web Capture Failure Fixes

| Symptom | Root Cause | Fix |
|---|---|---|
| Skeleton loaders or spinners in screenshot | Captured before API data resolved | Wait for a real content selector (`await page.waitForSelector('...')`) + `networkidle` before `page.screenshot()` |
| Broken images (`naturalWidth === 0`) | External CDN blocked or Next.js `next/image` domain error | Verify `document.images.every(i => i.complete && i.naturalWidth > 0)`; fix missing local assets or wait for image load |
| Cookie consent banner or dev overlay (`nextjs-portal`) | Third-party banner or dev error toast | Dismiss the banner via real click or run production build (`npm run build && npm run start`) |
| Fallback system fonts instead of custom typography | Screenshot taken before `document.fonts.ready` | Always `await page.evaluate(() => document.fonts.ready)` before capturing |
| Blank WebGL / Mapbox canvas | Software WebGL disabled in headless Chromium | Launch Chromium with `args: ['--use-gl=angle', '--use-angle=swiftshader']` or capture an alternative core view |
| Port stays occupied after capture | Dev server left running | Kill the dev server process during teardown and verify no temp files exist in the portfolio repo |
