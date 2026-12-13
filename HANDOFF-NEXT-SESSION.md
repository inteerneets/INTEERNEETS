# INTEERNEETS – Handoff for Next Session (Restored to `ef584c7` Nov 18 Baseline)

The live site code is now restored to **`ef584c7`** (2026-11-18 — the last clean version before the Nov 24–25 changes), while keeping all your `content/*.json` saves untouched.

---

## 1. Where Everything Lives

- **Live site:** https://inteerneets.inteerneets.workers.dev
- **Editor:** https://inteerneets.inteerneets.workers.dev/admin/
- **Preview URL (for testing without touching live):** https://preview-inteerneets.inteerneets.workers.dev (`npx wrangler versions upload --preview-alias preview`)
- **Git clone (author, test, commit, push here):** `C:\Users\xxx\Documents\GitHub\INTEERNEETS` (branch `main`)
- **Desktop deploy mirror (what `wrangler deploy` uploads):** `C:\Users\xxx\Desktop\INTEERNEETS\INTEERNEETS WEB`
- **Git binary:** `$env:LOCALAPPDATA\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`
- **Backup tags on GitHub (never deleted):**
  - `backup-before-revert-to-4b464fc` — full Nov 25 / Dec 1 state (`d835ed6`) containing all Phase 3 features (`#cart-fast`, red/black fade, `marquee.js`, zoomed drag/snap/push, unlimited page growth, 8-handle widget resize, etc.).
  - `backup-before-revert` — earlier Nov 24 backup before the first revert.

---

## 2. What Is Live Right Now (`ef584c7` Code + Size-Price Sync + Latest `content/*.json`)

- **Clean Nov 18 site & editor + size-price sync:** `ef584c7` baseline with **only** the dynamic variant price sync (`variantPriceUpdate` + `price{amount currencyCode}` in `shopify-shop.js`) added cleanly. Zero widgets, zero picture links/glow, zero `marquee.js`, zero `#cart-fast`, zero Nov 24–25 drag/canvas rewrites.
- **Original features intact:** Scaled stage desktop layout, stacked mobile layout, Printful-style Shop with categories/subcategories/search/sort/color swatches, custom black/red product page, glass scrollbar (`glass-scroll.js`), Spotify player (`spotify-player.js`), and security hardening (`d25943e`).
- **User's saved pages (`content/*.json`):** Untouched (`page-home.json`, `page-shop.json`, `page-product-*.json`, `settings.json`, etc.).

---

## 3. Features to Build Cleanly Next Session (On Top of Current Live)

Add **one feature at a time**, verify in headless Chromium (`node server.js` on port `8000`), upload to **Preview** (`https://preview-inteerneets.inteerneets.workers.dev`), and only deploy to live after you approve:

1. **SoundCloud playlist player (`soundcloud-player.js`, optional if replacing Spotify):**
   - Reference commit: `6a20726`.
2. **Always-visible transparent Cart button (`#cart-fast`) with smooth red ↔ black fade:**
   - Top-right icon + count from `localStorage.ish_cart`, no box/outline/shadow, smooth `color` fade to black over red backgrounds (`#ff0000` / `#f80000`) and back to red on all other pages.
   - Reference commits in `backup-before-revert-to-4b464fc`: `71f3fce`..`61df696`.
3. **Scrolling text (`marquee.js`), `Scroll/Align` panel & independent text width resize:**
   - Reference commits in `backup-before-revert-to-4b464fc`: `1afa6c2`, `620b83b`, `bfb977e`, `3df4cd2`.
4. **Editor drag/snap/push & unlimited downward page height:**
   - Reference commits in `backup-before-revert-to-4b464fc`: `33d5359`, `004dfdd`, `3df4cd2`, `71f3fce`, `9e7bd3d`.
5. **Embed / Widget block & picture links (only if wanted):**
   - Reference commits in `backup-before-revert-to-4b464fc`: `33d5359`, `004dfdd`, `bfb977e`, `71f3fce`.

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


## 5. Device sizing fix (2026-12-12)

- **Cause:** the saved Home page has a full-page section (`#i39i`, `position:absolute; width:1737px`) that is wider than the page stage (`refW` 1622). It made the whole site wider than the screen on every device (logo off-centre on desktop, cropped on phones), and on phones the logo kept its desktop pixel width.
- **Fix (code only, `content/` untouched), in `index.html`:** `.stage > section { max-width:100% !important }` and `.stage { overflow-x:clip }`; the phone stacker (`stackMeasure`/`stackEnter`/`stackExit`) now treats a full-width wrapper section as a container (`g.wraps`) and stacks the items inside it.
- **Fix in `shopify-shop.js`:** `.ish-narrow` (tablets/phones) uses `align-items:stretch` and a full-width `.ish-main`, so the product grid fills the screen (it stopped ~70px short on tablets).
- **Tested** (Playwright, `scratch/devtest.py`): 12 sizes from 360x640 to 3440x1440 on Home, Shop and product page, no horizontal overflow; live resize desktop to phone and back; cart button + drawer on phone/tablet/laptop.


## 6. Phone heading + cart button (2026-12-13)

- **Heading on phones:** one-line texts (e.g. `+INTEERNEETS SHOP+`) stay on one line on phones (`stackFit` in `index.html`): the font shrinks just enough to fit; texts that were several lines on the big page (paragraphs) wrap as before. A one-line text is recognised by "its whole line fits the box it had on the big page" (not by the box height: the heading box was saved 2 lines high).
- **Cart button:** a plain red cart icon + number, top right, in the menu row (`#cart-fast` in `index.html`, remembered in `localStorage.ish_cart` so it appears at once; the real Shopify button is hidden). It fades to black while it is over a red page background (Shop, product pages) and back to red elsewhere. Clicking it opens the drawer (`window.__shopUI.openCart()`); the drawer now opens from the RIGHT by default (`cart_side`, Shop panel "Cart opens from").
- `shopify-shop.js` has `InteerShop.prewarm()` (loads shop data early) and the top-right `cartSideCss()`; ported from the `backup-before-revert-to-4b464fc` tag.


## 7. Product pictures: names + separate pictures per colour (2026-12-13)

- **Settings keys** (`content/settings.json`, written by the editor's Save): `product_custom_images[key]` = pictures for every colour (as before); `product_color_images[key][colour]` = pictures of ONE colour; `product_image_names[url]` = the name you typed for a picture.
- **Editor** (product page tab, under the big picture): chips "Pictures for: All colors | White | Black" choose which set the strip edits (a tick marks colours that have their own pictures); `+ Add images`, drag to reorder, X to remove and the name field under each picture all work on the chosen set. The canvas previews that colour.
- **Visitors** (`shopify-shop.js`, gallery in `addProduct`): picking a colour shows that colour's own pictures (with thumbnails); a colour without its own pictures shows the general set (or Shopify's picture, as before). A picture's name is shown under the big picture when one was given. Old one-picture-per-colour (Shop panel > Products) still works as a fallback.
- Also today: picture background transparent by default (`card_bg`), editor product page previews the real description, tiny middle-finger cursor (`images/cursor-middle-finger.png`).
- **Test-cleanup warning:** never delete `content/page-product-*.json` by pattern after a test; real product page designs are saved there by the live editor. Use `git checkout -- content` only.


## 8. Links on pictures and text, Instagram, picture shadow (2026-12-13)

- **Picture / text panel** (editor, `Size` button on a picture or text; code in `admin/editor.js` "Links" section, markup in `admin/index.html` `#image-panel`): "Goes to" = a page of the site, an Instagram account (`@name` becomes `https://www.instagram.com/name/`) or any web address. Saved as `data-link` on the element. Pictures also get "Picture shadow / glow" (a `filter: drop-shadow(...)`).
- **Words inside a text:** double-click the text, select words, press the chain button on the text toolbar (`q-link`, `linkSelectedWords`). The editor closes text editing the moment a toolbar button is pressed, so the selection is remembered on mouse-down (`wordSel`). The result is `<a data-tl="1" href=... target="_blank">`; the rule `a[data-tl]{color:inherit;text-decoration:underline}` is in `index.html` and saved into the page CSS (`editor.Css.setRule`).
- **Live site** (`index.html`, after `glassScroll()`): one click handler for `[data-link]`: `#page` scrolls to that page (closing a product page first), `http(s)` opens a new tab, anything else opens in the same tab.
- Not built: a live Instagram photo feed (Instagram needs its own API / a paid widget). The links open the account.
- **Test tip:** never `return editor.select(...)` from Playwright `evaluate` (it tries to serialise the whole editor and fails with a fake "navigation" error); use braces: `() => { editor.select(x); }`.
