# File Organizer – Website

## 1. Apne links daalein
`config.js` kholein aur `""` ke andar link paste karein:

    const DOWNLOAD_URL = "https://...";
    const GITHUB_URL   = "https://github.com/USERNAME/REPO";

## 2. GitHub par upload karein
1. github.com par **New repository** banayein (Public), jaise `file-organizer-website`.
2. **Add file → Upload files** dabayein, saari files drag karein, phir **Commit changes**.

## 3. Website live karein
1. Repository ke **Settings → Pages** mein jayein.
2. Source: **Deploy from a branch**, Branch: **main**, folder: **/ (root)**, phir **Save**.
3. Kuch minute baad site yahan khulegi: `https://USERNAME.github.io/file-organizer-website/`

## Optional: WhatsApp/social par preview image
Live hone ke baad `index.html` mein `content="preview.png"` ko poore URL se badal dein:
`https://USERNAME.github.io/file-organizer-website/preview.png`
