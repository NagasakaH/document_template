# Document Template

Docusaurusを使用したドキュメント管理テンプレートリポジトリです。

## 概要

このテンプレートは、技術ドキュメントやプロジェクトドキュメントをマークダウン形式で管理するための環境を提供します。Docusaurusをベースにしており、美しく、検索可能で、バージョン管理されたドキュメントサイトを簡単に構築できます。

## 特徴

- 📝 **マークダウンベース**: 簡単にドキュメントを作成・編集
- 🌐 **多言語対応**: 日本語・英語など複数言語をサポート
- ⚡ **高速**: React製の高速なサイト生成
- 📱 **レスポンシブ**: モバイルにも対応したデザイン
- 🔍 **検索**: ドキュメント全体を検索可能（プラグイン追加で対応）
- 📚 **バージョニング**: 複数バージョンのドキュメントを管理可能
- 🎨 **カスタマイズ可能**: テーマやスタイルを自由に変更

## クイックスタート

### 必要環境

- Node.js >= 20.0
- npm または yarn

### インストールと起動

```bash
# ドキュメントディレクトリへ移動
cd docs

# 依存関係のインストール
npm install

# 開発サーバー起動
npm start
```

ブラウザで `http://localhost:3000` を開くとドキュメントサイトが表示されます。

## プロジェクト構成

```
document_template/
├── docs/                    # Docusaurusプロジェクト
│   ├── docs/               # ドキュメントファイル（マークダウン）
│   │   ├── intro.md
│   │   └── tutorial/
│   ├── blog/               # ブログ記事
│   ├── src/                # カスタムコンポーネント・ページ
│   ├── static/             # 静的ファイル（画像など）
│   ├── docusaurus.config.ts  # サイト設定
│   ├── sidebars.ts         # サイドバー設定
│   └── README.md           # 詳細なドキュメント
└── README.md               # このファイル
```

## 使い方

詳細な使い方については、[docs/README.md](./docs/README.md) を参照してください。

### ドキュメントの追加

`docs/docs/` 配下に `.md` ファイルを作成するだけです。

```markdown
---
sidebar_position: 1
---

# 新しいページ

ここに内容を書きます。
```

### ブログ記事の追加

`docs/blog/` 配下に `YYYY-MM-DD-タイトル.md` 形式でファイルを作成します。

## カスタマイズ

- **サイト情報**: `docs/docusaurus.config.ts` を編集
- **カラーテーマ**: `docs/src/css/custom.css` を編集
- **サイドバー構造**: `docs/sidebars.ts` を編集

## デプロイ

### ビルド

```bash
cd docs
npm run build
```

### GitHub Pagesへのデプロイ

```bash
cd docs
GIT_USER=<username> npm run deploy
```

その他のホスティングサービス（Netlify、Vercel、AWS Amplifyなど）にも対応しています。

## ドキュメント

- [Docusaurus公式ドキュメント](https://docusaurus.io/)
- [マークダウン記法ガイド](https://docusaurus.io/docs/markdown-features)

## ライセンス

このテンプレートは自由に使用できます。
