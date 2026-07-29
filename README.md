# Ledger — your private budget app

Everything here runs entirely on your phone. There's no server, no account,
and no data is ever sent anywhere — transactions live in your iPhone's local
browser storage only.

## 1. Install it on your iPhone

A PWA needs to be loaded over a URL (not a raw file) for "Add to Home Screen"
and offline caching to work properly. Easiest free options:

**Option A — GitHub Pages (recommended, free, 5 minutes)**
1. Create a free GitHub account if you don't have one.
2. Create a new repository, upload all files in this folder
   (`index.html`, `manifest.json`, `sw.js`, the 3 icon PNGs).
3. In the repo, go to Settings → Pages → set source to the `main` branch.
4. GitHub gives you a URL like `https://yourname.github.io/ledger/`.
5. Open that URL in **Safari** on your iPhone → tap the Share icon →
   **Add to Home Screen**.

**Option B — Any static host you already use** (Netlify, Vercel, iCloud+
web hosting, etc.) — just upload the folder as-is, no build step needed.

Once added to your home screen, it opens full-screen like a native app and
works fully offline after the first load.

## 2. First run

- You'll be asked to set a 4-digit PIN (required — this locks the app).
- Then enter your salary, loan payment, family support, and how you want
  the remainder split. All percentages are editable later in Settings.

## 3. Set up the WhatsApp-style quick add (iOS Shortcut)

This lets you share/paste text (like you would to WhatsApp) and have it
open Ledger with the transaction pre-filled.

1. Open the **Shortcuts** app on your iPhone → tap **+** for a new shortcut.
2. Add action: **"Receive Share Sheet Input"** → set type to **Text**.
   (This is what lets it appear when you share text from any app.)
3. Add action: **"URL Encode"** → input: Shortcut Input.
4. Add action: **"Open URLs"** → URL:
   `https://yourname.github.io/ledger/#add?text=[Encoded Text]`
   (replace with your actual hosted URL from step 1)
5. Rename the shortcut to **"Add Expense"**.
6. Tap the shortcut's settings (ⓘ) → enable **"Show in Share Sheet"**.

Now: copy or select any text (e.g. "500 lunch with friends"), tap Share →
Add Expense → it opens Ledger with that transaction ready to confirm and
save. You can also just type directly into the app using the **+** button
on the Today screen — no Shortcut needed for that.

## 4. Notes on the PIN lock

The PIN is a deterrent against casual access (e.g. someone picking up your
unlocked phone), not bank-grade encryption — like any client-side lock, it
could theoretically be bypassed by someone with real technical access to
your device. For a personal budgeting app this is a reasonable trade-off,
but worth knowing.

## 5. Editing your budget later

Everything set during onboarding — salary, loan, family support, cycle
reset day, and all percentages — can be changed anytime from the
**Settings** tab.
