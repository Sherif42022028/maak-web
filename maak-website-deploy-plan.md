# Plan: Deploy & Finish "Maak" Official Website

The marketing site (`maak-website.html`) is already designed and complete. This plan covers what's left before it goes live: splitting into a proper file structure, generating the missing icon/meta assets, wiring the APK download folder (the user will supply the actual `.apk` file), and publishing.

---

## User Review Required

> [!IMPORTANT]
> 1. **The `.apk` file itself is NOT part of this plan.** The user will add `maak.apk` manually into the `/downloads/` folder after deployment. Do not attempt to generate, stub, or fake this file.
> 2. **This is a separate project from the "Maak" app itself** — different repo/folder, different visual identity (Linen/Teal/Gold vs. the app's Pine/Gold dark theme), as already established. Do not merge the two file sets or reuse the app's `styles.css`.
> 3. Keep the download button's `href` pointed at `/downloads/maak.apk` exactly — this path must match where the user places the file.

---

## Proposed Changes

### [NEW] File structure split
Currently a single `maak-website.html` file. Split into:
- `index.html` — markup only
- `styles.css` — all styles (Linen/Teal/Gold token system, carried over exactly as designed)
- `/assets/` — folder for icons and images
- `/downloads/` — empty folder, ready for the user to drop `maak.apk` into

### [NEW] Favicon & app icon assets
Based on the agreed description (clock-face concept, simplified for favicon vs. full detail for app icon):
- `favicon.ico` (multi-size: 16×16, 32×32)
- `favicon-32x32.png`, `favicon-16x16.png`
- `apple-touch-icon.png` (180×180) — for when the site is bookmarked to an iPhone home screen
- Link all of them correctly in `<head>`:
  ```html
  <link rel="icon" type="image/png" sizes="32x32" href="/assets/favicon-32x32.png">
  <link rel="icon" type="image/png" sizes="16x16" href="/assets/favicon-16x16.png">
  <link rel="apple-touch-icon" href="/assets/apple-touch-icon.png">
  ```

### [NEW] SEO & social share meta tags
Currently missing from the page `<head>`. Add:
```html
<meta name="description" content="تطبيق مجاني يفكّر أهلك بمواعيد الدواء، ويبعتلك رسالة واتساب فورية بمجرد ما ياخدوه.">
<meta property="og:title" content="معاك — تطمّن على أهلك كل يوم">
<meta property="og:description" content="تطبيق بسيط لمتابعة مواعيد الدواء لكبار السن، مع تنبيه فوري لأهلهم على واتساب.">
<meta property="og:image" content="/assets/og-cover.png">
<meta property="og:locale" content="ar_EG">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
This needs one new image asset: `og-cover.png` (1200×630) — a simple static image reusing the hero's phone-mockup + WhatsApp bubble concept, since that's the page's one signature visual.

### [MODIFY] Download section — graceful fallback
- If `maak.apk` is missing from `/downloads/` (e.g. before the user uploads it), the download button should not silently 404. Add a simple existence-friendly approach: keep the link as-is (static hosting can't easily check file existence server-side), but this is a known, accepted limitation — no code workaround needed since the user will add the file before sharing the link publicly.

### [NEW] `robots.txt` and basic crawling config
- Minimal `robots.txt` allowing indexing (this is a public marketing page, not the patient-facing app).

---

## Verification Plan

### Manual Verification
1. **Structure check**: confirm `index.html`, `styles.css`, `/assets/`, `/downloads/` all exist and the page renders identically to the original single-file version.
2. **Favicon check**: open the deployed site in a browser tab — confirm the favicon (not a generic globe icon) appears in the tab and in bookmarks.
3. **Social preview check**: paste the deployed URL into a WhatsApp chat or Twitter/X composer — confirm the `og:title`, `og:description`, and `og:image` render correctly as a link preview card.
4. **Download link check**: after the user manually adds `maak.apk` to `/downloads/`, click the download button on a real Android phone — confirm the file downloads and the "unknown source" install warning appears as expected (this is normal, not a bug).
5. **Responsive check**: verify the hero, steps, features, and download sections all reflow correctly on a narrow (360px) mobile viewport — no horizontal scroll, no overlapping text.
6. **Mobile font check**: confirm Almarai and IBM Plex Sans Arabic both load and render (not falling back to a system font) on a real Android device, not just desktop Chrome.

### Deployment steps (manual, no code)
1. Push/drag the finished folder (`index.html`, `styles.css`, `/assets/`, `/downloads/`) to Netlify Drop (or connect the folder as a Netlify site if the user wants auto-redeploys later).
2. Confirm the live URL loads correctly.
3. User manually uploads `maak.apk` into the deployed site's `/downloads/` folder (via Netlify's file manager, or by including it in the next deploy if using a connected repo).
4. Share the live link.
