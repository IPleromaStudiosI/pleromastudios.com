# pleromastudios.com — the WORLDS: Anthropos website

Plain HTML. No build tools, no plugins, nothing to install. Every page is one file you can open and edit.

## The pages

| File | Page |
|---|---|
| `index.html` | Home |
| `world.html` | The World — Maya, Anthropos, the Malachi, the survivors |
| `manifest.html` | The Manifest — recovered in-game documents |
| `media.html` | Trailer, screenshots, key art |
| `news.html` | News |
| `studio.html` | Studio, team, press fact sheet, contact |
| `404.html` | Shown when a page doesn't exist |
| `wayfinder.html`, `seal.html` | Hidden. Not linked in the menu on purpose. |

The look lives in `assets/css/site.css`. The behaviour lives in `assets/js/site.js`.

## Common edits

**Change some text.** Open the page, find the words, change them, save. Don't touch anything inside `< >` unless you mean to.

**Add a news post.** Open `news.html`. Find the line `NEW POSTS GO HERE`. Copy one whole `<article class="post"> … </article>` block, paste it directly under that line, and change the date and text.

**Add or replace an image.** Put the file in `assets/img/shots/` (screenshots) or `assets/img/art/` (art). Screenshots are 1600×900 JPG, plus a 640×360 copy ending in `-sm.jpg` for the small grids. Then point the page's `src="..."` at the new file name.

**Settings** (top of `assets/js/site.js`):
- `newsletterAction` — paste the form URL from Kit or MailerLite once the account exists. Until then the form tells people signups open soon and points them to Discord.
- `heroVideo` — set to `true` after adding a looping video at `assets/video/hero.mp4` (keep it under ~10 MB, no sound needed).

**The featured video** is set in `build/build.py` (`FEATURED_ID`); see "Featured video" below. The footer YouTube link goes to the channel.

## Hosting

Hosted free on GitHub Pages. `CNAME` tells GitHub the address is `pleromastudios.com`. `.nojekyll` tells GitHub to serve the files as they are. Don't delete either.

## Featured video (added 29 Nov 2026)
The home page and Media page show one embedded video. To feature a newer video, open `build/build.py`,
change `FEATURED_ID` (the part after `v=` in the YouTube link), `FEATURED_TITLE` and, if you like,
`FEATURED_POSTER` (the still shown before it plays), then rebuild.

## Colours (29 Nov 2026)
The only accent is the logo's light blue: `--accent` and `--accent-hi` in `assets/css/site.css`.
No red or orange anywhere. The WORLDS ANTHROPOS logo image (`assets/img/art/logo.png`, `logo-sm.png`)
is the title on every page.
