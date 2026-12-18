# How to Get Better at WorldSkills

**Data Literacy, Group 15**: Philipp Böhm (7618578), Katharina Hamann (6391128), Johannes Ritzenhoff (7685284), Miklas Schmidt (7669583), TA: Linda Ulmer

**Repository:** https://github.com/M1klas/data-literacy

## Background

[WorldSkills](https://worldskills.org) is an international organisation that runs regional, national and world championships for vocational skills. At the world championships, young professionals from many countries compete in their own discipline (a "skill"), such as Mechatronics, Pâtisserie and Confectionery or Hotel Reception. The most recent one, held in Shanghai in September 2026, had 1,385 competitors from 68 countries and regions in 64 skills. One of our team members has competed at WorldSkills, which is why we chose this topic.

## Research Question

> **When the share of students in vocational education changes in a country, do that country's WorldSkills results change with it?**

We focus on one factor: the share of upper-secondary students enrolled in vocational programmes. WorldSkills competitors are young people who mostly come out of vocational training, so this is the factor we expect to matter most directly.

We look at changes over time within each country, not at differences between countries. Comparing a country with its own earlier self removes stable national characteristics (size, culture, how long it has taken part in WorldSkills) that would otherwise confound a comparison between countries.

**Hypothesis:** An increase in a country's vocational enrollment share is followed by an improvement in its WorldSkills results. Competitors are at most 22 years old (25 in a few skills), so we expect the effect with a delay of several years and will compare different lags.

## Data

| Data | Role | Description | Source |
|------|------|-------------|--------|
| WorldSkills results | Outcome | Results and rankings from the last 16 WorldSkills competitions: every skill (crafts, software, services, …) and the placement of each country's competitor | [results.worldskills.org](https://results.worldskills.org) (`dataset.json`) |
| Vocational enrollment | Explanatory variable | Share of upper-secondary students enrolled in vocational programmes, per country and year | e.g. UNESCO / OECD |
| GDP per capita | Control | Economic strength of each participating country per year | e.g. World Bank |

## Scope and Methods

- **Unit of analysis:** country × competition (year). Only countries with several participations and vocational enrollment data for the matching years are included.
- **Outcome measure:** national performance at each competition, e.g. medals, points or average placement, normalised for the number of competitors.
- **Exploration:** time series of vocational enrollment and WorldSkills performance per country, and scatter plots of changes in one against changes in the other.
- **Modelling:** panel regression of national performance on (lagged) vocational enrollment share, with country fixed effects so that only changes within a country are used.
- **Controls:**
  - GDP per capita
  - the number of competitors a country sends
  - host-country advantage
- **Out of scope:**
  - Education spending and PISA results. We may add them as extensions once the main question is answered.
  - Individual competitors' results. We look at aggregate national performance only.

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
