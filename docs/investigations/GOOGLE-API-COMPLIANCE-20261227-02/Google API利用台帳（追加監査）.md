# Google API利用台帳（追加監査）

GOOGLE-API-COMPLIANCE-20261227-02　｜　作成日時 2026-12-27 13:50:55 JST　｜　部分完了

対象 matrixdiamond512-cell/Chat-GPT-Market-Report　｜　main `158a9c22622cd569708ef864857c663fc159ae04`

## 追加監査の判定範囲

01 の69行・ID・実行一覧を継承。規約判定列を更新し、追加の稼働証拠と未解決理由を追記した。時刻の「最新」は固定集計期間の末尾。G07 欠番は旧版どおり。外部開発案件は別紙のため母数に加えない。

|判定|件数|解除・確認条件|
|---|---:|---|
|PASS|2|S18・R05 の過去の対象照合のみ。今の権限や全条文への適合を含まない|
|要対応|7|R01–03、R06、G08・13・14。原文の複製・公開経路について許諾・保持・解除手順を確定。GAS は配備有無も照合。MCP 移行件数ではない|
|HOLD|54|実行者・配備版・AI への提供目的・保持条件・本番との接続を行別に確認|
|PROVIDER DEPENDENT|5|B01–05。提供元の書面と該当プランの照合|
|対象外|1|D01 の通常保存に限った §1 移行判定|

[規約・実装対応表](規約・実装対応表（追加監査）.md) ／ [障害と配信の判定](配信障害原因調査・復旧計画書.md) ／ [前回版](<../GOOGLE-API-COMPLIANCE-20261227-01/Google API利用台帳.md>)

## 台帳の読み方

1 行は同じ目的・認証・起動条件を共有する呼び出し群。**M = 158a9c22622cd569708ef864857c663fc159ae04**。行番号は固定 SHA の1始まり。外部サービスに Git SHA はない。起動・成功数は workflow 単位。各 API 呼出や配信の成功数ではない。前回の集計期間（2026-11-27 12:38:33 以上、12-27 12:38:33 未満 JST）を固定。T1 等は規約・実装対応表の出典・項番号。

- S = spreadsheets、D = drive、文 = documents。「読」は .readonly。スコープの接頭辞は https://www.googleapis.com/auth/ 。SA はサービスアカウント。gspread の D は要求スコープで、Drive 本体の呼出を意味しない。
- REST は https://sheets.googleapis.com/v4/spreadsheets、https://www.googleapis.com/drive/v3/files、https://docs.googleapis.com/v1/documents 以下。GAS は組込みサービスを使うため REST URL は指定しない。外部 HTTP は GitHub API・公開ファイル・外部市場サイト等。設定は PropertiesService。表は SpreadsheetApp。
- 「?」は期限・実効権限等の未確認、「∞?」は Git 履歴に残り得て期限未特定。A 固定、B AI直接、C AI向け間接、D ローカル。判定は今回の重点確認範囲に限定。HOLD を継続許可に使わない。

|ID|ファイル・行|SHA|API・接続先|操作|主体・認証・権限|起動元|目的|AI|保存・保持|稼働証拠|規約判定|根拠|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|S01|[scripts/write_market_data_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/write_market_data_to_sheets.py#L180) 180–207,216,229|M|Sheets v4 /spreadsheets|認証・表取得・batchUpdate 作成|Python SA · S|下記各呼出元|共通クライアント|A/C|Sheets 継続?|利用先別|HOLD|T1–2・U・W・P。モデルへの反復提供・指揮範囲未確定|
|S02|[scripts/write_market_data_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/write_market_data_to_sheets.py#L238) 238,242,245,254,317|M|Sheets v4 /spreadsheets|values GET・clear・PUT・append・書式|Python SA · S|下記各呼出元|共通入出力|A/C|Sheets 継続?|利用先別|HOLD|T1–2・U・W・P。モデルへの反復提供・指揮範囲未確定|
|S03|[scripts/write_market_data_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/write_market_data_to_sheets.py#L320) 320–349,369|M|Sheets v4 /spreadsheets|入力と規則をクリア・更新、履歴追記|Python SA · S|update-market-data:140 手動／market-data-recovery-once:53|AI用表を構築|C|Sheets 継続?|30日内単体起動なし|HOLD|T1–2・U・W・P。モデルへの反復提供・指揮範囲未確定|
|S04|[scripts/sync_market_close_sheet.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_market_close_sheet.py#L158) 158–168,224–269,633,659|M|Sheets v4 /spreadsheets|import検証・日付行補完・ログ追記・再読|Python SA · S|market-data-08-anchor|sync_market_close_sheet|A/C|Sheets 継続?|起動 182／成功 0 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885128742)。朝の失敗標本9件は取得前に期限外。Sheets 到達を示さない|HOLD|T1–2・U・W・P。モデルへの反復提供・指揮範囲未確定|
|S05|[scripts/audit_close_sheet_missing.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/audit_close_sheet_missing.py#L122) 122–125|M|Sheets v4 /spreadsheets|欠損監査・読取のみ|Python SA · S|close-sheet-integrity|audit_close_sheet_missing|A|GitHub履歴 ∞?|起動 20／成功 18 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51816439116)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S06|[scripts/backfill_verified_close_archives.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/backfill_verified_close_archives.py#L198) 198–232|M|Sheets v4 /spreadsheets|検証履歴から空欄更新・再読|Python SA · S|close-sheet-integrity|backfill_verified_close_archives|A|Sheets 継続?|起動 20／成功 18 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51816439116)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S07|[scripts/backfill_jp_sector_history.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/backfill_jp_sector_history.py#L213) 213–247|M|Sheets v4 /spreadsheets|日本業種履歴を照合更新|Python SA · S|backfill-jp-sector-history|backfill_jp_sector_history|A|Sheets 継続?|起動 4／成功 4 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/50879698104)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S08|[scripts/backfill_us_sector_history.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/backfill_us_sector_history.py#L215) 215–248|M|Sheets v4 /spreadsheets|米業種履歴を照合更新|Python SA · S|backfill-us-sector-history|backfill_us_sector_history|A|Sheets 継続?|起動 4／成功 4 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/50706338545)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S09|[scripts/fetch_japan_stock_movers.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/fetch_japan_stock_movers.py#L232) 232–244|M|Sheets v4 /spreadsheets|騰落銘柄の読取・更新|Python SA · S|update-japan-stock-movers|fetch_japan_stock_movers|A|Sheets 継続?|起動 120／成功 120 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51840121083)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S10|[scripts/fetch_us_stock_movers_sp500_contributions.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/fetch_us_stock_movers_sp500_contributions.py#L378) 378–391|M|Sheets v4 /spreadsheets|米株・寄与を読取更新|Python SA · S|update-us-stock-movers-contributions|fetch_us_stock_movers_sp500_contributions|A|Sheets 継続?|起動 66／成功 0 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51883804782)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S11|[scripts/fetch_us_stock_breadth.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/fetch_us_stock_breadth.py#L306) 306–349|M|Sheets v4 /spreadsheets|表作成・更新・追記・再読|Python SA · S|update-us-stock-breadth|fetch_us_stock_breadth|A|Sheets 継続?|30日内該当なし|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S12|[scripts/update_tokyo_stock_table_from_sheet.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/update_tokyo_stock_table_from_sheet.py#L195) 195–205|M|Sheets v4 /spreadsheets|東京市場の参照値読取のみ|Python SA · S|update-tokyo-stock-table|update_tokyo_stock_table_from_sheet|A|GitHub履歴 ∞?|起動 120／成功 40 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51838784316)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S13|[scripts/write_gold_supply_demand_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/write_gold_supply_demand_to_sheets.py#L146) 146–153|M|Sheets v4 /spreadsheets|金需給表の作成・クリア・更新・書式|Python SA · S|単体スクリプト|write_gold_supply_demand_to_sheets|A|Sheets 継続?|起動元未確定|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S14|[scripts/enrich_latest_morning_from_sheet.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/enrich_latest_morning_from_sheet.py#L164) 164–171|M|Sheets v4 /spreadsheets gspread|朝刊向け終値読取|Python SA · S読+D読|sync-latest-report-publication|enrich_latest_morning_from_sheet|A|GitHub履歴 ∞?|起動 177／成功 177 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51933345076)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S15|[scripts/fetch_nikkei_contributions.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/fetch_nikkei_contributions.py#L281) 281–297,307–344|M|Sheets v4 /spreadsheets gspread|日経寄与の読取更新|Python SA · S+D|update-nikkei-contributions|fetch_nikkei_contributions|A|Sheets 継続?|起動 20／成功 20 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51801536076)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S16|[scripts/fetch_sector_performance.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/fetch_sector_performance.py#L477) 477–498,553–607|M|Sheets v4 /spreadsheets gspread|業種の読取・一括更新|Python SA · S+D|update-sector-performance|fetch_sector_performance|A|Sheets 継続?|起動 41／成功 40 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51801975950)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S17|[scripts/sync_nikkei_metrics.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_nikkei_metrics.py#L190) 190–219,256–276|M|Sheets v4 /spreadsheets gspread|日経指標の読取・更新・クリア|Python SA · S+D|update-nikkei-metrics|sync_nikkei_metrics|A|Sheets 継続?|起動 41／成功 41 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51803673019)|HOLD|T1–2・U・W・P。実効権限・保存終了条件が未確定|
|S18|[.github/workflows/diagnose-market-sheet-account.yml](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/.github/workflows/diagnose-market-sheet-account.yml#L33) 33–34|M|Sheets v4 /spreadsheets|GET・アクセス診断|Python SA · S読|診断|接続確認|A|実行ログ ?|30日なし。旧枝で診断実績あり。38359576323 で所属照合。現在の鍵の同一性は未検証|PASS|T1–2・U・W・P。当時の接続先照合のみ|
|R01|[scripts/sync_reports_from_drive.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_reports_from_drive.py#L50) 50,56–79,98|M|Drive v3 /files|GET 月フォルダと候補を列挙|Python SA · D読+文読|publish-saved-google-docs-reports:55,61,63|既存原文の同期|A|GitHub履歴 ∞?|起動 161／成功 4 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51835855873)／月検索で停止。12月の失敗標本7件で月次検索0件|要対応|G5e・W・T2／51835855873。永続複製・公開の許諾と解除時処理を文書化|
|R02|[scripts/sync_reports_from_drive.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_reports_from_drive.py#L146) 146–149|M|Docs v1 /documents|GET 本文・版・題名|Python SA · D読+文読|publish-saved-google-docs-reports:55,61,63|既存原文の同期|A|GitHub履歴 ∞?|最新は未到達。11月標本では本文取得後に見出し不一致|要対応|G5e・W・T2／51835855873。永続複製・公開の許諾と解除時処理を文書化|
|R03|[scripts/sync_reports_from_drive.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_reports_from_drive.py#L150) 150–162|M|Drive v3 /files|GET 親と版を再照合|Python SA · D読+文読|publish-saved-google-docs-reports:55,61,63|既存原文の同期|A|GitHub履歴 ∞?|最新は未到達。12月標本は月次検索で停止|要対応|G5e・W・T2／51835855873。永続複製・公開の許諾と解除時処理を文書化|
|R04|[scripts/verify_drive_infographic_upload.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/verify_drive_infographic_upload.py#L121) 121–126,136,148–164|M|Drive v3 /files|一覧・alt=media GET|Python SA · D読|check-scheduled-report-delivery:63|PNG実体・親・重複検証|A|メモリ・検証記録 ?|起動 81／成功 0 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51832934086)。監視標本で図解格納先0件と正本欠落|HOLD|T2・P／51832934086。実効権限・保存終了条件が未確定|
|R05|[.github/workflows/verify-real-google-docs-access.yml](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/.github/workflows/verify-real-google-docs-access.yml#L33) 33–34,44,55|M|Docs v1 /documents / Drive v3 /files|GET 読取試験|Python SA · D読+文読|診断|本文と表の可視性|A|実行ログ ?|10/14 UTC 成功 38642148383。38642148383 で表の一致を確認|PASS|T1–2・U・W・P。当時の接続先照合のみ|
|R06|[scripts/sync_latest_report_publication.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/sync_latest_report_publication.py#L31) 31,302|M|ローカルJSON・GitHub|最新参照整合・保存|Python／Google認証なし|sync-latest-report-publication|既存本文の公開整合|A/D|GitHub履歴 ∞?|起動 177／成功 177 [最新](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51933345076)。52051059613 で11/20 16時は公開対象外|要対応|G5e・T2／51933345076。SheetsはS14。永続複製・公開の許諾と解除時処理を文書化|
|R07|[scripts/deploy_market_report_apps_script.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/deploy_market_report_apps_script.py#L21) 21,59–72,92–98|M|script.googleapis.com/v1/projects/.../content|GET、apply時 PUT・再読|Python 利用者OAuth script.projects|sync-market-report-apps-script／sync-usdjpy-volume-apps-script|GAS 配備|A|GASプロジェクト 継続?|10月実績。現在版未照合|HOLD|G・U／40770416829。実効権限・保存終了条件が未確定|
|C01|[scripts/run_market_data_window.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/scripts/run_market_data_window.py#L14) 14,344–355,448|M|GitHub CSV → Sheets IMPORTDATA|公開CSV参照。関数自体は状態説明|Python→Sheets数式|market-data各枠／Sheets再計算|AI入力供給|C|GitHub＋表 継続?|GitHub_Market_Import A1:E5 数式確認|HOLD|T1・W／取得元と下流を区別。モデルへの反復提供・指揮範囲未確定|
|G01|[apps-script/DashboardJsonSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/DashboardJsonSync.gs#L19) 19 ほか|M|表・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|ダッシュボード連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G02|[apps-script/EventsJsonSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/EventsJsonSync.gs#L16) 16 ほか|M|表・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|イベント連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G03|[apps-script/GoldSupplyDemandMenu.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/GoldSupplyDemandMenu.gs#L13) 13 ほか|M|表・トリガー|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|金メニュー・旧トリガー整理|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G04|[apps-script/GoldSupplyDemandMenuFallback.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/GoldSupplyDemandMenuFallback.gs#L5) 5 ほか|M|表|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|金メニュー代替|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G05|[apps-script/GoldSupplyDemandPageUpdate.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/GoldSupplyDemandPageUpdate.gs#L10) 10 ほか|M|表・外部HTTP・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|金需給更新|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G06|[apps-script/MarketReportAutoPublish.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportAutoPublish.gs#L33) 33 ほか|M|表・Drive・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|本文自動探索|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G08|[apps-script/MarketReportHistoricalImport.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportHistoricalImport.gs#L11) 11 ほか|M|表・Drive・文書・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|既発行Docs取込|A|表・外部・設定等 ? |未確認|要対応|T1–2・S・G5e・W。永続複製・公開の許諾と解除時処理を文書化|
|G09|[apps-script/MarketReportMasterScheduler.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportMasterScheduler.gs#L41) 41 ほか|M|表・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|時間主導の同名関数|主時刻・再試行|A|表・外部・設定等 ? |同名実行あり・版未照合|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G10|[apps-script/MarketReportMenu.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportMenu.gs#L3) 3 ほか|M|表・外部HTTP・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|発行メニュー|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G11|[apps-script/MarketReportNearRealtime.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportNearRealtime.gs#L14) 14 ほか|M|表・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|短間隔の監視|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G12|[apps-script/MarketReportPrePublishValidation.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportPrePublishValidation.gs#L428) 428 ほか|M|表|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|事前検証|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G13|[apps-script/MarketReportStructuredImport.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportStructuredImport.gs#L43) 43 ほか|M|Drive・文書・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|構造化取込|A|表・外部・設定等 ? |未確認|要対応|T1–2・S・G5e・W。永続複製・公開の許諾と解除時処理を文書化|
|G14|[apps-script/MarketReportWebSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/MarketReportWebSync.gs#L12) 12 ほか|M|表・Drive・文書・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|原稿・画像読取、GitHub反映と再検証|A|表・外部・設定等 ? |未確認|要対応|T1–2・S・G5e・W。永続複製・公開の許諾と解除時処理を文書化|
|G15|[apps-script/RatesBondsPageUpdate.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/RatesBondsPageUpdate.gs#L10) 10 ほか|M|表・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|債券ページ連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G16|[apps-script/StockAnalysisFreshnessGuard.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/StockAnalysisFreshnessGuard.gs#L86) 86 ほか|M|表・トリガー・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|株価鮮度管理|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G17|[apps-script/StockAnalysisJsonSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/StockAnalysisJsonSync.gs#L39) 39 ほか|M|表・外部HTTP・トリガー・設定|読取／変更候補 ※|GAS 利用者OAuth 自動推定／実許可不明|トリガー管理等|株式JSON連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G18|[apps-script/TokyoFlowSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/TokyoFlowSync.gs#L20) 20 ほか|M|表・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|東京市場連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G19|[apps-script/UsdJpySupplyDemandPageUpdate.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpySupplyDemandPageUpdate.gs#L10) 10 ほか|M|表・外部HTTP・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|為替需給連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G20|[apps-script/UsdJpyVolumeBojImport.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumeBojImport.gs#L48) 48 ほか|M|表・外部HTTP|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|日銀データ取込|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G21|[apps-script/UsdJpyVolumeJsonFlexibleSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumeJsonFlexibleSync.gs#L6) 6 ほか|M|表・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|為替出来高変換|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G22|[apps-script/UsdJpyVolumeJsonStatus.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumeJsonStatus.gs#L2) 2 ほか|M|設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|出来高の状態|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G23|[apps-script/UsdJpyVolumeJsonSupport.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumeJsonSupport.gs#L178) 178 ほか|M|表|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|出来高補助|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G24|[apps-script/UsdJpyVolumeJsonSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumeJsonSync.gs#L41) 41 ほか|M|表・設定|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|出来高JSON連携|A|表・外部・設定等 ? |未確認|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G25|[apps-script/UsdJpyVolumePageAutoUpdate.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/UsdJpyVolumePageAutoUpdate.gs#L130) 130 ほか|M|表・Drive・Drive.Files・文書・外部HTTP・トリガー・設定|読取・作成・更新・ゴミ箱 ※|GAS 利用者OAuth 自動推定／実許可不明|時間主導の同名関数|出来高更新・一時PDFとOCR文書はゴミ箱移動|A|表・Drive一時・外部 ?|同名実行あり・版未照合|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G26|[apps-script/VerifiedMarketDataAutoSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/VerifiedMarketDataAutoSync.gs#L60) 60 ほか|M|表・外部HTTP・トリガー・設定|読取／変更候補 ※|GAS 利用者OAuth 自動推定／実許可不明|時間主導の同名関数|最新JSONからAI入力と履歴更新|C|表・履歴 継続?|同名実行あり・版未照合|HOLD|T1–2・S・G5e・W。AI照会の読取範囲と配備版|
|G27|[apps-script/VerifiedMarketDataSheetSync.gs](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/apps-script/VerifiedMarketDataSheetSync.gs#L82) 82 ほか|M|表・外部HTTP・設定|読取／変更候補 ※|GAS 利用者OAuth 自動推定／実許可不明|メニュー／関数経由等|検証値からAI入力更新|C|表・履歴 継続?|未確認|HOLD|T1–2・S・G5e・W。AI照会の読取範囲と配備版|
|G28|[downloads/UsdJpyVolumeJsonSupport_2026-08-06.gs.txt](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/downloads/UsdJpyVolumeJsonSupport_2026-08-06.gs.txt#L178) 178 ほか|M|表|参照・UI／外部通信等 ※|GAS 利用者OAuth 自動推定／実許可不明|配布用テキスト|旧配布・出来高補助|A|表・外部・設定等 ? |旧配布／導入不明|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|G29|[downloads/UsdJpyVolumePageAutoUpdate_2026-08-06_light.gs.txt](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/158a9c22622cd569708ef864857c663fc159ae04/downloads/UsdJpyVolumePageAutoUpdate_2026-08-06_light.gs.txt#L273) 273 ほか|M|表・Drive・Drive.Files・文書・外部HTTP・トリガー|読取・作成・更新・ゴミ箱 ※|GAS 利用者OAuth 自動推定／実許可不明|配布用テキスト|旧配布・PDFのOCRと破棄|A|表・Drive一時・外部 ?|旧配布／導入不明|HOLD|T1–2・S・G5e・W。配備版・作成者・実権限未照合|
|B01|外部提供元 実装非公開|外部|Drive検索|検索・読取／許可時書込|提供元 OAuth 等・実スコープ不明|ChatGPT定時／手動|Drive検索|B|Drive・AI側 ? |対象定時は停止、手動不明|PROVIDER DEPENDENT|T1–4・M・L・W。提供元のGoogle側経路・保持・消去証跡待ち|
|B02|外部提供元 実装非公開|外部|Docs本文の登録・再読|検索・読取／許可時書込|提供元 OAuth 等・実スコープ不明|ChatGPT定時／手動|Docs本文の登録・再読|B|Drive・AI側 ? |対象定時は停止、手動不明|PROVIDER DEPENDENT|T1–4・M・L・W。提供元のGoogle側経路・保持・消去証跡待ち|
|B03|外部提供元 実装非公開|外部|Sheets参照・編集|検索・読取／許可時書込|提供元 OAuth 等・実スコープ不明|ChatGPT定時／手動|Sheets参照・編集|B|Drive・AI側 ? |対象定時は停止、手動不明|PROVIDER DEPENDENT|T1–4・M・L・W。提供元のGoogle側経路・保持・消去証跡待ち|
|B04|外部提供元 実装非公開|外部|Drive PNG作成・再読|検索・読取／許可時書込|提供元 OAuth 等・実スコープ不明|ChatGPT定時／手動|Drive PNG作成・再読|B|Drive・AI側 ? |対象定時は停止、手動不明|PROVIDER DEPENDENT|T1–4・M・L・W。提供元のGoogle側経路・保持・消去証跡待ち|
|B05|外部提供元 実装非公開|外部|Codex・Claude等からの取得・更新|検索・読取／許可時書込|提供元 OAuth 等・実スコープ不明|対話・自動処理|Codex・Claude等からの取得・更新|B|Drive・AI側 ? |今回Codex読取。Claude不明。今回も Codex の Drive 読取を確認。Claude 本人接続は未確定|PROVIDER DEPENDENT|T1–4・M・L・W。提供元のGoogle側経路・保持・消去証跡待ち|
|D01|Drive for desktop ミラー|外部|ローカルI/O→同期|MD等の読取・保存|デスクトップ利用者／OAuth内部|ファイル変更時|成果物|D|ローカル・Drive 継続?|同期先照合。前回5件をクラウドで再照合済み|対象外|S・T1–2。独立した通常保存の§1に限定|
|X01|Cloud Run／Scheduler 管理画面|外部|GCP|時刻起動|実行ID・IAM未照合|試験・影系|事前処理|A/C|試験ログ ?|試験3有効・3停止（影含む）|HOLD|Q・T1／本番関係不明。本番からの実呼出・主体未確定|
|X02|[scripts/reporting/google_drive_writer.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/292ad3de7199323712acfa359f7afc1c64ec1918/scripts/reporting/google_drive_writer.py#L23) 23–34,89,121,186–196,294,331,386–400|292ad3de7199323712acfa359f7afc1c64ec1918|Drive/Docs・GCSロック、登録・再読|試験用読書|SA drive.file / drive.metadata.readonly / devstorage.read_write|TEST_ONLY|Drive/Docs・GCSロック、登録・再読|A/C|試験用 ? |PR230 草案|HOLD|T1–2・W／非main。本番からの実呼出・主体未確定|
|X03|[scripts/cloud_run_market_close_job.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/0918b968360e0a1fff023dc1f2581815f46334d1/scripts/cloud_run_market_close_job.py#L2) 2,19,137–161|0918b968360e0a1fff023dc1f2581815f46334d1|Cloud Run・Sheets補完|試験用読書|実行SA等未照合|TEST_ONLY|Cloud Run・Sheets補完|A/C|試験用 ? |PR206 草案|HOLD|T1–2・W／非main。本番からの実呼出・主体未確定|
|H11|[scripts/write_market_data_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa/scripts/write_market_data_to_sheets.py#L197) 197–206,258,386–407|8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa|Sheets v4|表更新|Python SA · S|PR94系|表更新|A/C|表 ?|30日内CIのみ|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|
|H12|[scripts/sync_market_close_sheet.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa/scripts/sync_market_close_sheet.py#L196) 196–204,269,307|8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa|Sheets v4|終値補完|Python SA · S|PR94系|終値補完|A/C|表 ?|30日内CIのみ|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|
|H13|[scripts/sync_reports_from_drive.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa/scripts/sync_reports_from_drive.py#L28) 28–29,44–50|8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa|Drive v3 / Docs v1|本文取得|Python SA · D読+文読|PR94系|本文取得|A|GitHub ?|30日内CIのみ|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|
|H21|[scripts/write_market_data_to_sheets.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/defbb0536880af64a6fcc5ce45bb08af267a8715/scripts/write_market_data_to_sheets.py#L197) 197–206,258,386–407|defbb0536880af64a6fcc5ce45bb08af267a8715|Sheets v4|表更新|Python SA · S|PR94系|表更新|A/C|表 ?|10/30 41078230764 実行枝・呼出未確定|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|
|H22|[scripts/sync_market_close_sheet.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/defbb0536880af64a6fcc5ce45bb08af267a8715/scripts/sync_market_close_sheet.py#L196) 196–204,269,307|defbb0536880af64a6fcc5ce45bb08af267a8715|Sheets v4|終値補完|Python SA · S|PR94系|終値補完|A/C|表 ?|10/30 41078230764 実行枝・呼出未確定|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|
|H23|[scripts/sync_reports_from_drive.py](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/blob/defbb0536880af64a6fcc5ce45bb08af267a8715/scripts/sync_reports_from_drive.py#L28) 28–29,44–50|defbb0536880af64a6fcc5ce45bb08af267a8715|Drive v3 / Docs v1|本文取得|Python SA · D読+文読|PR94系|本文取得|A|GitHub ?|10/30 41078230764 実行枝・呼出未確定|HOLD|T1–2・W・G5e。本番からの実呼出・主体未確定|

## GAS 呼出箇所の索引

※ 変更候補にはトリガー操作も含む。行番号はサービス入口と変更メソッドの静的検出で、コメントや条件分岐を含む。G07 MarketReportContext.gs はコンテキスト処理。直接の対象サービス入口は検出せず欠番。G25 の 1062–1075 は一時PDF作成、Drive.Files.copy によるOCR、Docs読取、両方のゴミ箱移動。G26 の 95、175、226–228、254、264–265 は最新JSON取得・入力再作成・履歴・規則更新。G14 の 450–453 は GitHub API、779・795 は公開確認。

- **G01**　SpreadsheetApp 19,208,209,789 · UrlFetchApp 698,722 · PropertiesService 737,771
- **G02**　SpreadsheetApp 16,713 · UrlFetchApp 626,650 · PropertiesService 663,695
- **G03**　SpreadsheetApp 13,24,49,62 · ScriptApp 35,40
- **G04**　SpreadsheetApp 5,14,22
- **G05**　SpreadsheetApp 13,37,56,165,176,219,245,263 · UrlFetchApp 93,195 · ScriptApp 135,139,141 · PropertiesService 10,32,150,156,211
- **G06**　SpreadsheetApp 57,67,84,96,106,116 · DriveApp 464,504 · ScriptApp 33,43,52,76,575,578 · PropertiesService 81,329,607
- **G08**　SpreadsheetApp 21,39,44 · DriveApp 128 · DocumentApp 141 · ScriptApp 15,29,190,193 · PropertiesService 11,43,55,200
- **G09**　SpreadsheetApp 61,71,85,95,118,198,209 · ScriptApp 41,51,106,279,282,292,294,307 · PropertiesService 116,323
- **G10**　SpreadsheetApp 3,15,127,149,152,159,164,166,175,221,224,238,241,271,277,294 · UrlFetchApp 136,185,206,232 · ScriptApp 291,293 · PropertiesService 125,173,276
- **G11**　SpreadsheetApp 19,40,51,120 · ScriptApp 14,32,35,47 · PropertiesService 46,64,129
- **G12**　SpreadsheetApp 428
- **G13**　DriveApp 47,84 · DocumentApp 106 · UrlFetchApp 250,261,272 · PropertiesService 43,80,283
- **G14**　SpreadsheetApp 12,33,208,219 · DriveApp 228,378,644,661,762,900 · DocumentApp 651,960 · UrlFetchApp 392,453,779,795,1571,1590,1618,1635,1652 · PropertiesService 503,1667
- **G15**　SpreadsheetApp 13,47,67,183,205,228 · UrlFetchApp 104,156 · PropertiesService 10,42,177
- **G16**　SpreadsheetApp 86,261,273,292,391,399 · ScriptApp 252,281,310,315 · PropertiesService 289,407
- **G17**　SpreadsheetApp 39,144,401 · UrlFetchApp 240,314,340 · ScriptApp 87,109,302,305 · PropertiesService 112,353,380 ／ 変更メソッド候補 147
- **G18**　SpreadsheetApp 20,35,41,53,59,68,76 · UrlFetchApp 166,184 · PropertiesService 57,156
- **G19**　SpreadsheetApp 12,46,67,174,211 · UrlFetchApp 104,148 · PropertiesService 10,41,163
- **G20**　SpreadsheetApp 48,90 · UrlFetchApp 175,249
- **G21**　SpreadsheetApp 6,177 · PropertiesService 60,351
- **G22**　PropertiesService 2
- **G23**　SpreadsheetApp 178
- **G24**　SpreadsheetApp 41,92,421 · PropertiesService 65,243
- **G25**　SpreadsheetApp 273,547,1149,1316,1497 · DriveApp 1062,1075 · Drive.Files 1054,1067 · DocumentApp 1072 · UrlFetchApp 424,888,960,1017,1046 · ScriptApp 353,373,375,442,490,512,1305,1308 · PropertiesService 350,361,379,448,515 ／ 変更メソッド候補 1074,1249,1318,1386
- **G26**　SpreadsheetApp 170,218 · UrlFetchApp 175 · ScriptApp 60,77,411,413 · PropertiesService 80,110,426 ／ 変更メソッド候補 226,264,345,363
- **G27**　SpreadsheetApp 82,89,126 · UrlFetchApp 100 · PropertiesService 87,261 ／ 変更メソッド候補 131,158,240
- **G28**　SpreadsheetApp 178
- **G29**　SpreadsheetApp 273,547,1149,1316,1497 · DriveApp 1062,1075 · Drive.Files 1054,1067 · DocumentApp 1072 · UrlFetchApp 424,888,960,1017,1046 · ScriptApp 353,373,375,442,490,512,1305,1308

## ワークフロー側の参照行

.github/workflows/ 以下。環境変数の受け渡し、依存導入、テスト、呼出を含み、これだけでは外部接続の証明にならない。OpenAI の単発生成・資金確認用 YAML の 89 行は api.openai.com。Google 接続や定時配信の証拠には使わない。

- backfill-jp-sector-history.yml　58, 59
- backfill-us-sector-history.yml　58, 59
- check-scheduled-report-delivery.yml　41, 57, 63
- close-sheet-integrity.yml　10, 11, 21, 22, 75, 76, 77, 82, 83, 84
- delivery-health-regression-ci.yml　10
- diagnose-market-sheet-account.yml　10, 11, 24, 26, 32
- freeze-report-slot-evidence.yml　130, 131
- market-data-08-anchor.yml　59, 60, 61, 82, 83, 98, 99, 102
- market-data-08-fallback.yml　66, 67
- market-data-08-health.yml　47, 48
- market-data-intraday-anchor.yml　76, 77
- market-data-intraday-fallback.yml　78, 79
- market-data-intraday-health.yml　69, 70
- market-data-recovery-once.yml　44, 45, 53
- market-report-sync-recovery-ci.yml　15
- publish-saved-google-docs-reports.yml　6, 54, 55, 58, 61, 63, 71
- sync-latest-report-publication.yml　162, 163
- sync-latest-report-watchdog.yml　93
- sync-market-report-apps-script.yml　36, 37
- sync-usdjpy-volume-apps-script.yml　32, 33
- update-japan-stock-movers.yml　48, 49
- update-market-data.yml　129, 130, 140
- update-nikkei-contributions.yml　40, 41
- update-nikkei-metrics.yml　41, 42
- update-sector-performance.yml　43, 44
- update-tokyo-stock-table.yml　39, 40
- update-us-stock-breadth.yml　41, 42
- update-us-stock-movers-contributions.yml　51, 52
- verify-real-google-docs-access.yml　22, 28, 61, 63

## 実行証拠一覧

30日内に記録があった 44 種。最新日時は UTC、リンク先が run、数字は結果別件数。無実行の登録は停止と区別する。

|workflow|イベント|総数|成功 / 失敗 / 取消 / スキップ|最新日時と結果|実行SHA|
|---|---|---:|---|---|---|
|archive-nikkei225-arbitrage.yml|schedule|20|20 / 0 / 0 / 0|[2026-12-25T18:49:33Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51831838249) success|8c0e5635783b4e64ffe665a4c5b1405cf931d295|
|backfill-jp-sector-history.yml|schedule|4|4 / 0 / 0 / 0|[2026-12-21T19:22:54Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/50879698104) success|ecac278c3543436352357fbf2446682ce1f68e2b|
|backfill-us-sector-history.yml|schedule|4|4 / 0 / 0 / 0|[2026-12-21T01:16:13Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/50706338545) success|ed7e28594b91efad68ee6a877b91b7274142672c|
|capture-japan-close-reference.yml|schedule|135|63 / 72 / 0 / 0|[2026-12-26T09:48:55Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51930447251) success|ae7ebfa8bbaf591161925268acdf9e8a023b5d48|
|check-scheduled-report-delivery.yml|schedule|81|0 / 81 / 0 / 0|[2026-12-25T18:58:57Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51832934086) failure|7bd666c1c9449a00f343e787f7bca7875379132e|
|close-sheet-integrity.yml|schedule|20|18 / 2 / 0 / 0|[2026-12-25T16:43:22Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51816439116) success|bcff3b0bee141a49e3b95dbf4dcb099d856695a8|
|deploy-pages.yml|push|117|83 / 34 / 0 / 0|[2026-12-27T03:31:49Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52051059613) success|7e44fa8bfa2dc9a61d05f3587a63579528e93bac|
|freeze-report-evidence-on-acquisition.yml|workflow_run|517|517 / 0 / 0 / 0|[2026-12-26T02:40:46Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885376536) success|d86322ca0b6ede9fb55204b96adf9cf592cad8a9|
|freeze-report-slot-evidence.yml|schedule|81|0 / 81 / 0 / 0|[2026-12-25T17:56:12Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51825329350) failure|a43dec1ca4f1caa9b6789a819182167d8139313b|
|full-archive-91-dual-view-audit.yml|workflow_run|117|78 / 5 / 0 / 34|[2026-12-27T03:34:22Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52051323566) success|158a9c22622cd569708ef864857c663fc159ae04|
|market-data-08-anchor.yml|schedule|182|0 / 182 / 0 / 0|[2026-12-26T02:38:25Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885128742) failure|d86322ca0b6ede9fb55204b96adf9cf592cad8a9|
|market-data-08-fallback.yml|schedule|52|0 / 52 / 0 / 0|[2026-12-26T02:37:50Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885068801) failure|d86322ca0b6ede9fb55204b96adf9cf592cad8a9|
|market-data-08-health.yml|schedule|26|0 / 26 / 0 / 0|[2026-12-26T02:39:54Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51885279005) failure|d86322ca0b6ede9fb55204b96adf9cf592cad8a9|
|market-data-intraday-anchor.yml|schedule|60|0 / 60 / 0 / 0|[2026-12-25T17:51:54Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51824811690) failure|255dba0d0d9a120e464ec776f4ba037598c9b95f|
|market-data-intraday-fallback.yml|schedule|120|0 / 120 / 0 / 0|[2026-12-25T17:56:53Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51825405571) failure|799dd4fa8f9de4698a5ed1c6eaf9955979fa20e9|
|market-data-intraday-health.yml|schedule|60|0 / 60 / 0 / 0|[2026-12-25T18:25:21Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51828903368) failure|cff86279c26a8cbb6dd5932d618554b13bf242db|
|market-data-live-recovery.yml|schedule|80|25 / 55 / 0 / 0|[2026-12-25T17:45:00Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51823971811) success|138772721ccdc0616df57c1c4499e44c1978f4b9|
|market-report-frozen-cutoff-ci.yml|push|2|2 / 0 / 0 / 0|[2026-11-28T03:45:32Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/46104368307) success|8c05d4384ff33e4837de7fc3a3ac4b512ba7a3aa|
|market-report-validation.yml|schedule|87|55 / 32 / 0 / 0|[2026-12-27T01:47:44Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52040155929) success|ff0a7b88485d13ca11468e054deb81e273ceb683|
|publish-saved-google-docs-reports.yml|schedule|161|4 / 157 / 0 / 0|[2026-12-25T19:22:48Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51835855873) failure|7bd666c1c9449a00f343e787f7bca7875379132e|
|restore-us-market-internals.yml|schedule|26|19 / 7 / 0 / 0|[2026-12-26T01:29:01Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51877637129) success|0fda812e9a6b0812569e6a6ab8c16a01bcd8e954|
|sync-latest-report-publication.yml|schedule|177|177 / 0 / 0 / 0|[2026-12-26T10:15:41Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51933345076) success|c7f6461e7cf30569646884e537d087e400f64360|
|sync-latest-report-watchdog.yml|schedule|101|0 / 101 / 0 / 0|[2026-12-25T18:39:05Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51830579377) failure|cff86279c26a8cbb6dd5932d618554b13bf242db|
|tradingview-close-evidence-ci.yml|push|1|1 / 0 / 0 / 0|[2026-11-28T03:44:34Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/46104290377) success|dced59937909d2e12b05659373d8fffa72ef5864|
|update-economic-calendar.yml|schedule|88|88 / 0 / 0 / 0|[2026-12-27T01:55:15Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52040928636) success|ff0a7b88485d13ca11468e054deb81e273ceb683|
|update-gold-supply-demand.yml|schedule|86|85 / 1 / 0 / 0|[2026-12-26T02:15:03Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51882565160) success|95e203f03f6c90d2929d7c08f19e627e63724d36|
|update-japan-stock-movers.yml|schedule|120|120 / 0 / 0 / 0|[2026-12-25T19:59:24Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51840121083) success|f26cd64c828240e901108577e868045b6d225775|
|update-nikkei-contributions.yml|schedule|20|20 / 0 / 0 / 0|[2026-12-25T14:43:05Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51801536076) success|f98f7d219bb451d307c8d50fa81fce011fc84dfb|
|update-nikkei-metrics.yml|schedule|41|41 / 0 / 0 / 0|[2026-12-25T15:00:44Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51803673019) success|3170af2bb195e38ae401d40db89681530cc78d21|
|update-nikkei225-arbitrage.yml|schedule|40|40 / 0 / 0 / 0|[2026-12-25T17:15:43Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51820409368) success|5782bc93f2673674d886537155ddbbd0fda13a6d|
|update-nikkei225-options.yml|schedule|40|0 / 40 / 0 / 0|[2026-12-25T07:42:35Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51749378195) failure|2a9116719d4f8f590bf7e002c3735c18ce942987|
|update-nikkei225-supply-demand.yml|schedule|126|125 / 1 / 0 / 0|[2026-12-26T01:51:04Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51880009897) success|54fa9a244af447081937f4eb36d3069f05545f07|
|update-rates-bonds.yml|schedule|81|80 / 1 / 0 / 0|[2026-12-25T17:57:22Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51825460716) success|799dd4fa8f9de4698a5ed1c6eaf9955979fa20e9|
|update-sector-performance.yml|schedule|41|40 / 1 / 0 / 0|[2026-12-25T14:46:38Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51801975950) success|4947b22a4a805971abc26fe3b4be4ba9db3cf7f7|
|update-stock-sessions.yml|schedule|40|39 / 0 / 1 / 0|[2026-12-25T17:53:13Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51824970493) success|255dba0d0d9a120e464ec776f4ba037598c9b95f|
|update-stocks-history.yml|schedule|41|0 / 41 / 0 / 0|[2026-12-25T15:15:26Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51805553693) failure|d7fca3a34988d6dfecc6613d83e9f0a74777621b|
|update-tokyo-preopen.yml|schedule|41|41 / 0 / 0 / 0|[2026-12-25T04:55:12Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51727883518) success|9a3c40b9dde5f66d6e08124de6cfbb821b0e79a5|
|update-tokyo-stock-table.yml|schedule|120|40 / 80 / 0 / 0|[2026-12-25T19:47:40Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51838784316) failure|f26cd64c828240e901108577e868045b6d225775|
|update-us-premarket.yml|schedule|40|40 / 0 / 0 / 0|[2026-12-25T17:57:20Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51825457805) success|799dd4fa8f9de4698a5ed1c6eaf9955979fa20e9|
|update-us-stock-movers-contributions.yml|schedule|66|0 / 66 / 0 / 0|[2026-12-26T02:26:16Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51883804782) failure|aea49b7cb9c576bfd6fd04136571a4039d6c42d2|
|update-usdjpy-supply-demand.yml|schedule|81|81 / 0 / 0 / 0|[2026-12-25T18:10:44Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51827092732) success|fbcf4096b56f0bea94817fd455fbf4621eb68304|
|update-usdjpy-volume-prices.yml|push/schedule|137|117 / 20 / 0 / 0|[2026-12-27T03:31:49Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52051059652) success|7e44fa8bfa2dc9a61d05f3587a63579528e93bac|
|update-usdjpy-volume.yml|schedule|40|34 / 6 / 0 / 0|[2026-12-25T19:26:13Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/51836265143) failure|7bd666c1c9449a00f343e787f7bca7875379132e|
|pages-build-deployment|dynamic|1502|1125 / 20 / 357 / 0|[2026-12-27T03:32:25Z](https://github.com/matrixdiamond512-cell/Chat-GPT-Market-Report/actions/runs/52051122661) success|158a9c22622cd569708ef864857c663fc159ae04|
