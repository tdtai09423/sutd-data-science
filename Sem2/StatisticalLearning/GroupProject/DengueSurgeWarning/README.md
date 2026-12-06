# Dengue Surge Warning (Singapore)

42.510 Statistical Learning, Project 1.1. Can recent dengue counts and weather flag weeks with
elevated surge risk in Singapore, 1, 2 and 4 weeks ahead? A retrospective predictive study, not
causal inference or a live alert.

## Folders

| folder | contents |
|---|---|
| `data_raw/` | `MANIFEST.json`: sources, licences, retrieval dates and hashes. Raw downloads are not committed; `analysis/run.py fetch` gets them. |
| `data_processed/` | Analysis-ready weekly cases and weather (`brief/` = MOH 2014-2018 cross-check) |
| `src/dengue/` | Reusable functions: fetch, build, EDA, features, models, validation |
| `analysis/` | `run.py` (ordered stages), `config.yaml`, `config_brief.yaml`, `make_visuals.py` |
| `figures/` | Summary figures used in the report and slides |
| `outputs/` | Stage summaries, result tables and diagnostic figures (`outputs_brief/` for the 2014-2018 run) |
| `report/` | LaTeX source and `main.pdf` |
| `slides/` | `deck.html` / `deck.pdf` (presented), Beamer `slides.tex` / `slides.pdf`, `script.md` |
| `docs/` | `DATA.md` (data dictionary, QA, limitations) and notes |
| `proposal/` | One-page proposal |
| `AI_USE.md` | AI-use disclosure |

## Reproduce

Python 3.9. Run from this folder:

```bash
python -m venv .venv
.venv/bin/pip install -r requirements-lock.txt
.venv/bin/python analysis/run.py all          # fetch -> inspect -> build -> eda -> features -> model (~9 h)
.venv/bin/python analysis/run.py evaluate     # re-score saved forecasts only (minutes)
.venv/bin/python analysis/run.py peak         # exploratory decline analysis (~4 min)
.venv/bin/python analysis/run.py all --config config_brief.yaml   # 2014-2018 cross-check
.venv/bin/python analysis/make_visuals.py     # summary figures -> figures/
```

Build the report and Beamer slides with `tectonic main.tex` in `report/` and
`tectonic slides.tex` in `slides/`.
