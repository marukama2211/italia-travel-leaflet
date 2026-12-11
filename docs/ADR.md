# ADR（Architecture Decision Records）草案：旅行管理アプリ（TabiShiori）

本ドキュメントは、「家族共有・AI連携 旅行管理Webアプリ（TabiShiori）」における主要なアーキテクチャ上の意思決定、比較検討した代替案、および採用に伴うトレードオフ（制約と再検討条件）を記録する。

- **関連PRD:** `travel-app-prd-draft.md`
- **決定者（Decision Owner）:** 開発者本人
- **決定日（Decision Date）:** 2026-12-11（Firebase完結方針で更新）

## ADR-001：ホスティング・認証・データストアの選定（Firebase 統一）
- **ステータス:** Accepted
- **関連要件:** FR-01, FR-03, FR-04, AC-02, AC-04
- **決定事項:** 認証（Googleログイン）、データベース（Cloud Firestore）、ホスティング（Firebase Hosting）を **Firebase（Spark 無料枠）** に統一する。

### 背景と制約
- 家族4名のみが利用する私的アプリであり、インフラ維持費は無料枠内に収めたい。
- 旅先（地下鉄・機内・海外）での利用が多いため、オフライン永続化とオンライン復帰時の自動同期が重要。
- 過去のGAS＋Google Sheets＋StatiCrypt案では、共通パスワード方式による個人識別不可、CORS/302リダイレクト制約、ロック・擬似ロールバックの自前実装コストが課題となった。

### 比較検討した選択肢

| 選択肢 | メリット | デメリット・不採用理由 |
| :--- | :--- | :--- |
| **A. Firebase（Auth + Firestore + Hosting）（採用）** | ・Googleログインと `firestore.rules` で4名限定のアクセス制御が堅牢<br>・`onSnapshot` と IndexedDB オフライン永続化が標準で利用可能<br>・StatiCrypt のような手動暗号化・独自ロック機構が不要 | ・Googleアカウントのログイン操作が初回のみ必要<br>・Firebase Console でのルール・プロジェクト管理が必要 |
| **B. GAS + Google Sheets + GitHub Pages + StatiCrypt（旧案）** | ・Sheets GUIで管理者が直接緊急修正できる<br>・Googleアカウント不要で合言葉のみで使える | ・GAS の `302` リダイレクトや `LockService` 擬似ロールバックなど実装・運用が複雑<br>・共通パスワードのため個人ごとのアクセス遮断や権限分離が困難 |
| **C. Cloudflare Pages + Workers + D1** | ・エッジで高速、SQL（D1）が使える | ・リアルタイム同期やオフライン永続化を自前で組む必要があり、4人規模のしおりアプリには実装負荷が大きい |

### Consequences（影響）と Revisit Conditions（再検討条件）
- **良い影響:** 認証・リアルタイム同期・オフライン対応を最小コードで実現でき、`Repository` インターフェース越しに `LocalAdapter` と切り替えることで開発初期のモック検証も容易になる。
- **悪い影響・受容するリスク:** 家族のGoogleアカウントを事前に `firestore.rules` の許可リストへ登録する必要がある。
- **Revisit Conditions（再検討条件）:** 家族がGoogleログインを使えない事情が生じた場合はメールリンク認証へ切り替え、Spark枠を超える大規模運用へ変化する場合は別BaaSを検討する。

## ADR-002：Gemini API 呼び出し構成（Firebase 完結：Firebase AI Logic 採用）
- **ステータス:** Accepted
- **関連要件:** FR-05, AC-05
- **決定事項:** Firebase 完結構成とし、Phase 1 では **Firebase AI Logic（`firebase/ai` ＋ Firebase App Check ＋ Gemini Developer API 無料枠）** を採用する。フロントエンドは `AiProvider` インターフェースで抽象化し、将来サーバー側処理が必要になった場合は **Cloud Functions for Firebase ＋ `@google/genai`** へ差し替え可能な構造を維持する。

### 背景と制約
- ホスティング・認証・DBと管理基盤を Firebase に一本化し、Cloudflare Pages Functions などの別プラットフォーム併用による環境変数・デプロイ先の分散を避けたい。
- クライアントコード内に生の `GEMINI_API_KEY` を埋め込むことはセキュリティ上禁止である。
- Phase 1 は Spark 無料枠（請求先アカウント登録なし）の範囲で完結させたい。

### 比較検討した選択肢

| 選択肢 | メリット | デメリット・不採用理由 |
| :--- | :--- | :--- |
| **A. Firebase AI Logic（`firebase/ai` ＋ App Check）（採用）** | ・Firebase 完結かつ **Spark 無料プラン** で Gemini Developer API を利用可能<br>・Firebase 側のプロキシと App Check により API キーをクライアントコードに埋め込まずに済む<br>・ユーザー単位のレート制限やモデル切替を Remote Config 等と連携しやすい | ・`@google/genai` SDK ではなく `firebase/ai` を使うため、独自のサーバー側前処理（気象API結果のサーバー結合等）を挟みにくい |
| **B. Cloud Functions for Firebase ＋ `@google/genai`** | ・Firebase 完結のまま `@google/genai` や外部API（Open-Meteo等）をサーバー側で自由に組み合わせられる | ・Cloud Functions のデプロイには **Blaze プラン（請求先登録）** が必須となるため、Phase 1 の Spark 無料枠前提では見送り |
| **C. Cloudflare Pages Functions ＋ `@google/genai`** | ・無料枠のまま `@google/genai` をサーバー実行できる | ・Firebase 以外のホスティング／プロキシ基盤が増え、構成・シークレット管理が分散するため不採用 |

### Consequences（影響）と Revisit Conditions（再検討条件）
- **良い影響:** 認証・DB・ホスティング・AI呼び出しのすべてを Firebase 単一プロジェクトで完結でき、Spark 無料枠のまま運用開始できる。
- **悪い影響・受容するリスク:** サーバー側での高度なオーケストレーションや外部API秘匿キーの併用が必要になった場合は、`firebase/ai` 単体では不足する。
- **Revisit Conditions（再検討条件）:** Phase 2 で気象API連携やサーバー主導のリプラン処理などを本格導入し、サーバー側で `@google/genai` を動かす必要が生じた時点で、Blaze プランへ切り替えて Cloud Functions for Firebase 版 `AiProvider` を実装する。

## ADR-003：AI権限境界と Human-in-the-Loop（編集フォーム引き渡し）設計
- **ステータス:** Accepted
- **関連要件:** FR-05, AC-05
- **決定事項:** Gemini API にはデータベースへの直接書き込み権限を与えず、**構造化出力（JSON Schema）＋ `zod` 検証を通した候補データを既存の手動編集フォーム／確認モーダルへ引き渡し、ユーザーの保存操作でのみ反映する**。

### 比較検討した選択肢

| 選択肢 | メリット | デメリット・不採用理由 |
| :--- | :--- | :--- |
| **A. 既存の手動編集フォームへの下書き引き渡し（採用）** | ・専用の「AI反映エンジン」や提案キューDBを別途作らずに済み、実装がシンプル<br>・必ず人間の目視確認と通常の保存・マージ経路を通るためデータが壊れない | ・一括生成（複数日分）のときだけチェックボックス付きプレビュー画面が別途必要 |
| **B. AI提案専用テーブル＋承認API（旧GAS案の `applyAiChanges`）** | ・差分比較や有効期限管理を厳密に制御できる | ・家族4人のアプリに対して状態管理が重く、編集フォームと保存経路が二重化する |
| **C. AI出力をそのまま Firestore へ自動保存** | ・ワンクリックで完結する | ・ハルシネーションや誤解釈で予約情報・既存日程が上書き破壊されるリスクが高いため不採用 |

### Consequences（影響）
- チャット欄やコンシェルジュ機能を自由に使えるようにしても、データ破壊が起きない安全な境界線を維持できる。
- 在外公館などの重要連絡先も同様に「検索・取得結果の確認画面 → ユーザー承認後に保存」を必須とする。

## ADR-004：地図連携方式の選定
- **ステータス:** Proposed
- **関連要件:** FR-02-5
- **決定事項:** Phase 1 の基本は **APIキー不要の Google Maps 検索URL生成**（`https://www.google.com/maps/search/?api=1&query=...`）を採用し、画面内埋め込みが必要な場合のみ **リファラー制限付き Maps Embed API** を任意で追加する。

### 理由とトレードオフ
- 地図SDKや Places API を全面導入すると Google Cloud の請求設定・キー管理・クォータ監視が必要になる。
- スマホで実際にルート案内を使う場面では、アプリ内地図より Google マップアプリへ直接飛ぶ方が操作性・最新営業情報の面でも優れている。

## ADR-005：データモデルと同時編集の競合解決戦略
- **ステータス:** Accepted
- **関連要件:** FR-03-4, FR-04-1, AC-03
- **決定事項:** Firestore 上で `trips/{tripId}/days/{dayId}` の**日単位ドキュメント**に `items` 配列を持たせ、`rev` による楽観ロックと `domain/merge.ts` による**項目単位（`updatedAt` 比較）のマージ**を行う。また、日時は `Date` 型ではなく文字列（`YYYY-MM-DD` / `HH:mm`）＋ IANA タイムゾーンで永続化する。

### 理由とトレードオフ
- **日単位ドキュメント:** 家族が別々の日を同時に編集した際にそもそも衝突せず、1日の予定件数（数件〜十数件）なら配列内包で十分なパフォーマンスが出る。
- **配列順表示:** 時刻未定の予定を扱えるよう、表示順は時刻ソートではなく配列順とし、「時刻順に並べる」機能は任意操作として提供する。
- **文字列日時:** 端末のローカルタイムゾーン（日本時間と現地時間）の違いによる日付ズレバグを構造的に防げる。

## ADR-006：テーマ着せ替えとフェーズ分割方針
- **ステータス:** Accepted
- **関連要件:** FR-02, Section 6.1
- **決定事項:** アプリのレイアウト・操作UI（器）は共通化し、配色・フォント・表紙・通貨・タイムゾーンを `Trip` データのテーマ設定（CSS変数）で切り替える構造にする。開発は **Phase 1（単一イタリア旅プランで確実に動かす基盤）** と **Phase 2（複数管理・行き先別自動テーマ・高度AI拡張）** に明確に分離する。

### 理由とトレードオフ
- 最初から複数旅管理・自動テーマ生成・気象API・動画生成まで一度に組むと、MVP到達前にUIと仕様が複雑化するため。
- Phase 1 の段階からデータスキーマ（`TripSchema` やテーマCSS変数）だけを汎用にしておくことで、Phase 2 への拡張時に作り直しを防げる。
