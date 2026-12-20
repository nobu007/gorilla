# gorilla — 長期方針の見直し

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-20 (UTC)。基準: gorilla @ main。
文書の役割: [PURPOSE.md](../PURPOSE.md) が大目標・非目標・成功条件、本書が全体計画・長期計画（Plan ID 正本）、[ORDER.md](../ORDER.md) が短期計画・実行順序、[MILESTONES.md](MILESTONES.md) がマイルストーンと Work、[GOAL.md](GOAL.md) が唯一の Next Action、[DOT.md](DOT.md) がワーカー指示書、[LOOP.md](../LOOP.md) が bounded 実行規約、[AGENTS.md](../AGENTS.md) が運用入口。旧 `docs/PLAN.md` は本書への互換参照。

## 目的と変更してはいけない条件

- 目的: gorilla owner fork を学習・検証・改修の作業基盤として健全に維持する（PURPOSE.md が正本）。
- 最終的な成果と判定範囲: README・サブプロジェクト README・CHANGELOG 間の参照と記述が実在ファイルに解決され、upstream との差分が意図的なものだけになること（PURPOSE.md 成功条件）。
- 保護制約・資源・権限: LOOP.md の規律（1 run = 1 改善・最小変更・検証・1 commit・push/deploy/upstream 操作禁止）、PURPOSE.md の非目標、`tools/commit_guard.py` の rule。
- 他担当/外部システムとの責務境界: 発火・実行枠・停止・着地は TAS が管理する。upstream `ShishirPatil/gorilla` への操作は owner の明示指示がある場合のみ。本書は計画のみで、ワーカー起動・デーモン登録を含まない。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|GOR-P-001|none（Task Packet に許可済み事業参照なし — リポ目的へ接続）|none（同上）|none（同上）|none（同上）|リポ内文書・リンク整合（README・docs・サブプロジェクト README）|[MS-001](MILESTONES.md#ms-001-文書整合の維持)|
|GOR-P-002|none（同上）|none（同上）|none（同上）|none（同上）|upstream との差分管理（owner 判断待ち）|[MS-002](MILESTONES.md#ms-002-upstream-との差分管理)|

IDはTask Packetまたは許可された事業正本の値だけを記す。共有できないIDはtracked fileへ出さず、private task/run metadataだけに保持する。事業参照がない計画は `none` と理由を記し、リポの既存目的に接続する。
Plan IDはリポ内で一意に発行し、文言・commit・再試行で変更しない。同じ目的・事業参照の既存IDがあれば再利用する。
この表のID列が計画キー（`repository ID + Business ID + Goal ID@Revision + Business Activity ID + Plan ID`）。未提供の事業IDはキーに入れない。別台帳や内容hashは作らない。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: owner による目的・制約の変更、許可済み事業参照の付与、Work の受入完了・失敗、計画スコープ内の前提を崩す新証拠、リンク欠落・ID 重複の検出。計画キーと受入証拠が有効でスコープ内に差分がなければ全体を再分析しない。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|文書・リンク整合（MS-001）|README.md、サブプロジェクト README、`berkeley-function-call-leaderboard/CHANGELOG.md`|進行中 — Work GOR-W-001 が ready|MILESTONES.md GOR-W-001 Evidence（2026-12-11 実測で README 内リンク 18 件中 15 件が解決不能）|README の絶対パス形式・不存在参照の修正未着地|
|upstream 差分管理（MS-002）|`upstream` remote、fork 管理ファイル|owner 判断待ち|MS-002 の Next（同期方針の owner 判断を待つ）|同期方針の owner 判断が未提示|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|---|
|Plan ID 未発行（GOAL/MILESTONES/DOT のみで運用）|dot-milestone-loop 適用により計画ノードへの安定 ID が必要|変更|GOR-P-001/GOR-P-002 を発行し MILESTONES の Work へ `Plan Ref` で接続。GOAL の Next Action・Work ID・DOT の構造は維持|
|長期計画の正本パスは docs/PLAN.md|dot-milestone-loop の固定正本は docs/GOAL_LONG_TERM.md（全体計画）と ORDER.md（短期計画）|変更|計画内容を本書へ移行し docs/PLAN.md は互換参照として残す。短期計画の順序・制約は ORDER.md に分離。MILESTONES.md・DOT.md・AGENTS.md の参照先を更新|
|MS-002 は owner 判断待ち|判断は未提示|維持|待ち条件はマイルステータスに保持し、判断前に upstream 操作を行わない|

古い成功・失敗はその候補/条件の記録として保持する。現在の仕様・実績へ付け替えない。

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|MS-001 文書整合|主要エントリ文書のリポジトリ内リンクが全て追跡済みファイルに解決|GOR-W-001 の Acceptance（`git ls-files --error-unmatch` 全件解決・commit_guard exit 0）|GOR-W-001 の実施未了|GOR-W-001 done 後、LOOP.md 候補順で次の不一致を Work 登録|
|MS-002 upstream 差分管理|意図しない差分が無いことの確認|owner の同期方針判断と差分確認結果|owner 判断待ち|owner の明示指示が下りた時点で Work を分割登録|

現在の実行波は [MILESTONES.md](MILESTONES.md) に約30分単位で定義する。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。
目的・保護条件以外の計画を変えるときは理由、影響する依存、再検証範囲を残す。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
