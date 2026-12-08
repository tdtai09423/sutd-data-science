# AI-use disclosure

## Tools

| tool | date | purpose |
|---|---|---|
| AI coding assistant (Copilot SDK agent in VS Code; earlier sessions with Claude Code) | Oct-Nov 2026 | code for the data pipeline, debugging data-format problems, drafting documentation, LaTeX report and slides |
| Claude Code (Claude Opus 5.5, desktop app) | Nov 2026 | exploratory decline extension (`peak.py`), its figures, report and slide text; rubric checklist |
| Claude Code (Claude Opus 5.5, desktop app) | Dec 2026 | HTML presentation deck (`slides/deck.html`), two explanatory figures in `slides/img/`, folder check against the rules |

## Representative prompts (translated from Vietnamese where needed)

1. "The MSS daily rainfall files won't load, some of them throw a decode error. Can you find
   out why ?" (Oct 2026)
2. "I'm worried about leakage. Check that every feature only uses data up to week t, and that
   the surge threshold isn't computed with future weeks. Explain where it could still leak."
   (Nov 2026)
3. "Should we use the 2014-2018 file from the brief or the longer 2012-2022 one? Give me the
   pros and cons, we'll decide as a group." We kept 2012-2022 as the main analysis and
   2014-2018 as a cross-check. (Nov 2026)
4. "Looking at July 2022 the model kept firing after the peak. Can it tell when the outbreak is
   about to go down? Try it with the same rolling evaluation and explain each chart to me
   simply." (Nov 2026)
5. "Go through the files in Requirement and give me a checklist of what the report already
   covers and what's still missing." (Nov 2026)
6. "We have 3 people presenting. Make an HTML deck with the main charts
   and models, not too much text on each slide." (Dec 2026)

## Material AI-generated code, text and graphics

* **Code**: most of `Python/dengue/` and `analysis/`, including data retrieval and cleaning
  (`fetch.py`, `build.py`), features and rolling-origin evaluation (`features.py`,
  `modeling.py`), the exploratory decline analysis (`peak.py`) and figures (`eda.py`,
  `make_visuals.py`).
* **Text**: first drafts of `data_raw/DATA.md`, the README, report sections and slides.
* **Graphics**: the HTML deck and two figures drawn from the saved out-of-sample predictions,
  `slides/img/rolling_origin.png` and `slides/img/threshold_pr_curve.png`.

## How it was checked

* **Data**: totals compared across two MOH releases (209 of 261 weeks identical, maximum
  difference 8 cases); weather cross-checked between MSS, Open-Meteo and NEA monthly humidity;
  duplicate, missing-week and range checks (`analysis/outputs/build_summary.md`).
* **Code**: every predictor is lagged to week *t*; training rows whose label lies after the
  forecast origin are purged; thresholds use only past data; lasso tuning uses forward-chaining
  CV inside the training window.
* **Results**: every number in the report and slides is read from files written by the pipeline
  (`analysis/outputs/*.md`, `analysis/outputs/tables/*.csv`); re-running
  `analysis/run.py all` reproduces them with fixed random seeds.
* **Citations**: each reference was checked against the publisher page or DOI. The AI tool was
  not trusted to supply references.
