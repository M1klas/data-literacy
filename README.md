# How to get Better at WorldSkills

**Data Literacy, Group 15**: Philipp Böhm (7618578), Katharina Hamann (6391128), Johannes Ritzenhoff (7685284), Miklas Schmidt (7669583), TA: Linda Ulmer

**Repository:** https://github.com/M1klas/data-literacy

## Background

[WorldSkills](https://worldskills.org) is an international organisation that runs regional, national and world championships for vocational skills. At the world championships, young professionals from many countries compete in their own discipline (a "skill"), such as Mechatronics, Pâtisserie and Confectionery or Hotel Reception. The most recent one, held in Shanghai in September 2026, had 1,385 competitors from 68 countries and regions in 64 skills. One of our team members has competed at WorldSkills, which is why we chose this topic.

## Research Question

> **Are changes in national vocational training and general education indicators associated with subsequent changes in a country's WorldSkills performance?**

We deliberately keep the question broad and exploratory: instead of testing a single factor, we look at several indicators of a country's vocational training and general education system and see which of them move together with WorldSkills results.

We look at changes over time within each country, not at differences between countries. Comparing a country with its own earlier self removes stable national characteristics (size, culture, language, how long it has taken part in WorldSkills) that would otherwise confound a comparison between countries.

**Sub-questions:**

1. Do increases in vocational training indicators (e.g. share of students in vocational or work-based programmes, VET spending) precede improvements in WorldSkills performance?
2. Do changes in general education indicators (e.g. PISA scores, preschool enrollment, education spending) precede changes in WorldSkills performance?
3. How long is the delay between a change in an indicator and a change in WorldSkills results?
4. Do these relationships hold after accounting for changes in GDP per capita?

**Expected time lags:** Competitors are at most 22 years old (25 in a few skills), so an indicator can only show up in WorldSkills results years after it was measured:

| Indicator | Measured at age | Shows up at WorldSkills roughly |
|-----------|-----------------|---------------------------------|
| Preschool enrollment | 3–5 | 15–18 years later |
| PISA scores | 15 | 5–7 years later |
| Vocational enrollment / work-based learning | 15–19 | 2–5 years later |
| VET spending, reforms | system level | 3–5 years later |

For example, students tested in PISA 2015 (born around 2000) were in the right age range for WorldSkills 2019–2024.

## Data

### WorldSkills results (outcome)

`dataset.json` contains the official results from [results.worldskills.org](https://results.worldskills.org): 12,827 results from 15 world championships (St. Gallen 1997 to Shanghai 2026), covering 79 countries and regions. Each result records the skill, the competition, the country (member), the competitor(s), the mark, the placement and the medal (Gold, Silver, Bronze, Medallion for Excellence).

### Country indicators

| Dimension | Indicator | Source |
|-----------|-----------|--------|
| Vocational training: size | Share of upper-secondary students in vocational programmes; share of those in work-based or dual programmes | UNESCO Institute for Statistics, OECD Education at a Glance, Cedefop |
| Vocational training: investment | Spending per vocational student or VET spending as % of GDP | OECD, Eurostat |
| General education: quality | PISA mathematics, science and reading scores | OECD PISA |
| General education: access | Preschool enrollment (ages 3–5), upper-secondary completion rate | UNESCO Institute for Statistics, OECD |
| General education: investment | Public education spending as % of GDP | World Bank World Development Indicators, UNESCO Institute for Statistics |
| Controls | GDP per capita, population | World Bank World Development Indicators |
| Controls | Host country, years of membership, skills entered | WorldSkills International (`dataset.json`) |

We start with the indicators that have broad country coverage (UNESCO, World Bank, PISA). Indicators that mostly cover OECD and EU countries (work-based learning, VET spending) are used for a smaller subset of countries.

The indicator series are collected as far back as they are available, so that lagged values can be matched to as many competitions as possible.

## Scope

- **Time window:** all 15 world championships in the dataset, from St. Gallen 1997 to Shanghai 2026. How far back an indicator can be used depends on its data coverage and its time lag: PISA started in 2000, for example, so lagged PISA scores can only be matched to competitions from the mid-2000s onwards. The 2022 Special Edition was held in a different, decentralised format and is treated separately.
- **Countries:** only countries with at least 3–4 participations and indicator data for the matching years.
- **Level:** aggregate national performance per competition, not individual competitors' results.
- **Out of scope:** labour-market indicators (youth unemployment, NEET rate, manufacturing share). We may add them as extensions.
- **Associations, not causation:** WorldSkills success may itself drive investment in vocational training, and national preparation programmes for competitors can raise results independently of the education system.

## Repository Structure

```
├── dataset.json     # WorldSkills results (Git LFS)
├── document/        # LaTeX source of the project proposal / report
└── presentations/   # Slides (e.g. project pitch, 09.12.2026)
```

## Getting the Dataset

`dataset.json` is stored with Git LFS. Install Git LFS before cloning, otherwise you will only get a pointer file instead of the actual dataset:

```sh
git lfs install
git clone https://github.com/M1klas/data-literacy.git
```

If you already cloned without Git LFS, run `git lfs pull` inside the repository to fetch the dataset.
