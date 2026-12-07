# FCB Hub app: setup guide

This folder is the app shell. It puts the live FCB Hub full screen behind an FCB icon on staff phones. The Hub itself stays in Apps Script; nothing here holds any FCB data.

## Before you start

You need:
- A free GitHub account (github.com, sign up with your work email)
- The Hub's web app link, ending in `/exec` (Apps Script > Deploy > Manage deployments)

## 1. Add the Hub link

Open `index.html`, find this line near the bottom and paste your link between the quotes:

    var HUB_URL = "https://script.google.com/macros/s/PASTE_YOUR_DEPLOYMENT_ID_HERE/exec";

That is the only setting.

## 2. Put it on GitHub

1. On GitHub, click **New repository**. Name it `fcb-hub`, set it to **Public** (free GitHub Pages needs this; the shell holds no data, the PINs protect the Hub), and click **Create**.
2. Click **uploading an existing file**, drag in everything from this folder (including the `icons` folder), and click **Commit changes**.
3. Go to **Settings > Pages**. Under Source pick **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the page shows your address, something like `https://YOUR-USERNAME.github.io/fcb-hub/`. That is the app link.

## 3. Let Google show the Hub inside the app

By default Google blocks the Hub from being shown inside another page. The Hub's `doGet` needs one setting added to what it returns:

    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)

Claude will add this to the full Code.gs when the PIN changes are made, so there is nothing to paste separately. After pasting the new Code.gs, publish it as a **new version** of the existing deployment so the `/exec` link stays the same.

## 4. Install it on a phone

- **iPhone:** open the app link in **Safari** > Share > **Add to Home Screen** > Add
- **Android:** open the app link in **Chrome** > tap **Install app** (or menu ⋮ > Install app)

## Changing things later

- **Hub content and tools:** change the Hub as normal. The app always shows the live version, so nobody needs to reinstall.
- **Icon or shell files:** upload the new files to the GitHub repository, then change `fcb-hub-shell-v1` to `v2` in `sw.js` so phones pick up the change.

## Moving to hub.fcbcoffee.com later

GitHub Pages supports a custom address (Settings > Pages > Custom domain). Nero IT would need to add one DNS record. Installed apps would need reinstalling from the new address.
