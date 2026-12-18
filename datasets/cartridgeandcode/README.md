---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Cartridge & Code — Video Games & Gaming Hardware Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- video-games-gaming-hardware
- cartridgeandcode
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Cartridge & Code — Video Games & Gaming Hardware Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Video Games & Gaming Hardware**, curated from [Cartridge & Code](https://cartridgeandcode.com/en).

- **Canonical Source:** [cartridgeandcode.com](https://cartridgeandcode.com/en)
- **Live Buying Guides Hub:** [https://cartridgeandcode.com/en/guides](https://cartridgeandcode.com/en/guides)
- **Live Reviews Index:** [https://cartridgeandcode.com/en/reviews](https://cartridgeandcode.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Video Games & Gaming Hardware |
| Active Taxonomy Categories | 3 |
| Product Entities Exported (`products.csv`) | 89 (of 89 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 511 live in source) |
| Observed Median Price Span | $7.99 – $1,326.61 USD (median $49.99) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Retro & Legacy Video Games](https://cartridgeandcode.com/en/guides/retro-legacy-video-games) | 320 | 18 |
| [Console & PC Games](https://cartridgeandcode.com/en/guides/current-generation-video-games) | 155 | 68 |
| [Strategy Guides & Reference](https://cartridgeandcode.com/en/guides/video-game-strategy-reference) | 36 | 3 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Microsoft Xbox 360 | Console & PC Games | $7.46–$15.15 | 4 | Type: Xbox Live Subscriptions |
| Sony PlayStation 5 Blu-Ray Edition | Console & PC Games | $50.71–$53.64 | 2 | Country/Region of Manufacture: United States; Manufacturer Warranty: 1 Month; Platform: Sony PlayStation 5; Region Code: NTSC-U/C (US / Canada) |
| EA Games 7511401601 | Console & PC Games | $52.97–$57.88 | 2 | MPN: 7511401601, EA-Sports-FC-27-PlayStation5, MLS-Major-League-Soccer-FIFA-Football…; Country/Region of Manufacture: United States; Cover Athlete: Kylian Mbappe; Developer: EA Sp… |
| Marvel Entertainment 1000052659 | Console & PC Games | $59.88–$64.88 | 2 | MPN: 1000052659, 1000052659-AC, Marvel-Tōkon-Fighting-Souls-Launch-Pre-Order-Bonus-P…; Country/Region of Manufacture: Austria; Developer: Arc System Works; Edition: Launch Pre-Ord… |
| Rockstar SV171792 | Console & PC Games | $29.99–$59.95 | 2 | MPN: SV171792; Country/Region of Manufacture: United States; Features: Complete Edition; Game Name: Grand Theft Auto: The Trilogy - Definitive Edition; Genre: Action & Adventure /… |
| Microsoft EP2-83704 | Console & PC Games | $101.95–$101.95 | 1 | Item Weight: 2.11 ounces; Language: English; Product Dimensions: 6.67 x 4.11 x 0.42 inches / 2.12 ounces; Rated: Mature; Release date: October 23 / 2026; Type of item: Video Game |
| Microsoft SUBSCRIPTION CARD | Console & PC Games | $9.99–$9.99 | 1 | MPN: X18-91639-01; Type: Xbox Live Subscriptions |
| Microsoft Xbox | Console & PC Games | $399.00–$399.00 | 1 | Type: Controller; Connectivity: Wireless; Country/Region of Manufacture: China; Platform: Microsoft Xbox |
| Microsoft Xbox 360 Live | Console & PC Games | $8.50–$8.50 | 1 | Type: Xbox Live Trial Card |
| Nintendo EShop | Console & PC Games | $39.95–$39.95 | 1 | Type: Nintendo eShop; Compatible Model: For Nintendo Switch; Compatible Product: Game(s); Features: Full Game Download; Platform: Nintendo Switch |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [PC Game](https://cartridgeandcode.com/en/guides/current-generation-video-games/pc-game) | Console & PC Games | 194,430 | 36 |
| [Nintendo Switch Game](https://cartridgeandcode.com/en/guides/current-generation-video-games/nintendo-switch-game) | Console & PC Games | 128,330 | 6 |
| [Nintendo 64](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/nintendo-64) | Retro & Legacy Video Games | 110,000 | 6 |
| [Retro Handheld Console](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/retro-handheld-console) | Retro & Legacy Video Games | 86,700 | 1 |
| [Video Game](https://cartridgeandcode.com/en/guides/current-generation-video-games/video-game) | Console & PC Games | 68,680 | 22 |
| [Retro Handheld Game Console](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/retro-handheld-game-console) | Retro & Legacy Video Games | 45,470 | 1 |
| [Retro Portable Game Console](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/retro-portable-game-console) | Retro & Legacy Video Games | 44,900 | 1 |
| [Handheld Retro Game Console](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/handheld-retro-game-console) | Retro & Legacy Video Games | 40,500 | 1 |
| [Retro Game Handheld](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/retro-game-handheld) | Retro & Legacy Video Games | 40,500 | 1 |
| [Retro Portable Console](https://cartridgeandcode.com/en/guides/retro-legacy-video-games/retro-portable-console) | Retro & Legacy Video Games | 40,500 | 1 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`89` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `cartridgeandcode.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Cartridge & Code](https://cartridgeandcode.com/en).
