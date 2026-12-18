---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "TechShelf Guide — Consumer Electronics Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- consumer-electronics
- techshelfguide
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# TechShelf Guide — Consumer Electronics Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Consumer Electronics**, curated from [TechShelf Guide](https://techshelfguide.com/en).

- **Canonical Source:** [techshelfguide.com](https://techshelfguide.com/en)
- **Live Buying Guides Hub:** [https://techshelfguide.com/en/guides](https://techshelfguide.com/en/guides)
- **Live Reviews Index:** [https://techshelfguide.com/en/reviews](https://techshelfguide.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Consumer Electronics |
| Active Taxonomy Categories | 80 |
| Product Entities Exported (`products.csv`) | 1,200 (of 3,204 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 10,043 live in source) |
| Observed Median Price Span | $4.50 – $6,200.00 USD (median $132.69) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Computers & Peripherals](https://techshelfguide.com/en/guides/computers-peripherals) | 474 | 513 |
| [Controllers & Gaming Accessories](https://techshelfguide.com/en/guides/controllers-gaming-accessories) | 421 | 275 |
| [Network Switches, Routers & Firewalls](https://techshelfguide.com/en/guides/network-switches-firewalls) | 366 | 223 |
| [VR Gaming Hardware & Accessories](https://techshelfguide.com/en/guides/vr-gaming-hardware-accessories) | 358 | 87 |
| [AV Cables & Interconnects](https://techshelfguide.com/en/guides/av-cables) | 347 | 69 |
| [Console & Handheld Hardware](https://techshelfguide.com/en/guides/console-handheld-hardware) | 299 | 94 |
| [Keycaps & Artisan Keycaps](https://techshelfguide.com/en/guides/keycaps) | 299 | 9 |
| [Smartphones](https://techshelfguide.com/en/guides/smartphones-wearables) | 294 | 250 |
| [In-Ear Earphones](https://techshelfguide.com/en/guides/iem-earphones) | 290 | 97 |
| [CPUs, Motherboards & Memory](https://techshelfguide.com/en/guides/cpu-motherboard-memory) | 283 | 67 |
| [Smart Home Electronics](https://techshelfguide.com/en/guides/smart-home-electronics) | 283 | 65 |
| [Over-Ear Headphones](https://techshelfguide.com/en/guides/over-ear-headphones) | 260 | 268 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Sony DualSense | Controllers & Gaming Accessories | $28.00–$1,299.99 | 61 | MPN: CFI-ZCT1W; Type: Game Controller / Controller; Color: White; Cable Length: Not Included; Compatible Brand: Sony; Compatible Model: For Sony PlayStation 5 |
| Meta Quest 2 | VR Gaming Hardware & Accessories | $25.00–$420.00 | 50 | MPN: 8990018202, 899-00182-02; Type: Standalone VR Headset; GTIN: 0815820021803 / 0815820021902; Color: White; Charger Included: No; Compatible Model: Meta Quest 2 |
| Meta Oculus Quest 2 | VR Gaming Hardware & Accessories | $25.50–$500.00 | 33 | MPN: Quest 2; Type: Standalone VR Headset; Color: White; Accessories: Silicone Cover Included; Charger Included: No; Connectivity: USB-C |
| Sony PULSE Elite | Over-Ear Headphones | $40.00–$135.00 | 30 | MPN: CFI-ZHW2; Type: Ear-Cup (Over the Ear); GTIN: 711719588009; Color: Black; Band: HF; Cable Length: 3ft |
| Meta Quest Pro | VR Gaming Hardware & Accessories | $124.95–$799.69 | 28 | MPN: 899-00412-01; Type: Standalone VR Headset; Color: Black; Charger Included: Yes; Connectivity: USB-C; Country/Region of Manufacture: China |
| Apple IPhone 12 Pro Max | Smartphones | $229.99–$399.00 | 26 | MPN: MGCN3LL/A; Color: Gold; Battery Health: 94%; Camera Resolution: 12.0 MP; Carrier: Unlocked; Cellular Band: 4G LTE 5G Unlocked |
| Apple IPod Classic | Digital Audio Players | $49.99–$269.00 | 23 | MPN: A1136; Type: Digital Music Player; Color: Black; Audio Outputs: Headphone Jack; Audio Supported Formats: Apple Lossless; Band: AM / FM |
| Samsung Galaxy S21 FE 5G | Smartphones | $99.99–$208.90 | 23 | MPN: SM-G990U; Type: Cellphone; Color: Gray; Camera Resolution: 12 MP; Capacity: 128GB; Cellular Band: 5G |
| Microsoft Xbox Elite Series 2 | Controllers & Gaming Accessories | $40.00–$249.99 | 22 | MPN: FST-00001; Type: Controller; Color: Black; Cable Length: 6ft.; Compatible Model: For Apple / For Microsoft Xbox Series X / For Android / For Microsoft Xbox One…; Compatible P… |
| Sennheiser HD 560S | Over-Ear Headphones | $74.99–$199.95 | 21 | MPN: HD 560S; Type: Ear-Cup (Over the Ear); GTIN: 0649661943662 / 0615104356146; Color: Black; Band: Headband; Cable Length: 1.8 m |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Record Player](https://techshelfguide.com/en/guides/turntables/record-player) | Turntables & Record Players | 382,510 | 45 |
| [Xbox Controller](https://techshelfguide.com/en/guides/controllers-gaming-accessories/xbox-controller) | Controllers & Gaming Accessories | 332,290 | 186 |
| [VR Headset](https://techshelfguide.com/en/guides/vr-gaming-hardware-accessories/vr-headset) | VR Gaming Hardware & Accessories | 317,690 | 205 |
| [Roku TV](https://techshelfguide.com/en/guides/tvs/roku-tv) | TVs & Display Panels | 302,600 | 0 |
| [Gaming PC](https://techshelfguide.com/en/guides/computers-peripherals/gaming-pc) | Computers & Peripherals | 237,470 | 15 |
| [HP Laptop](https://techshelfguide.com/en/guides/computers-peripherals/hp-laptop) | Computers & Peripherals | 236,310 | 142 |
| [VR Virtual Reality Headset](https://techshelfguide.com/en/guides/vr-gaming-hardware-accessories/vr-virtual-reality-headset) | VR Gaming Hardware & Accessories | 201,000 | 30 |
| [Television](https://techshelfguide.com/en/guides/tvs/television) | TVs & Display Panels | 200,750 | 1 |
| [NAS Storage](https://techshelfguide.com/en/guides/nas-storage-drives/nas-storage) | NAS Storage & Drives | 192,100 | 9 |
| [Laptop Computer](https://techshelfguide.com/en/guides/computers-peripherals/laptop-computer) | Computers & Peripherals | 165,800 | 16 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`1,200` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `techshelfguide.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [TechShelf Guide](https://techshelfguide.com/en).
