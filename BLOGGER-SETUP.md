# New Year 2027 Wishing Script: Setup Guide

Files in this pack:
- `theme.xml`: the Blogger theme (this is what you install).
- `index.html`: the same page as a single file, for testing in a browser or hosting anywhere else.
- `SETUP.md`: this guide.

## 1. Install on Blogger
1. Create a new blog at blogger.com (or use an empty one).
2. Go to **Theme**, click the small arrow next to **Customize**, choose **Restore** (Restore an old theme), and upload `theme.xml`.
   (Or choose **Edit HTML**, select everything with Ctrl + A, delete it, paste the full contents of `theme.xml` and click **Save**.)
3. Still on **Theme**, click the arrow next to **Customize**, open **Mobile settings**, choose **Desktop** and click **Save**. This makes phones show the same wishing page.
4. Open your blog's homepage: the wishing page is live.
5. Test it: add `?n=Ali` to the end of your blog address, for example `https://yourblog.blogspot.com/?n=Ali`.
   Links shared from the page also work with `#n=Ali`.

Tip: if Blogger adds `?m=1` to the address on phones, the name still works; the script reads `n` alongside it.

## 2. Add your Adsterra ads
Every ad place is a `<div>` with a clear comment. Search the editor (Ctrl + F) for `ADSTERRA` and paste your code **inside** the matching div, replacing the comment.

| Slot | Size | Where on the page | Search for |
|---|---|---|---|
| 1A | 728×90 | Top banner, desktop and tablet | `ADSTERRA SLOT 1A` |
| 1B | 320×50 | Top banner, mobile | `ADSTERRA SLOT 1B` |
| 2 | 300×250 | Between the wish show and the "Create your own wish" box | `ADSTERRA SLOT 2` |
| 3 | 300×250 or Native Banner | Under the share buttons | `ADSTERRA SLOT 3` |
| 4A | 468×60 or 728×90 | Footer, desktop and tablet | `ADSTERRA SLOT 4A` |
| 4B | 320×50 | Footer, mobile | `ADSTERRA SLOT 4B` |
| Popunder | script | Inside `<head>` | `ADSTERRA POPUNDER` |
| Social Bar | script | Just before `</body>` | `ADSTERRA SOCIAL BAR` |

Notes:
- Empty slots show a dashed "Ad slot" box so you can see them. When a slot has code, the box disappears automatically. To hide all empty boxes, open the script and set `showAdPlaceholders: false`.
- Desktop and mobile versions of a slot (1A/1B, 4A/4B) are switched by screen width. If you only want one network request per visitor, paste just the mobile 320×50 code and leave the desktop slot empty.
- Blogger is strict XML. If Blogger refuses to save after you paste ad code, change any `&` inside the ad code to `&amp;`, and make sure every `<script>` has its closing `</script>`.
- Keep ads policy-safe: never hide the wish behind an ad, never add "click the ad to continue" text.

## 3. Change texts, colours and fortunes
- **Colours**: inside `<b:skin>`, edit the variables at the top (`--gold`, `--bg-1`, `--bg-2`, `--bg-3`, and so on).
- **Share message**: in the script, edit `shareText` in the `SETTINGS` block. `{name}` is replaced with the visitor's name.
- **Fortunes**: in the script, edit the `FORTUNES` list. Keep one fortune per line, inside quotes, with a comma after each. The same name always gets the same fortune.
- **Page texts** (titles, buttons, countdown labels): search for the text in the editor and change it.
- **Footer credit**: search for `Your Name` and put your channel name and link.
- **WhatsApp / Facebook preview image**: search for `OG IMAGE`, paste a 1200×630 image URL and remove the comment marks around the two meta lines. The preview title and description are in the `og:title` and `og:description` lines.

## 4. Custom domain (optional)
In Blogger go to **Settings → Custom domain**, enter your domain (for example `wish.yourdomain.com`), then add the two CNAME records Blogger shows you at your domain provider. Wait for it to connect, then turn on **HTTPS redirect**. A short custom domain looks more trustworthy when shared on WhatsApp.

## Good to know
- The countdown uses each visitor's own time zone and switches to "Happy New Year 2027!" automatically at midnight.
- Sound is off by default; visitors turn it on with the "Sound off" button.
- Visitors can tap anywhere on the page after opening the gift to launch a firework.
- Visitors who prefer reduced motion get a calm version without the animations.
