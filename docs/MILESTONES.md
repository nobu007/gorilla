# MILESTONES — gorilla（実行用分解）

正本: [PURPOSE.md](../PURPOSE.md)（大目標・非目標・成功条件） / [README.md](../README.md)（プロジェクト構成） / [LOOP.md](../LOOP.md)（bounded 実行規約） / 長期計画: [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)（Plan ID 正本） / 短期計画: [ORDER.md](../ORDER.md)

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|GOR-P-001|[MS-001](#ms-001-文書整合の維持)（文書整合の維持）|GOR-W-001|
|GOR-P-002|[MS-002](#ms-002-upstream-との差分管理)（upstream 差分管理）|なし（owner 判断待ち・ready Work 未登録）|

canonical plan が適用される Work カードの `Plan Ref` はこの表の Plan ID を一つだけ指す。該当する計画がない Work は `Plan Ref: none (<理由>)` とする。

## MS-001: 文書整合の維持

Outcome: README・サブプロジェクト README・CHANGELOG 間の参照と記述が実在ファイル・実態と一致する。
Acceptance: 主要エントリ文書のリポジトリ内リンクが全て追跡済みファイルに解決する。
Status: in_progress
Depends: なし
Next: GOR-W-001 で README.md のリンク切れを修正する。以降は LOOP.md の候補順で次の不一致を Work に登録する。

## MS-002: upstream との差分管理

Outcome: upstream `ShishirPatil/gorilla` との差分が意図的なもの（fork 管理ファイル・owner 変更）だけである。
Acceptance: owner の明示指示に基づく同期方針が決まり、意図しない差分が無いことを確認できる。
Status: pending
Depends: owner 判断（upstream 同期は owner の明示指示時のみ）
Next: 同期方針の owner 判断を待つ。判断前に upstream への操作は行わない。

## Work

### Work GOR-W-001
Status: ready
Task: README.md のリポジトリ内リンクを実在ファイルと一致させる。`](...)` 形式のリンクのうち、先頭 `/` 付き（`/gorilla/inference`, `/data`, `/agent-arena/README.md` 等）は GitHub 上ではリポジトリルート基準で解決されるが相対パスとしては解決不能であり、`inference/README.md`（実体は `gorilla/inference/README.md`）と `apizoo/`（リポ内に実体なし・外部プロジェクト）はそもそも対象が存在しない。実在する追跡済みファイルへの相対リンクへ付け替えるか、外部実体を指すものは正しい外部 URL へ修正する。
Acceptance: README.md 内の全てのリポジトリ内リンクが追跡済みファイルに解決すること（`grep -oE '\]\(([^)]+)\)' README.md` で列挙した非 http 相対パスを `git ls-files --error-unmatch` で全件確認）。`python3 tools/commit_guard.py` が exit 0 を返すこと。

### GOR-W-001 補足

Milestone: MS-001（README リンク整合）
Plan Ref: GOR-P-001
Evidence: 2026-12-11 実測で README.md のリポジトリ内リンク 18 件中 15 件が `git ls-files --error-unmatch` で解決不能（`/agent-arena/README.md`, `apizoo/`, `inference/README.md`, `/data` 等）。
Depends: なし
