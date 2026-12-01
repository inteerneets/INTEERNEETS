# INTEERNEETS – Handoff for Next Session (Restored to `4b464fc` Baseline)

This handoff captures the exact state of the project after reverting the live site code to **`4b464fc`** (Nov 24, 21:55 — the working version with the dynamic size-price sync fix) while keeping all user `content/*.json` saves untouched.

---

## 1. Where Everything Lives

- **Live site:** https://inteerneets.inteerneets.workers.dev
- **Editor:** https://inteerneets.inteerneets.workers.dev/admin/
- **Preview URL (for testing without touching live):** https://preview-inteerneets.inteerneets.workers.dev (`npx wrangler versions upload --preview-alias preview`)
- **Git clone (author, test, commit, push here):** `C:\Users\xxx\Documents\GitHub\INTEERNEETS` (branch `main`)
- **Desktop deploy mirror (what `wrangler deploy` uploads):** `C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB`
- **Git binary:** `$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`
- **Safety backup tags on GitHub (never deleted):**
  - `backup-before-revert-to-4b464fc` — exact `main` state (`d835ed6`) right before reverting to `4b464fc`, containing all Phase 3 features (`marquee.js`, `#cart-fast`, red/black fade, zoomed drag/snap/push, unlimited page growth, 8-handle widget resize, etc.) for clean reference/porting.
  - `backup-before-revert` — earlier Nov 24 backup before the first revert.

---

## 2. What Is Active Right Now (`4b464fc` Code + Latest `content/*.json`)

- **Dynamic variant pricing (`shopify-shop.js`):** Queries `price { amount currencyCode }` per variant and updates `.pg-price` when selecting size/options (`variantPriceUpdate`).
- **SoundCloud playlist player (`soundcloud-player.js`):** Glassmorphic SoundCloud player widget (replaced Spotify in `6a20726`).
- **Embed / Widget block (`admin/editor.js`, `admin/index.html`):** `</> Widget` toolbar button (fills selected widget or creates a new `.custom-widget-block`) + Studio sidebar `Embed / Widget` block.
- **Image clickable links + shadow/glow (`admin/editor.js`, `admin/index.html`, `index.html`):** Picture panel `Link URL` (`#bi-link`, saved as `data-link`) + shadow/glow picker (`#bi-shadow-box`), with live-site click handler.
- **Performance & Product page scroll (`index.html`, `shopify-shop.js`):** Cached section offsets (`cacheSectionOffsets`), product page scrolls cleanly on size dropdown open (`productFit`).
- **Glass scrollbar (`glass-scroll.js`):** Active on pages and product overlay.
- **User's saved pages (`content/*.json`):** Untouched (`page-home.json`, `page-shop.json`, `page-product-*.json`, `settings.json`, etc.).

### Known quirks present in `4b464fc` (already documented in `HANDOFF-SESSION-2.md`)
- Cart button (`shopify-shop.js` + `index.html`) only appears once an item is in the cart (or per `4b464fc` toggle CSS at `top:12px; right:16px`), and may sit near the `56px` top menu bar.
- Widget blocks in `4b464fc` do not have the custom 8-handle resizer, `+24px` native scrollbar clip, or `Scroll` glass-scrollbar box yet.
- Editor canvas in `4b464fc` does not have the later fixed-stage zoom/drag/snap/push rewrite or unlimited page growth yet.

---

## 3. Features to Port Cleanly in the Next Session (From `backup-before-revert-to-4b464fc`)

When adding these features back on top of `4b464fc`, implement and browser-test **one feature at a time** in Playwright (`node server.js` on port `8000`) and upload to **Preview** (`https://preview-inteerneets.inteerneets.workers.dev`) before deploying to live:

1. **Always-visible transparent Cart button in top-right (`#cart-fast` + `InteerShop.prewarm()`):**
   - Instant render from `localStorage.ish_cart` (icon + item count, no box, no shadow/outline).
   - Smooth red ↔ black color fade (`transition: color .4s ease`) when scrolling onto or opening a red background (`#ff0000` Shop / `#f80000` Product overlay) and back to red on all other pages.
   - Reference commit in backup: `71f3fce`..`61df696`.
2. **Scrolling text (`marquee.js`) + `Scroll/Align` text toolbar + independent text width resize:**
   - Smooth GPU `transform: translate3d` `::after` loop with 1-space gap, width restoration on toggle-off, `43px` white default text, width-only resize handles.
   - Reference commits in backup: `1afa6c2`, `620b83b`, `bfb977e`, `3df4cd2`.
3. **Editor drag, snapping, sibling push-away & unlimited page height:**
   - Zoom-accurate floating drag (`snapshotAbs`, `ptr`, `applySnap`, `resolveOverlaps`), blue-guide flow mode (`autoDragMode`), 1-step undo (`trackSelection: false`, `.gjs-freezed` cleanup), downward page growth + edge auto-scroll (`growPage`, `tick`, `growOnEdit`), and click-through floating sections (`.ed-clickthrough`).
   - Reference commits in backup: `33d5359`, `004dfdd`, `3df4cd2`, `71f3fce`, `9e7bd3d`.
4. **Widget / Embed block polish:**
   - Code persistence via `setWidgetCode`/`getWidgetCode`, custom 8-handle resize (`makeWidgetResizable`), `+24px` iframe width clip for unstyleable third-party scrollbars, and `Scroll` toolbar button (`data-scroll-h` + `--eh`) wired to `glass-scroll.js`.
   - Reference commits in backup: `33d5359`, `004dfdd`, `bfb977e`, `71f3fce`.

---

## 4. Deploy & Preview Routine (Always Follow This Order)

```powershell
$git = "$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe"
cd "C:\Users\xxx\Documents\GitHub\INTEERNEETS"
& $git checkout -- content                      # drop any local test saves to content/
& $git add -A . ; & $git reset -q HANDOFF-DETAILED.md
& $git commit -m "message"
$token = [Environment]::GetEnvironmentVariable('GH_PUSH_TOKEN','User')
$auth  = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("x-access-token:$token"))
$gh = @('-c','credential.helper=','-c',"http.https://github.com/.extraheader=AUTHORIZATION: basic $auth")
& $git @gh pull --rebase origin main            # REQUIRED: preserve live editor saves
& $git @gh push origin main
robocopy "C:\Users\xxx\Documents\GitHub\INTEERNEETS" "C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB" /MIR /XD .git .wrangler node_modules /XF HANDOFF-DETAILED.md
cd "C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB"
npx wrangler versions upload --preview-alias preview   # test on preview URL first
npx wrangler deploy                                    # promote to live when ready
```
