# Small Business Pricing, Margin & Break-Even Calculator — MarginLens

**What does each sale actually make?** Compare up to 3 products, services or pricing tiers side by side — gross margin, contribution margin, net profit per unit after fees & ads, break-even units & revenue, units for a target profit, and the recommended minimum price for your target margin.

**▶ Live tool: https://94cube-sys.github.io/small-business-margin-calculator/**

A free, single-file, zero-dependency web tool. No signup, no cookies, no tracking, no server — it runs entirely in your browser and works offline.

![Small Business Margin Calculator preview](preview.png)

## What it does

Enter up to three products (Product A / B / C) and the tool calculates, live:

| Metric | Formula |
|---|---|
| **Gross Margin $** | price − COGS/materials − labor/fulfillment − shipping/packaging |
| **Gross Margin %** | Gross Margin $ ÷ price |
| **Fees per order** | price × (platform fee % + payment processing %) + fixed fee |
| **Contribution Margin / unit** | Gross Margin $ − fees |
| **Net Profit / unit** | Contribution Margin − ad spend / CAC per order |
| **Break-Even Units / month** | monthly fixed overhead ÷ net profit per unit (rounded up) |
| **Break-Even Revenue / month** | break-even units × price |
| **Units for Target Profit** | (monthly fixed overhead + target monthly profit) ÷ net profit per unit (rounded up) |
| **Recommended Min Price** | (COGS + labor + shipping + fixed fee + CAC) ÷ (1 − fee % − target net margin %), rounded up to the cent |

Per-product inputs:

- Unit selling price, COGS / materials, labor / fulfillment, shipping & packaging
- Fee preset — Shopify Payments (2.9% + $0.30), Etsy (6.5% + 3% + $0.25), Amazon (15% + $0.40), Stripe (2.9% + $0.30), Custom — with editable platform fee %, payment processing % and fixed fee
- Ad spend / CAC per order, monthly fixed overhead (allocated to this product), target monthly profit, target net margin %

Outputs:

- Winner cards for Best Net Profit / Unit, Best Gross Margin % and Lowest Break-Even Units (ties supported)
- Comparison bars for Net Profit / Unit, Gross Margin %, Break-Even Units and Target Profit Units (shorter bar is better), plus a full summary table
- 2-product / 3-product toggle, reset, and a shareable link that encodes your inputs in the URL (`#s=…`)
- Dark / light / auto theme, mobile layout at 390px with no horizontal scroll, print-friendly
- Works offline — one HTML file, zero external requests, zero console errors

## Pro workbook

Running the whole business? The **2027 Small Business Pricing, Margin & Cashflow Workbook** ($15, Excel + Google Sheets) has 5 formula-driven tabs: Dashboard, SKU Pricing & Margins (60 rows, same exact maths as this tool), Break-Even & Overhead, Cashflow & Tax Reserve and Fee & Discount Simulator.

→ **https://cube941.gumroad.com/l/2027-small-business-pricing-workbook/MARGIN2027** — discount link (code `MARGIN2027` applied automatically, 25% off → $11.25).

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire tool (HTML + CSS + JS, no dependencies) |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Single-URL sitemap |
| `preview.png` | 1440×900 social/preview image |
| `.nojekyll` | Serve files as-is on GitHub Pages |
| `README.md` | This file |

## Notes

Estimates only — not financial, tax or legal advice. Taxes are not modelled. Fee presets are common US rates and vary by plan, region and category — edit them to match your own rates.

© 2027 MarginLens
