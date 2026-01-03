# ドキュメントテンプレート

Docusaurusを使用したドキュメント管理テンプレートです。

## 必要環境

- Node.js >= 20.0
- npm または yarn

## セットアップ

### 1. 依存関係のインストール

```bash
cd docs
npm install
```

### 2. 開発サーバーの起動

```bash
npm start
```

ブラウザで `http://localhost:3000` を開きます。

## 基本的な使い方

### ドキュメントの作成

`docs/` ディレクトリ配下にマークダウンファイルを作成します。

```markdown
---
sidebar_position: 1
title: ページタイトル
---

# 見出し

ここに内容を書きます。
```

ファイルを保存すると、自動的にサイドバーに追加されます。

### ブログ記事の作成

`blog/` ディレクトリに `YYYY-MM-DD-タイトル.md` 形式でファイルを作成します。

```markdown
---
slug: my-post
title: 記事のタイトル
authors: [author-name]
tags: [tag1, tag2]
---

記事の内容

{/* truncate */}

続きの内容
```

### ディレクトリ構造

```
docs/
├── docs/              # ドキュメントファイル
│   ├── intro.md
│   └── tutorial/
│       ├── basics.md
│       └── advanced.md
├── blog/              # ブログ記事
│   └── 2024-01-01-welcome.md
├── src/
│   ├── components/    # カスタムReactコンポーネント
│   ├── css/          # カスタムCSS
│   │   └── custom.css
│   └── pages/        # カスタムページ
│       └── index.tsx
├── static/           # 静的ファイル（画像など）
│   └── img/
├── docusaurus.config.ts  # サイト設定
├── sidebars.ts       # サイドバー設定
└── package.json
```

## コマンド一覧

### 開発

```bash
npm start              # 開発サーバー起動
```

### ビルド

```bash
npm run build          # 本番用ビルド
npm run serve          # ビルドしたサイトをローカルで確認
```

### メンテナンス

```bash
npm run clear          # キャッシュをクリア
npm run write-translations  # 翻訳ファイル生成
npm run write-heading-ids   # 見出しIDを自動付与
```

## カスタマイズ

### サイト情報の変更

`docusaurus.config.ts` を編集します：

```typescript
const config: Config = {
  title: 'あなたのサイト名',
  tagline: 'キャッチフレーズ',
  url: 'https://your-site.com',
  // ...
};
```

### カラーテーマの変更

`src/css/custom.css` でカラーを変更できます：

```css
:root {
  --ifm-color-primary: #2e8555;
  /* 他の色も変更可能 */
}
```

### サイドバーの構造

`sidebars.ts` で手動設定できます：

```typescript
const sidebars: SidebarsConfig = {
  tutorialSidebar: [
    'intro',
    {
      type: 'category',
      label: 'チュートリアル',
      items: ['tutorial/basics', 'tutorial/advanced'],
    },
  ],
};
```

## デプロイ

### GitHub Pagesへのデプロイ

1. `docusaurus.config.ts` を更新：

```typescript
url: 'https://<username>.github.io',
baseUrl: '/<repository-name>/',
organizationName: '<username>',
projectName: '<repository-name>',
```

2. デプロイ実行：

```bash
GIT_USER=<username> npm run deploy
```

### その他のホスティング

- **Netlify**: ビルドコマンド `npm run build`、出力ディレクトリ `build`
- **Vercel**: 自動検出されます
- **AWS Amplify**: ビルドコマンド `npm run build`、出力ディレクトリ `build`

## 高度な機能

### バージョニング

```bash
npm run docusaurus docs:version 1.0.0
```

### 多言語対応

`docusaurus.config.ts` で設定済み（日本語・英語）

### 検索機能の追加

プラグインを追加してください：

```bash
npm install @docusaurus/plugin-search
```

## 参考リンク

- [Docusaurus公式ドキュメント](https://docusaurus.io/)
- [マークダウン記法](https://docusaurus.io/docs/markdown-features)
- [MDX（Markdown + React）](https://mdxjs.com/)

## トラブルシューティング

### ポートが使用中の場合

```bash
PORT=3001 npm start
```

### キャッシュをクリア

```bash
npm run clear
rm -rf node_modules package-lock.json
npm install
```

### Node.jsバージョンエラー

Node.js 20以上が必要です。nvmを使用してバージョンを切り替えてください：

```bash
nvm install 20
nvm use 20
```
