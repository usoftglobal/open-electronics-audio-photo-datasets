---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Sensor & Scene — Cameras & Photography Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- cameras-photography
- sensorandscene
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Sensor & Scene — Cameras & Photography Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Cameras & Photography**, curated from [Sensor & Scene](https://sensorandscene.com/en).

- **Canonical Source:** [sensorandscene.com](https://sensorandscene.com/en)
- **Live Buying Guides Hub:** [https://sensorandscene.com/en/guides](https://sensorandscene.com/en/guides)
- **Live Reviews Index:** [https://sensorandscene.com/en/reviews](https://sensorandscene.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Cameras & Photography |
| Active Taxonomy Categories | 18 |
| Product Entities Exported (`products.csv`) | 836 (of 836 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,862 live in source) |
| Observed Median Price Span | $5.99 – $8,999.00 USD (median $160.32) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Astronomy Telescopes](https://sensorandscene.com/en/guides/telescopes) | 262 | 121 |
| [Mirrorless & DSLR Cameras](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras) | 226 | 129 |
| [Compact & Action Cameras](https://sensorandscene.com/en/guides/compact-action-cameras) | 208 | 93 |
| [Film & Instant Cameras](https://sensorandscene.com/en/guides/film-instant-cameras) | 196 | 120 |
| [Memory, Batteries & Power](https://sensorandscene.com/en/guides/memory-batteries-power) | 196 | 8 |
| [Camera Lenses & Filters](https://sensorandscene.com/en/guides/camera-lenses-filters) | 148 | 178 |
| [Video & Cinema Production](https://sensorandscene.com/en/guides/video-cinema-production) | 120 | 28 |
| [Binoculars](https://sensorandscene.com/en/guides/birding-binoculars) | 106 | 4 |
| [Astronomy Eyepieces & Filters](https://sensorandscene.com/en/guides/eyepieces-filters) | 70 | 12 |
| [Tripods, Bags & Supports](https://sensorandscene.com/en/guides/tripods-bags-supports) | 69 | 50 |
| [Telescope Mounts & Tripods](https://sensorandscene.com/en/guides/mounts-tripods) | 59 | 9 |
| [Spotting Scopes](https://sensorandscene.com/en/guides/spotting-scopes) | 57 | 2 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Sony Alpha A6400 | Mirrorless & DSLR Cameras | $497.00–$859.99 | 40 | MPN: ILCE-6400L/B\|ILCE6400LB; Type: Mirrorless Interchangeable Lens; Color: Black; Aspect Ratio: 3:2; Assembled Product Weight - Unit: lb; Battery Type: Lithium-Ion |
| Fujifilm Instax Mini Evo | Film & Instant Cameras | $139.99–$239.99 | 23 | MPN: 16745183; Type: Instant; Color: Black; Autofocus: FALSE; Automatic Flash: TRUE; Battery Type: Lithium-Ion |
| Canon EOS 5D Mark IV | Mirrorless & DSLR Cameras | $599.96–$1,599.95 | 19 | MPN: 1483C002; Type: Digital SLR; Color: Black; Battery Type: Lithium-Ion; Camera Format: Full-Frame; Charger Included: Yes |
| Canon Powershot A550 | Compact & Action Cameras | $49.99–$99.99 | 14 | MPN: A550; Type: Compact; Color: Silver; 6x4x4 box: printer room shelf; Battery Type: AA; Charger Included: No |
| Fujifilm X-T5 | Mirrorless & DSLR Cameras | $1,199.99–$1,849.99 | 14 | MPN: 16782337; Type: Mirrorless Interchangeable Lens; Color: Black; Battery Type: Lithium-Ion; Bundle Listing: No; Charger Included: Yes |
| Sony Alpha A7 III | Mirrorless & DSLR Cameras | $530.00–$1,058.99 | 14 | MPN: ILCE7M3/B; Type: Mirrorless Interchangeable Lens; Color: Black; Battery Type: Lithium-Ion; Charger Included: Yes; Connectivity: HDMI / USB |
| Canon PowerShot SX740 HS | Compact & Action Cameras | $353.30–$679.00 | 13 | MPN: 2955C001AA; Type: Point & Shoot; GTIN: 0013803306309; Color: Black / Silver; Battery Type: NB-13L; Bluetooth: Yes |
| Canon A-1 | Film & Instant Cameras | $109.00–$295.00 | 13 | MPN: 1458036; Type: SLR; Color: Black; Country of Manufacture: Japan; Country/Region of Manufacture: Japan; Features: Timer |
| Canon RF 50 | Camera Lenses & Filters | $149.97–$180.00 | 12 | MPN: 4515C002; Type: Lens; GTIN: 0013803338744; Compatible Brand: For Canon; Compatible Filter Size: 43 mm; Compatible Lens Front: 43 mm |
| Nikon D850 | Mirrorless & DSLR Cameras | $1,007.81–$2,500.00 | 12 | MPN: 1585; Type: Digital SLR; Color: Black; Battery Type: Lithium-Ion; Bluetooth: Yes; Camera Format: Full-Frame |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Portable Power Station](https://sensorandscene.com/en/guides/memory-batteries-power/portable-power-station) | Memory, Batteries & Power | 201,000 | 0 |
| [Micro Sd Card](https://sensorandscene.com/en/guides/memory-batteries-power/micro-sd-card) | Memory, Batteries & Power | 152,200 | 10 |
| [Film Camera](https://sensorandscene.com/en/guides/film-instant-cameras/film-camera) | Film & Instant Cameras | 104,800 | 131 |
| [Mirrorless Camera](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras/mirrorless-camera) | Mirrorless & DSLR Cameras | 86,750 | 282 |
| [DSLR Camera](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras/dslr-camera) | Mirrorless & DSLR Cameras | 85,690 | 60 |
| [Point And Shoot Camera](https://sensorandscene.com/en/guides/compact-action-cameras/point-and-shoot-camera) | Compact & Action Cameras | 84,960 | 8 |
| [Sd Card](https://sensorandscene.com/en/guides/memory-batteries-power/sd-card) | Memory, Batteries & Power | 80,480 | 34 |
| [Compact Mirrorless Camera](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras/compact-mirrorless-camera) | Mirrorless & DSLR Cameras | 74,590 | 282 |
| [Digital Camera](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras/digital-camera) | Mirrorless & DSLR Cameras | 74,560 | 192 |
| [Digital SLR](https://sensorandscene.com/en/guides/mirrorless-dslr-cameras/digital-slr) | Mirrorless & DSLR Cameras | 74,000 | 35 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`836` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `sensorandscene.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Sensor & Scene](https://sensorandscene.com/en).
