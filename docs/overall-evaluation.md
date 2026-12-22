# 新規事業開発部 全体評価（部長）2026-12-08

前提（社長方針）：外部ヒアリング・試験運用は原則なし（洗浄履歴のみバイト先1施設可）／弁護士費用なし。

## 順位
| 順 | 案 | 評価 | 初期現金 | 社長の手（公開後） | 社長の判断 |
|---|---|---|---|---|---|
| 1 | 経営ダッシュボード（何も送らない型） | 7 | 0.2〜5万 | 週2.5〜3.5h | なし |
| 2 | 内視鏡の事前準備（前処置＋問診＋予約併用） | 7 | 0〜3万 | 週2〜4h | 1月に監修20〜30h |
| 3 | 内視鏡洗浄履歴 | 6.5 | 3〜5万 | 週2〜4h | バイト先で観察・1施設試用 |
| 4 | 待合室の画面（サイネージ＋呼び出し） | 6〜7 | 約3万 | 週1.5〜3h | Clidoor告知 |
| 5 | 在庫管理 | 6 | 20〜45万 | 週3〜5h | 空き箱、保険 |
| 6 | AIカルテ下書き（内視鏡口述） | 6 | 数万 | 週5〜8h | 試作に進むか、PMDA相談 |
| 7 | 勤怠（medikumi機能・段階A） | 6 | 0〜5万 | 小 | medikumiセッションへ |
| 8 | 院内マニュアル版管理（medikumiオプション） | 5.5 | 約5万 | 週3〜5h | お知らせ文面 |
| 保留 | 空床共有 | 4 | — | — | — |
| 保留 | 転院打診 | 2 | — | — | — |
| 保留（後回し） | 健診後の前処理ツール（健診システム一式は見送り） | 5 | 0〜3万 | 週1.5〜3h | ダッシュボードの土台ができたら再検討 |

## 全体所見
- 全案の社長の手を合計すると週30時間超。同時にはできない。順番に出す。
- 共通の集客路：レジドクター（記事・PDF配布）と Clidoor（告知）。ヒアリングの代わりに「無料版の自己登録数」で判断する点で全課一致。
- 柱は2本：①内視鏡・消化器クリニック一式（事前準備→当日→洗浄→在庫→待合室）②medikumi周辺（勤怠・マニュアル）。
- 弁護士なしで残る共通の穴：利用規約の責任上限の有効性。人身損害に繋がる判定機能を持たないこと、有料化後のIT賠償保険で対応。

## 推奨の進め方
1. 2027年1〜4月：ダッシュボード（社長の判断不要）と事前準備（監修のみ）を先行。洗浄履歴はバイト先観察を並行。
2. medikumi機能（勤怠A・マニュアル）は medikumi セッションに引き継ぐ。
3. 待合室の画面・在庫・AIカルテは、先行2案の登録数を見てから着手。
4. 空床・転院は保留（再開条件は各報告書）。

## 未整合（第2ラウンドで揃える）
- 社長の時給の仮定（1万円／1.5万円が混在）
- 予約課の初期費用（25〜60万円）と統合版（0〜3万円）の不一致
- 一式のセット価格（事前準備4,980/9,800、洗浄4,980/9,800、呼び出し5,000、サイネージ2,980、在庫7,800）

## 各課の成果物
- 勤怠：claude/biz-work-hours ／ https://claude.ai/artifact/6q4pQF5vqD9DcDumA54BMg
- 洗浄：claude/biz-endoscope-reprocessing ／ https://claude.ai/artifact/BAp3e8ZBgDMfiitvK49thA
- ダッシュボード：claude/biz-receipt-dashboard ／ https://claude.ai/artifact/6EPUJUw3tMjfbk2Wc6yyox
- マニュアル：claude/biz-manual-versioning ／ https://claude.ai/artifact/14y8caKgMMvSB3TAj4SzwD
- 予約：claude/biz-web-reservation ／ https://claude.ai/artifact/WuMzibPADSQN3PmoX6D3gd
- 問診：claude/biz-web-monshin ／ https://claude.ai/artifact/W4THPEvNA9Rsa7aUpQj7nf
- 呼び出し：claude/biz-queue-call ／ https://claude.ai/artifact/Nmnkxsmkq1H7tJjoe5vBAT
- 前処置（統合版主担当）：claude/biz-prep-reminder ／ https://claude.ai/artifact/Ho7dLa1ZxQVdpa46XfpryN
- 空床：claude/biz-bed-sharing ／ https://claude.ai/artifact/X5rStWSDgQJ586AAQrW57k
- 在庫：claude/biz-clinic-inventory ／ https://claude.ai/artifact/N5oukCNz79tQAtYzA21uXK
- AIカルテ：claude/biz-ai-scribe ／ https://claude.ai/artifact/6aGWEyGn5YBC7rq2sYiTCa
- 転院：claude/biz-transfer-coordination ／ https://claude.ai/artifact/Jf3seEh85PeMcy7kkbK4W6
- サイネージ：claude/biz-waiting-room-signage ／ https://claude.ai/artifact/Sba6BxSrZbi9VSe8z6cBaB
- 健診システム：claude/biz-health-checkup-software ／ https://claude.ai/artifact/HoJFWXcWZyvwYMaiAb3aTj
