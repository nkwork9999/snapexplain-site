# SnapExplain Web (Cloudflare Pages)

App Store Connect 用のプライバシー / サポート / ライセンスページと、リリース時のランディング。素 HTML + CSS、ビルド不要。

## 構成

```
sites/web/
├── index.html       # ランディング（App Store バッジ + 訴求）
├── privacy.html     # プライバシーポリシー (App Store Connect 必須)
├── support.html     # サポート (App Store Connect 必須)
├── licenses.html    # OSS 表記
├── style.css        # 共通スタイル
└── README.md
```

## ローカル確認

```bash
cd sites/web
python3 -m http.server 8080
# → http://localhost:8080
```

## Cloudflare Pages デプロイ

### 初回セットアップ

1. **Cloudflare Registrar でドメイン取得**（例 `snapexplain.app`、$10〜15/年）
2. リポジトリを GitHub に push (`snapexplain-site` 等。SnapExplain 本体と分けるのが安全)
3. Cloudflare ダッシュボード → **Workers & Pages** → Create → **Pages** → Connect to Git
4. リポジトリを選択、ブランチ `main`
5. ビルド設定:
   - **Build command**: なし（空欄）
   - **Build output directory**: `/sites/web`（本体リポと同居の場合）or `/`
6. デプロイ完了後、Custom domains で `snapexplain.app` を割り当て

### 更新

```bash
git add sites/web && git commit -m "site: update" && git push
# → Cloudflare Pages が自動デプロイ
```

## App Store Connect への登録

| 項目 | URL |
|---|---|
| Marketing URL | `https://snapexplain.app/` |
| Privacy Policy URL | `https://snapexplain.app/privacy` |
| Support URL | `https://snapexplain.app/support` |

ドメイン未取得の段階では `*.pages.dev` のサブドメイン（例 `snapexplain.pages.dev`）でも提出可能。

## 編集メモ

- 配色はアプリアイコンに合わせる（`--bg-deep`, `--accent` = #F4E6BA）
- 「データ収集なし」表記は App Privacy ラベルと食い違わないよう注意
- メールアドレスは支援用に専用エイリアス推奨（現状 `nkwork1234@gmail.com` 直書き）
- App Store リリース後は `index.html` の App Store バッジを実 URL にリンク
