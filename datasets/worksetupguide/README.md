---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "WorkSetup Guide — Office & Business Equipment Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- office-business-equipment
- worksetupguide
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# WorkSetup Guide — Office & Business Equipment Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Office & Business Equipment**, curated from [WorkSetup Guide](https://worksetupguide.com/en).

- **Canonical Source:** [worksetupguide.com](https://worksetupguide.com/en)
- **Live Buying Guides Hub:** [https://worksetupguide.com/en/guides](https://worksetupguide.com/en/guides)
- **Live Reviews Index:** [https://worksetupguide.com/en/reviews](https://worksetupguide.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Office & Business Equipment |
| Active Taxonomy Categories | 20 |
| Product Entities Exported (`products.csv`) | 640 (of 640 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 2,082 live in source) |
| Observed Median Price Span | $1.00 – $7,900.00 USD (median $64.59) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Packing & Shipping](https://worksetupguide.com/en/guides/packing-shipping) | 366 | 53 |
| [Label Makers & Supplies](https://worksetupguide.com/en/guides/label-makers-supplies) | 248 | 81 |
| [Fountain Pens](https://worksetupguide.com/en/guides/fountain-pens) | 181 | 65 |
| [Stationery, School & Office Consumables](https://worksetupguide.com/en/guides/stationery-school-office) | 128 | 74 |
| [Ergonomic Office Gear](https://worksetupguide.com/en/guides/ergonomic-office) | 116 | 9 |
| [Printers & Scanners](https://worksetupguide.com/en/guides/printers-scanners) | 103 | 88 |
| [Fountain Pen Paper & Notebooks](https://worksetupguide.com/en/guides/writing-paper) | 100 | 5 |
| [Office Organization](https://worksetupguide.com/en/guides/office-organization) | 98 | 49 |
| [Digital & Platform Scales](https://worksetupguide.com/en/guides/weighing-scales) | 95 | 1 |
| [POS & Retail Supplies](https://worksetupguide.com/en/guides/pos-retail-supplies) | 91 | 71 |
| [Commercial Printers & Copiers](https://worksetupguide.com/en/guides/commercial-printers-copiers) | 88 | 21 |
| [Cash Handling & Mailroom](https://worksetupguide.com/en/guides/cash-handling-mailroom) | 83 | 19 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Brother QL-800 | Label Makers & Supplies | $30.00–$95.00 | 9 | MPN: QL800; Type: Label Printer; Connectivity: Cable; Country/Region of Manufacture: China; Input Type: Monochrome; Maximum Resolution: 300 x 600 DPI |
| Epson TM-T88V M244A | POS & Retail Supplies | $34.99–$99.99 | 8 | MPN: M244A; GTIN: 0853585467214; Connectivity: USB; Print Method: Thermal; Series: Epson TM-T88V |
| Dymo LabelManager | Label Makers & Supplies | $25.95–$64.99 | 7 | MPN: 2175583; Type: Laser Print; GTIN: 0071701059352 / 0611105195234 / 0723856450521; Connectivity: USB; Country/Region of Manufacture: China; Label Maker Tapes Width: Label Maker… |
| Epson TM-T88V | POS & Retail Supplies | $34.99–$118.99 | 7 | MPN: M244A; Connectivity: USB; Country/Region of Manufacture: China; Cutter Option: JamFree Auto-Cutter; Industry: Retail; Machine Compatibility: Windows |
| Clover Station | POS & Retail Supplies | $50.00–$600.00 | 6 | Type: Credit Card Terminals; Connectivity: Wired; Country/Region of Manufacture: Taiwan |
| Zebra ZP450 | Printers & Scanners | $70.00–$190.97 | 6 | MPN: ZP450-0101-0000; Type: Label Printer; Black Print Speed: 6 IPS; Board Revision: A; Color Depth: 12 Bit; Compatible Platforms: eBay / UPS / FedEx / USPS / Stamps.com / ShipSta… |
| OFFICEONE LEATHER DESK ORGANIZER | Office Organization | $170.00–$297.00 | 5 | Type: Desktop Organizer; Material: Leather |
| POLYSELLS Poly Mailer Shipping Bags | Packing & Shipping | $458.09–$1,679.99 | 5 | MPN: WH; Color: White; Size: 14.5x19 |
| Star TSP650II | POS & Retail Supplies | $30.00–$318.95 | 5 | MPN: TSP654IIU; Type: thermal paper receipt printer; Connectivity: USB; Cutter Option: JamFree Auto-Cutter; Industry: Kitchen / Restaurant; Machine Compatibility: Windows |
| HP Envy 4500 | Printers & Scanners | $30.60–$169.99 | 5 | MPN: A9T80A#B1H; Type: All-In-One Printer; Black Print Speed: 8.8 ppm; Color Depth: 24 Bit; Connectivity: Wireless / USB 2.0; Country/Region of Manufacture: China |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Label Maker](https://worksetupguide.com/en/guides/label-makers-supplies/label-maker) | Label Makers & Supplies | 93,040 | 131 |
| [Dtf Printer](https://worksetupguide.com/en/guides/wide-format-printers-plotters/dtf-printer) | Wide-Format Printers & Plotters | 90,500 | 0 |
| [Cardboard Box](https://worksetupguide.com/en/guides/packing-shipping/cardboard-box) | Packing & Shipping | 75,550 | 33 |
| [Moving Box](https://worksetupguide.com/en/guides/packing-shipping/moving-box) | Packing & Shipping | 73,860 | 13 |
| [Back Brace](https://worksetupguide.com/en/guides/ergonomic-office/back-brace) | Ergonomic Office Gear | 60,080 | 25 |
| [Cardboard Packing Box](https://worksetupguide.com/en/guides/packing-shipping/cardboard-packing-box) | Packing & Shipping | 50,090 | 25 |
| [Greeting Card](https://worksetupguide.com/en/guides/stationery-school-office/greeting-card) | Stationery, School & Office Consumables | 43,550 | 28 |
| [Label Printer](https://worksetupguide.com/en/guides/label-makers-supplies/label-printer) | Label Makers & Supplies | 39,900 | 131 |
| [Fountain Pen](https://worksetupguide.com/en/guides/fountain-pens/fountain-pen) | Fountain Pens | 38,360 | 146 |
| [Foot Rest](https://worksetupguide.com/en/guides/ergonomic-office/foot-rest) | Ergonomic Office Gear | 36,300 | 0 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`640` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `worksetupguide.com`
- `updated_at`: last verification date (`YYYY-MM-DD`)

### `buying_guides.json`
Structured JSON catalog containing category taxonomy summaries plus `250` live buying guides with `title`, `head_phrase`, `monthly_search_demand`, `intro`, `price_range`, `buying_tips`, `faq` (question/answer pairs), and live canonical `url`.

## Quick Start (Python)

```python
import json, pandas as pd

products = pd.read_csv("products.csv")
with open("buying_guides.json", encoding="utf-8") as f:
    guides = json.load(f)

print(f"Loaded {len(products)} products and {len(guides['guides'])} buying guides.")
```

## Attribution & License

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [WorkSetup Guide](https://worksetupguide.com/en).
