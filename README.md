# Open Electronics, Pro Audio, Photography, Gaming & Software Spec Datasets

Open CC-BY-4.0 structured product specifications, observed USD price bands, and buying guide datasets across consumer electronics, pro audio, photography, gaming, PC software, and office equipment.

All sub-datasets in this repository are extracted from verified production product entities, observed USD market offers, and live buying guide taxonomies (`snapshot: 2026-12-18`). Each subdirectory is self-contained and ready for direct consumption in Python/Pandas, HuggingFace Datasets, Kaggle, and Zenodo (DOI).

## Included Datasets (6 Vertical Collections)

| Dataset Directory | Vertical Scope | Categories | Exported Products (`products.csv`) | Exported Guides (`buying_guides.json`) |
| :--- | :--- | ---: | ---: | ---: |
| [`datasets/techshelfguide/`](./datasets/techshelfguide/) | Consumer Electronics | 80 | 1,200 | 250 |
| [`datasets/toneharbor/`](./datasets/toneharbor/) | Musical Instruments & Pro Audio | 9 | 818 | 250 |
| [`datasets/sensorandscene/`](./datasets/sensorandscene/) | Cameras & Photography | 18 | 836 | 250 |
| [`datasets/cartridgeandcode/`](./datasets/cartridgeandcode/) | Video Games & Gaming Hardware | 3 | 89 | 250 |
| [`datasets/byteandkey/`](./datasets/byteandkey/) | PC Software & Security | 8 | 383 | 250 |
| [`datasets/worksetupguide/`](./datasets/worksetupguide/) | Office & Business Equipment | 20 | 640 | 250 |
| **Total** | **6 datasets** | **138** | **3,966** | **1,500** |

## Directory Layout

Each subdirectory under `datasets/<slug>/` includes:

- `products.csv` — Normalized product entities, technical specifications, and real observed USD market offer statistics (where available).
- `buying_guides.json` — Structured buying guide metadata, monthly search demand, selection criteria, and buyer FAQs.
- `README.md` — Dataset card with HuggingFace Datasets YAML frontmatter, comparison tables, and canonical source attribution.
- `dataset-metadata.json` — Pre-configured Kaggle dataset metadata (`CC-BY-4.0`).
- `zenodo.json` — Pre-configured Zenodo DOI deposit metadata (`CC-BY-4.0`).

## Data Quality & Methodology

1. **Zero Synthetic Values:** Every entity, price band, demand metric, and specification is exported directly from verified production records. Missing offer prices remain empty rather than imputed.
2. **Independent Verticals:** Each sub-dataset is documented independently with attribution to its own canonical source.
3. **Open License:** All files in this repository are published under [CC-BY-4.0](./LICENSE).
