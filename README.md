# Stratify: esports and creator-economy analytics

> **Status: design stage.** The product spec, database design and package layout are in place. The six model modules are stubs and are **not implemented yet**. This README describes the intended system.

Stratify aims to replace raw vanity metrics (prize pool, subscriber count, total earnings) with six interpretable scores that compare esports genres, tournaments, teams and creators.

## Planned models

| Module | Question it answers |
|---|---|
| `engagement_clustering` | Which creators share an engagement profile, regardless of channel size? |
| `genre_saturation` | Which esports genres are crowded and which are under-served? |
| `prize_hype_ratio` | Does a tournament's prize pool match the audience it actually attracts? |
| `team_dominance` | How concentrated are wins within a title, and is that changing? |
| `growth_efficiency` | Which creators grow fastest per unit of output? |
| `tournament_stability` | Which tournament series are durable and which are one-offs? |

Each module follows the same `train.py → evaluate.py → predict.py` contract and has a matching test file in `tests/`.

## What is in the repo

- `Stratify v1.0_PRD.md`, `Stratify v2.0_prd.md`: product requirements, scope, data sources, risks
- `stratify_er_diagram.html`: PostgreSQL schema
- `stratify/`: package skeleton (data loader/validator, models, Streamlit pages)
- `.github/workflows/ci.yml`, `pyproject.toml`, `scripts/train_all.py`, `scripts/seed_db.py`

## Known data constraint

The team dataset has only 47 records, so `team_dominance` will need to be descriptive or Bayesian rather than a fitted classifier.
