# セキュアチャット - エンタープライズレベルのリアルタイムメッセージングアプリケーション

![セキュアチャット](https://img.shields.io/badge/Security-Enterprise%20Level-green)
![React](https://img.shields.io/badge/React-19-blue)
![Flask](https://img.shields.io/badge/Flask-Latest-red)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-yellow)

## 📋 目次

- [概要](#概要)
- [主要機能](#主要機能)
- [セキュリティ機能](#セキュリティ機能)
- [技術スタック](#技術スタック)
- [プロジェクト構造](#プロジェクト構造)
- [クイックスタート](#クイックスタート)
- [詳細セットアップ](#詳細セットアップ)
- [ファイル構造と役割](#ファイル構造と役割)
- [API仕様](#api仕様)
- [セキュリティ設定](#セキュリティ設定)
- [デプロイメント](#デプロイメント)
- [トラブルシューティング](#トラブルシューティング)
- [開発ガイド](#開発ガイド)
- [ライセンス](#ライセンス)

## 🚀 概要

セキュアチャットは、LINE、Instagram DMのようなモダンなメッセージングアプリケーションのセキュリティ機能を参考に開発された、エンタープライズレベルのリアルタイムチャットアプリケーションです。現代的なセキュリティ要件を満たし、企業内コミュニケーションや顧客サポートシステムとして活用できる高度なセキュリティ機能を提供します。

### 🎯 開発目標

- **エンタープライズセキュリティ**: 企業レベルのセキュリティ要件を満たす
- **リアルタイム通信**: 遅延のないスムーズなメッセージング体験
- **スケーラビリティ**: 大規模ユーザーベースに対応可能な設計
- **使いやすさ**: 直感的で現代的なユーザーインターフェース
- **拡張性**: 将来的な機能追加に対応できる柔軟なアーキテクチャ

## ✨ 主要機能

### 💬 チャット機能
- **リアルタイムメッセージング**: Socket.IOによる即座のメッセージ配信
- **ルーム管理**: プライベート・パブリックルームの作成と管理
- **タイピングインジケーター**: リアルタイムの入力状態表示
- **オンラインステータス**: ユーザーのオンライン/オフライン状態表示
- **メッセージ履歴**: 過去のメッセージの保存と検索
- **メッセージ編集・削除**: 送信後のメッセージ修正機能

### 👥 ユーザー管理
- **ユーザー登録・認証**: 強力なパスワード要件による安全な登録
- **プロフィール管理**: ユーザー情報の編集と管理
- **アカウント設定**: パスワード変更、セキュリティ設定
- **ユーザー検索**: 他のユーザーの検索と友達追加

### 🎨 ユーザーインターフェース
- **レスポンシブデザイン**: デスクトップ・タブレット・モバイル対応
- **ダークモード対応**: 目に優しいダークテーマ
- **カスタマイズ可能**: テーマカラーとレイアウトの調整
- **アクセシビリティ**: スクリーンリーダー対応とキーボードナビゲーション



## 🔒 セキュリティ機能

セキュアチャットは、ユーザーのプライバシーとデータの安全性を最優先に設計されています。以下のセキュリティ機能が実装されています。

### 1. 認証・認可システム

- **JWT（JSON Web Token）認証**: 
  - アクセストークンとリフレッシュトークンを組み合わせることで、セッションの安全性を高めています。アクセストークンは短期間で失効し、リフレッシュトークンを用いて新しいアクセストークンを取得します。これにより、アクセストークンが漏洩した場合のリスクを最小限に抑えます。
  - トークンはHTTP Only Cookieに保存され、XSS攻撃からの保護を強化しています。

- **パスワードハッシュ化**: 
  - ユーザーのパスワードは、業界標準の強力なハッシュアルゴリズムである`bcrypt`を使用してハッシュ化され、データベースに保存されます。ソルトが自動的に生成され、レインボーテーブル攻撃に対する耐性があります。
  - パスワードは一方向のハッシュ化が行われるため、データベース管理者でさえも元のパスワードを知ることはできません。

- **パスワード強度要件**: 
  - ユーザー登録時には、以下の要件を満たす強力なパスワードが必須です。
    - 8文字以上
    - 大文字を1文字以上含む
    - 小文字を1文字以上含む
    - 数字を1文字以上含む
    - 特殊文字（例: `!@#$%^&*()`）を1文字以上含む
  - これにより、ブルートフォース攻撃や辞書攻撃に対する耐性を高めています。

- **2段階認証（2FA）**: 
  - TOTP（Time-based One-Time Password）をサポートしており、Google Authenticatorなどの認証アプリと連携可能です。ユーザーはパスワードに加えて、一定時間で変化するワンタイムパスワードを入力することで、アカウントのセキュリティをさらに強化できます。
  - 2FAのセットアップにはQRコードが生成され、ユーザーは簡単に設定できます。

### 2. アクセス制御と不正アクセス対策

- **ログイン試行制限**: 
  - 連続してログインに失敗した場合、アカウントが一時的にロックされます。これにより、ブルートフォース攻撃やクレデンシャルスタッフィング攻撃を防ぎます。
  - ロック期間は設定可能で、不正なログイン試行の頻度に応じて調整できます。

- **セッション管理**: 
  - 各ユーザーセッションは厳密に管理され、不正なセッションハイジャックを防ぐための対策が講じられています。
  - 一定期間の非アクティブ状態が続くと、自動的にセッションが終了し、再認証が求められます。

- **権限ベースアクセス**: 
  - 各チャットルームにはアクセス権限が設定されており、許可されたユーザーのみが参加・メッセージ送信できます。これにより、機密性の高い情報の漏洩を防ぎます。
  - 管理者権限を持つユーザーは、ルームの作成・削除、ユーザーの管理など、より広範な操作が可能です。

### 3. データ保護とプライバシー

- **メッセージ暗号化**: 
  - 送信されるメッセージは、データベースに保存される前に暗号化されます。これにより、データベースが不正にアクセスされた場合でも、メッセージの内容が保護されます。
  - 暗号化にはAES-256などの強力な対称鍵暗号方式が使用されます。

- **入力検証とサニタイズ**: 
  - ユーザーからの全ての入力データは、バックエンドで厳格な検証とサニタイズが行われます。これにより、SQLインジェクション、クロスサイトスクリプティング（XSS）、その他のインジェクション攻撃を防ぎます。
  - 不正なHTMLタグやスクリプトは自動的に除去またはエスケープされます。

- **CORS（Cross-Origin Resource Sharing）設定**: 
  - 許可されたオリジンからのリクエストのみを受け入れるようにCORSが適切に設定されています。これにより、悪意のあるウェブサイトからのクロスサイトリクエストフォージェリ（CSRF）攻撃を防ぎます。

### 4. 監査とロギング

- **詳細なログ記録**: 
  - ログイン試行（成功・失敗）、アカウントロック、パスワード変更、2FA設定変更などの重要なセキュリティイベントは、詳細なログとして記録されます。
  - これらのログは、セキュリティインシデントの調査や監査に利用されます。

- **セキュリティイベント監視**: 
  - 異常なログインパターンや不審なアクティビティを検知するための監視メカニズムが導入されています。これにより、潜在的な脅威を早期に発見し、対応することができます。

これらのセキュリティ機能は、セキュアチャットが機密性の高い情報を扱う環境でも安心して利用できる基盤を提供します。


## 🛠️ 技術スタック

セキュアチャットは、最新かつ堅牢な技術スタックを採用しており、高いパフォーマンス、スケーラビリティ、そしてセキュリティを実現しています。

### 💻 フロントエンド

- **React 19**: ユーザーインターフェース構築のための宣言的で効率的なJavaScriptライブラリです。コンポーネントベースのアプローチにより、再利用性と保守性に優れたUIを実現しています。
- **Tailwind CSS**: ユーティリティファーストのCSSフレームワークです。事前に定義されたクラスをHTMLに直接適用することで、高速なUI開発と一貫性のあるデザインを可能にします。これにより、カスタムCSSを記述する手間を省き、開発効率を向上させています。
- **Socket.IO Client**: リアルタイム双方向通信を実現するためのJavaScriptライブラリです。WebSocketを基盤とし、WebSocketが利用できない環境ではHTTPロングポーリングなどの代替手段に自動的にフォールバックします。これにより、安定したリアルタイム通信を保証します。
- **Axios**: ブラウザとNode.jsの両方で動作するPromiseベースのHTTPクライアントです。APIリクエストの送信、レスポンスの処理、エラーハンドリングなどを簡潔に記述できます。
- **Lucide React**: 軽量でカスタマイズ可能なオープンソースのアイコンセットです。アプリケーションの視覚的な魅力を高め、ユーザーエクスペリエンスを向上させます。

### 🖥️ バックエンド

- **Flask**: Python製の軽量なWebフレームワークです。シンプルで柔軟性が高く、APIサーバーの構築に適しています。必要に応じて拡張機能を導入することで、様々な機能を追加できます。
- **Socket.IO**: リアルタイム双方向通信を実現するためのPythonライブラリです。フロントエンドのSocket.IO Clientと連携し、チャットメッセージのリアルタイム配信、タイピングインジケーター、オンラインステータス更新などを可能にします。
- **SQLAlchemy**: PythonのSQLツールキットおよびオブジェクトリレーショナルマッパー（ORM）です。データベース操作をPythonオブジェクトとして扱うことができ、データベースの種類に依存しないコード記述を可能にします。これにより、開発者はSQLを直接記述することなく、Pythonのコードでデータベースを操作できます。
- **Flask-JWT-Extended**: FlaskアプリケーションでJSON Web Token（JWT）ベースの認証を簡単に実装するための拡張機能です。アクセストークンとリフレッシュトークンの生成、検証、失効などの機能を提供し、セキュアなAPI認証を実現します。
- **Flask-Bcrypt**: Flaskアプリケーションでbcryptハッシュアルゴリズムを使用してパスワードを安全にハッシュ化するための拡張機能です。パスワードの保存と検証を簡単に行うことができます。
- **PyOTP**: PythonでTOTP（Time-based One-Time Password）とHOTP（HMAC-based One-Time Password）を生成・検証するためのライブラリです。2段階認証機能の実装に利用されます。

### 🗄️ データベース

- **SQLite**: 開発環境では軽量なファイルベースのデータベースとしてSQLiteを使用しています。セットアップが容易で、開発初期段階でのプロトタイピングに適しています。
- **PostgreSQL (推奨)**: 本番環境では、堅牢性、信頼性、スケーラビリティに優れたオープンソースのリレーショナルデータベースであるPostgreSQLの使用を強く推奨します。トランザクション処理、データ整合性、セキュリティ機能が充実しており、大規模なアプリケーションに適しています。

### 🔒 セキュリティライブラリ

- **bcrypt**: パスワードハッシュ化のための強力なアルゴリズムです。計算コストが高く、ブルートフォース攻撃に対する耐性があります。
- **pyotp**: 2段階認証（TOTP）の実装に不可欠なライブラリです。
- **qrcode**: TOTP設定時にQRコードを生成するために使用されます。
- **cryptography**: メッセージ暗号化など、様々な暗号化処理に使用されるPythonの暗号化ライブラリです。

これらの技術の組み合わせにより、セキュアチャットは高性能で安全、かつ拡張性の高いアプリケーションとして機能します。


## 📂 プロジェクト構造

セキュアチャットプロジェクトは、フロントエンドとバックエンドが明確に分離されたモノレポ構造を採用しています。これにより、開発の独立性とデプロイの柔軟性を両立させています。

```
secure_chat_app/
├── secure_chat_frontend/  # Reactフロントエンドアプリケーション
│   ├── public/            # 静的アセット
│   ├── src/               # フロントエンドソースコード
│   │   ├── components/    # 再利用可能なUIコンポーネント
│   │   ├── hooks/         # カスタムReactフック
│   │   ├── lib/           # APIクライアント、Socket.IOクライアントなど
│   │   ├── App.jsx        # メインアプリケーションコンポーネント
│   │   └── main.jsx       # アプリケーションエントリーポイント
│   ├── index.html         # HTMLテンプレート
│   ├── package.json       # フロントエンドの依存関係とスクリプト
│   └── tailwind.config.js # Tailwind CSS設定
├── secure_chat_backend/   # Flaskバックエンドアプリケーション
│   ├── instance/          # データベースファイル、設定ファイルなど（.gitignoreで管理）
│   ├── src/               # バックエンドソースコード
│   │   ├── models/        # データベースモデル定義
│   │   ├── routes/        # APIエンドポイント定義
│   │   ├── websocket_handler.py # Socket.IOイベントハンドラ
│   │   ├── main.py        # Flaskアプリケーションエントリーポイント
│   │   └── config.py      # アプリケーション設定
│   ├── venv/              # Python仮想環境（.gitignoreで管理）
│   ├── requirements.txt   # Pythonの依存関係
│   └── .flaskenv          # Flask環境変数
├── .gitignore             # Git無視ファイル
├── README.md              # プロジェクトの概要とドキュメント
└── secure_chat_summary.md # アプリケーションの完成レポート
```

### 構造の意図

- **分離された開発**: フロントエンドとバックエンドが独立したディレクトリに配置されているため、それぞれの開発チームが並行して作業を進めることができます。
- **明確な責任範囲**: 各ディレクトリが特定の役割（UI、API、データベースなど）を持つことで、コードの可読性と保守性が向上します。
- **デプロイの柔軟性**: フロントエンドは静的ファイルとしてデプロイ可能であり、バックエンドは独立したサーバーで実行できます。これにより、異なるデプロイ戦略（例: CDN経由のフロントエンド、コンテナ化されたバックエンド）を採用できます。
- **依存関係の管理**: `package.json`と`requirements.txt`により、それぞれの環境の依存関係が明確に管理されます。
- **セキュリティ**: `instance/`や`venv/`などの機密情報や生成ファイルは`.gitignore`で管理され、バージョン管理システムに誤ってコミットされることを防ぎます。

この構造は、小規模なプロジェクトから大規模なエンタープライズアプリケーションまで、幅広い規模のプロジェクトに対応できるように設計されています。


## 🚀 クイックスタート

セキュアチャットをローカル環境で素早く起動するための手順を説明します。この手順では、開発環境でのセットアップを想定しています。

### 📥 前提条件

- **Python 3.9+**: バックエンドの実行に必要です。
- **Node.js 18+**: フロントエンドの実行に必要です。
- **pnpm**: フロントエンドの依存関係管理に推奨されます。`npm install -g pnpm` でインストールできます。
- **Git**: プロジェクトのリポジトリをクローンするために必要です。

### 1. プロジェクトのクローン

まず、GitHubリポジトリからプロジェクトをローカルにクローンします。

```bash
git clone https://github.com/your-repo/secure-chat-app.git
cd secure-chat-app
```

### 2. バックエンドのセットアップと起動

バックエンドはFlaskとPythonで構築されています。仮想環境を作成し、依存関係をインストールします。

```bash
cd secure_chat_backend
python3.11 -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\activate
pip install -r requirements.txt

# データベースの初期化（初回のみ）
# Flaskアプリケーションのコンテキスト内で実行する必要があります
# 以下を実行する前に、secure_chat_backend/src/main.py に
# from src.models.user import db
# with app.app_context():
#     db.create_all()
# のようなコードが一時的に追加されていることを確認してください。
# または、直接Pythonシェルから実行することも可能です。
# python -c "from src.main import app; from src.models.user import db; with app.app_context(): db.create_all()"

# 開発サーバーの起動
flask run --host=0.0.0.0 --port=5000
# または、本番環境に近い形で実行する場合 (推奨)
# gunicorn -w 4 -b 0.0.0.0:5000 "src.main:app"
```

バックエンドサーバーが `http://0.0.0.0:5000` で起動します。

### 3. フロントエンドのセットアップと起動

フロントエンドはReactとpnpmで構築されています。依存関係をインストールし、開発サーバーを起動します。

```bash
cd ../secure_chat_frontend
pnpm install

# 開発サーバーの起動
pnpm run dev --host 0.0.0.0
```

フロントエンド開発サーバーが `http://0.0.0.0:5173` (または利用可能なポート) で起動します。ブラウザでこのURLにアクセスしてください。

### 4. アプリケーションの利用

ブラウザでフロントエンドにアクセスすると、ログイン/登録画面が表示されます。

1. **新規登録**: 「新規登録」ボタンをクリックし、ユーザー名、メールアドレス、強力なパスワードを入力してアカウントを作成します。
2. **ログイン**: 登録したメールアドレスとパスワードでログインします。
3. **チャット開始**: ログイン後、チャットインターフェースが表示され、メッセージの送受信やルームの作成が可能です。

これで、セキュアチャットアプリケーションの基本的な機能を利用できます。


## ⚙️ 詳細セットアップ

クイックスタートで基本的な起動方法を説明しましたが、ここではより詳細なセットアップ手順と設定について説明します。

### 1. 環境変数の設定

バックエンドアプリケーションは、機密情報や環境固有の設定を環境変数で管理します。`secure_chat_backend/.flaskenv` ファイルを編集するか、システム環境変数として設定してください。

```ini
# .flaskenv の例
FLASK_APP=src/main.py
FLASK_ENV=development
SECRET_KEY='your_super_secret_key_here' # 強力なランダムな文字列に置き換えてください
JWT_SECRET_KEY='your_jwt_secret_key_here' # 強力なランダムな文字列に置き換えてください
DATABASE_URL='sqlite:///instance/chat.db' # 本番環境ではPostgreSQLなどのURLに置き換える
```

- `SECRET_KEY`: Flaskアプリケーションのセッション管理などに使用される秘密鍵です。本番環境では必ず強力なランダムな文字列に置き換えてください。
- `JWT_SECRET_KEY`: JWTの署名に使用される秘密鍵です。これも本番環境では必ず強力なランダムな文字列に置き換えてください。
- `DATABASE_URL`: データベース接続文字列です。開発中はSQLiteを使用しますが、本番環境ではPostgreSQLなどの適切なデータベースURLに設定してください。

### 2. データベースのマイグレーション

アプリケーションのデータモデルに変更があった場合、データベーススキーマを更新するためにマイグレーションが必要です。Flask-Migrate（Alembic）を使用することを推奨します。

```bash
# secure_chat_backend ディレクトリで実行
flask db init      # 初回のみ
flask db migrate   # モデル変更時に実行
flask db upgrade   # データベースに適用
```

### 3. 本番環境でのデータベース設定

本番環境では、SQLiteではなくPostgreSQLのような堅牢なデータベースを使用することを強く推奨します。`DATABASE_URL`環境変数を以下のように設定してください。

```
DATABASE_URL='postgresql://user:password@host:port/database_name'
```

### 4. SSL/TLSの設定

本番環境では、クライアントとサーバー間の通信を暗号化するためにHTTPSを有効にする必要があります。これにはSSL/TLS証明書が必要です。Nginxなどのリバースプロキシを使用してSSLを終端させるのが一般的です。

### 5. CORS設定の調整

`secure_chat_backend/src/main.py` 内でCORS設定が行われています。本番環境では、許可するオリジンを限定するように調整してください。

```python
# secure_chat_backend/src/main.py

# 開発中は全てのオリジンを許可 (セキュリティリスクあり)
# CORS(app, resources={r"/api/*": {"origins": "*"}})

# 本番環境では特定のオリジンのみを許可
CORS(app, resources={r"/api/*": {"origins": ["https://your-frontend-domain.com", "http://localhost:5173"]}})
```

### 6. ロギングの設定

アプリケーションのログは、デバッグ、監視、セキュリティ監査に不可欠です。`secure_chat_backend/src/main.py` でロギング設定を調整できます。本番環境では、ログをファイルや集中ログ管理システム（例: ELK Stack, Splunk）に送信するように設定することを推奨します。

```python
# secure_chat_backend/src/main.py

# ロギング設定の例
import logging
from logging.handlers import RotatingFileHandler

# ...

if not app.debug:
    # ファイルハンドラの設定
    file_handler = RotatingFileHandler(
        'logs/secure_chat.log', maxBytes=1024 * 1024 * 100, backupCount=10
    )
    file_handler.setFormatter(logging.Formatter(
        '%(asctime)s %(levelname)s: %(message)s [in %(pathname)s:%(lineno)d]'
    ))
    file_handler.setLevel(logging.INFO)
    app.logger.addHandler(file_handler)

    app.logger.setLevel(logging.INFO)
    app.logger.info('Secure Chat startup')
```

これらの詳細設定を行うことで、アプリケーションをより堅牢で本番環境に適した状態にすることができます。


## 📂 ファイル構造と役割

このセクションでは、プロジェクト内の主要なファイルとディレクトリの役割について詳しく説明します。これにより、開発者がコードベースを理解し、効率的に作業を進めることができます。

### `secure_chat_frontend/` (React アプリケーション)

フロントエンドアプリケーションは、ユーザーが直接操作するUIと、バックエンドAPIとの通信を担当します。React、Tailwind CSS、Socket.IO Clientを主要な技術として使用しています。

-   **`public/`**: 
    -   静的なアセット（例: `index.html`、favicon、画像など）を格納します。ブラウザから直接アクセス可能なファイルです。

-   **`src/`**: 
    -   Reactアプリケーションのソースコードの大部分がここにあります。
    -   **`components/`**: 
        -   再利用可能なUIコンポーネントを定義します。例えば、`LoginForm.jsx`はユーザーログインフォーム、`ChatInterface.jsx`はチャットのメイン画面、`CreateRoomDialog.jsx`は新しいチャットルームを作成するためのダイアログなどを担当します。これらのコンポーネントは、アプリケーションの様々な場所で利用され、UIの一貫性と開発効率を高めます。
    -   **`hooks/`**: 
        -   カスタムReactフックを格納します。`useAuth.jsx`は認証状態の管理（ログイン、ログアウト、ユーザー情報の取得など）を担当し、`useChat.jsx`はチャットメッセージの送受信、ルームの管理、リアルタイムイベントの処理など、チャット機能に関連するロジックをカプセル化します。これにより、コンポーネントからロジックを分離し、コードの再利用性とテスト容易性を向上させます。
    -   **`lib/`**: 
        -   アプリケーション全体で共有されるユーティリティ関数やクライアントライブラリを格納します。`api.js`はバックエンドAPIとのHTTP通信（Axiosを使用）を担当し、`socket.js`はSocket.IO接続の管理とリアルタイムイベントのハンドリングを担当します。これらのファイルは、バックエンドとの連携を抽象化し、フロントエンドコードの複雑さを軽減します。
    -   **`App.jsx`**: 
        -   Reactアプリケーションのメインコンポーネントです。ルーティングの設定、グローバルな状態管理（例: 認証コンテキスト）、主要なレイアウトの定義など、アプリケーション全体の構造を定義します。
    -   **`main.jsx`**: 
        -   Reactアプリケーションのエントリーポイントです。ReactアプリケーションをDOMにマウントし、ルートコンポーネント（`App.jsx`）をレンダリングします。通常、アプリケーションの初期設定やグローバルなプロバイダーの設定が行われます。

-   **`index.html`**: 
    -   ReactアプリケーションがレンダリングされるHTMLテンプレートです。通常、`<div id="root"></div>`のような要素が含まれ、JavaScriptバンドルがここに挿入されます。

-   **`package.json`**: 
    -   フロントエンドプロジェクトのメタデータ、依存関係（React, Tailwind CSS, Socket.IO Clientなど）、および開発スクリプト（`start`, `build`など）を定義します。`pnpm install`コマンドはこのファイルに基づいて依存関係を解決します。

-   **`tailwind.config.js`**: 
    -   Tailwind CSSの設定ファイルです。カスタムカラー、フォント、ブレークポイント、プラグインなど、Tailwind CSSの動作をカスタマイズするために使用されます。

### `secure_chat_backend/` (Flask アプリケーション)

バックエンドアプリケーションは、APIエンドポイントの提供、データベースとの連携、リアルタイム通信の処理、認証・認可ロジックなどを担当します。Flask、SQLAlchemy、Socket.IOを主要な技術として使用しています。

-   **`instance/`**: 
    -   アプリケーションの実行時に生成されるファイル（例: SQLiteデータベースファイル `chat.db`、設定ファイルなど）を格納します。このディレクトリは`.gitignore`で管理され、バージョン管理システムには含まれません。本番環境では、このディレクトリの内容は永続ストレージにマウントされることが一般的です。

-   **`src/`**: 
    -   Flaskアプリケーションのソースコードの大部分がここにあります。
    -   **`models/`**: 
        -   データベースのテーブル構造を定義するSQLAlchemyモデルを格納します。`user.py`はユーザー情報、メッセージ、チャットルームなどのデータモデルを定義し、データベースとのやり取りを抽象化します。また、パスワードのハッシュ化や2FA関連のロジックもここに含めることができます。
    -   **`routes/`**: 
        -   APIエンドポイントを定義するBlueprintを格納します。`auth.py`はユーザー登録、ログイン、トークン更新などの認証関連APIを担当し、`chat.py`はメッセージの送受信、ルームの作成・参加などのチャット関連API、`user.py`はユーザー情報の取得や更新などのユーザー管理APIを担当します。各ファイルは特定の機能領域のAPIをカプセル化し、コードの整理とモジュール化を促進します。
    -   **`websocket_handler.py`**: 
        -   Socket.IOイベントのハンドリングロジックを格納します。クライアントからのリアルタイムイベント（例: メッセージ送信、タイピング開始）を受け取り、適切な処理（例: データベースへの保存、他のクライアントへのブロードキャスト）を行います。これにより、リアルタイム通信の複雑なロジックをメインアプリケーションから分離します。
    -   **`main.py`**: 
        -   Flaskアプリケーションのエントリーポイントです。アプリケーションインスタンスの作成、設定の読み込み、Blueprintの登録、データベースの初期化、Socket.IOサーバーの起動など、アプリケーション全体の初期化と構成を行います。
    -   **`config.py`**: 
        -   アプリケーションの設定（データベースURI、秘密鍵、JWT設定など）を定義します。環境変数からの読み込みや、開発・テスト・本番環境ごとの設定を管理します。

-   **`venv/`**: 
    -   Pythonの仮想環境です。プロジェクト固有のPythonパッケージを分離して管理し、システム全体のPython環境との競合を防ぎます。このディレクトリも`.gitignore`で管理されます。

-   **`requirements.txt`**: 
    -   バックエンドプロジェクトのPython依存関係（Flask, SQLAlchemy, Flask-JWT-Extendedなど）をリストします。`pip install -r requirements.txt`コマンドはこのファイルに基づいて依存関係をインストールします。

-   **`.flaskenv`**: 
    -   Flaskアプリケーションの環境変数を定義します。`FLASK_APP`や`FLASK_ENV`などの設定が含まれます。開発時に便利ですが、本番環境ではシステム環境変数として設定することが推奨されます。

### その他のファイル

-   **`.gitignore`**: 
    -   Gitがバージョン管理の対象から除外するファイルやディレクトリを指定します。`venv/`、`instance/`、ログファイル、一時ファイルなどが含まれます。

-   **`README.md`**: 
    -   このファイルです。プロジェクトの概要、セットアップ手順、機能、技術スタック、使い方など、プロジェクトに関する包括的な情報を提供します。

-   **`secure_chat_summary.md`**: 
    -   アプリケーションの完成レポートです。実装された機能、セキュリティ対策、技術スタックの選定理由などがまとめられています。

この詳細なファイル構造と役割の理解は、セキュアチャットプロジェクトへの貢献や、将来的なメンテナンス、拡張を行う上で非常に重要です。


## 🔌 API仕様

セキュアチャットのバックエンドは、RESTful APIとWebSocketを介してフロントエンドと通信します。ここでは主要なAPIエンドポイントとWebSocketイベントについて説明します。

### 認証API (`secure_chat_backend/src/routes/auth.py`)

ユーザーの登録、ログイン、トークン更新、2段階認証の設定など、認証関連の機能を提供します。

#### `POST /api/auth/register`

- **説明**: 新しいユーザーアカウントを登録します。
- **リクエストボディ**: `application/json`
  ```json
  {
    "username": "string",
    "email": "string (email format)",
    "password": "string (strong password)"
  }
  ```
- **レスポンス**: `application/json`
  - **成功 (201 Created)**:
    ```json
    {
      "message": "ユーザー登録が完了しました",
      "user": {
        "id": "integer",
        "username": "string",
        "email": "string"
      }
    }
    ```
  - **エラー (400 Bad Request, 409 Conflict, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/auth/login`

- **説明**: ユーザーを認証し、アクセストークンとリフレッシュトークンを発行します。
- **リクエストボディ**: `application/json`
  ```json
  {
    "email": "string",
    "password": "string",
    "totp_token": "string (optional, for 2FA)"
  }
  ```
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "access_token": "string",
      "refresh_token": "string",
      "user": {
        "id": "integer",
        "username": "string",
        "email": "string",
        "is_2fa_enabled": "boolean"
      }
    }
    ```
  - **エラー (400 Bad Request, 401 Unauthorized, 403 Forbidden, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/auth/refresh`

- **説明**: リフレッシュトークンを使用して新しいアクセストークンを取得します。リフレッシュトークンはHTTP Only Cookieとして送信されます。
- **リクエストヘッダー**: `Authorization: Bearer <refresh_token>`
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "access_token": "string"
    }
    ```
  - **エラー (401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/auth/logout`

- **説明**: ユーザーをログアウトさせ、アクセストークンとリフレッシュトークンを無効化します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "message": "ログアウトしました"
    }
    ```
  - **エラー (401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `GET /api/auth/2fa/setup`

- **説明**: 2段階認証（TOTP）のセットアップに必要な情報（秘密鍵とQRコード画像）を生成します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "secret": "string (TOTP secret key)",
      "qrcode_image": "string (Base64 encoded PNG image)"
    }
    ```
  - **エラー (401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/auth/2fa/verify`

- **説明**: ユーザーが提供したTOTPトークンを検証し、2段階認証を有効化します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **リクエストボディ**: `application/json`
  ```json
  {
    "totp_token": "string"
  }
  ```
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "message": "2段階認証が有効になりました"
    }
    ```
  - **エラー (400 Bad Request, 401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/auth/2fa/disable`

- **説明**: 2段階認証を無効化します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **リクエストボディ**: `application/json`
  ```json
  {
    "totp_token": "string"
  }
  ```
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    {
      "message": "2段階認証が無効になりました"
    }
    ```
  - **エラー (400 Bad Request, 401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```



### チャットAPI (`secure_chat_backend/src/routes/chat.py`)

チャットルームの管理、メッセージの取得など、チャット機能に関連するRESTful APIを提供します。

#### `GET /api/chat/rooms`

- **説明**: ユーザーが参加しているチャットルームのリストを取得します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    [
      {
        "id": "integer",
        "name": "string",
        "is_private": "boolean",
        "created_at": "datetime"
      }
    ]
    ```
  - **エラー (401 Unauthorized, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `POST /api/chat/rooms`

- **説明**: 新しいチャットルームを作成します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **リクエストボディ**: `application/json`
  ```json
  {
    "name": "string",
    "is_private": "boolean (optional, default: false)"
  }
  ```
- **レスポンス**: `application/json`
  - **成功 (201 Created)**:
    ```json
    {
      "message": "ルームが作成されました",
      "room": {
        "id": "integer",
        "name": "string",
        "is_private": "boolean",
        "created_at": "datetime"
      }
    }
    ```
  - **エラー (400 Bad Request, 401 Unauthorized, 409 Conflict, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

#### `GET /api/chat/rooms/<room_id>/messages`

- **説明**: 特定のチャットルームのメッセージ履歴を取得します。
- **リクエストヘッダー**: `Authorization: Bearer <access_token>`
- **パスパラメータ**: `room_id` (integer)
- **クエリパラメータ**: `limit` (integer, optional, default: 50), `offset` (integer, optional, default: 0)
- **レスポンス**: `application/json`
  - **成功 (200 OK)**:
    ```json
    [
      {
        "id": "integer",
        "user_id": "integer",
        "username": "string",
        "room_id": "integer",
        "content": "string",
        "timestamp": "datetime"
      }
    ]
    ```
  - **エラー (401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error)**:
    ```json
    {
      "error": "エラーメッセージ"
    }
    ```

### WebSocketイベント (`secure_chat_backend/src/websocket_handler.py`)

リアルタイム通信はSocket.IOを介して行われます。クライアントは以下のイベントを送受信します。

#### クライアントからサーバーへのイベント

-   **`join_room`**
    -   **説明**: ユーザーがチャットルームに参加します。
    -   **データ**: `{"room_id": integer}`

-   **`leave_room`**
    -   **説明**: ユーザーがチャットルームから退出します。
    -   **データ**: `{"room_id": integer}`

-   **`send_message`**
    -   **説明**: ユーザーがメッセージを送信します。
    -   **データ**: `{"room_id": integer, "content": "string"}`

-   **`typing`**
    -   **説明**: ユーザーがメッセージを入力中であることを通知します。
    -   **データ**: `{"room_id": integer}`

-   **`stop_typing`**
    -   **説明**: ユーザーがメッセージ入力を停止したことを通知します。
    -   **データ**: `{"room_id": integer}`

#### サーバーからクライアントへのイベント

-   **`message`**
    -   **説明**: 新しいメッセージがルームに送信されたことを通知します。
    -   **データ**: `{"room_id": integer, "user_id": integer, "username": "string", "content": "string", "timestamp": "datetime"}`

-   **`user_joined`**
    -   **説明**: ユーザーがルームに参加したことを通知します。
    -   **データ**: `{"room_id": integer, "user_id": integer, "username": "string"}`

-   **`user_left`**
    -   **説明**: ユーザーがルームから退出したことを通知します。
    -   **データ**: `{"room_id": integer, "user_id": integer, "username": "string"}`

-   **`typing_started`**
    -   **説明**: 他のユーザーがルームで入力中であることを通知します。
    -   **データ**: `{"room_id": integer, "user_id": integer, "username": "string"}`

-   **`typing_stopped`**
    -   **説明**: 他のユーザーがルームでの入力を停止したことを通知します。
    -   **データ**: `{"room_id": integer, "user_id": integer, "username": "string"}`

-   **`error`**
    -   **説明**: WebSocket通信中にエラーが発生したことを通知します。
    -   **データ**: `{"message": "string"}`

これらのAPIとWebSocketイベントは、セキュアチャットのリアルタイム性とインタラクティブ性を実現するための基盤となります。


## ⚙️ セキュリティ設定

セキュアチャットアプリケーションのセキュリティを最大限に活用し、本番環境で安全に運用するための重要な設定について説明します。

### 1. 秘密鍵の管理

`SECRET_KEY` と `JWT_SECRET_KEY` は、アプリケーションのセキュリティにおいて最も重要な要素です。これらの鍵は、セッションの暗号化、JWTの署名と検証に使用されます。漏洩した場合、アプリケーションのセキュリティが著しく損なわれます。

-   **生成**: 強力なランダムな文字列を生成し、使用してください。例えば、Pythonの`os.urandom(24).hex()`などで生成できます。
-   **保存**: これらの鍵は、コードベースに直接ハードコードするべきではありません。環境変数、または安全な鍵管理サービス（例: AWS KMS, Azure Key Vault, Google Cloud KMS）を使用して管理してください。
-   **更新**: 定期的にこれらの鍵を更新（ローテーション）することを検討してください。

### 2. データベースのセキュリティ

データベースはアプリケーションの最も機密性の高いデータが保存される場所です。以下の対策を講じてください。

-   **本番環境でのデータベース選択**: 開発環境ではSQLiteを使用していますが、本番環境ではPostgreSQLのような堅牢なリレーショナルデータベースを使用してください。PostgreSQLは、高度なアクセス制御、暗号化機能、監査ログなどのセキュリティ機能を提供します。
-   **接続情報の保護**: データベースの接続文字列（ユーザー名、パスワード、ホストなど）は、環境変数として安全に管理し、バージョン管理システムに含めないでください。
-   **アクセス制御**: データベースへのアクセスは、アプリケーションサーバーからのみに制限し、最小限の権限を持つデータベースユーザーを使用してください。不要なポートは閉鎖し、ファイアウォールで保護してください。
-   **データ暗号化**: データベースに保存される機密性の高いデータ（例: メッセージ内容）は、アプリケーションレベルで暗号化することを検討してください。これにより、データベースが侵害された場合でもデータが保護されます。
-   **定期的なバックアップ**: データの損失を防ぐために、データベースの定期的なバックアップと、そのバックアップの復元テストを必ず実施してください。

### 3. ネットワークセキュリティ

アプリケーションへのアクセス経路を保護することは非常に重要です。

-   **HTTPSの強制**: 全ての通信はHTTPSを介して行われるように強制してください。SSL/TLS証明書は、信頼できる認証局（CA）から取得し、定期的に更新してください。Let's Encryptのような無料の証明書サービスも利用できます。
-   **ファイアウォール**: サーバーのファイアウォールを設定し、必要なポート（例: 80/TCP, 443/TCP, 5000/TCP (バックエンド), 5173/TCP (フロントエンド開発時)）のみを開放してください。不要なポートは全て閉鎖してください。
-   **DDoS対策**: CDN（Content Delivery Network）やWAF（Web Application Firewall）サービスを利用して、DDoS攻撃やその他のWebベースの攻撃からアプリケーションを保護することを検討してください。

### 4. ログと監視

セキュリティイベントの監視とログの分析は、脅威の早期発見と対応に不可欠です。

-   **詳細なロギング**: 認証試行、アクセスエラー、異常な動作など、全てのセキュリティ関連イベントを詳細にログに記録してください。
-   **集中ログ管理**: ログをサーバーローカルに保存するだけでなく、Splunk, ELK Stack (Elasticsearch, Logstash, Kibana), Grafana Lokiなどの集中ログ管理システムに転送することを検討してください。これにより、ログの集約、検索、分析が容易になります。
-   **リアルタイム監視とアラート**: ログデータやシステムメトリクスをリアルタイムで監視し、異常が検知された場合にはアラートを発生させるシステムを構築してください。これにより、セキュリティインシデントに迅速に対応できます。

### 5. 依存関係の管理と脆弱性対策

使用しているライブラリやフレームワークの脆弱性は、アプリケーションのセキュリティリスクとなります。

-   **定期的な更新**: Pythonの`requirements.txt`やNode.jsの`package.json`に記載されている依存関係を定期的に更新し、既知の脆弱性が修正された最新バージョンを使用してください。
-   **脆弱性スキャンツール**: Dependabot, Snyk, OWASP Dependency-Checkなどの自動脆弱性スキャンツールをCI/CDパイプラインに組み込み、新しい脆弱性が発見された際に通知を受け取るように設定してください。
-   **最小限の依存関係**: 必要最小限のライブラリのみを使用し、不要な依存関係は追加しないようにしてください。

### 6. コードレビューとセキュリティテスト

開発プロセスにおけるセキュリティ対策も重要です。

-   **セキュアコーディングプラクティス**: 開発チーム全体でセキュアコーディングのベストプラクティス（例: OWASP Top 10）を遵守してください。
-   **コードレビュー**: セキュリティの専門家や経験豊富な開発者によるコードレビューを定期的に実施し、潜在的な脆弱性を特定してください。
-   **ペネトレーションテスト**: 外部のセキュリティ専門家によるペネトレーションテスト（侵入テスト）を定期的に実施し、アプリケーションのセキュリティ体制を評価してください。

これらのセキュリティ設定と運用プラクティスを組み合わせることで、セキュアチャットアプリケーションは高いレベルのセキュリティを維持し、ユーザーに安全なメッセージング環境を提供することができます。


## 🚀 デプロイメント

セキュアチャットアプリケーションを本番環境にデプロイするための推奨されるアプローチと考慮事項について説明します。開発環境でのセットアップとは異なり、本番環境ではスケーラビリティ、信頼性、セキュリティが重要になります。

### 1. バックエンドのデプロイ

Flaskアプリケーションは、GunicornのようなWSGIサーバーとNginxのようなリバースプロキシを組み合わせてデプロイするのが一般的です。

#### a. WSGIサーバー (Gunicorn)

Gunicornは、PythonのWSGIアプリケーションを本番環境で実行するための堅牢なサーバーです。複数のワーカープロセスを管理し、同時リクエストを効率的に処理できます。

```bash
# secure_chat_backend ディレクトリで実行
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 "src.main:app" --worker-class eventlet.wsgi.server
```

-   `-w 4`: 4つのワーカープロセスを起動します。CPUコア数やメモリに応じて調整してください。
-   `-b 0.0.0.0:5000`: 全てのネットワークインターフェースのポート5000でリッスンします。
-   `"src.main:app"`: `src/main.py` ファイル内の`app`という名前のFlaskアプリケーションインスタンスを指定します。
-   `--worker-class eventlet.wsgi.server`: Socket.IOを使用するために`eventlet`ワーカークラスを指定します。

#### b. リバースプロキシ (Nginx)

Nginxは、静的ファイルの配信、ロードバランシング、SSLターミネーション、リクエストのGunicornへのプロキシなどを行うための高性能なリバースプロキシサーバーです。

**Nginx設定例 (`/etc/nginx/sites-available/secure_chat`)**:

```nginx
server {
    listen 80;
    server_name your_domain.com www.your_domain.com;

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name your_domain.com www.your_domain.com;

    ssl_certificate /etc/letsencrypt/live/your_domain.com/fullchain.pem;
    ssl_key /etc/letsencrypt/live/your_domain.com/privkey.pem;

    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location /socket.io/ {
        proxy_pass http://127.0.0.1:5000/socket.io/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # フロントエンドの静的ファイルをNginxで直接配信する場合
    location / {
        root /var/www/secure_chat_frontend/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

-   `listen 80;` と `listen 443 ssl;`: HTTPとHTTPSの両方でリッスンします。HTTPリクエストはHTTPSにリダイレクトされます。
-   `ssl_certificate` と `ssl_key`: SSL証明書のパスを指定します。Let's Encryptなどで取得した証明書を使用してください。
-   `location /api/` と `location /socket.io/`: バックエンドのAPIリクエストとSocket.IO接続をGunicornサーバー（`http://127.0.0.1:5000`）にプロキシします。特にSocket.IOの`Upgrade`ヘッダーと`Connection`ヘッダーの設定が重要です。
-   `location /`: フロントエンドのビルドされた静的ファイルを配信します。`root`パスは、フロントエンドのビルド出力ディレクトリに合わせてください。

### 2. フロントエンドのデプロイ

Reactアプリケーションは、ビルド後に静的ファイルとして配信されます。これはNginx、CDN（Content Delivery Network）、またはS3のようなオブジェクトストレージサービスでホストできます。

#### a. アプリケーションのビルド

```bash
# secure_chat_frontend ディレクトリで実行
pnpm run build
```

これにより、`secure_chat_frontend/dist` ディレクトリに本番用の最適化された静的ファイルが生成されます。

#### b. 静的ファイルの配信

-   **Nginx**: 上記のNginx設定例のように、`location /` ブロックで`dist`ディレクトリを`root`として指定し、Nginxに直接配信させることができます。
-   **CDN**: Cloudflare, Amazon CloudFront, Google Cloud CDNなどのCDNサービスを利用すると、ユーザーに近いエッジロケーションからコンテンツが配信されるため、パフォーマンスが向上します。
-   **オブジェクトストレージ**: Amazon S3, Google Cloud Storageなどのオブジェクトストレージにファイルをアップロードし、そこから配信することも可能です。

### 3. コンテナ化 (Docker)

アプリケーションをDockerコンテナとしてパッケージ化することは、デプロイの一貫性と移植性を高めるための推奨される方法です。フロントエンドとバックエンドそれぞれにDockerfileを作成し、Docker Composeを使用して両方をオーケストレーションできます。

**利点**:
-   **環境の一貫性**: 開発、テスト、本番環境で同じ実行環境を保証します。
-   **依存関係の分離**: アプリケーションとその依存関係がコンテナ内にカプセル化されます。
-   **スケーラビリティ**: Docker SwarmやKubernetesのようなコンテナオーケストレーションツールを使用して、簡単にスケールアウトできます。

### 4. 継続的インテグレーション/継続的デプロイ (CI/CD)

GitHub Actions, GitLab CI/CD, JenkinsなどのCI/CDパイプラインを構築することで、コードの変更が自動的にテストされ、本番環境にデプロイされるプロセスを自動化できます。これにより、デプロイの頻度と信頼性が向上します。

### 5. 監視とアラート

デプロイ後も、アプリケーションの健全性とパフォーマンスを継続的に監視することが重要です。

-   **アプリケーションパフォーマンス監視 (APM)**: Prometheus, Grafana, Datadog, New Relicなどのツールを使用して、CPU使用率、メモリ使用量、リクエストレイテンシ、エラー率などを監視します。
-   **ログ管理**: 集中ログ管理システム（上記参照）を使用して、アプリケーションログとシステムログを収集・分析します。
-   **アラート**: 定義した閾値を超えた場合や異常が検知された場合に、開発チームに自動的に通知されるアラートを設定します。

これらのデプロイメント戦略とツールを適切に組み合わせることで、セキュアチャットアプリケーションを安全かつ効率的に本番環境で運用することができます。

