# Citation

**Project:** Same Chip, Two Worlds: How a gaming chip became the most expensive thing in AI
**Group 5:** Louis Belot, Kosta Nojkovic, James Kim, Tenzin Bray
**Course:** FRST 232, University of British Columbia, Fall 2026
**Licence for our work:** CC BY 4.0 (see LICENSE.md)

## Data

1. Epoch AI (2026). *Data on Machine Learning Hardware*. Published online at epoch.ai. https://epoch.ai/data/machine-learning-hardware (CSV: https://epoch.ai/data/ml_hardware.csv). Documentation: https://epoch.ai/data/machine-learning-hardware-documentation. Downloaded November 15, 2026 and saved as `data/ml_hardware.csv`, which is the file our code reads. Licence: CC BY 4.0.
2. NVIDIA Corporation. Form 10-K annual reports, fiscal years 2019 to 2026, revenue by market platform (Data Center, Gaming, total). U.S. Securities and Exchange Commission, EDGAR. https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001045810&type=10-K. Values typed into `data/nvidia_revenue.csv` (US$ millions).
   - FY2019 10-K: https://www.sec.gov/Archives/edgar/data/1045810/000104581019000023/nvda-2019x10k.htm
   - FY2023 10-K: https://www.sec.gov/Archives/edgar/data/1045810/000104581023000017/nvda-20230129.htm
   - FY2025 CFO commentary: https://www.sec.gov/Archives/edgar/data/1045810/000104581025000021/q4fy25cfocommentary.htm
   - FY2026 results: https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/default.aspx

3. TechSpot (November 2026). *GPU Prices Are Spiraling Out of Control: Q4 2026 Update*. https://www.techspot.com/article/3192-gpu-pricing-q4-2026/. Cheapest in-stock prices for 14 graphics cards in 10 countries (USA, Australia, Germany, UK, Canada, India, Philippines, Brazil, Poland, Netherlands) for February, September and October 2026, in local currency. Typed into `data/gpu_prices_by_country.csv`. The UK October price for the Arc B580 was listed in US dollars, so we left it out.
11. S&P Dow Jones Indices LLC, S&P 500 [SP500], retrieved from FRED, Federal Reserve Bank of St. Louis. https://fred.stlouisfed.org/series/SP500. Closing values used for the bonus chart on the last slide: 6,878.88 (Feb 27, 2026), 7,651.54 (Sep 30, 2026), 7,580.07 (Oct 30, 2026). Typed into the code, not saved as a file. The RTX 5090 line uses the USA prices from source 3.

## News sources (price slides)

4. Digital Citizen (2026). GPU prices remain high in 2026 as AI demand pushes up costs. https://www.digitalcitizen.life/gpu-prices-remain-high-in-2026-as-ai-demand-pushes-up-costs-across-nvidia-amd-and-intel-cards/
5. tbreak (February 2026). Nvidia warns of 'very tight' GPU supplies for next two quarters (quotes NVIDIA CFO Colette Kress). https://tbreak.com/nvidia-gpu-shortage-uae-prices/
6. Acer (2026). Why GPU prices are expected to rise in 2026. https://blog.acer.com/en/discussion/3846/why-gpu-prices-are-expected-to-rise-in-2026
7. NVIDIA (February 25, 2026). NVIDIA Announces Financial Results for Fourth Quarter and Fiscal 2026 (75.0% GAAP gross margin in Q4). Same link as data source 2.
8. Tom's Hardware (2025). Nvidia RTX Pro 6000 up close (same GB202 die as the RTX 5090). https://www.tomshardware.com/pc-components/gpus/nvidia-rtx-pro-6000-up-close-blackwell-rtx-workstation-max-q-workstation-and-server-variants-shown
9. TechPowerUp. NVIDIA GeForce RTX 5090 specs (GB202, 750 mm², 92,200 million transistors). https://techpowerup.com/gpu-specs/details.c4216
10. HotHardware (2025). NVIDIA GeForce RTX 5090 Founders Edition review (MSRP $1,999, 21,760 CUDA cores). https://hothardware.com/reviews/nvidia-geforce-rtx-5090-review

## Images (Wikimedia Commons)

| File in `images/` | Author | Licence | Source | Changes |
|---|---|---|---|---|
| gaming_pc.jpg | Jacek Halicki | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:2025_Wnętrze_komputera_PC.jpg | Resized |
| data_centre.jpg | Carl Lender | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Datacenter_Server_Racks_(22370909788).jpg | Resized |
| pc_parts.png | Gustavb | CC BY 2.5 | https://commons.wikimedia.org/wiki/File:Personal_computer,_exploded_5,_unlabeled.svg | Labels and circle added |
| geforce256.jpg | Hyins | Public domain | https://commons.wikimedia.org/wiki/File:VisionTek_GeForce_256.jpg | Resized |
| game.jpg | QwertyChouskie (SuperTuxKart) | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:SuperTuxKart_in-race_(2018).png | Converted to JPG |
| animation.jpg | Blender Foundation (Big Buck Bunny) | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Big_Buck_Bunny_-_forest.jpg | None |

## Font

- Lato by Łukasz Dziedzic, SIL Open Font License 1.1 (`fonts/OFL.txt`). https://fonts.google.com/specimen/Lato

## Software and R packages

These are the versions used for the submitted render.

- R Core Team (2024). *R: A Language and Environment for Statistical Computing*. R version 4.3.3. R Foundation for Statistical Computing, Vienna, Austria. https://www.R-project.org/
- Allaire, J.J. et al. *Quarto* (version 1.6). https://quarto.org
- Wickham, H. et al. (2019). Welcome to the tidyverse. *Journal of Open Source Software*, 4(43), 1686. tidyverse 2.0.0 (readr 2.1.5, dplyr 1.1.4, ggplot2 3.4.4, tidyr, stringr, lubridate)
- Firke, S. (2023). *janitor: Simple Tools for Examining and Cleaning Dirty Data*. R package version 2.2.1.
- Müller, K. (2020). *here: A Simpler Way to Find Your Files*. R package version 1.0.1.
- Qiu, Y. (2024). *showtext: Using Fonts More Easily in R Graphs*. R package version 0.9.8.
- Wickham, H., Pedersen, T. L. and Seidel, D. (2023). *scales: Scale Functions for Visualization*. R package version 1.3.0.
- Xie, Y. (2023). *knitr: A General-Purpose Package for Dynamic Report Generation in R*. R package version 1.45.
- Allaire, J.J. et al. (2023). *rmarkdown: Dynamic Documents for R*. R package version 2.25.

Run `citation("packagename")` in R for the full reference of any package.

## AI Disclosure

Claude (Anthropic) helped us find sources, build the price dataset, write the R code and tests, design the slides and draft the script. We checked the results and edited everything.
