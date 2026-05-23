# snapexplain-site

[SnapExplain](https://github.com/nkwork9999/snapexplain) — オンデバイス AI で画像の文字を解説する iOS アプリ ── の **静的サイト**。App Store Connect が要求するプライバシーポリシー / サポートページを Cloudflare Pages でホストする。

## 構成

```
.
├── index.html       ランディング (App Store バッジ + 訴求)
├── privacy.html     プライバシーポリシー — App Store Connect 必須
├── support.html     サポート + FAQ — App Store Connect 必須
├── licenses.html    OSS 表記
├── style.css        共通スタイル
└── DEPLOY.md        Cloudflare Pages デプロイ手順
```

ビルドステップなし。素 HTML + CSS のみ。

## ローカル確認

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## デプロイ

[DEPLOY.md](DEPLOY.md) 参照。Cloudflare Pages に GitHub 連携、`main` push で自動デプロイ。

## 関連

- [SnapExplain (iOS アプリ本体)](https://github.com/nkwork9999/snapexplain) — 未公開時はリンク無効
