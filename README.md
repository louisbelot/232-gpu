# FRST232_Lab11_Group5

Same Chip, Two Worlds: how a gaming chip became the most expensive thing in AI.

Group 5: Louis Belot, Kosta Nojkovic, James Kim, Tenzin Bray. FRST 232, Fall 2026.

## What to look at

| Required item | Source | Rendered |
|---|---|---|
| Slide deck | `presentation.qmd` | `_site/presentation.html` |
| HTML landing page | `index.qmd` | `_site/index.html` |
| Report 1: chip speed | `speed.qmd` | `_site/speed.html` |
| Report 2: NVIDIA's business | `money.qmd` | `_site/money.html` |
| Report 3: store prices in 10 countries | `prices.qmd` | `_site/prices.html` |
| Citations | `CITATION.md` | |
| Licence (CC BY 4.0) | `LICENSE.md` | |

## Other files

- `SCRIPT.md`: the speaker script, same as the speaker notes in the slides
- `data/ml_hardware.csv`: Epoch AI chip data, downloaded Nov 15, 2026
- `data/nvidia_revenue.csv`: NVIDIA revenue by fiscal year, typed from the 10-K filings
- `data/gpu_prices_by_country.csv`: store prices typed from the TechSpot survey
- `images/`, `fonts/`, `style.scss`, `page.css`, `font.html`: the look of the slides and pages

## Render

Install the packages once.

```r
install.packages(c("tidyverse", "janitor", "here", "showtext", "scales"))
```

Open `FRST232_Lab11_Group5.Rproj`, then render the whole project. Everything goes into the `_site` folder.

```bash
quarto render
```

Press `S` in the slides to open the speaker notes.

## Publish

Live site: https://louisbelot.github.io/232-gpu/

The site is hosted on GitHub Pages. To update it, render the project and push the `_site` folder to the `gh-pages` branch of https://github.com/louisbelot/232-gpu.

## AI Disclosure

Claude (Anthropic) helped us find sources, build the price dataset, write the R code and tests, design the slides and draft the script. We checked the results and edited everything.
