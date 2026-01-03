---
sidebar_position: 2
---

# 高度な機能

Docusaurusの高度な機能を活用しましょう。

## MDXの活用

DocusaurusはMDX（Markdown + JSX）をサポートしています。これにより、マークダウン内でReactコンポーネントを使用できます。

### インタラクティブな要素

```mdx
export const Highlight = ({children, color}) => (
  <span
    style={{
      backgroundColor: color,
      borderRadius: '2px',
      color: '#fff',
      padding: '0.2rem',
    }}>
    {children}
  </span>
);

これは <Highlight color="#25c2a0">緑色</Highlight> のハイライトです。
```

## タブの使用

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
  <TabItem value="js" label="JavaScript" default>
    ```javascript
    console.log('Hello from JavaScript!');
    ```
  </TabItem>
  <TabItem value="py" label="Python">
    ```python
    print('Hello from Python!')
    ```
  </TabItem>
  <TabItem value="java" label="Java">
    ```java
    System.out.println("Hello from Java!");
    ```
  </TabItem>
</Tabs>

## ドキュメントのバージョニング

複数のバージョンのドキュメントを管理できます：

```bash
npm run docusaurus docs:version 1.0
```

## カスタムページの作成

`src/pages/` ディレクトリにReactコンポーネントを配置すると、カスタムページを作成できます。

## プラグインの追加

### 検索機能

```bash
npm install @docusaurus/plugin-search
```

### Google Analytics

docusaurus.config.tsに追加：

```typescript
presets: [
  [
    'classic',
    {
      gtag: {
        trackingID: 'G-XXXXXXXXXX',
      },
    },
  ],
],
```

## デプロイ

### GitHub Pagesへのデプロイ

```bash
npm run build
npm run deploy
```

### 他のホスティングサービス

- Netlify
- Vercel
- AWS Amplify
- Azure Static Web Apps

ビルドコマンド: `npm run build`
出力ディレクトリ: `build`

## カスタムCSS

`src/css/custom.css` でスタイルをカスタマイズできます。

```css
:root {
  --ifm-color-primary: #2e8555;
  --ifm-code-font-size: 95%;
}
```
