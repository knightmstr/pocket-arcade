# Pocket arcade

Small games that run in a phone or desktop browser. Plain HTML, CSS and JavaScript, with no build step.

| Game | How to play |
| --- | --- |
| [Moonhop](moonhop/) | Tap to let go of a planet and get caught by the next one. |
| [Tide Pool](tidepool/) | Drop sea creatures. Two of the same kind merge into a bigger one. |
| [Mango Smash](mangosmash/) | Pond hockey with frogs, for one or two players on the same screen. |
| [Sock Cat](sockcat/) | Slide a cat across the floor, collect the socks and reach the basket. 60 rooms, then endless extras. |
| [Rust Rush](rustrush/) | 3D third-person robot shooter with waves, upgrades and bosses. |

## Run it

Open `index.html` in a browser.

## Host it on GitHub Pages

1. Go to **Settings > Pages**.
2. Under **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Add a game

Put it in its own folder as `index.html`, then copy one of the `<a>` blocks in the main `index.html` and point it at the new folder.

Best scores are saved in each player's own browser. The games load fonts from Google Fonts and fall back to system fonts when offline. Rust Rush also loads three.js 0.149.0 from jsDelivr, so it needs a connection the first time.
