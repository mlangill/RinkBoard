# RinkBoard

Hockey practice plan app that allows drawing, downloading, and creating drills and practice plans.

**Use it:** https://morganlangille.com/RinkBoard/

## What it does
- **Draw** drills on quarter, half or full ice: skating, backwards, puck-carry, pass and shot lines; players (with quick labels F1, D2…), goalies, coaches, cones, nets, pucks, tires, bumpers, sticks, pivot markers and text.
- **My drills** — save drills in your browser, or download them as `.drill.json` files to keep or share and open again later.
- **Drill library** — shared drills from the `drills/` folder of this repo.
- **Practice plan** — collect drills, order them, add numbers (e.g. 2A) and notes (e.g. "If time"), and export a PDF.

Everything runs in the browser; there are no accounts and nothing is sent to a server.

## Adding a drill to the library
1. Draw the drill and use **Save drill file**.
2. Put the `.drill.json` file in `drills/`.
3. Add an entry to `drills/index.json` with `file`, `name`, `rink` (`quarter`, `zone` = half ice, or `full`) and `tags`.

## File format
Drill files are JSON with `app: "RinkBoard"` and a format `version`. Positions are in feet on a standard 200 × 85 ft rink: `x` from the end boards (0) to the far end boards (200), `y` from the centre line of the rink lengthwise (−42.5 to 42.5). Older files are converted automatically when opened.
