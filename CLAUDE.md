# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

営業リスト自動作成エージェント。Web検索でBtoB IT/SaaS企業を調査・収集し、情報をリッチ化して最終的なCSV/Excel/JSONリストを出力する汎用マルチエージェントシステム。

Claude Codeの実験的エージェントチーム機能（`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）を利用。

## Directory Structure

```
.
├── .claude/agents/          # エージェント定義（汎用）
│   ├── sales-researcher.md     # 調査・収集
│   ├── sales-list-enricher.md  # 情報リッチ化
│   └── sales-list-builder.md   # 統合・出力
├── rules/                   # 構造化された条件・設定（プロダクト固有）
│   ├── product.md              # サービス概要・バリュープロポジション
│   ├── target.md               # ターゲット条件（Must/Want/除外/地域）
│   ├── research.md             # リサーチソース・検索キーワード
│   └── output.md               # 収集項目・出力形式・Tier定義
├── docs/                    # プロダクト資料（PDF/Word/画像等）
├── list/                    # 出力先ディレクトリ
└── CLAUDE.md
```

## Agent Architecture

3つのエージェントが**必須パイプライン**で連携する。リッチ化フェーズのスキップは不可:

```
[1] sales-researcher → [2] sales-list-enricher → [3] sales-list-builder
     (調査・収集)           (情報リッチ化)            (統合・出力)
```

各エージェントは起動時に `rules/` と `docs/` を読み込み、プロダクト固有の条件に基づいて動作する。

### [1] sales-researcher (sonnet)
- Web検索で地域別にターゲット企業をリストアップ（最低30社目標）
- 参照: `rules/product.md`, `rules/target.md`, `rules/research.md`, `rules/output.md`
- 出力: JSON配列 → `./list/` に保存

### [2] sales-list-enricher (sonnet) — 必須ステージ
- 既存リストに担当者名・メールアドレス・SNS・最新ニュース等を付加
- WebSearch/WebFetch を使用してリッチ化を実行
- 参照: `rules/product.md`, `rules/output.md`
- 入力: researcher の JSON → 出力: リッチ化済みJSON配列

### [3] sales-list-builder (sonnet)
- データ統合・重複排除・品質チェック・Tier分類
- **入力はenricherのリッチ化済みデータ**（researcherの生データを直接使用しない）
- 参照: `rules/target.md`, `rules/output.md`, `rules/product.md`
- Python スクリプト (`./list/generate_sales_list.py`) で CSV/Excel/JSON を生成
- 出力先: `./list/`

### パイプライン実行の注意

- リッチ化フェーズは**スキップ不可**。researcherの出力を直接builderに渡さないこと
- 大量データの場合はバッチ分割（30社/バッチ）して並列enrichmentを推奨

## Key Business Rules

- ターゲット条件・除外条件は `rules/target.md` で定義
- 個人情報は公開情報のみ収集。個人メール推測時は「推測」と注記

## Commands

```bash
# リスト生成スクリプト実行（uv で依存を自動解決、環境を汚さない）
uv run --with openpyxl ./list/generate_sales_list.py
```

## Data Flow

- 中間データ: `sales_list_*.json` / `sales_list_*.csv`
- 最終出力: `sales_list_YYYYMMDD.{csv,xlsx,json}` (`./list/`)
- CSV は UTF-8 BOM (`utf-8-sig`) で出力（Excel文字化け防止）
- 既存ファイルは上書きせずタイムスタンプ付きで新規作成

## Setup for a New Product

新しいプロダクトに対応する場合は、以下の手順でセットアップする：

1. `rules/product.md` を編集 — サービス名・概要・価格帯・差別化ポイントを記載
2. `rules/target.md` を編集 — Must/Want条件、対象/除外地域、除外条件を定義
3. `rules/research.md` を編集 — 検索ソース・キーワード・優先順位を設定
4. `rules/output.md` を編集 — 収集項目・Tier定義・Excel仕様を調整
5. `docs/` にプロダクト資料（PDF/Word/画像等）を配置（任意）
6. エージェントを実行（エージェント自体の編集は不要）
