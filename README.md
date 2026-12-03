# Basketball Legends

The HTML5 build of Basketball Legends (2020), packaged as a static site so it can be embedded in math_class.

Source: [Unblocked-Games-786/Basketball-Legends-2020](https://github.com/Unblocked-Games-786/Basketball-Legends-2020) (gh-pages). Changes from that copy:

- Removed the Google Analytics, backlink and ubg235 tracking scripts, plus the ads.txt and site-verification files.
- The Poki SDK stub resolves ad breaks immediately instead of loading ad scripts from ubg235.com, so the game never waits on a blocked ad.

`index.html` at the root starts the game, so any static host works (Vercel, Cloudflare Pages, Netlify, GitHub Pages). There is no build step.
