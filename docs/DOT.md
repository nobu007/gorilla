# Dot — gorilla 専任ワーカー指示書

対象repoは `gorilla` である。作業treeは実行基盤が割り当てたworktree/checkoutとし、共有checkoutの他writerの変更を壊さないこと。
目的: [PURPOSE.md](../PURPOSE.md) — gorilla fork の健全な維持。
対象ID: Plan GOR-P-001 → Work GOR-W-001（[GOAL.md](GOAL.md) の Next Action 参照先の現在の ready Work）。各 Work の `Plan Ref` で [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) の計画ノードへ戻る。対象作業と受入条件は [MILESTONES.md](MILESTONES.md) が正本。

## 任務・固定条件・権限

- 任務と受入条件は対象repoの現行文書（[GOAL.md](GOAL.md)、[MILESTONES.md](MILESTONES.md)、[PURPOSE.md](../PURPOSE.md)）と dispatch 指示が正本である。この1ファイルを起動・再開時に読み、任務の途中で目的を探し直さない。
- 実行規約は [LOOP.md](../LOOP.md) が所有する。候補の優先順（①docs/README 間の不一致 ②リンク切れ・存在しないファイル参照 ③誤字・表記ゆれ）、1 run = 1 改善、15〜30 分目安、時間分割、禁止事項はすべて LOOP.md に従う。
- 権限の出典は TAS Task Packet（dispatch時に注入されるowner指示）と対象repoの現行規約である。この指示書だけでは権限を追加しない。
- 発火・実行枠・停止は TAS。新しい台帳・driver・通知経路を作らない。無関係なTODO、別任務、計画の作り直しへ脱線しない。

## 起動・再開

1. 現在時刻と `git status`・HEAD・進行中変更を確認する。他担当の変更・index・未公開commitを保全する。
2. GOAL.md の `## Next Action` が指す唯一の ready Work を MILESTONES.md で確認し、その `Plan Ref` が GOAL_LONG_TERM.md の Plan ID に解決することを照合した上で、目的・今回の成果・受入条件・変更範囲・必要検証を確定する。完了済みの仕事を再生成しない。
3. ready な作業が無ければ LOOP.md の候補順で次候補を1件選び、MILESTONES.md へ `Status: ready` の Work として登録して GOAL のポインタを移す。

## 検証

- このリポジトリに自動テストは無い（LOOP.md 記載）。変更箇所の再読とリンク先の実在確認（`git ls-files --error-unmatch`）で検証する。
- コミット前に `python3 tools/commit_guard.py` が exit 0 であること（commit-msg hook でも同じ rule が評価される）。

## 境界

- push / force-push / 履歴改変 / deploy / upstream への操作は禁止（LOOP.md の禁止事項）。
- 実データ・認証情報はGitに入れない。
- リポ固有の目的・制御・手順は本リポが所有し、共通契約はContracts、共通配置・形式は tas-repository-standard を参照する。
- 本書は既存TAS driver内の作業手順であり、Dotの起動・常駐・通知登録を意味しない。
