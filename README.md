# Sales List Agent

営業リスト自動作成エージェント。Web検索でBtoB企業を調査・収集し、情報をリッチ化してCSV/Excel/JSONリストを出力するマルチエージェントシステム。

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) のエージェントチーム機能を利用。`rules/` と `docs/` を編集するだけで、任意のプロダクトの営業リスト作成に対応できる。

## Architecture

3つのエージェントがパイプラインで連携する:

```
sales-researcher → sales-list-enricher → sales-list-builder
   (調査・収集)      (情報リッチ化)        (統合・出力)
```

| Agent | 役割 | 主要ツール |
|-------|------|-----------|
| **sales-researcher** | ターゲット企業をWeb検索で調査・収集（30社以上） | WebSearch, WebFetch |
| **sales-list-enricher** | 担当者名・メール・SNS・ニュース等を付加 | WebSearch, WebFetch |
| **sales-list-builder** | データ統合・重複排除・品質チェック・ファイル出力 | Python (openpyxl) |

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [uv](https://docs.astral.sh/uv/)（Python依存の隔離実行に使用）

## Quick Start

```bash
# 1. リポジトリをクローン
git clone https://github.com/4-ner/sales-list-agent.git
cd sales-list-agent

# 2. エージェントチーム機能を有効化して Claude Code を起動
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude
```

## Project Structure

```
.
├── .claude/agents/          # エージェント定義（汎用・編集不要）
│   ├── sales-researcher.md
│   ├── sales-list-enricher.md
│   └── sales-list-builder.md
├── rules/                   # 条件・設定（プロダクトごとに編集）
│   ├── product.md              # サービス概要・バリュープロポジション
│   ├── target.md               # ターゲット条件（Must/Want/除外/地域）
│   ├── research.md             # リサーチソース・検索キーワード
│   └── output.md               # 収集項目・出力形式・Tier定義
├── docs/                    # プロダクト資料（PDF/Word/画像等）
├── list/                    # 出力先
└── CLAUDE.md                # Claude Code 用プロジェクト設定
```

## Customization

別のプロダクトの営業リストを作成する場合、**エージェント自体の編集は不要**。`rules/` 配下のファイルを編集するだけで対応できる。

### rules/product.md

サービスの基本情報を記載する。

```markdown
## サービス名
YourService

## 提供会社
株式会社Example

## サービス概要
BtoB向け〇〇管理SaaS...

## 価格帯
- 月額: 5万円〜
```

### rules/target.md

ターゲットとする企業の条件を定義する。

```markdown
## Must条件
1. BtoB向けIT関連事業
2. 自社プロダクトを保有
...

## 除外地域
- 東京23区
```

### rules/research.md

検索に使うソースとキーワードを設定する。

### rules/output.md

収集する項目、Tier定義、Excel出力仕様を調整する。

### docs/

プロダクト資料（PDF/Word/画像等）を配置すると、エージェントが参照する。

## Output

`./list/` に以下の3形式で出力される:

| 形式 | ファイル名 | 備考 |
|------|-----------|------|
| CSV | `sales_list_YYYYMMDD.csv` | UTF-8 BOM付き（Excel文字化け防止） |
| Excel | `sales_list_YYYYMMDD.xlsx` | Tier別色分け・サマリーシート付き |
| JSON | `sales_list_YYYYMMDD.json` | メタデータ付き |

## License

MIT
