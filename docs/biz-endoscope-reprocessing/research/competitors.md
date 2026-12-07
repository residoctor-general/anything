# 軟性内視鏡リプロセッシング履歴管理 競合調査

- 調査日：2026-12-07
- 方法：WebSearch / WebFetch（公開情報のみ。外部への問い合わせはしていない）
- 表記ルール：料金・実績・数字は出典で確認できたものだけ載せた。確認できないものは「未確認」または「要問合せ」と書いた。
- 出典の強さ：【公式】は製品ページを直接読めたもの。【検索】は検索結果の抜粋だけで確認したもの（ページ本体を開けなかったもの）。

---

## 0. 前提：ガイドラインが求める記録（製品要件の土台）

| 文書 | 内容 | 出典 |
|---|---|---|
| 消化器内視鏡の洗浄消毒標準化にむけたガイドライン（第2版）、日本消化器内視鏡学会雑誌 Vol.68(9), 2026年9月 | BQ7「適切な感染管理・トレーサビリティのために，洗浄消毒の履歴管理を行う．ただし，その保存方法は各施設に委ねる．」最低限の記録項目は ①年月日・時刻 ②患者氏名・ID ③スコープ番号 ④洗浄担当者 ⑤洗浄消毒機番号 ⑥消毒薬濃度 | 【公式PDF】amtecnet掲載PDF（本文を抽出して確認） |
| 消化器内視鏡の感染制御に関するマルチソサエティ実践ガイド（改訂版, 2013） | 「洗浄・消毒の記録を残す」推奨度II。「記録は手書きノート運用でも良いが、専用市販ソフトの活用が便利である」 | 【公式PDF】jges.net（本文を抽出して確認） |
| 厚労省 審議会資料（2007） | 患者名、診療録番号、手技名、術者、内視鏡シリアルナンバー、洗浄者、洗浄消毒装置の検査記録簿を作る | 【検索】mhlw.go.jp |

意味すること：記録は「推奨」で、保存方法（紙・Excel・システム）は施設の自由。最低6項目を電子で残せれば、ガイドラインの要件は満たせる。この6項目には洗浄機の工程データ（温度・時間など）は入っていない。

---

## 1. 比較表（国内）

| # | 製品 | 会社 | 種類 | 記録の取り方 | 洗浄機メーカーの縛り | 価格 | 対象・実績 | 出典 |
|---|---|---|---|---|---|---|---|---|
| 1 | ENDOSTREAM 洗浄消毒履歴管理（本体／PCソフト） | 富士フイルム | 洗浄機付属 | 本体メモリに12,000件。RFIDリーダライタ（オプション）でスコープID・作業者ID。プリント出力は「履歴管理機能オプション部品」が必要。PCソフトで最大10台を一元管理（Windows 10/11）。患者情報は本体では持てず、PCソフトでは手入力 | 富士フイルム製洗浄機（ESR-110/210等） | 要問合せ | 「大病院からクリニック・健診センターまで」（同社リリース） | 【公式】fujifilm.com management／news/275 |
| 2 | NEXUS（内視鏡情報管理システム）洗浄履歴管理機能 | 富士フイルム | 部門システム | タッチパネルで登録。RFID／バーコードで、洗浄履歴のないスコープを読むと警告。患者名⇔スコープの双方向検索 | ENDOSTREAMとの連携を案内。他社洗浄機との連携は記載なし | 要問合せ | 全国約600施設で稼働（NEXUS全体の数。洗浄機能を使う施設数ではない）。住友別子病院などの事例 | 【公式】fujifilm.com NEXUS |
| 3 | ASSISTA Management ES（AMES） | 富士フイルム | 遠隔分析サービス | NEXUSの検査・洗浄情報をACTIVE LINE経由で集計・分析 | NEXUSが前提 | 未確認 | 事例あり（2019年〜利用の病院） | 【検索】fujifilm.com case-studies |
| 4 | OER-5/OER-6 ＋ EndoTrace（MAJ-2460「洗浄消毒履歴簡易ビュワーソフト」） | オリンパス | 洗浄機付属 | ポータブルメモリー（USB）で履歴を書き出し、EndoTraceで院内PCで管理。EndoTraceはメディカルタウン（会員制）からダウンロード。OER-5は開始者ID 2名と終了者ID 1名を読める。OER-6は開始者ID 1名 | オリンパス洗浄機 | 未確認（添付文書で「添付品」扱い。無償かは確認できず） | OER-5は2019年2月発売 | 【公式】olympus-medical.jp oer5_6、【検索】monoist、PMDA |
| 5 | SolemioQUEV／QUEV DICOM Enhance | オリンパス | 部門システム | 「いつ、どの患者に、どの内視鏡を、どの装置で、誰が」を記録。他社製スコープに対応。QUEVタブレットを使えば他社製洗浄機にも対応 | 他社洗浄機はタブレット入力で対応 | 要問合せ | 筑波記念病院（2020）など病院の事例 | 【公式】olympus-medical.jp quev_dicom_enhance、【検索】quev_case2 |
| 6 | （旧製品）OER-3（2006）／Solemio ENDO Ver.3.3（2008）／Storia（2011） | オリンパス | 洗浄機＋部門システム | OER-3はRFIDでスコープと作業者を記録。Solemio ENDOは、RFIDのない洗浄機向けにハンディターミナルを用意。Storiaは専用タグをかざすとPCに記録 | — | Storia：税込1,050,000円（2011年発売時、サーバー兼クライアントのノートPC込み） | — | 【公式】olympus.co.jp ニュース（2006, 2008）、【検索】med.eizojoho.co.jp（Storia。ページ本体は開けず） |
| 7 | 機器稼働データ可視化ソリューション（仮称）実証実験 | オリンパス | クラウド（実証中） | 内視鏡システム（CV-290、CV-1500）と洗浄機（OER-3/4/5/6）の稼働データをクラウドに集めて可視化。目的は稼働状況・人員配置の分析で、履歴管理そのものではない | オリンパス機器 | 未定 | 2025年10月27日発表。「複数の医療施設」で実施 | 【公式】yakuji.co.jp（薬事日報） |
| 8 | ウォシュレコ（Washreco） | オカダ電子（奈良） | 専用ソフト（タブレット） | タブレットに入力。バーコード運用はオプション。洗浄履歴、消毒液濃度、機器管理（修理箇所・回数・金額）、統計。印刷・Excelに出力できる | 「スコープ・洗浄機のメーカーによらず」使える | 未確認（「安価に導入が可能」とだけ記載） | 公開ユーザーは全部クリニック：たまプラーザ南口胃腸内科、福岡天神内視鏡、仙台消化器・内視鏡内科はじめのクリニック（3院）、新星おなかのクリニック、のざき消化器IBDクリニック。販売店は三笑堂 | 【公式】okada.co.jp/washreco、sanshodoh.co.jp、各クリニックのページ |
| 9 | EIS 内視鏡スコープ洗浄履歴管理システム | デージーエスメディカル | 専用ソフト（タブレット） | 防塵・防滴（IP65）タブレット。バーコードはオプション。漏水検知・薬液濃度・アルコールフラッシュの記録、シフト表、修理履歴、ATP測定器ルミテスターPD-30の値取り込み | 「スコープ、洗浄機のメーカーは問いません」 | 未確認 | 未確認 | 【公式】dgsm.co.jp/product/eis.html |
| 10 | ScopeReader α1 | ライズ（仙台） | 専用ソフト（Windows） | スコープごとの検査・洗浄履歴。QRコード入力に標準対応（スキャナは別途）。消毒液・フィルタの交換時期を通知。同社ファイリング「J1 Professional」と予約連携 | ファイリング・洗浄機のメーカーを問わない | 未確認 | 2008年発売、2012年リプレイス版 | 【公式】risecorp.co.jp/product/alpha1.html |
| 11 | MityForReport ESPK 洗浄履歴管理オプション | インフィニティメディカルソフト | 部門システムのオプション | タブレット操作。バーコード運用可。スコープのメンテナンス管理 | 記載なし | 要問合せ（「低価格で使いやすい構成」とだけ記載） | 主に病院。クリニック向けには低価格版 Mity For One Smart CLT を案内 | 【公式】inf-medicalsoft.co.jp |
| 12 | UNIFI-ES 内視鏡等洗浄履歴管理機能（クラウド） | 開発元は未確認（販売：冨木医療器ほか） | クラウド医療機器管理のオプション | ブラウザで使う。サーバー不要。「洗浄登録はバーコードだけで完結」。「いつ・どの機器に・どの機器で・誰が・何を」を記録。洗浄機能だけの導入も可能。2022年6月にβ版公開 | 「各種洗浄器との連携はできません」と明記 | 本体：月額3,300円（税込）から（300台まで）。別途、年間サポート料19,800円。最小構成の年間費用59,400円。洗浄履歴オプションは要問合せ | 「500床未満」向けの価格表あり | 【検索】official.unifi-es.com（WebFetchは403で開けず。検索抜粋で確認）、【公式】tomiki.co.jp |
| 13 | LIS内視鏡システム | ファインデックス | 部門システム | 洗浄に関する機能がある、と検索結果に出た（内容は確認できず） | 未確認 | 未確認 | 未確認 | 【検索】findex.co.jp（ページは404） |
| 14 | SSMS-BASIC（滅菌物品質管理システム） | サクラ精機 | 中材トレーサビリティ | 2次元シンボル・バーコードで工程ごとの履歴と所在を管理 | 軟性内視鏡に使えるかは未確認 | 未確認 | 未確認 | 【検索】medical-s-p.com |
| 15 | SURGICAL BRAIN SYSTEM | 瑞穂医科工業 | 手術器械トレーサビリティ | 2次元シンボル・RFIDで洗浄・滅菌・修理の履歴 | 軟性内視鏡に使えるかは未確認 | 未確認 | 未確認 | 【検索】surgicalbrain.com |

### 国内の洗浄機メーカー（PMDA「軟性内視鏡用洗浄消毒器」一覧より）

| メーカー | 機種 | 履歴の出し方 |
|---|---|---|
| 富士フイルム | ESR-100/110/200/210 | 上表の1・2 |
| オリンパス | OER-3/4/5/6/S/Smart | 上表の4〜7 |
| カイゲンファーマ | クリーントップ KD-1 | 未確認。参考：表示不備による改修の対象が、2016年3月〜2023年3月出荷の全3,814台（厚労省 回収情報）。小規模施設にも広く入っている可能性が高い機種 |
| ヤマト製作所 | ESPAL-III／V／X／b-I | 未確認 |
| 豊栄工業 | ESPAL＋ | 未確認 |
| アマノ（ASP系「エンドクレンズ」） | エンドクレンズ-D／S／Neo | 未確認 |
| IHI物流産業システム | オゾン水 OED-1000SPlus／OED-2000 | 未確認。OED-1000S Plus は税込2,728,000円（東京ドクターズの記事） |
| 興研 | 鏡内侍2G 50／60 | 未確認 |
| 第一医科 | FFW-02、EFEWD ほか | 未確認 |
| EPJメディカルサービス | Noeth（細径用） | 未確認 |

富士フイルムとオリンパス以外の洗浄機について、プリンタ・USB・LANで履歴を出せるかは、今回の公開情報では確認できなかった（取扱説明書を読む必要がある）。

---

## 2. 比較表（海外）

| 製品 | 会社 | 概要 | 洗浄機連携 | 価格 | 出典 |
|---|---|---|---|---|---|
| ScopeTrac Advanced | Censis（米） | 工程ごとのハードストップ、手順の強制、ハングタイム警告、「ゴールデンアワー」タイマー。バーコード／QR／RFID／シリアル手入力。単体で使うか、CensiTracと統合。AAMI ST91準拠をうたう | Medivators Advantage、ASP Evotech と直接連携 | 施設ごとに見積もり（スコープ数と連携範囲で決まる） | 【公式】censis.com |
| SPM Endo | STERIS（米） | 使用現場から乾燥・保管まで全工程を電子化。能力（資格）に応じた作業割り当て | AER・乾燥庫とのインターフェース | 非公開 | 【公式】steris.com、sterilewire.com |
| T-DOC Endo（EndoTrace） | Getinge（スウェーデン） | 患者・職員・スコープ・洗浄・保管・搬送を追跡。修理中は隔離。期限切れ使用の防止 | 「幅広い」滅菌器・AER・乾燥庫と接続（機種一覧はなし）。自社のAquadis Endo 110、EDS8+ | 非公開 | 【公式】getinge.com |
| Unifia | Olympus America | 2017年10月発売。オリンパスのスコープとOER-Proに内蔵されたRFIDで所在と洗浄を記録。ダッシュボード、感染予防モジュール、資産管理モジュール | 実質オリンパス製（他社製への対応は不明） | 非公開 | 【公式】medical.olympusamerica.com |
| Hytrack | Olympus Europa | 手動・自動の洗浄工程を記録。ライセンスは最大3つまで組み合わせるモジュール型 | 記載なし | 非公開 | 【公式】olympus-europa.com |
| CANEXIS／ENDORA | Cantel Medical（Medivators） | ENDORA（2013年）は工程の記録と抜け漏れ警告。CANEXISはワークフロー管理。2020年にCensisと提携し、CensiTracとの統合を発表 | 自社のAERと連携。RAPIDAERは印刷・USB・WiFi・クラウドで履歴を出せる | 非公開 | 【検索】marketscreener、businesswire、cantelmedical.eu |
| ASP ACCESS | ASP（Advanced Sterilization Products） | 自社の滅菌器・HLD機器（EVOTECH、AEROFLEX）の工程記録を病院サーバーや追跡システムに送る（クラウド／LAN） | 自社の機器のみ | 非公開 | 【公式】asp.com |
| EndoXpert Manager／Process Manager | Wassenburg Medical（蘭） | 洗浄機と乾燥庫の工程データを登録し、HISや他社ソフトに外部プロトコルで渡す | 自社のWD4200、WD415、WD440など | 非公開 | 【公式】wassenburgmedical.com |
| ScopeCycle | NewCura（米） | クラウドSaaS（施設側のサーバー不要）。工程ガイド、監査証跡、修理・貸出機・能力記録。EndoManager EMSと連携 | AERのブランドは記載なし | 施設ごとに見積もり（価格表は出していない） | 【公式】newcura.com |
| iRIScope | Mobile Aspects（米） | RFIDリーダーを内蔵した乾燥保管庫。保管→患者→洗浄→保管の動きを自動で追う | 保管庫が中心 | 非公開 | 【検索】rfidjournal |
| Scope Reprocessing（旧 EndoSuite） | MedAppz | 消化器科・耳鼻科クリニック向けアプリ。スコープ台帳、汚染→洗浄→消毒→乾燥→使用可の段階管理、消毒薬ロットとAERを記録、未処理スコープは割り当て不可。データは米ボストンでホスト | 手入力 | 個別の価格は未掲載（プラットフォーム全体で「30日無料」） | 【公式】medappz.com |
| HangTimeKit | Healthmark（Getinge） | 紙のラベル・タグで最終洗浄の時刻などを記録 | なし | 未確認 | 【検索】infectioncontroltoday |
| （参考）InspectWrk Endoscope Compliance App | InspectWrk | iOS/Android対応のオフライン点検アプリ。サイクルごとの記録より、監査チェック向け | なし | 未確認 | 【公式】inspectwrk.com |

見つからなかったもの：「ScopeTrak」「IntelliTrace」という名前の内視鏡追跡製品は確認できなかった。「ScopeBuddy」は、管路をフラッシュする補助機器（Medivators）として知られる名前で、追跡ソフトではないとみられる（今回の検索では確認できず）。Cantel が STERIS に買収されたかどうかも今回は出典で確認していない（要確認）。

---

## 3. 各社メモ（強み・弱み）

**富士フイルム（ENDOSTREAM＋NEXUS＋AMES）**
- 強み：洗浄機、RFID、部門システム（約600施設）、遠隔分析まで一社でそろう。ENDOSTREAMはクリニックや健診センターでも売っている。履歴のないスコープを使おうとすると警告する機能がある。
- 弱み：洗浄機単体だと患者情報を持てない。患者とつなぐにはNEXUSが必要で、価格は非公開。他社洗浄機との連携は記載がない。PCソフトは単体PCで動かす前提（「他ソフトとの干渉は保証しない」）。

**オリンパス（OER＋EndoTrace／QUEV／Unifia）**
- 強み：洗浄機の国内シェアが大きく（ただし数値は今回確認していない）、2006年からRFIDで履歴を取ってきた。QUEVはタブレット入力で他社洗浄機にも対応する。2025年からクラウドで稼働データを集める実証を始めている。
- 弱み：EndoTraceはUSBで取り出してPCで見るビューアで、患者とのひも付けや複数拠点での管理には部門システムが必要。クラウド化はまだ実証段階で、目的は稼働分析。

**病院の調達仕様書に見るロックイン**
- 市立宇和島病院の内視鏡室部門システム更新仕様書（2019年）では、既存のOER-3/4から洗浄記録を自動で取得することを求め、「取得できない場合は対応できる洗浄消毒装置へ交換し」とまで書いている。済生会日向病院（2024年）も、OER-3〜6から自動取得する要件を入れている。病院では「洗浄機と部門システムを同じメーカーでそろえる」動きが強いことを示している（仮説「メーカー囲い込み」を裏付ける）。

**オカダ電子 ウォシュレコ** ― いちばん「クリニック向けの独立系」に近い製品
- 強み：メーカーを問わない。タブレットとバーコードで使える。公開ユーザーは全部、内視鏡クリニック（多院展開の法人を含む）。濃度管理、修理費の分析もできる。
- 弱み：価格は非公開。クラウドかどうか、洗浄機データを自動で取り込めるかは記載がない（手入力かバーコードとみられる）。

**デージーエスメディカル EIS／ライズ ScopeReader α1／インフィニティ MityForReport**
- どれも「メーカーを問わない」「タブレットかPC＋バーコード／QR」型。価格・実績は非公開。α1はWindowsのソフトで、クラウドではない（記載なし）。

**UNIFI-ES** ― 国内で唯一、価格が公開されているクラウド型
- 強み：ブラウザだけで使い、月額3,300円からと分かりやすい。洗浄機能だけでも導入できる。
- 弱み：もともとは病院のME機器管理システムで、内視鏡洗浄はオプション（価格は要問合せ）。洗浄機とは連携しないと明記。患者とのひも付けやUIがクリニック向けかは未確認。電子カルテ端末（閉じたネットワーク）からは基本的に使えない。

**海外の大手（Censis、STERIS、Getinge、Olympus Unifia）**
- 対象はすべて病院や大規模なGI部門。価格は非公開で見積もり、導入作業込み。日本で展開しているかは今回確認していない。小規模クリニック向けのSaaSで料金が公開されているものは見つからなかった（MedAppzがいちばん近いが米国向け）。

---

## 4. 「空白地帯」の考察

1. **無床クリニック向けで、価格が公開されているクラウド製品はほぼない。** 国内で価格が出ているのはUNIFI-ESの本体料金だけで、それも医療機器管理の付属機能（洗浄オプションは要問合せ）。ウォシュレコやEISは「安価」とうたうが、価格は出していない。仮説「クリニック向けの安いクラウド製品は見当たらない」は、**「独立系の手入力・バーコード製品は複数あるが、価格公開・クラウド・セルフ導入の3つがそろった製品は見当たらない」**と言い直すのが正確。
2. **洗浄機のデータを外から自動で取り込む独立系製品は確認できなかった。** 独立系はどれも手入力かバーコード／QRで記録する。UNIFI-ESは「連携できない」と明記。自動で取り込むのは、富士フイルム（ENDOSTREAM→NEXUS）とオリンパス（OER→QUEV／EndoTrace）という同じメーカー同士の組み合わせだけ。
3. **富士フイルム・オリンパス以外の洗浄機を使う施設が狙い目になりうる。** カイゲン KD-1（改修対象だけで3,814台）、ヤマト ESPAL、興研、アマノ、IHIなどの機種は、履歴の出し方を公開情報で確認できなかった。これらを使う施設では紙やExcelで記録している可能性があり、メーカー系の部門システムも組み合わせにくい（要検証：取扱説明書や現場ヒアリングで確かめる）。
4. **ガイドライン第2版（2026年9月）の最低6項目は、手入力やQRで十分に満たせる。** 「保存方法は各施設に委ねる」とあるので、洗浄機と連携しなくても準拠を訴えられる。ただし「消毒薬濃度」は洗浄機に入っていないことが多いので、試験紙の結果を記録する画面が要る（ウォシュレコやEISは濃度管理を売りにしている）。
5. **クリニックの集患ページで「洗浄履歴を電子管理しています」とうたう例が多い**（たまプラーザ、福岡天神、仙台、国立国際医療センターなど）。患者に安全をアピールする使い道があり、「患者向けの証明書表示」「Webで公開できるバッジ」などは差別化の切り口になりうる（仮説）。
6. **紙・Excelのテンプレートを配っている学会や業者は見つからなかった**（海外ではNHS ScotlandやCDC HICPACが記録様式を公開している）。日本では各施設が自作しているとみられ、無料テンプレートを入り口にしたマーケティングの余地がある。
7. **リスク：** 富士フイルムは「クリニック・健診センターまで」をうたい、オリンパスはクラウド化を実証中。どちらかがクリニック向けの安いクラウド版を出すと、空白は小さくなる。

---

## 5. 確認できなかったこと（今後の課題）

- 価格：ENDOSTREAMのRFIDとPCソフト、NEXUS、EndoTrace（無償か）、QUEV、ウォシュレコ、EIS、ScopeReader α1、MityForReport、UNIFI-ESの洗浄オプション、海外製品の全部。
- 導入施設数：NEXUSの「約600施設」以外はすべて未確認（洗浄機能を使っている施設の数も未確認）。
- 富士フイルム・オリンパス以外の洗浄機（カイゲン、ヤマト、豊栄、アマノ、IHI、興研、第一医科）にプリンタ・USB・LAN出力があるか。
- HOYA（ペンタックス）の履歴管理製品：見つからなかった。
- NEC・富士通・ニデック・Panasonicなどの内視鏡ファイリングに洗浄履歴機能があるか：見つからなかった。ファインデックスLISの詳細も未確認。
- 鴻池メディカル、ホギメディカル、日本ステリ、セントラルユニの滅菌トレーサビリティが軟性内視鏡に使えるか：見つからなかった。
- kintoneのテンプレートやExcelの記録様式の配布：見つからなかった。
- UNIFI-ESの開発会社と、公式ページ本体（403で開けず、検索抜粋で確認）。
- 洗浄機のメーカー別国内シェア。
- 今回開けなかったページ：official.unifi-es.com（403）、med.eizojoho.co.jp（ネットワーク制限）、2ndlabo.com（503）、findex.co.jp/products/medical/lis/（404）。

---

## 6. 出典URL一覧

### 国内（メーカー・製品）
- https://www.fujifilm.com/jp/ja/healthcare/endoscopy/endoscopy-endostream/endostream/management
- https://www.fujifilm.com/jp/ja/healthcare/endoscopy/endoscopy-endostream/endostream
- https://www.fujifilm.com/jp/ja/healthcare/healthcare-it/it-endoscopy/endoscopy-nexus
- https://www.fujifilm.com/jp/ja/healthcare/healthcare-it/it-endoscopy/endoscopy-nexus/case-studies/sbh
- https://www.fujifilm.com/jp/ja/healthcare/healthcare-it/it-endoscopy/endoscopy-nexus/case-studies/gobyou
- https://www.fujifilm.com/fms/ja/news/275
- https://www.olympus-medical.jp/product/cds/oer5_6
- https://www.olympus-medical.jp/product/it/quev_dicom_enhance
- https://www.olympus-medical.jp/solution/ict/quev_case2
- https://monoist.itmedia.co.jp/mn/articles/1902/27/news036.html
- https://www.pmda.go.jp/PmdaSearch/bookSearch/01/04953170423765 （EndoTrace MAJ-2460 添付品の記載）
- https://www.yakuji.co.jp/?p=125113 （オリンパス クラウド実証）
- https://www.olympus.co.jp/jp/news/2006b/nr061208oer3j.html
- https://www.olympus.co.jp/jp/news/2008b/nr081224solemioj.html
- https://med.eizojoho.co.jp/news/2011/01/storia.html （Storia。検索抜粋のみ）
- https://www2.huhp.hokudai.ac.jp/~mi-w/contents/medinfo/02.pdf/olympus/endoscope_management.pdf
- https://www.okada.co.jp/washreco/
- https://www.sanshodoh.co.jp/product/sales/medical/post_14.php
- https://www.dgsm.co.jp/product/eis.html
- https://risecorp.co.jp/product/alpha1.html
- https://inf-medicalsoft.co.jp/products-services/s-hospital/mityforreport-espk/
- https://official.unifi-es.com/index.php/wash/ （検索抜粋のみ）
- https://official.unifi-es.com/index.php/kakakusm/ （検索抜粋のみ）
- https://tomiki.co.jp/service/software/
- https://findex.co.jp/products/medical/lis/ （検索抜粋のみ）
- https://www.medical-s-p.com/post/%E6%BB%85%E8%8F%8C%E7%89%A9-%E5%93%81%E8%B3%AA%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0-ssms-basic-%E3%82%B5%E3%82%AF%E3%83%A9%E7%B2%BE%E6%A9%9F%E6%A0%AA%E5%BC%8F%E4%BC%9A%E7%A4%BE
- http://www.surgicalbrain.com/SP/product_outline.html
- https://www.pmda.go.jp/PmdaSearch/kikiDetail/GeneralList/301AGBZX00019000_E_01 （洗浄消毒器の一覧）
- https://www.mhlw.go.jp/topics/bukyoku/iyaku/kaisyu/2023/03/kaisyuu2023-3-2818.html （KD-1 3,814台）
- https://tokyo-doctors.com/webdoctor/7216 （OED-1000S Plus の価格）

### 国内（ユーザー施設・仕様書）
- https://www.fukuoka-tenjin-naishikyo.com/characteristic/clean/
- https://www.tamapla-ichounaika.com/introduction/clean/
- https://www.sendai-naisikyou.jp/safety/
- https://www.hosp.jihs.go.jp/esc/040/index.html
- https://www.uwajima-mh.jp/info/wp-content/uploads/2019/09/07cb4ac25f15c5749016b8e1da4b9fdb.pdf
- http://hyuga.saiseikai.or.jp/wp/wp-content/uploads/2024/03/%E5%86%85%E8%A6%96%E9%8F%A1%E5%AE%A4%E5%85%A5%E6%9C%AD%E4%BB%95%E6%A7%98%E6%9B%B8%E2%91%A2.pdf （検索抜粋のみ）

### ガイドライン
- https://www.amtecnet.co.jp/wp/wp-content/uploads/2026/09/gi-endoscope-cleaning-disinfection-guidelines-v2.pdf
- https://jges.net/wp-content/uploads/2016/12/CD_MSguide20130710.pdf
- https://www.mhlw.go.jp/shingi/2007/03/dl/s0315-4f78.pdf

### 海外
- https://censis.com/products/scopetrac-advanced/
- https://sterilewire.com/rankings/endoscope-tracking-software/
- https://www.steris.com/healthcare/products/spm-endoscope-tracking-software
- https://www.getinge.com/int/products/t-doc-endo/
- https://medical.olympusamerica.com/articles/olympus-launches-unifia-reprocessing-documentation-workflow-and-asset-management-system
- https://www.olympus-europa.com/medical/en/Products-and-Solutions/Products/Product/Hytrack.html
- https://www.marketscreener.com/quote/stock/CANTEL-MEDICAL-CORP-12112/news/Cantel-Medical-Corp-MEDIVATORS-Launches-Endoscope-Tracking-System-to-Bolster-Patient-Safety-17333768/
- https://www.businesswire.com/news/home/20201207005157/en/Censis-Technologies-and-Cantel-Medical-Enter-Into-Partnership-to-Develop-Differentiated-Endoscope-Reprocessing-Software-Solution
- https://www.cantelmedical.eu/product/canexis-endoscopy-solution/
- https://www.cantelmedical.eu/wp-content/uploads/2021/11/LIT-00525_B_LR.pdf
- https://www.asp.com/en-us/products/connectivity/asp-access
- https://www.wassenburgmedical.com/products/traceability-software-endoexpert-manager/
- https://newcura.com/products/scopecycle
- https://www.rfidjournal.com/?p=196288
- https://medappz.com/apps/endosuite
- https://www.inspectwrk.com/apps/health-care/endoscope-compliance-app
- https://infectioncontroltoday.com/view/healthmark-industries-offers-toolkit-managing-scope-storage
- https://www.nss.nhs.scot/media/2971/pro-179-550r-v10-apr-2017.pdf
- https://stacks.cdc.gov/view/cdc/182186
