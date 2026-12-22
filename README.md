# ZAnalysis

Review your chess games with engine analysis, a coach, mistake retries and endgame tablebases.

## Run it
Upload every file here to any static web host (keep them in one folder), then open the site.
In `index.html`, replace `YOUR-SITE` in the `og:image` tag with your address.
On iPad or iPhone: Share, then Add to Home Screen.

## How it is built
Everything (markup, styles, code and embedded images) is in `index.html`. There is no build step.

Loaded from the internet: chess.js 0.10.3 (cdnjs), Stockfish builds (jsDelivr or unpkg), Google Fonts,
and the Chess.com and Lichess APIs. The app does not work offline.

## Data
Games and settings stay in the browser. Export games from the Games page before clearing browser data.
The opening explorer needs your own Lichess token. Never commit a token to the repository.

## License
MIT for the app's own code (see LICENSE). Stockfish is GPL-3.0, and other third-party code and assets
keep their own terms. Check that you may redistribute the embedded artwork before publishing.
