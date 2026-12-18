---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Byte & Key — PC Software & Security Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- pc-software-security
- byteandkey
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Byte & Key — PC Software & Security Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **PC Software & Security**, curated from [Byte & Key](https://byteandkey.com/en).

- **Canonical Source:** [byteandkey.com](https://byteandkey.com/en)
- **Live Buying Guides Hub:** [https://byteandkey.com/en/guides](https://byteandkey.com/en/guides)
- **Live Reviews Index:** [https://byteandkey.com/en/reviews](https://byteandkey.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | PC Software & Security |
| Active Taxonomy Categories | 8 |
| Product Entities Exported (`products.csv`) | 383 (of 383 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,144 live in source) |
| Observed Median Price Span | $1.99 – $929.00 USD (median $29.95) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Creative Design, Photo, Video & Audio](https://byteandkey.com/en/guides/creative-photo-video-audio-software) | 300 | 72 |
| [Office & Business Software](https://byteandkey.com/en/guides/office-business-software) | 219 | 49 |
| [Utilities, Backup & Data Recovery](https://byteandkey.com/en/guides/utilities-backup-data-recovery) | 161 | 56 |
| [Operating System Software](https://byteandkey.com/en/guides/operating-system-software) | 121 | 74 |
| [Business, Accounting & Tax](https://byteandkey.com/en/guides/business-accounting-tax-software) | 114 | 60 |
| [Developer, Server & Database](https://byteandkey.com/en/guides/developer-server-database-software) | 84 | 18 |
| [Antivirus & Security Software](https://byteandkey.com/en/guides/antivirus-security-software) | 79 | 32 |
| [Education, Language & Reference](https://byteandkey.com/en/guides/education-language-reference-software) | 66 | 22 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| OpenShot Studios OpenShot Video Editor | Creative Design, Photo, Video & Audio | $16.49–$24.99 | 5 | MPN: 38482; Type: Video Editing; GTIN: 732133038581 |
| Microsoft Windows Server | Operating System Software | $44.99–$395.00 | 5 | Type: Office Software Suites |
| Apache Open Office Open Office For Windows | Business, Accounting & Tax | $9.99–$12.75 | 4 | MPN: GM001; Type: Office Software Suites; GTIN: 732133038093 |
| Gimp 2024 Photo Editing Software | Creative Design, Photo, Video & Audio | $6.44–$14.99 | 4 | MPN: 38598; Type: Photo / Image / Graphics Editing; GTIN: 732133038598 |
| Corel Corporation WordPerfect Office 2021 | Office & Business Software | $159.99–$399.99 | 4 | — |
| Webroot Antivirus 2026 | Antivirus & Security Software | $39.99–$60.00 | 3 | MPN: Webroot SecureAnywhere; Type: Anti-Spyware / Antivirus / Internet Security / Firewall / VPN Firewall |
| Webroot Essentials 2026 | Antivirus & Security Software | $63.99–$90.00 | 3 | MPN: Webroot SecureAnywhere; Type: Anti-Spyware / Antivirus / Internet Security / Firewall / VPN Firewall |
| Turbotax Premier 2025 | Business, Accounting & Tax | $84.50–$103.99 | 3 | MPN: 5102413; Type: Tax Preparation; GTIN: 0028287609600 |
| Picasa 3.9 | Creative Design, Photo, Video & Audio | $19.95–$29.99 | 3 | MPN: 38048; Type: photo organizer; GTIN: 732133038048 |
| Microsoft SQL Server 2022 Standard | Developer, Server & Database | $179.00–$999.25 | 3 | MPN: DG7GMGF0M7XW; Type: Database Management Systems |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Video Editing Software](https://byteandkey.com/en/guides/creative-photo-video-audio-software/video-editing-software) | Creative Design, Photo, Video & Audio | 289,630 | 23 |
| [Microsoft Excel](https://byteandkey.com/en/guides/business-accounting-tax-software/microsoft-excel) | Business, Accounting & Tax | 135,000 | 1 |
| [Intuit Quickbook](https://byteandkey.com/en/guides/business-accounting-tax-software/intuit-quickbook) | Business, Accounting & Tax | 110,000 | 1 |
| [Canva Photo Editor](https://byteandkey.com/en/guides/creative-photo-video-audio-software/canva-photo-editor) | Creative Design, Photo, Video & Audio | 110,000 | 0 |
| [Free Photo Editor](https://byteandkey.com/en/guides/creative-photo-video-audio-software/free-photo-editor) | Creative Design, Photo, Video & Audio | 47,490 | 0 |
| [Tax Software](https://byteandkey.com/en/guides/business-accounting-tax-software/tax-software) | Business, Accounting & Tax | 41,200 | 20 |
| [Pdf Signing Software](https://byteandkey.com/en/guides/office-business-software/pdf-signing-software) | Office & Business Software | 39,600 | 0 |
| [Open Office](https://byteandkey.com/en/guides/business-accounting-tax-software/open-office) | Business, Accounting & Tax | 33,100 | 4 |
| [Antivirus Software](https://byteandkey.com/en/guides/antivirus-security-software/antivirus-software) | Antivirus & Security Software | 31,380 | 7 |
| [Photo Editing App](https://byteandkey.com/en/guides/creative-photo-video-audio-software/photo-editing-app) | Creative Design, Photo, Video & Audio | 31,330 | 30 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`383` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `byteandkey.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Byte & Key](https://byteandkey.com/en).
