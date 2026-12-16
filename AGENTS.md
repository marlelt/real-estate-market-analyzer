# real-estate-market-analyzer の作業手順

このリポジトリは、駅・物件条件ごとに月次の不動産相場を集計し、推移を比較するアプリを管理する。
[README](README.md) に構成と実行方法、[要件定義](docs/requirements.md) と [DB設計](docs/db-design.md) に設計の前提がある。

- `backend/` は PHP・Laravel 12 と PostgreSQL を使い、相場の集計と API を担当する。
- `frontend/` は Next.js 16（App Router）・React・TypeScript・Tailwind CSS・Recharts を使う。
- 開発環境は Docker Compose で構成する。

## 作業開始時

共通ルールの正本は [marlelt/ai-development-common の main](https://github.com/marlelt/ai-development-common/tree/main)。
ChatGPT は GitHub 連携から正本を、Codex はこのリポジトリのルートから見た
`../../ai-development-common/` のローカルクローンを参照する。以下の共通文書のパスはそのクローンを基準とする。

1. 対象 Issue の目的・完了条件・対象外・依存関係、引き継ぎ、[開発ルール](docs/development-rules.md) と作業ツリーを確認する。
2. 共通クローンの HEAD と GitHub 上の正本の最新コミット ID を照合し、作業ツリーも確認する。未コミット・未承認の変更は基準に含めず、自動で上書きしない。
3. 共通の `foundation.md` と `workflow.md` 第5節・第27.1節を読み、作業に応じて `prompts.md`、`review-checklist.md`、`knowledge/` の関連箇所を確認する。既存の決定や知見は、現在のコード・設定と適用条件を照合して再利用する。
4. 実装方針の提案・実装・レビューの前に、共通の `coding-standards/common.md`、該当する言語固有規約があれば `coding-standards/languages/` の該当文書、[プロジェクト固有規約](docs/ai-development/coding-standards.md) を順に確認する。

取得不能・版の不一致・一致未確認の場合は、対象文書、理由、確認できた版を報告し、
[共通 workflow.md 第27.1節](https://github.com/marlelt/ai-development-common/blob/main/workflow.md#271-リポジトリ側のai開発基盤)
に従って、影響する判断・実装・レビューを保留する。正本を取得できず旧版を使う場合は、版と作業範囲について人間の承認を得る。

## 作業範囲と確認

- この指示はリポジトリ全体に適用する。`frontend/` では [frontend/AGENTS.md](frontend/AGENTS.md) も適用し、コードを書く前に `frontend/node_modules/next/dist/docs/` の該当ガイドを読む。[frontend/CLAUDE.md](frontend/CLAUDE.md) の `@AGENTS.md` は同じディレクトリの指示を参照する。
- Issue の範囲に変更を絞る。既存の設計・運用の変更や共通 MUST との矛盾は、理由と影響を報告し、人間の判断まで該当作業を保留する。
- 変更に応じて [CI](.github/workflows/ci.yml) の確認項目を参照する。バックエンドでは `backend/` で `php artisan test`、フロントエンドでは `frontend/` で `npm run lint` と `npm run typecheck` を使う。文書変更ではリンク先と既存指示との整合性を確認する。
- 差分、実施した確認と結果、未確認事項を報告する。コミット・push・PR は [開発ルール](docs/development-rules.md) に従う。
