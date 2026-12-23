[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **林木茂盛🌳** · Program: Cohort 4 (LSY-04) (`LSY04-Q23`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Futures Session Split (Night / Day / Gap) Research Skill

An empirical Chinese futures session-attribution skill that splits returns of a single frozen signal into night session, day session, and close-to-open gap across 12 varieties (441 trading days, ~400k real minute bars). Compares full-day hold, day-only, and overnight-filtered windows under corrected equal-cost accounting and documents an honest negative net-of-cost finding.

## Key Highlights

- Decomposes strategy PnL cleanly into night session, day session, and close-to-open gap with trading-day boundary verification.
- Audits cost accounting discrepancies (`docs/成本口径修正.md`, `outputs/cost_audit_corrected.json`) and data quality (`outputs/data_quality.csv`).
- Provides full YAML study/variety configs (`config/`) and reproducible attribution tables (`outputs/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `config/`
- `docs/`
- `outputs/`
- `platform/`
- `references/`
- `review/`
- `scripts/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Real Chinese futures minute bars across 12 varieties (441 trading days) configured via `config/varieties.yaml` with audit artifacts in `outputs/`.
- **Assumptions**: Session open/close boundaries follow official Chinese futures exchange night/day calendars and uniform slippage/commission rules apply across holding modes.
- **Parameters**: Variety universe (`config/varieties.yaml`), study schedule (`config/study.yaml`), frozen signal rules, and equalized transaction-cost parameters.
- **Limitations**: Minute-bar aggregation cannot replicate exact auction fill slippage at session open/close; findings are specific to the 12-variety sample and frozen signal.
- **Risk Boundary**: Overnight futures positions carry unhedged gap and margin-call risk; empirical findings (all five tested rules negative net of cost in v3) are for research study only.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **林木茂盛🌳** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
