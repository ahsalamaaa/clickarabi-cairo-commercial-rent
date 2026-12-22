# ClickArabi — Cairo Commercial Rent Dataset / بيانات إيجارات القاهرة التجارية

**GitHub-ready repo package** (prepared 2026-12-22; publishing needs Ahmed's word — account in his name).
Live page: https://clickarabi.com/cairo-commercial-rent · Data file: `clickarabi-cairo-commercial-rent-2026-12.csv`

## EN — What this is
District-level commercial rent benchmarks for Greater Cairo, collected by hand from live listings by [ClickArabi](https://clickarabi.com): ordinary offices/administrative premises, clinics, warehouses, and nursery villas — each district named as itself, never blended into a city average. Every row carries: premise type, low / median / high in EGP per m² per month, listing count, collection date, review-due date, sources, and a plain-Arabic caveat.

## AR — إيه ده
بيانات إيجارات تجارية على مستوى الحي في القاهرة الكبرى، متجمعة يدويًا من إعلانات حية: مكاتب ومقارّ إدارية عادية، عيادات، مخازن، وفيلات حضانات — كل حي باسمه، من غير خلط في متوسط مدينة. كل صف فيه: نوع المكان، والأدنى والوسيط والأعلى بالجنيه للمتر شهريًا، وعدد الإعلانات، وتاريخ الجمع وتاريخ المراجعة، والمصادر، وتنبيه صريح بالعربي.

## Methodology (the part journalists can quote)
- Sources: live commercial listings (Dubizzle Egypt and named broker pages), URLs recorded per row in `sources`.
- **Commercial premises only.** Residential flats are never rent evidence for a business, even when a broker lists them that way.
- A district is published only with its own sample; thin samples stay empty rather than borrowing a neighbour's numbers. An absent number beats an invented one.
- Rents are *asking* prices from listings, not signed contracts — stated on every row (`price_basis=asking`).
- Rows carry `as_of` and `review_due`; stale rows are re-collected or dropped, never silently extended.

## Data dictionary
| Column | Meaning |
|---|---|
| record_id | Stable record key (patch, country, city, premise, tier) |
| table / place_ar / scope_ar | Table group, place and scope in Arabic |
| premise_type_ar / scope | Premise type (Arabic) and scope type (e.g. district_scoped) |
| low/median/high_egp_sqm_month | EGP per m² per month — low, median, high of the sample |
| currency / unit | EGP / sqm_month |
| listing_count | n listings behind the row |
| state / confidence | filled / provisional + confidence grade |
| price_basis / area_basis / fit_out | asking vs contract; built area; fit-out state |
| as_of / review_due | Collection date / next review date |
| dataset_version / sources | Version tag / source URLs |
| caveat_ar | Plain-Arabic caveat, printed beside the number wherever it's used |

## Licence & citation
CC BY 4.0 — cite: "ClickArabi, Cairo Commercial Rent Dataset (Dec 2026), clickarabi.com/cairo-commercial-rent". A `CITATION.cff` ships in the repo root.

## Repo layout (when published)
```
README.md  (this file)
CITATION.cff
LICENSE-CC-BY-4.0.txt
data/clickarabi-cairo-commercial-rent-2026-12.csv
```
Repo name: `clickarabi-cairo-commercial-rent` · Topics: egypt, cairo, commercial-real-estate, rent, open-data, arabic
