# 不動産相場可視化アプリ

駅 × 条件（面積帯 / 築年帯 / 物件種別）で、㎡単価中央値の推移を可視化するアプリケーション。

2つの駅を選択し、同じ物件条件における相場推移を比較することもできます。

## 概要

不動産価格の「なんとなく高い・安い」ではなく、**データに基づいた相場の把握**を目的としたアプリです。

駅単位で不動産価格を集計し、物件条件ごとに分析することで、以下の情報を把握できます。

- 相場の上昇・下降
- 条件別の価格差
- 駅ごとの相場の違い
- 市場の傾向

また、基準駅と比較駅を選択し、同じ物件条件で㎡単価中央値の推移を比較できます。

---

## 特徴

- 駅単位での不動産価格分析
- 2駅の㎡単価中央値の推移を比較する機能
- 面積帯・築年帯によるセグメント分析
- URLクエリと連動した条件指定UI
- SSRによる相場推移表示
- Rechartsを用いた相場推移グラフ
- p25 / median / p75 の可視化
- 生データと集計データの分離設計
- 再集計可能な構造による拡張性

---

## 技術スタック

### Backend

- Laravel 12
- PostgreSQL

### Frontend

- Next.js App Router
- TypeScript
- Tailwind CSS
- Recharts

### Infrastructure

- Docker
- Nginx

### Development

- Xdebug
- Bruno

### CI

- GitHub Actions

#### 自動実行内容

Frontend

- `npm run lint`
- `npm run typecheck`

Backend

- `php artisan test`

---

## 現在のステータス

**Phase1 完了**

### Phase1で実装した機能

#### 開発環境・CI

- Dockerによるローカル環境構築
- Xdebugによるデバッグ環境構築
- GitHub ActionsによるCI構築（Frontend lint・typecheck、Backendテスト）

#### Backend

- 駅・物件・価格履歴・月次相場集計テーブルの設計・実装
- 物件価格から㎡単価を自動計算する処理
- 月次相場集計コマンド
- 床面積帯・築年帯による相場集計
- 集計済み相場データ取得API
- APIの任意フィルタ（`floor_area_band`・`built_year_band`）
- 駅一覧取得API
- Unitテスト
- Featureテスト

#### Frontend

- Next.js + TypeScriptによるフロントエンド実装
- 駅・物件種別・面積帯・築年帯の条件指定UI
- URLクエリと連動した状態管理（検索条件・比較駅）
- SSRによるデータ取得
- Rechartsによる相場推移グラフ表示
- Tooltipによる詳細表示
- 比較駅の選択UI
- 2駅の相場推移を重ねて表示する比較グラフ
- レスポンシブ対応
- データ0件時UI

---

## API例

### リクエスト

```http
GET /api/market-price-series?station_id=1&property_type=mansion&floor_area_band=50_70
```

### レスポンス

```json
{
  "data": [
    {
      "target_month": "2025-01",
      "floor_area_band": "50_70",
      "built_year_band": "11_20",
      "median_price_per_sqm": 820000,
      "p25_price_per_sqm": 760000,
      "p75_price_per_sqm": 900000,
      "sample_count": 18
    }
  ]
}
```

※ レスポンスはサンプルデータです。

---

## 画面イメージ

### 単一駅の相場分析

駅・物件種別・面積帯・築年帯を指定し、㎡単価の中央値・p25・p75の推移を確認できます。

![単一駅の相場推移グラフ](docs/images/top.png)

### 駅比較

基準駅と比較駅を選択し、同じ物件条件における2駅の㎡単価中央値の推移を比較できます。

グラフ上では2駅の推移を重ねて表示し、ツールチップで各駅の中央値を確認できます。

![駅比較グラフ](docs/images/station-comparison.png)

---

## 設計のポイント

### 生データと集計データの分離

#### 生データ

- `properties`
- `property_price_observations`

#### 集計データ

- `market_price_series`

これにより、以下を実現しています。

- 集計ロジックの変更に対応しやすい構造
- 集計データの再生成
- APIリクエスト時の集計処理を削減

### URLクエリと連動した状態管理

基準駅・比較駅・物件条件をURLクエリパラメータで管理しています。

主なパラメータは以下のとおりです。

| パラメータ | 内容 |
|---|---|
| `station_id` | 基準駅 |
| `compare_station_id` | 比較駅 |
| `property_type` | 物件種別 |
| `floor_area_band` | 面積帯 |
| `built_year_band` | 築年帯 |

例えば、以下のURLで分析条件を指定できます。

```text
/?station_id=6&compare_station_id=7&property_type=mansion&floor_area_band=50_70&built_year_band=6_10
```

URLクエリと画面の選択状態を連動させることで、条件を指定したURLの共有や、ページの再読み込み時の条件復元を可能にしています。

また、SSRによってURLクエリに応じた相場推移データを取得し、画面に表示しています。

---

## 開発における工夫

本開発では、ChatGPTやCodexなどのAIツールを活用し、設計検討やコードレビューの補助として利用しています。

ただし、AIの出力をそのまま採用するのではなく、仕様との整合性や影響範囲を自身で検証し、理解した上で実装に反映することを意識しています。

特に帯分けロジックやAPI設計においては、テストコードやレビューを通じて妥当性を確認しながら改善を行いました。

AIを単なるコード生成ツールとしてではなく、「レビュー・設計補助」として活用することで、品質と理解の両立を図っています。

---

## ER図

```mermaid
erDiagram

    stations {
        bigint id
        string line_name
        string station_name
        string display_name
    }

    properties {
        bigint id
        bigint station_id
        string property_type
        decimal floor_area_sqm
        smallint built_year
        smallint walk_minutes
        string building_structure
        boolean has_parking
        boolean is_new_build
        integer management_fee_yen
    }

    property_price_observations {
        bigint id
        bigint property_id
        date observed_on
        bigint price_yen
        decimal price_per_sqm
    }

    market_price_series {
        bigint id
        bigint station_id
        string property_type
        string floor_area_band
        string built_year_band
        date target_month
        integer median_price_per_sqm
        integer p25_price_per_sqm
        integer p75_price_per_sqm
        integer sample_count
    }

    stations ||--o{ properties : has
    properties ||--o{ property_price_observations : has
    stations ||--o{ market_price_series : has
```

---

## 今後の予定

- エリア別分析機能
- エリア比較機能
- モバイルUI改善
- デプロイ環境構築
- CD（自動デプロイ）導入

---

## 補足

Docker ComposeのDB接続情報は、プロジェクト直下の `.env` から読み込みます。

DB名・ユーザー名・パスワードは必須の環境変数として管理し、設定されていない場合はDocker Composeの設定検証時や起動時にエラーとなります。

`.env` はGitの管理対象から除外しています。
