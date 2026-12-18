# WordBank website

The website for [WordBank](https://play.google.com/store/apps/details?id=com.smartspherical.wordbank), a vocabulary builder for Android, served by GitHub Pages at https://smartspherical.github.io/wordbank/.

It's a single static page with no build step: `index.html`, plus `strokes.js` for the calligraphy animation, self-hosted fonts and images. To preview it, serve this folder with any static server, for example `python3 -m http.server`.

Chinese stroke data comes from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) through hanzi-writer-data, under the Arphic Public License (`ARPHICPL.TXT`). Fonts are Cormorant Garamond and Manrope, under the SIL Open Font License.
