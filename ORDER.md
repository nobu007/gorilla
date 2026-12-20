# ORDER — gorilla（短期計画）

全体計画・長期方針: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)（Plan ID 正本）。
Work の受入条件・状態・証拠は [docs/MILESTONES.md](docs/MILESTONES.md) が正本。実行対象は [docs/GOAL.md](docs/GOAL.md) の `## Next Action` が指す唯一の ready Work。

## 実行順序

|順序|Plan ID|計画ノード（到達点）|現在のWork|状態|
|---|---|---|---|---|
|1|GOR-P-001|[MS-001 文書整合の維持](docs/MILESTONES.md#ms-001-文書整合の維持)|[GOR-W-001](docs/MILESTONES.md#work-gor-w-001)|in_progress（ready Work あり）|
|2|GOR-P-002|[MS-002 upstream との差分管理](docs/MILESTONES.md#ms-002-upstream-との差分管理)|なし|waiting（owner 判断待ち）|

事業参照は Task Packet に許可済みIDがないため `none`。各 Plan ID の対象範囲・事業対応は GOAL_LONG_TERM.md の対応表を参照する。

## 直近の成果

- GOR-W-001 は未実施。2026-12-11 実測で README.md のリポジトリ内リンク 18 件中 15 件が `git ls-files --error-unmatch` で解決不能（MILESTONES.md GOR-W-001 の Evidence）。

## 制約

- 実行規約・禁止事項は [LOOP.md](LOOP.md)（1 run = 1 改善・最小変更・検証・push/deploy/upstream 操作禁止）。
- MS-002 は owner の同期方針判断まで着手しない。判断前に upstream への操作は行わない。
- Work の分割・受入・証拠は MILESTONES.md を正本とし、本書へ複製しない。
