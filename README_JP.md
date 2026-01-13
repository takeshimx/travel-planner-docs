# 🌴 Travel Planner App（旅行プランナーアプリ）

現代的なWeb技術で構築された包括的な旅行計画・支出管理アプリケーション。旅行の管理、BigQuery統合による支出追跡、予約の整理、旅費分析を一元管理でき、美しいダークモードUIを備えています。

[English README](./README.md)

## 🚀 技術スタック

### フロントエンド
- **React 18** with TypeScript
- **Vite** による高速開発と最適化されたビルド
- **React Router v7** によるナビゲーション
- **Tailwind CSS** によるレスポンシブUI設計（ダークモード対応）
- **Framer Motion** によるスムーズなアニメーション
- **React Dropzone** によるファイルアップロード

### バックエンド
- **FastAPI** (Python) による REST API
- **Firebase Firestore** によるリアルタイムデータベース
- **Firebase Authentication** によるユーザー管理
- **Google BigQuery** による分析とクロスプロジェクト経費データ
- **Gmail API** による予約確認書の自動抽出
- **Google Gemini 2.5 Flash** によるAI分析
- **Firecrawl SDK** によるWebスクレイピング
- **Tavily Search API** によるホテル検索

## 🎯 主要機能

### 🗺️ 旅行管理
- **旅行の作成・整理**: 目的地、日程、予算を設定して旅行を計画
- **複数目的地対応**: 複雑な旅程の追跡
- **ステータス管理**: 計画中・進行中・完了・キャンセル
- **予算計画**: 旅行予算の設定とモニタリング
- **Googleスプレッドシートインポート**: スプレッドシートから一括旅行インポート

### 💰 BigQuery経費統合（NEW）
- **クロスプロジェクトデータアクセス**: 別プロジェクト（Finance app）のBigQueryから経費データを取得
- **リアルタイム経費表示**: `project-2b-cbs.cbs_data.travel_expenses` からの経費表示
- **経費サマリーダッシュボード**: 
  - カテゴリ別内訳付き合計経費
  - 支出カテゴリの視覚的プログレスバー
  - 日付範囲フィルタリング
- **日毎の食費追跡**: B&O -F&D経費専用の可視化
  - バーチャート付き日別内訳
  - 合計と平均の計算
- **詳細経費テーブル**: 
  - 日付でソート可能（最新順）
  - 複数通貨対応（JPY、現地通貨）
  - 支払方法追跡
  - サブカテゴリベースの分類
- **ダークモードUI**: 鮮やかなグラデーション付きスタイリッシュなダークテーマ

### 📧 自動予約管理
- **Gmail連携**: メールから予約確認書を自動抽出
  - フライト予約
  - ホテル予約
  - レンタカー
  - アクティビティ予約
- **AI駆動の解析**: 予約詳細の自動抽出
- **承認前レビューシステム**: 自動抽出された予約を承認前に確認・編集
- **手動入力**: 必要に応じて手動で予約を追加
- **タイムラインビュー**: 全予約の視覚的タイムライン

### 🤖 AI搭載ホテル推奨システム
- **Agentic AI実装**: LangChainなしで自律的な意思決定
- **マルチソースデータ統合**: Google Maps + Booking.comの評価を統合
- **フェイクレビュー検出**: 統計分析とAIによる信頼性スコアリング（4段階評価）
- **パーソナライズド推奨**: ユーザー好み（静かさ、清潔さ、立地、朝食、コスパ）に基づく分析
- **AI思考プロセス可視化**: エージェントの意思決定ステップを表示
- **Webスクレイピング**: Firecrawl SDKによる正確なBooking.comデータ取得
- **リアルタイム分析**: Gemini 2.5 Flashによる高速レビュー分析

### 📊 分析・インサイト
- **BigQuery統合**: プロジェクト横断の過去経費分析
- **支出パターン**: カテゴリ、日付、旅行別の支出を可視化
- **予算 vs 実績**: 計画予算と実際の支出を比較
- **カテゴリ内訳**: 詳細なサブカテゴリ分析
- **トレンド可視化**: インタラクティブなチャートとグラフ

### 🎨 モダンUI/UX
- **ダークモードデザイン**: アプリ全体の美しいダークテーマ
- **レスポンシブレイアウト**: Tailwind CSSによるモバイルファースト設計
- **スムーズアニメーション**: Framer Motionによる心地よいインタラクション
- **折りたたみセクション**: 展開可能なカテゴリ内訳
- **英語インターフェース**: 完全な英語言語サポート

### 🔐 セキュリティ & 認証
- **Firebase Authentication**: 安全なユーザー認証
- **メールホワイトリスト**: メールベースのアクセス制御
- **データプライバシー**: ユーザー固有のデータ分離
- **セキュアAPI**: 認証ミドルウェアで保護されたエンドポイント
- **クロスプロジェクトIAM**: 適切なBigQuery権限設定

## 🏗️ アーキテクチャ

```
フロントエンド (React + Vite)  バックエンド (FastAPI)      データベース
┌─────────────────┐          ┌──────────────────┐       ┌─────────────────────┐
│ - React/TypeScript│         │ - REST API       │       │ Firestore           │
│ - Vite Build    │          │ - Gmail API      │       │ - 旅行データ        │
│ - Tailwind CSS  │          │ - AI解析         │       │ - 支出データ        │
│ - ダークモード   │          │ - BigQuery API   │       │ - 予約データ        │
└─────────────────┘          └──────────────────┘       └─────────────────────┘
        │                            │                            │
        └────────────────────────────┼────────────────────────────┘
                                     │
                         ┌──────────────────────┐
                         │ Google Cloud         │
                         │ - Firebase Auth      │
                         │ - BigQuery (2プロジェクト)│
                         │   * Travel App       │
                         │   * Finance App      │
                         │ - Gmail API          │
                         │ - Gemini AI          │
                         └──────────────────────┘
```

## 📁 プロジェクト構造

```
travel-planner-app/
├── frontend/                    # React フロントエンド
│   ├── src/
│   │   ├── components/         # 再利用可能なコンポーネント
│   │   │   ├── common/        # ボタン、カード、モーダル
│   │   │   ├── trip/          # 旅行関連コンポーネント
│   │   │   ├── expense/       # BigQuery経費コンポーネント
│   │   │   │   ├── BQExpenseSummaryCard.tsx
│   │   │   │   ├── BQExpenseTable.tsx
│   │   │   │   └── DailyFoodExpensesCard.tsx
│   │   │   ├── timeline/      # タイムラインビュー
│   │   │   ├── booking/       # 予約管理
│   │   │   └── hotel/         # AIホテル推奨
│   │   ├── pages/             # ページコンポーネント
│   │   │   ├── Dashboard.tsx
│   │   │   ├── TripExpensesPage.tsx
│   │   │   └── BookingManager.tsx
│   │   ├── hooks/             # カスタムReactフック
│   │   │   └── useBQExpenses.ts
│   │   ├── services/          # APIクライアント
│   │   │   ├── api.ts
│   │   │   └── expenseService.ts
│   │   ├── types/             # TypeScript型定義
│   │   │   └── expense.ts
│   │   └── utils/             # ユーティリティ関数
│   └── package.json
│
├── backend/                     # FastAPI バックエンド
│   ├── app/
│   │   ├── main.py            # FastAPIアプリケーション
│   │   ├── core/
│   │   │   └── config.py      # BigQuery設定
│   │   ├── schemas/           # Pydanticモデル
│   │   │   └── expense.py     # BigQuery経費スキーマ
│   │   ├── api/
│   │   │   └── endpoints/
│   │   │       └── expenses_endpoints.py
│   │   ├── services/          # ビジネスロジック
│   │   │   ├── firebase.py   # Firestore操作
│   │   │   ├── gmail.py      # Gmail API連携
│   │   │   ├── bigquery_service.py
│   │   │   ├── expense_service.py  # BigQuery経費クエリ
│   │   │   ├── hotel_agent.py      # Agentic AIコア
│   │   │   ├── gemini_service.py   # AI分析
│   │   │   ├── firecrawl_service.py # Webスクレイピング
│   │   │   └── fake_review_detector.py
│   │   └── utils/             # ヘルパー関数
│   ├── requirements.txt
│   └── Dockerfile
│
└── PROJECT_PLAN.md             # 完全な実装ガイド
```

## 🛠️ インストール & セットアップ

### 前提条件
- Node.js 18+
- Python 3.9+
- Firestore と Authentication が有効化された Firebase プロジェクト
- BigQuery と Gmail API が有効化された Google Cloud プロジェクト
- **2つのGCPプロジェクト**（推奨）:
  - Travel Planner Appプロジェクト
  - Finance Appプロジェクト（経費データ用）
- APIキー: Google Maps、Gemini、Tavily、Firecrawl

### フロントエンドセットアップ

```bash
cd frontend
npm install
npm run dev
```

フロントエンドは `http://localhost:5173` で利用可能になります

### バックエンドセットアップ

```bash
cd backend

# 仮想環境の作成
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 依存関係のインストール
pip install -r requirements.txt

# 環境変数の設定
cp .env.example .env
# .env ファイルを編集して認証情報を設定

# 開発サーバーの起動
uvicorn app.main:app --reload --port 8000
```

バックエンドAPIは `http://localhost:8000` で利用可能になります

### BigQueryセットアップ

1. **Finance Appプロジェクト** (`project-2b-cbs`):
   - データセット作成: `cbs_data`
   - テーブル作成: `travel_expenses` スキーマ:
     ```
     travel_expense_id, transaction_id, travel_id, travel_title,
     expense_date, item_name, item_category, item_subcategory,
     price_jpy, local_currency, local_price, payment_method,
     payment_provider, notes, created_at, updated_at
     ```

2. **Travel Appプロジェクト**:
   - Finance Appのサービスアカウントに権限付与:
     - `BigQuery Data Viewer`
     - `BigQuery Job User`

### Gmail OAuth セットアップ

1. **Web OAuth クライアントの作成** (Google Cloud Console):
   - APIs & Services → 認証情報 に移動
   - 「認証情報を作成」→「OAuth 2.0 クライアント ID」をクリック
   - アプリケーションの種類: **ウェブ アプリケーション**
   - 名前: `Travel Planner Web Client`
   - 承認済みの JavaScript 生成元:
     ```
     http://localhost:5173
     https://your-frontend-url.run.app
     ```
   - 承認済みのリダイレクト URI:
     ```
     http://localhost:5173
     https://your-frontend-url.run.app
     ```
   - 認証情報JSONをダウンロード

2. **Secret Manager に認証情報を保存**:
   ```bash
   # Web OAuth認証情報をSecret Managerにアップロード
   gcloud secrets create GOOGLE_OAUTH_CREDENTIALS \
     --data-file=web_client_credentials.json \
     --project=your-project-id
   
   # Cloud Runサービスアカウントにアクセス権限を付与
   gcloud secrets add-iam-policy-binding GOOGLE_OAUTH_CREDENTIALS \
     --member="serviceAccount:your-service-account@your-project.iam.gserviceaccount.com" \
     --role="roles/secretmanager.secretAccessor" \
     --project=your-project-id
   ```

3. **Gmail API の有効化**:
   - APIs & Services → ライブラリ に移動
   - 「Gmail API」を検索して有効化

4. **ユーザー認証フロー**:
   - ユーザーがアプリ内の「📧 Gmailと連携」ボタンをクリック
   - OAuth同意画面が表示される
   - 認証後、トークンがFirestoreの `gmail_tokens` コレクションに保存される
   - その後、Gmailから予約を同期可能になる

### 環境変数

#### フロントエンド (.env)
```env
VITE_API_URL=http://localhost:8000
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
```

#### バックエンド (.env)
```env
# Travel Appプロジェクト
GOOGLE_CLOUD_PROJECT=your_travel_app_project_id
FIREBASE_CREDENTIALS=./serviceAccountKey.json

# Finance Appプロジェクト（BigQuery経費用）
FINANCE_PROJECT_ID=project-2b-cbs
BIGQUERY_DATASET=cbs_data
BIGQUERY_TABLE=travel_expenses

# APIs
GMAIL_CREDENTIALS=./credentials.json
GEMINI_API_KEY=your_gemini_api_key
FIRECRAWL_API_KEY=your_firecrawl_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## 📱 使用方法

1. **サインイン**: Googleアカウントで認証
2. **旅行の作成**: 目的地、日程、予算を設定
3. **経費の表示**: 任意の旅行カードの「Expenses」ボタンをクリック
   - カテゴリ内訳付き経費サマリーを表示
   - 日毎の食費（B&O -F&D）を表示
   - 詳細な経費テーブルを閲覧
4. **予約のインポート**: 予約確認メールを転送して詳細を自動抽出
5. **ホテル検索**: AI搭載ホテル推奨を使用
6. **レビュー & 承認**: 保留セクションで自動抽出された予約を確認
7. **分析**: 支出パターンと予算遵守状況を表示

## 🔧 技術的ハイライト

### フロントエンドエンジニアリング
- **型安全性**: 厳密な型付けによる完全なTypeScript実装
- **モダンツーリング**: Viteによる超高速開発
- **レスポンシブデザイン**: Tailwind CSSによるモバイルファーストアプローチ
- **ダークモード**: 鮮やかなグラデーション付き一貫したダークテーマ
- **パフォーマンス**: 最適化されたビルドと遅延読み込み
- **アニメーション**: Framer Motionによるスムーズなトランジション
- **エラーハンドリング**: 空レスポンス（204 No Content）の適切な処理

### バックエンドエンジニアリング
- **RESTful API**: 適切なHTTPメソッドによる構造化エンドポイント
- **ルート優先順位**: 汎用パラメータルートの前に特定ルート
- **データバリデーション**: リクエスト/レスポンスバリデーション用Pydanticモデル
- **クロスプロジェクトBigQuery**: 別GCPプロジェクトからのデータクエリ
- **Gmail連携**: OAuth2認証とメッセージ解析
- **AI解析**: 非構造化メールから構造化データを抽出
- **Agentic AI**: LangChainなしで自律的ホテル分析
- **エラーハンドリング**: 包括的なエラーハンドリングとロギング

### データベース設計
- **Firestore コレクション**:
  - `trips`: 旅行メタデータと計画
  - `expenses`: リアルタイム支出追跡（非推奨、BigQuery使用）
  - `bookings`: 予約確認と詳細
  - `users`: ユーザープロファイルと設定
- **BigQuery テーブル**（Finance App）:
  - `travel_expenses`: サブカテゴリ付き詳細経費記録
  - `travel_id`で旅行にリンク
  - 複数通貨対応
  - 支払方法追跡

## 🎯 実証されたスキル

- **フルスタック開発**: エンドツーエンドアプリケーション開発
- **現代的Web技術**: React、TypeScript、Vite、Tailwind CSS
- **バックエンド開発**: Python、FastAPI、RESTful API設計
- **クラウドサービス**: Firebase、Google Cloud Platform、BigQuery
- **クロスプロジェクト統合**: マルチプロジェクトGCPアーキテクチャ
- **メール連携**: Gmail API、OAuth2、自動解析
- **AI統合**: テキストからの構造化データ抽出
- **Agentic AI実装**: LangChainなしで自律的AIエージェント構築
- **マルチソースデータ統合**: 複数APIの統合と信頼性検証
- **Webスクレイピング**: Firecrawl SDKによる動的コンテンツ取得
- **統計分析**: NumPy/SciPyによるフェイクレビュー検出
- **データベース設計**: NoSQL（Firestore）とSQL（BigQuery）モデリング
- **API設計**: RESTfulアーキテクチャとドキュメンテーション
- **UI/UXデザイン**: ダークモード、レスポンシブデザイン、スムーズアニメーション
- **DevOps**: Dockerによるコンテナ化

## 📊 開発ステータス

詳細な実装ロードマップと進捗状況については [PROJECT_PLAN.md](./PROJECT_PLAN.md) をご覧ください。

### 現在のステータス
- ✅ フロントエンド基盤（React + Vite + Tailwind）
- ✅ バックエンド基盤（FastAPI + Firestore）
- ✅ Gmail連携と予約抽出
- ✅ 旅行管理
- ✅ **BigQuery経費統合**（クロスプロジェクトデータアクセス）
- ✅ **ダークモードUI**（全ページ統一テーマ）
- ✅ **英語言語サポート**（完全な国際化）
- ✅ AI搭載ホテル推奨システム（Agentic AI実装）
- 🚧 分析ダッシュボード
- 📋 デプロイメントパイプライン

## 🚀 デプロイメント

### フロントエンド（Firebase Hosting）
```bash
cd frontend
npm run build
firebase deploy --only hosting
```

### バックエンド（Cloud Run）
```bash
cd backend
gcloud run deploy travel-planner-api \
  --source . \
  --region asia-northeast1 \
  --allow-unauthenticated
```

## 📝 ライセンス

これは、フルスタック開発能力、クラウド統合、現代的Web開発のベストプラクティスを実証するために開発された個人プロジェクトです。

---

**注記**: このプロジェクトは、React 18、TypeScript、FastAPI、Firebase、クロスプロジェクトBigQuery統合、Gmail API統合、Agentic AI実装、美しいダークモードUIデザインを含む現代的Web開発プラクティスを紹介しています。
