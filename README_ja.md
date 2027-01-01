<div align="center">

<img src="docs/brand/rushwind-tile.svg" width="120" alt="RushWind Shop">

# RushWind Shop

**グローバル市場向けのエンタープライズ多言語 EC プラットフォーム——Protobuf 契約駆動の Rust バックエンド + Vue 3 管理画面 + Nuxt ストアフロント**

[English](./README.md) | [中文](./README_cn.md) | **日本語**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.81+-DEA584?logo=rust)](https://www.rust-lang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.x-4FC08D?logo=vuedotjs)](https://vuejs.org/)
[![Nuxt](https://img.shields.io/badge/Nuxt-3.x-00DC82?logo=nuxt)](https://nuxt.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2463EB?logo=docker)](https://www.docker.com/)
[![last commit](https://img.shields.io/github/last-commit/tx7do/rushwind-shop?label=last%20commit&color=8A8A2E)](https://github.com/tx7do/rushwind-shop/commits)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-2EA043)](https://github.com/tx7do/rushwind-shop/pulls)
[![codecov](https://codecov.io/gh/tx7do/rushwind-shop/graph/badge.svg)](https://codecov.io/gh/tx7do/rushwind-shop)

</div>

---

## プロジェクト概要

RushWind Shop（疾風モール）は、海外市場（グローバル展開）向けのエンタープライズ級多言語 e コマースプラットフォームです。バックエンドは [RushWind](https://github.com/tx7do/rushwind)（Rust マイクロサービスフレームワーク）の上に立ち、**Protobuf-first（契約駆動）** のワークフローを採用します。管理画面フロントは Vue 3 + TypeScript、ストアフロントは Nuxt + Vue 3 です。

## ハイライト

- **契約駆動（Protobuf-first）**：インターフェース・データモデル・エラーコードは、すべて proto を単一の事実源とします。Rust 側では `rushwind-proto-build`（buf コンパイル）+ `rushwind-gen-http`（ルート／バインディング／trait／マウントの生成）が契約から HTTP フェースを直接生成し、tonic がドメインサービスの gRPC フェースを生成します
- **3 サービス BFF アーキテクチャ**：`admin` / `app` の薄いゲートウェイ + `core` の本体実装——ビジネスロジックとトランスポート層を分離します
- **RushWind フルセット組み立て**：authn-jwt + authn-gate（セッション検証）、authz-rbac、SeaORM ストレージ（ソフトデリート／キャッシュ／オブザーバビリティ・デコレータ）、Redis キャッシュ、apalis 非同期タスク、registry サービスディスカバリ、OpenTelemetry トレーシング、SSE プッシュ
- **broker エンジン抽象**：注文／在庫イベントは RushWind の 14 エンジン・メッセージ契約に乗ります。開発環境は memory、本番環境は設定一行で kafka/rabbitmq/… に切り替え
- **二面のフロントエンド**：管理画面（Vue 3 + Element Plus）とストアフロント（Nuxt）が同一リポジトリで共進化し、すべて同じ契約生成 TS クライアントで駆動します
- **本番 ready**：JWT 認証、RBAC 認可、Docker ワンコマンド配備

## 機能総覧

モール業務（`mall_*` ドメイン）：

- **商品センター**：商品 / SKU / カテゴリ / ブランド / 商品属性と属性値。すべて `zh-CN` / `en-US` の翻訳表を完全に携行します。レビューと返信（審査状態の遷移を含む）
- **取引チェーン**：カート → チェックアウト → 注文（合計金額はサーバ側で計算、クライアント側の金額は参考値）→ 支払い記録 → 発送 / 受領。注文ステートマシンは不正な遷移を拒否します（例：`支払済み → キャンセル済み` はそのまま拒否）
- **マーケティングとアフターセールス**：クーポンテンプレートと受け取り、プロモーション（特価 / 満額割引）、フラッシュセール、グループ購入、ポイント台帳、会員ランク、返金記録、インボイス、税率、送料テンプレート
- **在庫**：SKU 在庫と在庫操作台帳（注文時の減算、アラートルール）

ユーザー側：

- **アカウント**：登録（AES 暗号エンベロープ転送）、ログイン、パスワード変更、パスワード忘れ（メール認証コード）、TOTP 二段階認証（RFC 6238。機密は暗文で保存、チャレンジは原子的消費でリプレイ防止）
- **会員**：アドレス帳、お気に入り、会員ランク（累計消費で段位を判定）、ポイントチェックインと交換、サイト内メッセージセンター

プラットフォーム側：

- **権限**：マルチテナントの行レベル分離、ユーザー / ロール / 権限、ログインポリシー（IP / 地域のホワイトリスト／ブラックリスト）、ログイン監査
- **ガバナンス**：パラメータ設定、辞書、アクセスキー（AK/SK でマシン ID を取得、定数時間ダイジェスト比較）、プランパッケージとクォータ、非同期タスク、定期タスク
- **拡張**：スクリプトエンジン（Lua / JavaScript サンドボックス、TestRun + マウントポイント）、オブジェクトストレージ（S3 / MinIO、署名付きアップロード／ダウンロード、リクエストごとのバケット名による動的エンジン）、サーバー / Redis キャッシュ監視
- **AI アシスタント**：OpenAI 互換 Provider（クラウドモデルまたはローカル Ollama）、AI 対話（SSE ストリーミングを永続化）、商品コピー生成、NL2SQL データ問い合わせ（SELECT-only のフェンス + 行数上限）、AI エージェント（グラフ実行 + 人間の承認ゲート）、レビューインサイト要約、Token 使用量台帳

## 実装の境界

決済チャネルは現在内置のシミュレーションチャネルのみ（実ゲートウェイとの接続はなし）。EMAIL / SMS / WEBHOOK 通知チャネルは配信台帳の記録のみ（外部サービス事業者が必要）。ナレッジベースの意味検索は、embedding ランタイムが接続されるまでキーワードマッチングに縮退します。リポジトリ内の Unimplemented な面は、すべてエラーコードで正直に応答し、成功のふりはしません。

## 画面プレビュー

管理画面（Vue 3 + Element Plus、ダークテーマ）：

| ログイン（ブランド + 画像認証コード） | 分析ページ（リアルタイム指標 + 状態分布） |
| --- | --- |
| ![管理画面ログイン](docs/screenshots/admin-login.png) | ![分析ページ](docs/screenshots/admin-analytics.png) |
| **商品リスト（契約生成 TS クライアント駆動）** | |
| ![商品リスト](docs/screenshots/admin-products.png) | |

ストアフロント（Nuxt 3、多言語 + ダークテーマ）：

| ホーム（カテゴリナビ + おすすめ商品） | 商品グリッド | 商品詳細（規格 / レビューインサイト） |
| --- | --- | --- |
| ![ストアホーム](docs/screenshots/app-home.png) | ![商品グリッド](docs/screenshots/app-home-products.png) | ![商品詳細](docs/screenshots/app-product.png) |
| **カート（SKU 規格を同行）** | **チェックアウト（住所 + チャネル + クーポン）** | **注文一覧（全状態遷移）** |
| ![カート](docs/screenshots/app-cart.png) | ![チェックアウト](docs/screenshots/app-checkout.png) | ![注文一覧](docs/screenshots/app-orders.png) |

## システムアーキテクチャ

```
HTTP/REST リクエスト
  └─ admin-service  （管理ゲートウェイ BFF、REST:10600 / SSE:10601）
       └─ gRPC → core-service  （コア業務 + データの着地点）

app-service（ストアフロント ゲートウェイ BFF、REST:10700）──gRPC──→ core-service
core-service（gRPC、業務実装とデータアクセス）
```

| サービス | 役割 | DB アクセス |
|------|------|:---:|
| `app/admin/service` | 管理ゲートウェイ BFF（REST → gRPC 転送） | ❌ |
| `app/app/service` | ストアフロント ゲートウェイ BFF | ❌ |
| `app/core/service` | コア業務の実装（永続化、本物のロジック） | ✅ |

## 技術スタック

| 層 | 技術 |
|------|------|
| **バックエンドフレームワーク** | `Rust` · `RushWind` · `Protobuf / Buf` · `tonic (gRPC)` |
| **ORM** | `SeaORM` · `PostgreSQL` · `MySQL` |
| **ミドルウェア** | `Redis` · `SeaweedFS`（S3 互換オブジェクトストレージ）· `ElasticSearch / OpenSearch` · `etcd`（サービスディスカバリ） |
| **認証・認可** | `rushwind-authn-jwt`（JWT）· `rushwind-authn-gate`（セッション ホワイト／ブラックリスト）· `rushwind-authz-rbac` |
| **リアルタイム通信** | `SSE`（サーバープッシュ）· `apalis-postgres`（非同期タスク） |
| **メッセージキュー** | RushWind broker 契約（memory / kafka / rabbitmq / … 14 エンジン） |
| **分散** | `OpenTelemetry + Jaeger`（トレーシング） |
| **管理画面フロント** | `Vue 3` · `TypeScript` · `Vite` · `Element Plus` |
| **ストアフロント** | `Nuxt` · `Vue 3` · `TypeScript` · `Tailwind CSS` · `i18n` |
| **配備・運用** | `Docker` · `Docker Compose` |

## クイックスタート

### 環境要件

| ツール | バージョン |
|------|------|
| Rust | 1.81+（stable ツールチェーン） |
| buf | 1.50+（契約コンパイル、PATH 上） |
| Node.js | >= 20.10.0 |
| pnpm | >= 10.0.0 |
| Docker | 20.0+ |

> RushWind フレームワークはローカルパス依存（`../rushwind/crates/*`）で接続されています。ビルド前に、rushwind リポジトリが本リポジトリと同階層にあることを確認してください（または `backend/Cargo.toml` のパスを調整してください）。

### ミドルウェアの起動（推奨開発モード）

```bash
cd backend
docker compose -f docker-compose.libs.yaml up -d
```

### データベースの初期化（スキーマ + デモデータ）

```bash
createdb rushwind_shop   # または psql -c "CREATE DATABASE rushwind_shop"
psql -d rushwind_shop -f backend/sql/schema.sql
psql -d rushwind_shop -f backend/sql/postgresql-demo-data.sql
```

デモデータには、22 商品（122 SKU と中英翻訳を含む）、ブランド 6、カテゴリ 12、全状態をカバーする注文 27 件、クーポン / プロモーション / フラッシュセール / レビュー / サイト内メッセージなどの完全なスナップショットが含まれます。初回起動時、`core-service` は bootstrap（冪等）を自動実行します：テーブル作成、プラットフォーム管理者とナビゲーションツリーの種入れ。

### デモアカウント

| 画面 | アカウント | パスワード | 備考 |
|------|------|------|------|
| 管理画面 `:10300` | `admin` | `admin123` | プラットフォーム管理者（`sys:platform_admin`） |
| ストアフロント `:3000` | `suxiaotong` / `chenyi` / `heyutong` / `linzhiyuan` | `admin123` | デモ顧客（カート / 注文 / メッセージを事前投入済み） |

### バックエンドの起動

```bash
cd backend
cargo run -p core-service    # コア業務（gRPC）
cargo run -p admin-service   # 管理ゲートウェイ（REST :10600）
cargo run -p app-service     # ストアフロント ゲートウェイ（REST :10700）
```

### フロントエンドの起動

```bash
cd frontend/admin && pnpm install && pnpm dev    # 管理画面
cd frontend/app && pnpm install && pnpm dev      # ストアフロント
```

## リポジトリ構成

```
rushwind-shop/
├── backend/               # Rust ワークスペース
│   ├── api/               # proto 契約（buf ワークスペース、契約の単一事実源）
│   ├── crates/proto/      # 契約 crate：buf → prost/pbjson 型 + gen-http ルート面
│   ├── app/
│   │   ├── admin/service/ # 管理ゲートウェイ BFF
│   │   ├── app/service/   # ストアフロント ゲートウェイ BFF
│   │   └── core/service/  # コア業務（gRPC + SeaORM）
│   ├── pkg/               # 共有ライブラリ（ミドルウェア組み立て、エラーマッピング、設定）
│   └── sql/               # DB 初期化とデモデータ
├── frontend/              # フロントエンド（契約生成 TS クライアント駆動）
│   ├── admin/             # 管理画面（Vue 3 + Element Plus）
│   └── app/               # ストアフロント（Nuxt 3）
├── docs/                  # ドキュメントとブランド資産
└── frontend/*/deploy/     # フロントごとの nginx 配備設定
```

## ライセンス

[MIT](./LICENSE)

<div align="center">

**其疾如風。**——『孫子兵法』軍争篇

</div>
