# Dengue Surge Warning (Singapore)

42.510 Statistical Learning, Project 1.1. Can recent dengue counts and weather flag weeks with
elevated surge risk in Singapore, 1, 2 and 4 weeks ahead? A retrospective predictive study, not
causal inference or a live alert.

## Folders

| folder | contents |
|---|---|
| `data_raw/` | `MANIFEST.json` (sources, licences, retrieval dates, hashes) and `DATA.md` (data dictionary, QA, limitations). Raw downloads are not committed; `analysis/run.py fetch` gets them. |
| `data_processed/` | Analysis-ready weekly cases and weather (`brief/` = MOH 2014-2018 cross-check) |
| `Python/` | Reusable functions in `dengue/` (fetch, build, EDA, features, models, validation); `requirements.txt` and pinned `requirements-lock.txt` |
| `analysis/` | `run.py` (ordered stages), `config.yaml`, `config_brief.yaml`, `make_visuals.py`; results in `outputs/` (`outputs_brief/` for the 2014-2018 run) |
| `figures/` | Summary figures used in the report and slides |
| `report/` | LaTeX source and `main.pdf` |
| `slides/` | `deck.html` / `main_deck.pdf` (presented), Beamer `slides.tex` / `slides.pdf`, `script.md` |
| `AI_USE.md` | AI-use disclosure |

## Reproduce

Python 3.9. Run from this folder:

```bash
python -m venv .venv
.venv/bin/pip install -r Python/requirements-lock.txt
.venv/bin/python analysis/run.py all          # fetch -> inspect -> build -> eda -> features -> model (~9 h)
.venv/bin/python analysis/run.py evaluate     # re-score saved forecasts only (minutes)
.venv/bin/python analysis/run.py peak         # exploratory decline analysis (~4 min)
.venv/bin/python analysis/run.py all --config config_brief.yaml   # 2014-2018 cross-check
.venv/bin/python analysis/make_visuals.py     # summary figures -> figures/
```

Build the report and Beamer slides with `tectonic main.tex` in `report/` and
`tectonic slides.tex` in `slides/`.
