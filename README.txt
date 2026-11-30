# Adharul Imron: Data Analyst Portfolio

Live site: **[i-adharul.github.io](https://i-adharul.github.io)**

My data analytics portfolio from my time in growth and product marketing and the RevoU Full Stack Data Analysis program. It collects case studies on customer segmentation, KPI dashboards, churn analysis, SQL, Tableau and spreadsheets.

I now work as a developer, so my software projects live in a separate place: see my [GitHub profile](https://github.com/i-adharul).

## What's inside

**Case studies (E-commerceU)**

| Case study | Tools |
|---|---|
| Marketing strategy based on customer segmentation | Python, RFM, K-means |
| KPI dashboards for C-level, managerial and operational level | Tableau |
| Exploratory data analysis and churn analysis of the 2021 revenue decline | Cohort retention, revenue per transaction |
| Feature roll-out adoption analysis | Funnel and adoption analysis |

**Course work (RevoU)**

| Assignment | Tools |
|---|---|
| SQL: San Francisco Ford GoBike Share and Hacker News retention cohorts | BigQuery |
| Tableau and Google Data Studio: e-commerce dashboard, Singapore Airbnb listings | Tableau, Google Data Studio |
| Spreadsheet and Statistics, including an A/B test with a z-test | Google Sheets |
| BBCA stock price candlestick chart | Google Finance, Google Sheets, Tableau Public |

## How it is built

Plain static HTML in `docs/`, with no build step:

- `docs/index.html` (home) and one `docs/<slug>.html` per case study, so the URLs stay the same as before (`/bbca.html`, `/sql_assignment.html`, ...)
- Tailwind CSS from the Play CDN with the same design tokens as [adharul.my.id](https://www.adharul.my.id) (`docs/assets/tailwind-config.js`), plus a few rules for the case-study text (`docs/assets/site.css`)
- Images in `docs/images/`, a hand-kept sitemap, `robots.txt`, a 404 page, and an Open Graph image
- GitHub Pages serves the `docs/` folder of the `main` branch

To change a page, edit its HTML file. To preview locally:

```bash
cd docs
python3 -m http.server 8000   # http://localhost:8000
```

## Project structure

```
docs/      the published site (HTML, images, styles, sitemap)
design/    design mockups and notes, not published
```

## History and credits

- The first version (May 2022) was built on the [Editorial](https://html5up.net/editorial) template by [HTML5 UP](https://html5up.net), released under [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/) (see `LICENSE.txt`).
- In 2026 it was rebuilt with Astro, and then turned into plain static HTML with the same content. Both earlier versions are in the git history.

## Contact

[LinkedIn](https://www.linkedin.com/in/adharul-imron) · [i.adharul@gmail.com](mailto:i.adharul@gmail.com)
