---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "ToneHarbor — Musical Instruments & Pro Audio Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- musical-instruments-pro-audio
- toneharbor
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# ToneHarbor — Musical Instruments & Pro Audio Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Musical Instruments & Pro Audio**, curated from [ToneHarbor](https://toneharbor.com/en).

- **Canonical Source:** [toneharbor.com](https://toneharbor.com/en)
- **Live Buying Guides Hub:** [https://toneharbor.com/en/guides](https://toneharbor.com/en/guides)
- **Live Reviews Index:** [https://toneharbor.com/en/reviews](https://toneharbor.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Musical Instruments & Pro Audio |
| Active Taxonomy Categories | 9 |
| Product Entities Exported (`products.csv`) | 818 (of 818 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,936 live in source) |
| Observed Median Price Span | $1.60 – $6,000.00 USD (median $255.20) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Percussion](https://toneharbor.com/en/guides/percussion) | 446 | 101 |
| [Brass, Woodwind & Strings](https://toneharbor.com/en/guides/brass-woodwind-strings) | 439 | 23 |
| [Guitars & Basses](https://toneharbor.com/en/guides/guitars-basses) | 347 | 209 |
| [Instrument Accessories](https://toneharbor.com/en/guides/instrument-accessories) | 201 | 122 |
| [DJ Equipment](https://toneharbor.com/en/guides/dj-equipment) | 131 | 62 |
| [Keyboards & Pianos](https://toneharbor.com/en/guides/keyboards-pianos) | 113 | 103 |
| [Recording & Studio Gear](https://toneharbor.com/en/guides/recording-studio-gear) | 102 | 80 |
| [Microphones & Accessories](https://toneharbor.com/en/guides/microphones-accessories) | 80 | 81 |
| [Live Sound & Stage Lighting](https://toneharbor.com/en/guides/live-sound-stage-lighting) | 77 | 37 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Yamaha P45B | Keyboards & Pianos | $269.00–$489.90 | 13 | MPN: P45B; Color: Black; Action: Weighted; Built-in Speaker: Yes; Category Type: Musical Instruments; Configuration: Core |
| AlphaTheta DDJ-FLX2 | DJ Equipment | $85.99–$189.00 | 12 | MPN: DDJ-FLX2; Type: Double Deck Controller; Color: Black; Android Compatibility: Android OS 14 / 13 / 12 / 11; Audio: Sampling Rate: 44.1 kHz / 48 kHz D/A Converters: 16-Bit / 24… |
| Donner HUSH-X Pro | Guitars & Basses | $190.00–$479.99 | 11 | MPN: EC7030; Type: Electric Guitar; Body Color: Black; Body Material: Maghony; Body Type: Solid; Country/Region of Manufacture: China |
| AKG P120 | Microphones & Accessories | $31.99–$79.99 | 11 | MPN: 3101H00400; Color: Black; Compatible Brand: Universal / AKG; Compatible Model: Universal; Connectivity: Wireless / Wired; Connector(s): XLR 3 Pin / USB / Proprietary |
| AKG C414 XLII | Microphones & Accessories | $288.09–$989.99 | 9 | MPN: C414 XLII; Type: Condenser Microphone; GTIN: 00885038018636; Color: Black; Connectivity: Wired; Country/Region of Manufacture: China |
| Rode Wireless Pro | Microphones & Accessories | $59.99–$259.98 | 8 | MPN: WIPRO; Type: Wireless Microphone; Color: Black; Compatible Brand: Universal; Connectivity: Wireless / 3.5 mm (1/8 in) TRS / Wired / USB-C; Country/Region of Manufacture: China |
| PreSonus Studio 24C | Recording & Studio Gear | $55.00–$114.99 | 8 | MPN: STUDIO24C; Type: USB Audio Interface; Color: Black; Country/Region of Manufacture: China; Features: Software Included / Bus-Powered; Form Factor: Portable |
| ION TOTALPAULTIMATEXUS | Live Sound & Stage Lighting | $99.99–$249.99 | 8 | MPN: TOTALPAULTIMATEXUS; Type: PA Speaker; GTIN: 659680633505; Style: PA_SYSTEM |
| Alesis Harmony 61 Pro | Keyboards & Pianos | $89.99–$199.99 | 6 | MPN: HARMONY61PROXUS; Type: Keyboard Controller; Color: Black; Action: Synth; Country/Region of Manufacture: China; Experience Level: Beginner |
| Glarry GPP-106 | Keyboards & Pianos | $57.99–$89.90 | 6 | Color: Black |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Electric Guitar](https://toneharbor.com/en/guides/guitars-basses/electric-guitar) | Guitars & Basses | 281,910 | 216 |
| [Gibson Lp](https://toneharbor.com/en/guides/guitars-basses/gibson-lp) | Guitars & Basses | 60,500 | 7 |
| [Acoustic Guitar String](https://toneharbor.com/en/guides/brass-woodwind-strings/acoustic-guitar-string) | Brass, Woodwind & Strings | 53,880 | 0 |
| [Brass Instrument](https://toneharbor.com/en/guides/brass-woodwind-strings/brass-instrument) | Brass, Woodwind & Strings | 37,010 | 2 |
| [Rode Microphone](https://toneharbor.com/en/guides/microphones-accessories/rode-microphone) | Microphones & Accessories | 33,100 | 30 |
| [Brass Woodwind Instrument](https://toneharbor.com/en/guides/brass-woodwind-strings/brass-woodwind-instrument) | Brass, Woodwind & Strings | 33,100 | 1 |
| [Brass Wind Instrument](https://toneharbor.com/en/guides/brass-woodwind-strings/brass-wind-instrument) | Brass, Woodwind & Strings | 33,100 | 0 |
| [DJ Controller](https://toneharbor.com/en/guides/dj-equipment/dj-controller) | DJ Equipment | 33,080 | 92 |
| [12 String Guitar String](https://toneharbor.com/en/guides/brass-woodwind-strings/12-string-guitar-string) | Brass, Woodwind & Strings | 27,100 | 0 |
| [Electric Guitar String](https://toneharbor.com/en/guides/brass-woodwind-strings/electric-guitar-string) | Brass, Woodwind & Strings | 25,300 | 0 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`818` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `toneharbor.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [ToneHarbor](https://toneharbor.com/en).
