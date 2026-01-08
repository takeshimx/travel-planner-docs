# 🌴 Travel Planner App（旅行プランナーアプリ）

現代的なWeb技術で構築された包括的な旅行計画・支出管理アプリケーション。旅行の管理、支出の追跡、予約の整理、旅費分析を一元管理できます。

[English README](./README.md)

## 🚀 技術スタック

### フロントエンド
- **React 18** with TypeScript
- **Vite** による高速開発と最適化されたビルド
- **React Router v7** によるナビゲーション
- **Tailwind CSS** によるレスポンシブUI設計
- **Framer Motion** によるスムーズなアニメーション
- **React Dropzone** によるファイルアップロード

### バックエンド
- **FastAPI** (Python) による REST API
- **Firebase Firestore** によるリアルタイムデータベース
- **Firebase Authentication** によるユーザー管理
- **Google BigQuery** による分析と履歴データ
- **Gmail API** による予約確認書の自動抽出
- **Google Gemini 2.5 Flash** によるAI分析
- **Firecrawl SDK** によるWebスクレイピング
- **Tavily Search API** によるホテル検索

## 🎯 主要機能

### 🗺️ 旅行管理
- **旅行の作成・整理**: 目的地、日程、予算を設定して旅行を計画
- **複数目的地対応**: 複雑な旅程の追跡
- **ステータス管理**: 予定・進行中・完了・キャンセル
- **予算計画**: 旅行予算の設定とモニタリング

### 💰 支出追跡
- **リアルタイム支出記録**: 移動中でもその場で支出を追加
- **カテゴリ管理**: 食事、交通、宿泊、アクティビティ、ショッピング、その他
- **通貨対応**: 複数通貨の追跡と自動換算
- **レシートアップロード**: 写真や書類の添付
- **予算モニタリング**: 旅行予算に対する支出の追跡

### 📧 自動予約管理
- **Gmail連携**: メールから予約確認書を自動抽出
  - フライト予約
  - ホテル予約
  - レンタカー
  - アクティビティ予約
- **AI駆動の解析**: 予約詳細の自動抽出
- **承認前レビューシステム**: 自動抽出された予約を承認前に確認・編集
- **手動入力**: 必要に応じて手動で予約を追加

### 🤖 AI搭載ホテル推奨システム（NEW）
- **Agentic AI実装**: LangChainなしで自律的な意思決定
- **マルチソースデータ統合**: Google Maps + Booking.comの評価を統合
- **フェイクレビュー検出**: 統計分析とAIによる信頼性スコアリング（4段階評価）
- **パーソナライズド推奨**: ユーザー好み（静かさ、清潔さ、立地、朝食、コスパ）に基づく分析
- **AI思考プロセス可視化**: エージェントの意思決定ステップを表示
- **Webスクレイピング**: Firecrawl SDKによる正確なBooking.comデータ取得
- **リアルタイム分析**: Gemini 2.5 Flashによる高速レビュー分析

### 📊 分析・インサイト
- **支出パターン**: カテゴリ、日付、旅行別の支出を可視化
- **予算 vs 実績**: 計画予算と実際の支出を比較
- **過去データ分析**: BigQueryによる過去旅行の分析
- **トレンド可視化**: インタラクティブなチャートとグラフ

### 🔐 セキュリティ & 認証
- **Firebase Authentication**: 安全なユーザー認証
- **メールホワイトリスト**: メールベースのアクセス制御
- **データプライバシー**: ユーザー固有のデータ分離
- **セキュアAPI**: 認証ミドルウェアで保護されたエンドポイント

## 🏗️ アーキテクチャ

```
フロントエンド (React + Vite)  バックエンド (FastAPI)      データベース
┌─────────────────┐          ┌──────────────────┐       ┌─────────────────────┐
│ - React/TypeScript│         │ - REST API       │       │ Firestore           │
│ - Vite Build    │          │ - Gmail API      │       │ - 旅行データ        │
│ - Tailwind CSS  │          │ - AI解析         │       │ - 支出データ        │
│ - 状態管理       │          │ - ビジネスロジック │       │ - 予約データ        │
└─────────────────┘          └──────────────────┘       └─────────────────────┘
        │                            │                            │
        └────────────────────────────┼────────────────────────────┘
                                     │
                         ┌──────────────────────┐
                         │ Google Cloud         │
                         │ - Firebase Auth      │
                         │ - BigQuery Analytics │
                         │ - Gmail API          │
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
│   │   │   ├── budget/        # 支出・予算コンポーネント
│   │   │   ├── timeline/      # タイムラインビュー
│   │   │   └── booking/       # 予約管理
│   │   ├── pages/             # ページコンポーネント
│   │   ├── hooks/             # カスタムReactフック
│   │   ├── services/          # APIクライアント
│   │   ├── types/             # TypeScript型定義
│   │   └── utils/             # ユーティリティ関数
│   └── package.json
│
├── backend/                     # FastAPI バックエンド
│   ├── app/
│   │   ├── main.py            # FastAPIアプリケーション
│   │   ├── models/            # Pydanticモデル
│   │   ├── routers/           # APIエンドポイント
│   │   ├── services/          # ビジネスロジック
│   │   │   ├── firebase.py   # Firestore操作
│   │   │   ├── gmail.py      # Gmail API連携
│   │   │   └── bigquery.py   # 分析クエリ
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
GOOGLE_CLOUD_PROJECT=your_gcp_project_id
BIGQUERY_DATASET=travel_analytics
FIREBASE_CREDENTIALS=./serviceAccountKey.json
GMAIL_CREDENTIALS=./credentials.json
```

## 📱 使用方法

1. **サインイン**: Googleアカウントで認証
2. **旅行の作成**: 目的地、日程、予算を設定
3. **支出の追跡**: 旅行中に支出を追加
4. **予約のインポート**: 予約確認メールを転送して詳細を自動抽出
5. **レビュー & 承認**: 保留セクションで自動抽出された予約を確認
6. **分析**: 支出パターンと予算遵守状況を表示

## 🔧 技術的ハイライト

### フロントエンドエンジニアリング
- **型安全性**: 厳密な型付けによる完全なTypeScript実装
- **モダンツーリング**: Viteによる超高速開発
- **レスポンシブデザイン**: Tailwind CSSによるモバイルファーストアプローチ
- **パフォーマンス**: 最適化されたビルドと遅延読み込み
- **アニメーション**: Framer Motionによるスムーズなトランジション

### バックエンドエンジニアリング
- **RESTful API**: 適切なHTTPメソッドによる構造化エンドポイント
- **データバリデーション**: リクエスト/レスポンスバリデーション用Pydanticモデル
- **Gmail連携**: OAuth2認証とメッセージ解析
- **AI解析**: 非構造化メールから構造化データを抽出
- **エラーハンドリング**: 包括的なエラーハンドリングとロギング

### データベース設計
- **Firestore コレクション**:
  - `trips`: 旅行メタデータと計画
  - `expenses`: リアルタイム支出追跡
  - `bookings`: 予約確認と詳細
  - `users`: ユーザープロファイルと設定
- **BigQuery テーブル**:
  - `historical_trips`: アーカイブされた旅行データ
  - `expense_analytics`: 集計された支出分析
  - `booking_patterns`: 旅行トレンド分析

## 🎯 実証されたスキル

- **フルスタック開発**: エンドツーエンドアプリケーション開発
- **現代的Web技術**: React、TypeScript、Vite、Tailwind CSS
- **バックエンド開発**: Python、FastAPI、RESTful API設計
- **クラウドサービス**: Firebase、Google Cloud Platform、BigQuery
- **メール連携**: Gmail API、OAuth2、自動解析
- **AI統合**: テキストからの構造化データ抽出
- **Agentic AI実装**: LangChainなしで自律的AIエージェント構築
- **マルチソースデータ統合**: 複数APIの統合と信頼性検証
- **Webスクレイピング**: Firecrawl SDKによる動的コンテンツ取得
- **統計分析**: NumPy/SciPyによるフェイクレビュー検出
- **データベース設計**: NoSQL（Firestore）とSQL（BigQuery）モデリング
- **API設計**: RESTfulアーキテクチャとドキュメンテーション
- **DevOps**: Dockerによるコンテナ化

## 📊 開発ステータス

詳細な実装ロードマップと進捗状況については [PROJECT_PLAN.md](./PROJECT_PLAN.md) をご覧ください。

### 現在のステータス
- ✅ フロントエンド基盤（React + Vite + Tailwind）
- ✅ バックエンド基盤（FastAPI + Firestore）
- ✅ Gmail連携と予約抽出
- ✅ 旅行管理
- ✅ 支出追跡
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

**注記**: このプロジェクトは、React 18、TypeScript、FastAPI、Firebase、BigQuery、Gmail API統合を含む現代的Web開発プラクティスを紹介しています。
