# Data Analytics Portfolio — Oliver Jackson Victor (OLJACK)

A personal portfolio website for my data analytics work. It centres on my
**Sales Analytics Dashboard** — the capstone from the GOMYCODE Data Analytics
lab phase — built end-to-end in Power BI.

🔗 **Live site:** _add your GitHub Pages / Netlify URL here once deployed_

## What's inside

- **Flagship project** — Sales Analytics Dashboard: a Power BI report built on a
  star-schema model of sales transactions, products and customers, with DAX
  measures for revenue, quantity and average order value.
- **Toolkit** — Power BI, DAX, SQL, Excel, data modeling, Power Query / ETL.
- **About**, **Credentials** and **Contact** sections.

## Tech

A single self-contained `index.html` — no build step, no dependencies to install.
Fonts (Archivo, Space Grotesk) and animation libraries (anime.js, motion.dev)
load from a CDN. Includes a dark / light theme toggle and responsive layout.

## Run locally

Any static server works, for example:

```bash
python -m http.server 5510
# then open http://localhost:5510
```

## Embedding the live Power BI report

The dashboard link on the page currently points to a private Power BI workspace
report. To embed the interactive report for public viewers, in Power BI Service:
**File → Embed report → Publish to web (public)**, then paste the generated
`https://app.powerbi.com/view?r=...` link into the commented `<iframe>` block in
the flagship project card in `index.html`.

## Author

**Oliver Jackson Victor** — Data Analyst
[GitHub](https://github.com/socwitholiver) ·
[LinkedIn](https://www.linkedin.com/in/oliver-victor-0b69622bb)
