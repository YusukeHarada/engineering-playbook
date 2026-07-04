# CLAUDE.md

このリポジトリで作業する際のガイダンス。

## リポジトリの目的

組み込み開発チーム向けの開発プロセス・品質管理フレームワーク集（プレイブック）。コードは含まず、Markdownドキュメントで構成される。中心となるドキュメントは `docs/framework-guide.md`。

## 構成

- `README.md` — リポジトリ概要とドキュメント一覧
- `docs/framework-guide.md` — フレームワーク適用指針の本体（基本原則、階層別マップ、共通言語、トリガー早見表、KPI、展開ロードマップ）
- `docs/glossary.md` — 略語・用語集
- `.github/pull_request_template.md` — PRテンプレート（USDM形式で要求・理由を記述）
- `.github/workflows/markdown-lint.yml` — PR時のMarkdown Lint（markdownlint-cli2）

## 編集方針

- 本リポジトリはDocs-as-Codeの実践例そのものである。変更は必ずPull Requestベースで行い、差分レビューを経て取り込む。
- 用語・略語（USDM、FTA、KT法など）を追加する際は、初出箇所で正式名称・日本語訳を併記し、`docs/glossary.md` にも追記する。
- 階層分離（マネジメント層 / 現場実務層）の構造を崩さないこと。新規フレームワークを追加する場合は、どちらの層が主体となって使うかを明記してから該当セクションに追記する。
- 重要度・費用対効果の高いフレームワークには「★」を付与する慣例に従う。
- ドキュメントの大幅な構成変更（章立ての変更など）は、事前にユーザーに確認してから行う。
- KPI（`docs/framework-guide.md` の効果測定指標）の目標値はTBDのまま運用開始し、四半期棚卸しで実測値に基づき更新する。
