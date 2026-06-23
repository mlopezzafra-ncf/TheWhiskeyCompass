# The Pour 🥃

A small, single-file whiskey selector for the bar. Answer four quick questions —
flavor, how you're drinking it, the season, and what's on the plate — and it pours
you two or three bottles worth ordering, with origins, tasting notes, a cocktail to
try, and a saved log of what you've actually had.

**[▶ Open the app](https://YOUR-USERNAME.github.io/the-pour/)** — replace with your
GitHub Pages URL once published.

## What it does

- **Flavor → Serve → Season → Pairing.** Four taps and you get matched bottles.
- **Whiskey Sour as its own category** (plus generic cocktail, on the rocks, neat).
- **Type-your-own food** option, drawn beside the drink in the result.
- **A cocktail suggestion on every pick**, picked to differ from how you're serving it.
- **Picks spread across origins** — Kentucky, Tennessee, Ireland, Japan, Scotland, Canada.
- **A saved log** — tap "I had this" to keep a running list (stored on your device),
  with copy-out and clear.

## How it works

One self-contained `index.html` — no build step, no dependencies, no server.
Plain HTML, CSS, and vanilla JavaScript, with hand-drawn SVG glassware that changes
to match the serve (coupe with foam for a sour, a Collins for a cocktail, a rocks
glass, a Glencairn for neat). Your log is saved with `localStorage`, so it lives on
whatever device you open it on.

## Run it locally

Just open `index.html` in any browser. That's it.

## Credit

Bottle selection and the flavor framework are adapted from the whiskey wheel in
*The Essential Scratch & Sniff Guide to Becoming a Whiskey Know It All* by
Richard Betts, with Crystal English Sacca and Wendy MacNaughton. The expanded
bottle list reflects widely recognised core expressions as covered by standard
references — Dave Broom's *The World Atlas of Whisky*, *Whisky Advocate*,
ScotchWhisky.com, the *Malt Whisky Yearbook*, and enthusiast communities such as
r/Scotch and Whisky Fun. Tasting notes, cocktail pairings and matching logic are
original. This is a personal, non-commercial companion tool.

## License

MIT — see [LICENSE](LICENSE).
