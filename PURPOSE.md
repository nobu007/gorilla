# PURPOSE - gorilla

**Status**: Active

## 大目標（North Star）

[Gorilla](https://github.com/ShishirPatil/gorilla)（LLM に API 呼び出しをさせる Berkeley 発のプロジェクト）の owner fork を、学習・検証・改修の作業基盤として健全に維持する。

本リポは upstream `ShishirPatil/gorilla` の fork（origin: `nobu007/gorilla`）であり、README が示す通り複数のサブプロジェクト（`gorilla/` inference+eval、`openfunctions/`、`berkeley-function-call-leaderboard/`、`goex/`、`raft/`、`agent-arena/`、`data/`）を含む。

## 今期の優先順位

1. 文書・リンク・数値の整合を保つ（[LOOP.md](LOOP.md) の候補順序に従う bounded 改善）
2. fork として upstream との差分を意図的なものだけに保つ

## 非目標（What we are NOT）

- upstream への push・PR・issue 操作（owner の明示指示がある場合を除く）
- モデルの学習・大規模評価ジョブの実行（このリポの LOOP は文書保守の bounded 作業）
- 依存のメジャー更新・大規模リファクタ（1 run の範囲を超える）
- 実 API キー・認証情報を使った本番 API 呼び出し

## 成功条件

- README・各サブプロジェクト README・CHANGELOG 間の参照が実在ファイルに解決される
- 自律 run が [LOOP.md](LOOP.md) の規律（1 run = 1 改善・最小変更・検証・1 commit）を守って収束する
- コミット時に `tools/commit_guard.py` の rule が全て pass する
