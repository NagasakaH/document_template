---
sidebar_position: 1
---

# 基本的な使い方

Docusaurusの基本的な使い方を学びましょう。

## マークダウンの書き方

### 見出し

```markdown
# H1見出し
## H2見出し
### H3見出し
```

### リスト

箇条書き：
- アイテム1
- アイテム2
  - ネストしたアイテム

番号付きリスト：
1. 最初
2. 次
3. 最後

### コードブロック

```javascript
function hello() {
  console.log('Hello, Docusaurus!');
}
```

### リンク

[Docusaurus公式サイト](https://docusaurus.io/)

### 画像

```markdown
![代替テキスト](/img/example.png)
```

## フロントマター

各マークダウンファイルの先頭にメタデータを追加できます：

```markdown
---
sidebar_position: 1
title: カスタムタイトル
description: ページの説明
keywords: [docusaurus, markdown, documentation]
---
```

## Admonitions（警告ボックス）

:::tip ヒント
便利な情報をここに書きます。
:::

:::info 情報
補足情報をここに書きます。
:::

:::caution 注意
注意事項をここに書きます。
:::

:::danger 警告
重要な警告をここに書きます。
:::

## 次のステップ

詳細な機能については、次のページをご覧ください。
