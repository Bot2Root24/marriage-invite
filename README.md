# Jhinal Weds Raghuveer: wedding invitation website

Live: https://marriage-invite.bot2root.com (GitHub Pages, repo https://github.com/Bot2Root24/marriage-invite)
Bride-side copy of the groom site (folder "wedding card", wedding-invite.bot2root.com). Venues read "Bride's venue"; the map still points to Shanti Villa until the bride venue link is given.

A static site with no build step. All files sit in one folder, the same as in the repo:
- `index.html`: page structure
- `style.css`: look and animation
- `details.js`: **all wedding details: edit only this file**
- `app.js`: behaviour (gatefold opening, scroll, carousel, petals, music)
- `song.mp3`: background song ("Aaj Sajeya")
- `CNAME`: tells GitHub Pages to serve `marriage-invite.bot2root.com`
- `*.woff2`: the fonts, self-hosted so the page loads faster than with Google Fonts

## Change something later
Edit the file here (or ask Claude), then upload the changed file to the repo on github.com
(Add file → Upload files → Commit). The site updates in about a minute at the same link.

## Try it locally
```bash
cd "/Users/rveer/Documents/Claude project/wedding card" && python3 -m http.server 8737
```
Then open http://127.0.0.1:8737

## Domain
- Cloudflare DNS for bot2root.com: `CNAME marriage-invite → bot2root24.github.io` (DNS only, grey cloud).
- GitHub repo Settings → Pages: custom domain `marriage-invite.bot2root.com`, Enforce HTTPS.
