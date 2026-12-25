# ArrowVista website

Static pages for the Android game ArrowVista, served by GitHub Pages at
https://immaulik.github.io/ArrowVista-Web/

| Page | Used for |
|---|---|
| `index.html` | Start page |
| `help.html` | Help and contact, opened from Settings in the app |
| `privacy.html` | Privacy policy, for the app and the Play Console |
| `terms.html` | Terms of use, opened from Settings in the app |
| `404.html` | Wrong addresses |

There is no build step: edit the HTML and push to `main`. The app adds
`?app=1` to an address, which hides the header and footer.

Change the date in the privacy policy or the terms whenever their text changes.
When the game is on Google Play, replace "Coming soon" in `index.html` with a link.

`app-ads.txt` has to be at the top of the domain, so it is in the
`immaulik.github.io` repository.

The Baloo 2 font is under the SIL Open Font License, see `assets/Baloo2-OFL.txt`.
