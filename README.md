# Malta Brochure QR Redirect

This repository hosts a permanent redirect page for our printed QR codes so we can update the brochure PDF anytime without reprinting.

- **Permanent QR Link:** `https://github.io`
- **Redirect File:** [`index.html`](./index.html)

---

## How to Update the Brochure in the Future

1. **Upload the new PDF to Google Drive:**
   - Upload your updated brochure PDF to Google Drive.
   - Right-click the file → **Share** → **Share**.
   - Under **General access**, change **Restricted** to **Anyone with the link** (keep role as **Viewer**).
   - Click **Copy link**.

2. **Update the redirect link on GitHub:**
   - Open [`index.html`](./index.html) in this repository.
   - Click the **Edit this file** (pencil icon) in the top-right corner.
   - Replace the old Google Drive URL with your new Drive link in **all 3 places**:
     1. `<meta http-equiv="refresh" content="0; url=NEW_DRIVE_LINK" />`
     2. `window.location.replace("NEW_DRIVE_LINK");`
     3. `<a href="NEW_DRIVE_LINK">Click here</a>`
   - Click **Commit changes...** → **Commit changes**.

3. **Verify the update:**
   - Wait **1–2 minutes** for GitHub Pages to finish deploying.
   - Open `https://github.io` in an **Incognito / Private browser window** to confirm it opens the new PDF without asking to sign in.

---

## Important Rules (Do Not Change)

- **Keep this repository Public:** GitHub Pages requires a public repository on free accounts.
- **Do not rename `index.html`:** The permanent QR link depends on this exact lowercase filename.
- **Do not change the repository name (`malta_brochure`):** Renaming it will break existing printed QR codes.
