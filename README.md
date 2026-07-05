# 田舎でこの先生きのこるには

十勝の畑作農家が試す、田舎 × DX × サイドFIREの生存戦略ブログ。

- 静的サイトジェネレーター: Hugo（テーマは自作・このリポジトリに同梱）
- ホスティング: Cloudflare Pages
- 公開URL: https://inaka-kinokoru.pages.dev/

## Cloudflare Pages のビルド設定

| 項目 | 値 |
|---|---|
| Framework preset | Hugo |
| Build command | `hugo` |
| Build output directory | `public` |
| 環境変数 | `HUGO_VERSION` = `0.163.3` |

※ 環境変数 `HUGO_VERSION` は必ず設定すること。未設定だと古いHugoでビルドされ、失敗することがある。

## フォルダ構成

```
inaka-kinokoru/
├── hugo.toml            # サイト全体の設定（タイトル・タグラインなど）
├── content/
│   └── posts/           # ★記事はここに .md を置くだけ
├── layouts/             # ページの骨組み（テンプレート）
├── assets/css/main.css  # デザイン（配色・文字まわり）
└── static/              # ファビコンなどそのまま配信するファイル
```

## 記事の書き方（日常運用）

1. `content/posts/` に `YYYY-MM-DD-記事名.md` を作る
2. 冒頭に以下を書く（フロントマターと呼ぶ）

```markdown
---
title: "記事タイトル"
date: 2026-07-03
description: "検索結果に出る説明文（省略可）"
---

ここから本文。Markdownで普通に書く。
```

3. GitHubにpushすると、1〜2分で自動的にサイトへ反映される

下書きにしたい場合はフロントマターに `draft: true` を足す（本番には出ない）。

## ローカルでプレビューする場合（任意）

```bash
hugo server
# → http://localhost:1313 で確認
```

