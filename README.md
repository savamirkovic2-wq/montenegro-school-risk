# Primary schools at risk of closure in Montenegro

This repository holds the code and data behind my reflective policy essay for the Blavatnik School of Government (MPP application). It identifies the primary schools most at risk of closure and matches them with diaspora associations from the same area.

**Research question:** Which primary schools in Montenegro are most at risk of closure, and which diaspora associations would be viable partners to approach with support models?

## Data sources

- **Enrolment:** Ministry of Education, Science and Innovation of Montenegro, *Broj učenika, osnovne škole, po razredima, polu, nastavnom jeziku i tipu svojine* (number of pupils in primary schools by grade, gender, language and type of ownership), school years 2022/23 to 2026/27. Open data portal: https://data.gov.me/en/organization/ministarstvo-prosvjete-nauke-i-inovacija
- **School locations:** 91 schools geocoded automatically with OpenStreetMap, 72 located manually with Google Maps. Private schools were placed at their municipal seat.
- **Diaspora associations:** Ministry of Diaspora, address book of registered diaspora associations, a public record available on request under the Law on Free Access to Information. **It is not included in this repository.** See the note on privacy below.

## Repository structure

| Folder | Contents |
|---|---|
| `data/raw/` | The five enrolment files as downloaded, municipal seats with coordinates, and the school coordinates (automatic and manual) |
| `data/clean/` | Files created by the notebooks, plus `matching_summary.csv` |
| `notebooks/` | `datacleaning.ipynb` (cleaning and geocoding) and `EDA.ipynb` (trends, risk score, projection) |
| `figures/` | Figures 1–4 as used in the essay |

## How to run

1. Install Python 3 with `pandas`, `matplotlib`, `xlrd` and `openpyxl`.
2. Run `notebooks/datacleaning.ipynb`, then `notebooks/EDA.ipynb`. File paths are relative, so the notebooks work as long as the folder structure is kept.

## Method in brief

- **Critical:** every public school with 10 pupils or fewer in 2026/27 (15 schools).
- **High risk:** the five remaining schools with the highest composite risk score. The score gives equal weight (25% each) to the percentile ranks of enrolment change since 2022/23, school size, the replacement ratio (pupils in grades 1–3 compared with grades 7–9) and attrition. Missing values get a neutral 0.5. Weights of 35/30/20/15 select the same five schools.
- **Projection:** a cohort-flow (cohort-survival) projection to 2030/31.
- **Matching:** each of the 20 schools was matched with associations from the same municipality or historic region (e.g. Piva, Durmitor, Vasojevići, Morača).

## A note on privacy

The address book of diaspora associations contains the names and e-mail addresses of association representatives. It is deliberately left out. The matching results are published only as aggregate counts per school (`data/clean/matching_summary.csv`). No personal data are included in this repository.

## Author

Sava Mirković. The code is released under the MIT licence. The enrolment data belong to the Government of Montenegro and are republished from its open data portal.
