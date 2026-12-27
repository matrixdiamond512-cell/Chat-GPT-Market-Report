# Google API総合監査報告書

GOOGLE-API-COMPLIANCE-20261227-01　｜　作成日時 2026-12-27 12:57:43 JST　｜　監査資料・部分完了

対象 matrixdiamond512-cell/Chat-GPT-Market-Report　｜　main `158a9c22622cd569708ef864857c663fc159ae04`

## 結論　部分完了

**最優先は、止めている配信を再開する意図があるかを確認すること。** 12月27日に閲覧した ChatGPT の本文・図解・復旧・各時刻の定時タスクは一時停止中だった。これと並行してデータ収集、GAS、GitHub Actions、Pages は動いている。現在の不達を2027年の制度変更に帰属させる根拠はない。今回の本番変更は0件。再開、手動実行、権限調整、移行、削除を行っていない。

- **2027-02-01** に Workspace AI Tools Addendum が発効。AI が操作する経路や AI 照会用に Google のユーザーデータを体系的に取得する経路は、認定された内部例外がなければ Google MCP または指定 CLI が必要。Google API を使う固定処理全部の移行は根拠不足。個人・非商用の一括免除も確認できない。[追加規約](https://workspace.google.com/terms/ai-tools/)・[適用日](https://developers.google.com/workspace/guides/quota-usage-tiers)
- **2027-04-01** に標準上限と Scaled 課金が適用。請求先リンクは確認したが、共有 SA の属するプロジェクトの層・ピーク・請求先を結び付けられず、金額は未確定。標準枠の固定処理、Sheets 読戻し、PNG 検証等は条件を満たせば継続候補。
- **移行必須と特定した本番箇所は0件。** 外部 AI の実装は PROVIDER DEPENDENT、AI 向け取得と公開履歴は HOLD。非該当・適合と断定したルートはない。監査の部分完了は規約対応完了や配信再開許可を意味しない。

[Google API利用台帳](<Google API利用台帳.md>)　／　[規約・実装対応表](規約・実装対応表.md)　／　[現行システム接続構成図](現行システム接続構成図.md)　／　[移行作業計画書](移行作業計画書.md)

## 基準と調査範囲

目的は既存機能を維持できるか、期限までにどこを確認・移行すべきかを判断すること。共通 CORE と data-tool の入出力・日付・照合観点を使った読取監査。主対象は [固定 main](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/tree/158a9c22622cd569708ef864857c663fc159ae04)。正本、PR、既存作業ツリーを変更しない。コードの存在、成功表示、仕様書だけで運用成功を認定しない。

- AGENTS.md、README、HANDOFF、docs/system/DOCUMENT_CONTROL.md（冒頭2.3、11/17）、requirements・specification・operations、project-control の既存記録を参照。仕様の冒頭は2.2（11/04）。末尾の11/21 図解・監視日付・日跨ぎ追補まで確認。Drive の文書管理台帳・システム仕様書は固定IDを照合し、同じ日跨ぎ追補を確認した。二つの全文一致は未検証。GitHub 固定パスと Drive 固定文書は対で管理し、この監査は別の証拠資料とする。
- Google Drive for desktop の My Drive 登録、ミラーのルート実体識別子、ローカルの親・対象ディレクトリ、Drive 上の親子関係を照合。対応するローカル作業ツリーは Codex Projects/WEBマーケットレポート。main は f4dd2b9fe9b4c431df97c4bd6c39e48f93d34341。ローカル追跡先 4e32b410f6be7d7e51cc00d6079756642feac02d に対し先行738、遅れ4781。これは現在のリモートとの差ではない。変更28、未追跡32ファイル。インデックス187件と固定mainをパス・blobで比較し186件共通、113件同一、73件差異、ローカルのみ1件、リモートのみ2371件。別の同名 master は origin 表記不一致、変更1・未追跡表示134で採用せず。fetch・checkout・統合なし。
- 監査前235ブランチ、未マージの開いたPR31件（#230 #229 #206 #204 #203 #202 #201 #200 #199 #188 #184 #183 #182 #181 #180 #175 #170 #165 #151 #150 #145 #133 #130 #129 #128 #97 #94 #93 #90 #81 #73）。30日内はmain 5,019件、#94 の codex/market-data-completeness-recovery 3件はCI。#94 先端・10/30実行版・10/13診断版もキーワード走査（対象2,047／2,046／1,656ファイル）。#230 の TEST_ONLY Writer、#206 の Cloud Run 試験は未統合。全枝のデプロイ有無までは確定できない。
- main の再帰ツリーに省略なし。2,557ファイル中 PNG18・ICO1を除く2,538件をアーカイブから本文走査。Python214、JS149、MJS6、GAS27、YML109、JSON1,530、JSONL320、SH1、TS・PS1は該当拡張子なし。指定語、認証名、URL、組込みサービス、共有クライアント、ワークフローと動的参照候補を抽出。旧配布 .gs.txt 2件も確認。広い初回照合687件にはURL文字列・テスト・記録を含む。置換文字のある過去JSON5件、実行時生成、外部管理のコード・認可は限界。埋め込みや AI 索引の本番保存実装は特定できなかった。

## 現行運用と障害の切り分け

config/report_schedule.json 2–25 と正式仕様は平日08:00・12:00・16:00・21:00 JST、週末なし。収集、取り込み、検証には別時刻がある。朝の収集起動は06:28から、日中の主収集は11:28・15:28・20:28。保存済み Docs の取込設定は各枠後15・30・55分と翌時25分、検査は各枠45分。GitHub の起動時刻は予定より遅れることがある。

|優先度・段階|観測結果|判断と次の確認|
|---|---|---|
|最優先　本文・図解|ChatGPT 予定一覧で関連14行を抽出。本文優先、図解独立、未発行復旧、保存監視、英日各時刻等が一時停止。本文の前回表示は11/27 08:01。直接保存不能、PNG未生成、正式配信保留の自己報告。|停止日時、理由、他環境は未確定。同名11/27文書の存在だけで作成主体を断定しない。再開指示なし。|
|高　原本探索|Docs取込161回中157失敗。[51835855873](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51835855873) は12月月親が0件で BLOCKED_MONTHLY_FOLDER_ACCESS。成功例 [46074831851](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/46074831851) にも原稿タイトル不一致があった。|Drive で12月本文・図解の標準月名と12/25 21時の標準本文名を検索し該当なし。未作成、別名、権限不足を区別できない。非限定検索で代替しない。|
|高　検証|定時検査81回全敗、[51832934086](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51832934086) は図解月親の一意検索0件。watchdog 101回全敗、[51830579377](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51830579377) は12/25 21時の正規JSON欠落。|PNG 本体が破損した証拠ではない。対象枠、親、画像、原稿、JSONを別々に照合。|
|高　市場データ|朝のanchor 182回全敗。[51885128742](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885128742) は reportReady=false、更新なし。日中anchor 60回全敗。終値監査は20回中18成功。[51816439116](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51816439116) に主要空欄471、追加空欄5849、補完0。|空欄数はスクリプト集計で全件必須欠損を意味しない。[48700870953](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/48700870953) 読戻し差異、[48517299168](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/48517299168) 日付重複。[51801975950](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51801975950) は日米業種同期成功。価格の正確性は未判定。|
|高　公開|最新同期177回成功、[51933345076](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51933345076) も10/13 16時の既存枠。Pages [52051122661](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52051122661) 成功。|[公開一覧](https://matrixdiamond512-cell.github.io/Chat-GPT-Market-Report/reports.json) は162件、先頭10/13 16時。[dashboard](https://matrixdiamond512-cell.github.io/Chat-GPT-Market-Report/data/dashboard.json) の最新も同枠。両方とも固定mainとのSHA-256先頭16桁一致（順に3FEBAE92F8D52DAD、C8A9F2B879B88D72）。11/20 16時の個別JSONはmainで200、Pagesで404。index.html は双方200・バイト差あり。配信変換やキャッシュ等の原因は未確定。|

## 起動・認証・権限

- Actions を 2026-11-27 12:38:33 以上、12-27 12:38:33 未満 JST の3日刻み10区間でページ取得。区間件数合計と一意run IDがともに5,022。成功3,226、失敗1,404、取消358、スキップ34。登録129件（自動Pages含む）は active。登録履歴と main YAML は別集計。主要17ジョブの既存ログを抽出し、全ログの個別検証は未実施。選択した旧経路のみ9/28以降に拡張。実行SHAと直近時刻は台帳末尾。
- Sheets の GitHub_Market_Import A1:E5 に IMPORTDATA と chatgpt_input.csv。ChatGPT_Market_Input の同範囲に12/22日付、終値一覧 A1:A380 の日付文字列に12/21を確認。全範囲の最新日や個々の生成元は断定しない。run_market_data_window.py:344 の説明はその受渡しに限定する。別の終値補完・業種更新と競合しないか再確認。
- GAS 実行一覧の標本50件（12/27 08:57:47–12:42:47）は完了表示。syncVerifiedMarketDataIfChanged は約5分間隔、Master1230 と0930Retry、出来高2関数も観測。マイトリガー20行に主4枠の約30分後、再試行4、23時台の回復、出来高系、起動時メニュー、無効な金更新等。週末の実行もあり、関数完了は新規発行を証明しない。実行者別の全30日履歴と配備ソース同一性は未確定。
- 終値一覧は SA 編集、11月の文書・図解月親は同一 SA 閲覧。正式管理フォルダは所有者と編集者。標本では全員公開の許可なし。GitHub Secrets の値とは照合していない。S05・S12 は読み取り専用化、S14–17 は Drive スコープ縮小の試験候補。失効、鍵の保管全体・最終使用・代理権限は未確認。
- GitHub 登録名のみ。リポジトリは GOOGLE_SERVICE_ACCOUNT_JSON、MARKET_DATA_SPREADSHEET_ID、MARKET_DATA_TEST_SPREADSHEET_ID、FMP_API_KEY、OPENAI_API_KEY、OPENAI_PROJECT_ID。apps-script-production は APPS_SCRIPT_ID、APPS_SCRIPT_OAUTH_JSON。GAS 配備用は authorized_user。report-publication、github-pages の環境別登録名は取得結果なし。認証値の閲覧・出力・更新なし。
- Cloud Console の関連3プロジェクトは課金先にリンク。Script同期用は Apps Script API と Web・Desktop OAuth、影環境と試験用は Cloud Run Admin・Scheduler API、試験用は Sheets API も表示。30日表示で Script API と試験用 Sheets の件数欄は「—」。ゼロの証明ではない。影のサービス1、試験サービス1とジョブ2（うち使用不可1）。Scheduler は影2件停止、試験の単発1件停止、07:47／53／57 の試験3件は有効・直近成功。**共有 ACL の SA から得た所属はこの3件に一致しない。** 本番定時経路や本番の請求先とは断定しない。

## 保存と外部提供元

|データ|現状・期間|判断|
|---|---|---|
|Drive 本文・図解、終値、独自市場履歴、開発資料|月別・履歴として維持。自動削除日は未特定。|ユーザーデータは技術情報の30日規則から除外。自作原本を日数だけで削除しない。契約・原資料の許諾・利用目的は別に必要。|
|GitHub の原文複製、CSV、JSON、画像、URL・版・ハッシュ|公開リポジトリと履歴に残り得る。|G §5(e) と W、T §2(a,d) を確認。独自生成物と Google 経由の複製を分け、解除後に消せない複製は事前審査。|
|一時ダウンロード、OCR、APIキャッシュ、ログ|G25 は一時2ファイルをゴミ箱へ移す実装。完全消去・失敗時残存・履歴TTLは未確認。|キャッシュヘッダ、目的終了、取消しを確認。エラー由来の技術的知見はAIの取得・参照を含め個別評価。|
|AIメモリ、索引、埋め込み、派生技術情報|提供元の保管場所・利用・消去実績は不可視。|T §2(b) の対象なら初回取得から最長30日、取消し等が早ければ保持を終了。利用者データも解除後は別規定。プロバイダーの自己申告だけでPASSにしない。|

## 他プロジェクトの簡易調査

公開版では非公開リポジトリの固有識別子を伏せる。各既定ブランチの主要なコード・設定・資料拡張子を8 MiB以下で照合。依存物・認証ファイルは除外。稼働の証明ではない。

- バックテスター（377件）はデスクトップ同期の記述、直接APIは対象外との記録。データ管理（2件）は転送用 OAuth と Drive v3 の設計があり、作業枝には rclone による一覧、アップロード、検証、ダウンロードの実装。固定転送として別途権限・料金・AI利用目的を確認。
- 取引アプリ本体217、MT5版1,456、取引日誌35、AI開発環境11件では検索対象の直接接続は未検出。動的連携、ローカル独自版、外部ツールは未確定。
- Codex 共通指示の Drive ミラー保管は D、コネクタ呼出は B。共通開発管理資料で直接クライアントを特定せず。ChatGPT 共通運用規程は Drive の指定名検索で一意に特定できず HOLD。今回のコネクタ利用はユーザー指定のメタデータ、対象文書・表の読取。Claude の利用実績は不明。

## 本人・管理者による確認事項

1. [ChatGPT の予定](https://chatgpt.com/schedules)で停止が意図通りか確認。Drive では正式な12月親の有無、場所、実行者の権限、対象原稿・図解の存在を確認。現時点では再開や共有の変更をしない。
2. [Cloud Console](https://console.cloud.google.com/) のプロジェクト選択で共有 SA 所属と API の消費プロジェクトを管理者が照合。API とサービスの有効一覧・割当、Workspace Dashboard の Modeled impact / Cost estimator、課金先・層、IAM の最終使用と委任を確認。個人契約か組織か、組織なら特権管理者の内部例外認定を確認。鍵やトークンは共有不要。
3. [GAS 実行履歴](https://script.google.com/home/executions)で作成者別に実行版とトリガーを突合。提供元にはAIの接続先、Google MCP利用、データの保持・学習利用・解除後消去を照会し、公開許諾と履歴の撤回方針を確認。

## 証拠と限界

管理IDを実行IDとする。E0 構造・設定、E4 既存実行履歴、E5 Drive実物と公開HTTPまで部分到達。調査対象の配信受入は FAIL、権限・保持の全容は UNKNOWN、修正・配信試験・回帰試験は NOT_RUN。検査用の一時コードは本番に残さない。更新対象は本監査5文書だけ。保存と独立読戻しの成否は提出時に報告する。未確認項目の解消後に経路別の判定を更新する。
