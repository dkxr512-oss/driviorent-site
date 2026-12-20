# DRIVIORENT.COM

Static site: `index.html` with `img/`, `audio/` and `video/`.

- Hosting: GitHub Pages (Settings → Pages → branch `main`, folder `/root`).
- `CNAME` binds the domain driviorent.com.
- Availability comes from FLEXI (`https://flexi-crm.pro/api/public/lux-fleet`, see `SITE-LUX-API.md` in drivio-crm). Without it the cards show "Ask availability".

## French and Russian versions

`/fr/index.html` and `/ru/index.html` are generated from `index.html`. After any change to the English page, run
`python3 build_langs.py` (kept outside the repo) and commit both files. The scripts in the page
switch language by reading `<html lang>`; the build swaps the static text and meta tags.
Visitors whose phone/browser language is French or Russian are sent from `/` to `/fr/` or `/ru/` on their first
visit; a click on EN/FR/RU is remembered and always wins.
