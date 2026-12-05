# AGENTS.md

このドキュメントは、本リポジトリ（`italia-travel-leaflet`）で作業するコーディングエージェント向けの作業ルールを定めたものです。

## Git ブランチ運用・作業フロー

### 基本ルール
- コードやドキュメントの変更は必ず作業用ブランチ上で行い、`main` ブランチ上で直接作業しないでください。

### 1. 作業開始前（現在のブランチが `work` でない場合）
- まず `main` ブランチを最新の状態に更新してから、作業用ブランチ `work` を作成して作業を開始してください。
  ```bash
  git checkout main
  git pull origin main
  git checkout -b work
  ```
- すでに作業を終えてマージ済みの古いローカル `work` ブランチが残っている場合も、新規作業の開始時は明示的な継続指示がない限り `main` を最新化してから `work` を切り直してください。

### 2. すでに `work` ブランチにいる場合
- **現在のブランチが `work` の場合は「作業中」とみなします。**
- **ユーザーからの明示的な指示がない限り、`main` からのマージ（`git merge main`）やリベース、ブランチの切り替え・作り直しは行わないでください。**
- そのまま現在の `work` ブランチ上で作業を継続してください。

### 3. 作業完了時
- 変更内容・差分を確認した上でコミットし、`origin/work` へプッシュしてください。
- その後、`main` ブランチ宛のプルリクエスト（PR）を作成してください。
- PR のタイトルと本文（概要）は日本語で作成してください。
  ```bash
  git add <変更ファイル>
  git commit -m "<変更内容の要約>"
  git push -u origin work
  gh pr create --base main --head work --title "<日本語のタイトル>" --body "<日本語の概要>"
  ```
- ユーザーの指示なく `main` ブランチへ直接コミット・プッシュ・PR マージを行わないでください。

## リポジトリ構成上の注意
- GitHub Pages の公開コンテンツは `public/` ディレクトリ配下に配置します。
- `public/index.html` は `main` ブランチの `public/` 配下の HTML ファイルを GitHub API で自動取得して一覧表示します。
- `.github/workflows/pages.yml` により、`main` へのプッシュ時に `public/` の内容がデプロイ用の一時ディレクトリへコピーされ、`README.md` を除外した上で GitHub Pages へ公開されます。
