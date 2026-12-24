# SupeRR Selector: reliability under pressure

![The SupeRR Selector page: the 20 most reliable players when the match is on the line](superr-selector-screenshot.png)

An interactive companion to a methodology report: who are the 20 most reliable batters and bowlers in the IPL and T20Is when the match is on the line?

Every ball in the 2022-26 IPL and T20I data pack is scored by how much it could swing the result, using a win-probability Leverage Index. Balls at 1.5 or above are pressure balls, and each player is judged on those against an average player in the identical situation.

## What the page does

- **The 20**: ten batters and ten bowlers ranked by a 0 to 100 rating, each with a confidence label.
- **Player spotlight**: the seven rating components as percentiles, plus impact by phase and by season.
- **Strength map**: every eligible player against every component.
- **Under pressure**: each player's strike rate, or economy, on pressure balls against his own normal balls.
- **Pressure atlas**: pressure impact against top-10 certainty, with bubble size showing the evidence behind a pick.
- **How sure we are**: 180 match resamples with every rating rebuilt each time; the ten most certain make the list.
- **Method**: the six stages, audit, model, pressure, rate, validate, select, each checked before the next.

## Run it

No build step, no package manager, no network call. The page is a single self-contained file with its data and charts inlined. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no hosted version; this repository is the page.

## Notes

- Every figure in the page comes from the ball-by-ball data pack supplied with the competition brief (2022-26).
- This is an independent analysis for the SupeRR Selector competition, Season 2 Round 1. It is not an official Rajasthan Royals page.
