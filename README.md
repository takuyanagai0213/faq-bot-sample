# FAQ Bot Sample

Claude in Slack を使った FAQ Bot の検証用リポジトリです。

## 構成

```
faq-bot-sample/
├── CLAUDE.md           # Claude への指示（FAQ参照方法）
├── README.md           # このファイル
└── docs/
    └── faq/
        ├── general.md      # 一般的な質問
        ├── account.md      # アカウント関連
        ├── billing.md      # 請求・プラン関連
        └── technical.md    # 技術的な質問
```

## セットアップ手順

### 1. GitHubリポジトリを作成

```bash
# このリポジトリをGitHubにプッシュ
gh repo create faq-bot-sample --public --source=. --push
```

### 2. Claude Code on Web でリポジトリを接続

1. https://claude.ai/code にアクセス
2. GitHubアカウントを接続
3. `faq-bot-sample` リポジトリを認証

### 3. Slack で Claude を設定

1. Slack App Marketplace から Claude アプリをインストール
2. Claude アプリの App Home で「Connect」をクリック
3. ルーティングモードを「Code + Chat」に設定

### 4. 検証

Slack で以下のようにメンションして質問:

```
@Claude パスワードをリセットする方法を教えて
```

```
@Claude 料金プランについて教えて
```

```
@Claude APIのレート制限は？
```

## FAQ コンテンツの追加方法

1. `docs/faq/` に新しいマークダウンファイルを追加
2. `CLAUDE.md` の FAQ Documents セクションを更新
3. コミット & プッシュ

## 注意事項

- Claude Code for Slack はコーディングタスク向けに最適化されています
- 純粋な Q&A には通常の Claude in Slack が適している場合があります
- リポジトリの CLAUDE.md は Claude Code セッション開始時に読み込まれます
