# AGENTS.md — gorilla

このファイルは AI エージェントがこのリポジトリで作業する際の入口である。

## リポジトリの役割

upstream `ShishirPatil/gorilla` の owner fork（origin: `nobu007/gorilla`）。目的・非目標・成功条件は [PURPOSE.md](PURPOSE.md) が正本。

## 作業の進め方

- 現在のゴールと次の一手は [docs/GOAL.md](docs/GOAL.md)（`## Next Action` が唯一の ready Work を指す）と [docs/MILESTONES.md](docs/MILESTONES.md) が正本。
- 長期計画（Plan ID 正本）は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)、短期計画・実行順序は [ORDER.md](ORDER.md) が正本（旧 docs/PLAN.md は GOAL_LONG_TERM.md への互換参照）。
- bounded 自律作業は [LOOP.md](LOOP.md) に従う。候補順・1 run = 1 改善・検証・commit・禁止事項は LOOP.md が所有する。
- worker 向けの手順・検証・境界は [docs/DOT.md](docs/DOT.md)。
- コミット時は `COMMIT_GUARD.json` の rule が `tools/commit_guard.py`（commit-msg hook）経由で評価される。

## 共通運用標準への接続

- 共通の配置・形式・profile・skill呼出契約は tas-repository-standard（`registry/standards.yaml`）が所有し、標準の維持と適用は `repository-standard-maintenance` skill に従う。本ファイルはその接続点であり、共通ルールは複製しない。接続は `tools/check_agents_wiring.py` で検証する。
