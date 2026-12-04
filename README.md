# イタリア家族旅行 2027 ガイド集 (`italia-travel-leaflet`)

2027年3月のイタリア家族旅行に向けた、A4印刷用ガイドブック・要予約手配ガイド・街歩きマップガイドなどの静的 HTML ファイルを管理し、GitHub Pages で公開するためのリポジトリです。

## ディレクトリ構成

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml              # public/ を GitHub Pages へデプロイするワークフロー
├── docs/
│   └── archive/
│       └── index_old.html         # 以前のルート index.html のアーカイブ
├── public/                        # GitHub Pages 公開用ディレクトリ
│   ├── index.html                 # 公開 HTML ファイル一覧ページ
│   ├── guidebook.html             # 2027年3月 イタリア家族旅行 ガイドブック（A4縦・印刷用）
│   ├── reservation-guide.html     # イタリア4人家族旅行 要予約・手配ガイド（2027年3月）
│   └── maps-guide.html            # 2027年3月 イタリア家族旅行 Googleマップ＆街歩きガイド
└── README.md
```

## 公開コンテンツ (`public/`)

| ファイル名 | 内容 |
| --- | --- |
| `public/index.html` | 公開されている HTML ファイルの一覧を表示するトップページ（GitHub API で `main` ブランチの `public/` 配下を自動取得） |
| `public/guidebook.html` | 2027年3月 イタリア家族旅行 ガイドブック（A4縦・印刷用） |
| `public/reservation-guide.html` | イタリア4人家族旅行 要予約・手配ガイド（2027年3月） |
| `public/maps-guide.html` | 2027年3月 イタリア家族旅行 Googleマップ＆街歩きガイド |

## GitHub Pages への公開について

- `.github/workflows/pages.yml` により、`main` ブランチへのプッシュ時（および手動実行 `workflow_dispatch` 時）に `public/` ディレクトリの内容が GitHub Pages へ自動デプロイされます。
- 新しい HTML ページを公開対象に追加したい場合は、`public/` 配下に配置してください。`public/index.html` の一覧にも自動で反映されます。

## アーカイブ (`docs/archive/`)

- `docs/archive/index_old.html` は構成変更前にリポジトリルートへ置かれていた旧 `index.html` のアーカイブです。公開対象（`public/`）には含まれません。
