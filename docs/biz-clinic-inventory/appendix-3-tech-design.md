# クリニック向け 物品・診療材料・医薬品 在庫管理SaaS 技術調査・設計書

- 作成日: 2026-12-07
- 位置づけ: 新規事業の技術調査と設計（製品コードは含まない）
- 前提: 日本のクリニックが対象。患者情報は持たない。AWS 東京リージョン（Bedrock 利用中）。開発は Claude Code を使って1名。運用の手間は最小にする。
- 表記: 事実には出典URLを付けた。確認できなかったものは **【未確認】** と書いた。**【推定】** は筆者の判断。

---

## 0. エグゼクティブサマリー（重要な技術判断）

| # | 判断 | 結論 | 根拠 |
|---|---|---|---|
| 1 | PWAで作れるか | **作れる。ただし医薬品のロット・期限の自動読み取りには有償SDKが必要**。医薬品の販売包装単位は「GS1データバー限定型 **合成シンボル CC-A**」で、ロットと期限は CC-A 部分に入っている。無償の zxing 系は README に合成シンボルの記載がない。Dynamsoft と Scandit は合成シンボルに対応している。医療機器は GS1-128 / GS1 データマトリックスなので無償ライブラリで足りる。 | §1, §3 |
| 2 | 医薬品マスタの入手元 | **MEDIS-DC 医薬品HOTコードマスター（毎月更新）**。2026年5月から「販売包装単位コード（GTIN-14）付版」が出ている。JAN欄は空欄になった。医療機関は無料で使えるが、**SaaS事業者として配布・利用するには使用許諾申請が必要**（再配布は有償）。 | §2 |
| 3 | 診療材料マスタの入手元 | 単独で網羅できる無料の一次ソースはない。①MEDIS 医療機器データベース（閲覧は誰でも可、一括取得の条件は【未確認】）、②メディアスの医療材料DB無料版（約80万件、月1回更新）、③施設ごとの独自登録と学習の3層で組む。将来は **PMDAの公的製品データベース**（令和8年度に設計・開発開始、無料でダウンロードとAPIを提供する方針）に寄せる。 | §2 |
| 4 | 卸との連携 | **MVPは発注書PDFとメール・FAX送信**。医療機関と卸をつなぐ公開APIや公開EDIは見つからなかった。JD-NET と @MD-Net はメーカーと卸の間のVAN。大手卸は自社Web発注（例: メディパル系の Order-epi、3万軒超が利用）を持つが、外部連携仕様は非公開。 | §4 |
| 5 | DBと構成 | **サーバーレス構成**: CloudFront+S3（PWA）、API Gateway(HTTP)+Lambda、**Aurora Serverless v2 PostgreSQL を RDS Data API 経由で使う**（VPCとNATが要らない）、Cognito（MFA）、EventBridge Scheduler、SES。在庫は台帳型で集計や棚卸の照会が多いので、DynamoDB よりRDBの方が一人開発で扱いやすい。インフラ費の目安は10テナントで月$100〜150、100テナントで月$190〜330、1000テナントで月$800〜1,500（SDKライセンスとFAX従量は別）。 | §6 |

---

## 1. 日本の医療用医薬品・医療機器のバーコード

### 1.1 法制度（2022年12月施行）
- 令和元年の薬機法改正（法第68条の2の5）で、**令和4年(2022年)12月1日**から医療用医薬品の**販売包装単位**へのバーコード表示が法律上の義務になった。医療機器と体外診断用医薬品の販売包装単位も同じ日から義務化された。
  - 出典（医薬品）: 厚労省「医療用医薬品における情報化進捗状況調査（令和6年9月末時点）」 https://www.mhlw.go.jp/content/10807000/001442471.pdf
  - 出典（医療機器）: 厚労省「医療機器等における情報化進捗状況調査（令和6年9月末時点）」 https://www.mhlw.go.jp/content/10807000/001442481.pdf
- 医薬品の実施要項は、令和4年9月13日付 医政産情企発0913第1号・薬生安発0913第1号「医療用医薬品を特定するための符号の容器への表示等について」。 https://www.pmda.go.jp/files/000248256.pdf
- 医療機器等の実施要項は、同日付の「医療機器、体外診断用医薬品等を特定するための符号の容器への表示等について」。 https://www.pmda.go.jp/files/000248255.pdf

### 1.2 包装単位の定義
| 包装単位 | 定義 | 例 |
|---|---|---|
| 調剤包装単位 | 製造販売業者が医薬品を包装する最小の単位 | PTPシート、バラ瓶、アンプル、バイアル |
| 販売包装単位 | 卸から医療機関に販売される最小の単位 | PTP100シート入りの箱、10アンプル入りの箱 |
| 元梱包装単位 | 販売包装単位を複数梱包した単位（原則未開封で出荷） | 箱が10箱入った段ボール |

出典: MEDIS-DC「医薬品コード Q&A」 https://www2.medis.or.jp/hcode/QA20260511.pdf

医療機器では「**個装**（最小の荷姿）」「**販売包装**（最小販売単位。個装が最小販売単位ならそれも含む）」「**元梱包装**」の3区分になる（出典: https://www.pmda.go.jp/files/000248255.pdf ）。

### 1.3 使うシンボル（ここが設計上いちばん重要）
**医療用医薬品**（出典: https://www.pmda.go.jp/files/000248256.pdf 「５．バーコードシンボル体系」）
| 包装単位 | シンボル |
|---|---|
| 調剤包装 | 商品コード＋ロット＋期限を表示する場合: **GS1データバー限定型合成シンボル CC-A**（小面積なら二層型合成シンボル CC-A）。商品コードのみの場合: GS1データバー限定型（小面積なら二層型）。 |
| 販売包装 | **GS1データバー限定型合成シンボル CC-A**（小面積なら二層型合成シンボル CC-A） |
| 元梱包装 | **GS1-128** |

→ 設計への影響: **医薬品の箱のロットと期限は、合成シンボルの2次元部分（CC-A、MicroPDF417系）に入っている**。データバー限定型の1次元部分は (01) GTIN しか持たない。合成シンボルを読めないライブラリでは、GTIN は取れてもロットと期限は取れない。

**医療機器・体外診断用医薬品**（出典: https://www.pmda.go.jp/files/000248255.pdf 「６．バーコードシンボル体系」）
- **GS1-128 または GS1データマトリックス**。通知の発出時点でデータバー（合成シンボル含む）を使っていた製品は、当面の間そのまま使ってよい。
- 期限は YYMMDD。日を設定しない場合は「00」または月末日にする。
- 適用: 令和4年12月1日以降に出荷判定した製品から。コンタクトレンズだけは令和7年12月1日以降。

**GS1データマトリックスは医薬品の規定にはない**（医療機器と体外診断用医薬品のみ）。PMDA資料の整理による。

### 1.4 AI（アプリケーション識別子）と表記順
医薬品の実施要項に表記順が決まっている（出典: https://www.pmda.go.jp/files/000248256.pdf ）。

| 順 | データ | AI | 桁 | 実装メモ |
|---|---|---|---|---|
| 1 | 商品コード | (01) GTIN | 固定14桁 | 全コードを GTIN-14 に正規化して保存する（GTIN-13 は先頭に0を付ける） |
| 2 | 有効期限 | (17) または (7003) | (17) は YYMMDD 固定6桁 | DD=00 は「月末」と解釈する（医療機器通知の規定） |
| 3 | 数量 | (30) | 可変（最大8桁） | 元梱だけで使う |
| 4 | 製造番号・製造記号 | (10) ロット / (21) シリアル | 可変（最大20桁） | 可変長は FNC1（GS, 0x1D）で区切られる。末尾は区切りなし |

- パーサ要件: シンボルID（`]C1`, `]e0`, `]d2` など）と GS 区切りを扱えること。読み取り値を (01)(17)(10)(21)(30)(7003) に分解して検証する（チェックディジット、日付として正しいか）。
- 医療機器の商品コードは GTIN-13（日本で「JANコード」と呼ばれるもの）、GTIN-14、GTIN-12 のいずれか（出典: https://www.pmda.go.jp/files/000248255.pdf ）。

### 1.5 GTIN-14 の先頭桁（インジケータ）
- MEDIS HOTマスター（2026-10-31版）の「販売包装単位コード」は `14987…` のように **先頭が1の GTIN-14** だった（実データで確認。§2.1）。
- 調剤包装単位が先頭0、元梱包装単位が先頭2という運用が一般的と言われるが、**公的な規定は【未確認】**。**設計方針: 先頭桁で包装単位を決めない。必ずマスタの「コード→包装単位」対応で判定する。**

### 1.6 医薬品のJANコードは廃止済み
- 平成24年6月29日付の通知で「平成27(2015)年7月から製品へのJANコードの表示を行わない」ことになった。MEDIS HOTマスターもダウンロードデータのJAN欄を空欄にしている。
  - 出典: MEDIS「HOTコードダウンロードデータのJANコード無記入について」 https://www2.medis.or.jp/hcode/HOT%E3%82%B3%E3%83%BC%E3%83%89%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AEJAN%E3%82%B3%E3%83%BC%E3%83%89%E7%84%A1%E8%A8%98%E5%85%A5%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6.pdf
  - 出典: MEDIS「マスター項目に関するお知らせ（2026.05.11）」 https://www2.medis.or.jp/hcode/%E3%83%9E%E3%82%B9%E3%82%BF%E3%83%BC%E9%A0%85%E7%9B%AE%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B20260511.pdf
- お知らせの要点: HOTコードは現在、**販売包装単位コードと調剤包装単位コードに対応**している。販売包装単位コードを変えずに調剤包装単位コードだけ変える例があるので、**両方のコードとの対応が必要**。

### 1.7 表示率（令和6年9月末時点、厚労省調査）
**医療用医薬品**（出典: https://www.mhlw.go.jp/content/10807000/001442471.pdf ）
- 必須表示項目は、調剤包装単位と販売包装単位で概ね100%、元梱包装単位で約94〜100%。
- 販売包装単位の有効期限・製造番号の表示率は、内用薬99.6%、注射薬99.9%、外用薬98.0%。
- **調剤包装単位（PTPシート・アンプル）の有効期限・製造番号は任意項目で、表示率は約3〜17%**（内用5.3%、注射3.4%、外用約5%、生物由来17.1%、特定生物由来100%）。
  → **箱から出したアンプルやシートを読んでも、ロットと期限はほぼ取れない**。入庫は箱単位でスキャンし、ロットはそこで確定させる業務設計にする。

**医療機器等**（出典: https://www.mhlw.go.jp/content/10807000/001442481.pdf ）
| 区分 | JANコード取得 | DB登録 | 販売包装の表示 | 個装の表示 |
|---|---|---|---|---|
| 特定保険医療材料 | 100.0% | 99.1% | 100.0% | 97.7% |
| 高度管理医療機器等 | 99.8% | 78.2% | 99.6% | 94.1% |
| その他の医療機器 | 99.8% | 90.0% | 99.7% | 88.6% |
| 医療機器計 | 99.9% | 90.4% | 99.8% | 91.4% |
| **消耗材料（医療機器以外）** | 96.3% | **71.9%** | **90.3%** | – |
| 体外診断用医薬品 | 98.2% | 85.6% | 99.9% | 97.2% |

- 「DB登録」は MEDIS-DC データベースまたは歯科用医療機器データベースに登録されている割合。
- 医療機器以外の消耗材料（専ら医療機関で使うもの）では、販売包装の商品コードは必須だが、製造識別子（ロット・期限）は任意（出典: 同PDFの表）。
- 2022年に医療DXの文脈で「GS1コード普及率は病院の4割」という報道があるが、本文は【未確認】（日刊薬業 https://nk.jiho.jp/article/173728 の見出しのみ）。

### 1.8 JANコードしかない消耗品・バーコードがない物品の扱い（設計）
1. **JAN(GTIN-13)だけの品**（ガーゼ、手袋、日用品など）: GTIN-14 に正規化して同じ品目テーブルで扱う。ロットと期限は手入力（任意）。期限管理が要らない品は「期限管理なし」フラグを立てる。
2. **マスタにない GTIN**: 初回スキャン時に施設独自品目として登録する（品名、規格、入数、取引先、単価）。登録の手間を減らすため、写真（箱）を撮ると **Bedrock（Claudeのマルチモーダル）で品名・規格・入数の候補を出す**機能をオプションで付ける【推定・有用】。
3. **バーコードがない品・小分けした品**: SaaSで**施設内ラベル（QRコード。施設内品目IDとロットIDを入れる）**を発行し、ラベルプリンタかA4シールで印刷する。GS1のインストアコード（先頭2系）を使うと外部コードと衝突しにくいが、【推定】の段階なので運用前に GS1 Japan の規定を確認する。
4. **複数テナントで同じ未知GTINが登録された場合**: 共通マスタ候補として運営者が審査してから共通化する（クラウドソース型）。ただし、元データのライセンス（MEDIS の使用許諾など）と混ぜないよう出所を管理する。

---

## 2. 商品マスタの入手元

### 2.1 一覧
| ソース | 内容 | 入手方法 | 利用条件・費用 | 更新頻度 | 出典 |
|---|---|---|---|---|---|
| **MEDIS-DC 医薬品HOTコードマスター** | HOT13（JANと1対1）、薬価基準コード、YJコード、レセ電コード、販売名、規格、包装形態、包装単位数、総量、製造・販売会社。**2026年5月から「販売包装単位コード（GTIN-14）付版」を追加**。オプションファイルに包装数量・入数がある。HOT9 38,432件、HOT13 59,473件（2026-10-31版） | Webから全件ZIP（約2MB, CSV）、差分データ、HOT9一覧 | 「医療機関は無料」。**再配布目的は有償で使用許諾申請が必要**（Q&A A29）。標準マスター全般は「医療機関以外での使用若しくは配布目的で利用する場合は使用許諾申請書を提出し許可を得る」。改変して配布するときは MEDIS-DC の標準マスターを使ったと明記する | **毎月**（全件）＋薬価収載告示分 | https://www2.medis.or.jp/hcode/ 、 https://www2.medis.or.jp/hcode/QA20260511.pdf 、 https://www.medis.or.jp/4_hyojyun/medis-master/riyou/index.html |
| MEDIS 医薬品コード登録システム（製品情報コード） | 製品情報コード（調剤・販売・元梱のGTIN）。メーカーが登録する | https://medhot.medd.jp/ でダウンロード | 上と同じQ&Aの枠組み（医療機関は無料、再配布は有償）。細かい項目は【未確認】 | 毎月全件 | https://www2.medis.or.jp/hcode/QA20260511.pdf |
| **MEDIS 医療機器データベース** | 医療機器、体外診断用医薬品、消耗材料（綿棒、包帯など）。JAN、JMDN、特定保険医療材料名、単位呼称などのマスタを持つ。製造販売業者が登録して責任を持つ | https://www.kikidb.jp （調査時点で503応答。閲覧・検索は「どなたでも」可能） | **一括ダウンロードの可否と料金は【未確認】**。2009年の資料では販売業者がダウンロード用ID/PWを取得していた | 随時（メーカー登録） | https://www2.medis.or.jp/master/kiki/ 、 https://www.mhlw.go.jp/shingi/2009/06/dl/s0604-8d_0008.pdf |
| **メディアス 医療材料DB（無料版）** | 単回使用の医療材料が中心で80万件以上。メーカー名、商品名、JAN、薬事承認番号。定価と償還履歴は有料版のみ | 全件ダウンロード（2025年3月公開） | 無料版は無償。利用条件（商用SaaSでの利用可否）は**【未確認】**。有料版は日次更新 | 無料版は月1回 | https://www.logi-today.com/741230 |
| MEDIE（メディエ株式会社 WebMEDIE） | 医療材料DB。2011年時点で77万件以上。JAN、償還価格など | 契約 | 2011年時点で初年度6桁円、次年度以降は月額5桁円。**現在の提供状況は【未確認】** | – | https://www.innervision.co.jp/03book/buhin2011/pdf/14/14-248.pdf |
| **診療報酬情報提供サービス（厚労省保険局）基本マスター** | 医薬品マスター（レセ電コード、薬価）、特定器材マスター（**償還価格**、特定器材コード）、診療行為マスターなど | 全件ダウンロード（zip） | 料金記載なし（無償と思われるが明記は【未確認】） | 不定期（改定、新規収載、価格改定ごと）。例: 医薬品マスター19,316件（令和8年1月16日更新）、特定器材マスター1,364件（令和7年11月28日更新） | https://shinryohoshu.mhlw.go.jp/shinryohoshu/downloadMenu |
| PMDA 添付文書等情報 / 添文ナビ | 電子添文。GS1バーコードから添付文書を表示する（添文ナビは製薬団体連合会、医機連、GS1 Japanの共同開発、無償アプリ） | Web検索、アプリ | 一括取得の条件は【未確認】 | 随時 | https://www.pmda.go.jp/files/000240664.pdf |
| **PMDA 公的製品データベース（構築中）** | GTIN＋販売名＋製造販売業者などを法律で登録義務化する方向。特定器材コードも当初から登録を検討 | 計画: **Webからファイルダウンロードし、APIは申請制を検討。いずれも無料で取得できる方針** | 無料（回数制限の可能性あり） | 差分取得を検討 | https://www.mhlw.go.jp/content/001737200.pdf （令和8年3月30日 検討会報告書。**令和8年度から設計・開発**、ガバメントクラウド上に構築） |
| GS1 Japan（GJDB / JICFS など） | 主に小売向けの商品情報 | 契約 | 料金は【未確認】。医療材料の網羅性は低いと推定 | – | https://www.meti.go.jp/policy/economy/distribution/006.pdf |

### 2.2 マスタ戦略（設計）
- **医薬品**: MEDIS HOTマスター（販売包装単位コード付版）とオプションファイル（包装数量・入数）を毎月取り込み、`gtin → hot13 → 薬価コード/レセ電コード` を引けるようにする。薬価は診療報酬情報提供サービスの医薬品マスターをレセ電コードで突合する。
  - **調剤包装単位GTIN（PTPやアンプル）** は medhot.medd.jp の製品情報コードから取る（項目の詳細は【未確認】。S1で取得して確認する）。
  - **事業開始前に MEDIS-DC へ使用許諾を申請する**（SaaSは「医療機関以外での使用・配布」に当たる可能性が高い）。費用は【未確認】。
- **診療材料**: ①特定保険医療材料は特定器材マスター（償還価格）と MEDIS 医療機器DB（JAN↔特定器材）。②一般の材料はメディアス無料版（商用利用の可否を要確認）。③施設独自登録。将来は PMDA 公的DB が公開されたら主ソースを切り替える。
- **設計上の原則**: マスタは「共通マスタ（運営者管理、出所とライセンスを記録）」と「施設品目（テナント管理）」の2層にする。施設品目が共通マスタを参照する形にして、共通マスタを更新しても施設の設定（発注単位、定数、保管場所）は壊れないようにする。

---

## 3. スマホカメラでの読み取り

### 3.1 選択肢
| 方式 | GS1-128 | GS1 DataMatrix | DataBar 限定型 / 二層型 | DataBar Expanded / Expanded Stacked | **合成シンボル CC-A（医薬品のロット・期限）** | iOS Safari | 費用 | 出典 |
|---|---|---|---|---|---|---|---|---|
| **BarcodeDetector API**（ネイティブのブラウザAPI） | – | – | – | – | – | **iOS Safari は既定で無効**（17以降はフラグ付き） | 無料 | https://caniuse.com/mdn-api_barcodedetector_barcodedetector 、 https://bugs.webkit.org/show_bug.cgi?id=281848 |
| ZXing-js (`@zxing/library`) | ○ | ○ | 記載なし | RSS-Expanded は「not production ready」 | 記載なし | ○（getUserMedia） | 無料 | https://github.com/zxing-js/library （**メンテナンスモード**） |
| **zxing-wasm**（zxing-cpp の WASM 版） | ○ | ○ | ○ (Limited, Stacked) | ○ (Expanded, Expanded Stacked) | **README に記載なし（非対応と推定。PoCで確認）** | ○ | 無料（Apache-2.0） | https://github.com/zxing-cpp/zxing-cpp 、 https://github.com/Sec-ant/zxing-wasm/wiki |
| **Dynamsoft Barcode Reader JS** | ○ | ○ | ○ | ○ | **○（GS1 Composite を明記）** | ○（iOS は Safari 11+） | **$1,499/年から**（公式） | https://www.dynamsoft.com/barcode-reader/pricing/ 、 https://www.dynamsoft.com/barcode-types/GS1-Composite-Code/ 、 https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/user-guide/features-requirements.html |
| Scandit Web SDK | ○ | ○ | ○ | ○ | 合成シンボル対応の記載あり（**Webでの対応は【未確認】**） | ○ | 小規模なら**年$1,000から**（公式の目安）。他は見積もり | https://scandit.com/pricing 、 https://docs.scandit.com/composite-codes.html |
| STRICH | Code128 | ○ | 「GS1 DataBar」（どの派生型かは【未確認】） | 【未確認】 | 記載なし | ○ | Basic €99/月（月1万スキャン）、Professional €249/月（月10万）、Business €4,000/年から（スキャン数無制限） | https://strich.io/ |
| ネイティブアプリ（iOS AVFoundation / Android ML Kit など） | ○ | ○ | 可否はOS・ライブラリ次第 | 同左 | 標準APIは非対応と推定。有償SDK（Scandit/Dynamsoft のネイティブ版）なら対応 | – | ストア登録費＋SDK費 | 【推定】 |

### 3.2 判断
1. **PWAで行ける**。カメラ（getUserMedia）と WASM デコーダは iOS Safari でも動く。BarcodeDetector は iOS で使えないので前提にしない（出典: caniuse）。
2. **医薬品の箱（CC-A）からロットと期限を自動で取るには、合成シンボル対応の有償SDKが必要**。候補は Dynamsoft（年$1,499〜、合成シンボルの対応を公式に明記）。Scandit の Web 版の合成シンボル対応は要確認。
   - 代わりの方法（無料構成）: zxing-wasm で GTIN だけ読み、**ロットと期限は印字を撮影して Bedrock で文字認識する**か、手入力する。精度とコストはPoCで比べる【推定】。
3. **医療機器（GS1-128 / DataMatrix）は zxing-wasm で十分**。読み取りエンジンを差し替えられるように抽象化する（`ScannerAdapter`）。
4. **Sprint 1 を PoC にする**: 実物のサンプル（内用、注射、外用の箱、PTP、アンプル、医療材料の個装・販売包装をそれぞれ10種以上）を iPhone（Safari、ホーム画面PWA）と Android Chrome で読み、読取率と読み取り時間を記録してSDKを決める。

### 3.3 ネイティブ vs PWA
| 観点 | PWA | ネイティブ |
|---|---|---|
| 配布・更新 | URLだけで配れる。ストア審査なし。一人運用に向く | ストア審査、OS更新への追従が必要 |
| 読み取り性能 | WASMで実用レベル（連続読み取りや暗所ではネイティブに劣る【推定】） | 最良 |
| オフライン | Service Worker と IndexedDB で可能。iOS ではストレージが消える場合がある（ホーム画面に追加していないサイトは、7日間使わないとスクリプトが書いたストレージが削除される。出典: https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/ ）→ **ホーム画面への追加を必須にする運用** | 安定 |
| 業務端末（Zebra などのハンディ） | キーボードウェッジ型のスキャナならテキスト入力として受けられる（入力欄で GS 文字を扱う設定が必要） | SDK連携 |
| 推奨 | **MVPはPWA**。将来、読み取り性能やオフラインの要件が厳しくなったら Capacitor でラップしてネイティブSDKを使う | – |

### 3.4 オフライン設計
- 院内の倉庫や往診先では電波が弱いことを前提にする。
- **スキャンとトランザクション作成はオフラインでも完了させる**。IndexedDB の送信キューに入れ、各トランザクションにクライアント生成のUUID（冪等キー）を付ける。オンラインに戻ったら順番に送信する。サーバーは冪等キーで重複を除く。
- 端末には自施設の品目、GTINの索引、ロット在庫のスナップショットをキャッシュする。共通マスタ全件はキャッシュしない（施設で使う品目だけ）。
- 競合: 在庫数は**サーバー側のトランザクション合算で決める**（端末の在庫数は表示用の推定値）。マイナス在庫になっても受け付けて警告し、棚卸で補正する。
- オフラインのまま24時間以上経った端末は「未送信あり」を強く警告する。

---

## 4. 卸とのデータ連携

### 4.1 業界EDIの実態
| 仕組み | 誰と誰をつなぐか | クリニックから使えるか | 出典 |
|---|---|---|---|
| **JD-NET**（医薬品業界データ交換システム） | 製薬メーカー ↔ 医薬品卸（業界VAN、1988年開始。運営はJD-NET協議会、システムはNTTデータ） | **直接は不可**（会員制VAN） | https://www.nttdata.com/jp/ja/lineup/jd_net 、 https://www.mhlw.go.jp/file/05-Shingikai-10601000-Daijinkanboukouseikagakuka-Kouseikagakuka/0000023463.pdf |
| **@MD-Net** | 医療機器メーカー ↔ ディーラー（VAN。JX手順とebXML MS3.0） | 直接は不可 | https://www.logi-today.com/124934 、 https://www.medtronic.com/content/dam/medtronic-wide/public/asia-pacific/japan/customer-support-services/distributor-resources/distributors-medtronic-md-net-faq-ja.pdf |
| MEDICODE | 経産省資料で JD-NET と並んで「物流EDIを開始」とある。**運営主体と医療機関向け機能は【未確認】** | 【未確認】 | https://www.meti.go.jp/policy/mono_info_service/digital_architecture/ouranos/ouranos_project/20260220_iryo_overview.pdf |
| 卸各社のWeb発注 | 卸 ↔ 医療機関・薬局。例: メディパル系4社（メディセオ、エバルス、アトル、東七）の **Order-epi**。全国3万軒以上が利用。2026年8月に物流センター在庫の表示と代替品選択を追加し、出庫データを使った自動発注も進める方針 | 画面から手で操作する。**外部APIは非公開（【未確認】）**。アルフレッサ、スズケン、東邦薬品のシステム名と仕様は【未確認】 | https://www.lnews.jp/2026/08/s0828509.html |
| 「MeDIC」 | 依頼文中の医療材料EDIの名称。**該当する標準は確認できなかった【未確認】** | – | – |

補足: 「日本医薬品卸売業連合会」の正式名称は「**日本医薬品卸業連合会**」である可能性が高い（厚労省資料の表記）。卸と医療機関の間の標準EDIを同会が定めているかは【未確認】。

### 4.2 クリニックの発注の現実（推定を含む）
- 医薬品: 担当MS（卸の営業）への電話、FAX、口頭、または卸のWeb発注（Order-epi など）。1つのクリニックが2〜3社の卸と取引するのが普通【推定】。
- 診療材料: 医療機器ディーラーへのFAXや電話、通販サイト（アスクル系やモノタロウ系の医療通販）【推定】。
- **FAX発注の比率を示す公的な定量データは見つからなかった【未確認】**。医薬品通販業者がWeb、FAX、電話で受注している例はある（ https://2ndlabo.com/ps2024/ ）。

### 4.3 結論（段階的に進める）
1. **MVP**: 卸ごとの書式で**発注書PDF**を作る（取引先ごとに得意先コード、届け先、品名、規格、包装、数量、希望納期）。送り方は「メール添付（SES）」「FAX送信API」「印刷・ダウンロード」から選べるようにする。
2. **次の段階**: 卸Web発注への**CSV出力**（各社の一括取込形式がわかれば合わせる。【未確認】のため、顧客経由で書式を入手する）。
3. **将来**: 卸が医療機関向けAPIを公開したら連携する。PMDA公的DBができればGTINで品目同定が楽になる。**MVPの段階でEDIを前提にしない**。
4. 納品の取り込み: 納品書のQRや電子データがあればそれを読む【未確認】。なければ**箱をスキャンして入庫**するのが基本。納品書の写真から Bedrock で明細を読み、入庫候補を作る機能はオプション。

### 4.4 FAX送信API
| サービス | API | 料金（公開分） | 出典 |
|---|---|---|---|
| faximoSilver（エディックワークス） | Web-API（REST/SOAP。追加料金なし） | 初回登録2,000円、**月額940円、国内送信1枚12円**（税抜。**プレスリリース時点の価格なので最新は要確認**） | https://www.atpress.ne.jp/news/178465 |
| NTT BizFAX スマートキャスト | Webからの同報。**APIの有無は【未確認】** | 1枚25円（税込27.5円）の例 | https://www.ntt.com/bizfax/smart/data/fee.html |
| FAX.PLUS / Sinch(Phaxio) / mFax / WestFax | REST API、Webhook | 海外の価格表。Phaxio は国際送信1枚10¢から（第三者情報）。**日本宛ての単価は【未確認】** | https://fax.plus/fax-api 、 https://sinch.com/apis/fax-api/ |
| Twilio Programmable Fax | **2021年12月17日に終了** | – | https://twilio.com/en-us/changelog/programmable-fax-end-of-life-one-year-notice |

**推奨**: 国内事業者のAPI（faximoSilver など）を `FaxProvider` インターフェースの裏に置き、送信結果をWebhookかポーリングで受けて発注のステータスに反映する。送信料は利用者に従量で請求するか、プランに含める。

---

## 5. レセコン連携（将来）

### 5.1 ORCA（日医標準レセプトソフト）のAPI
- **API仕様は公開されている**（ https://www.orca.med.or.jp/receipt/tec/api/overview.html ）。HTTP POST、XML(xml2)/JSON、Basic認証。電子カルテ分野だけで50社超の連携製品がある（ https://www.orcamo.co.jp/doc/A4_WEBORCA_20211001.pdf ）。
- 出庫データの取得に使えそうなAPI:
  | API | 用途 | 注意 |
  |---|---|---|
  | `/api01rv2/visitptlstv2` 来院患者一覧 | 日付から来院した患者を一覧する | 患者ID・氏名が返る |
  | `/api01rv2/medicalgetv2` 診療行為 | class=02 で日付・診療科ごとの剤の詳細（薬剤、特定器材、数量） | **Patient_ID が必須**。患者を指定しない一括取得はない（ https://www.orca.med.or.jp/receipt/tec/api/medicalinfo.html ） |
  | `/api01rv2/pusheventgetv2` PUSH通知一括取得 | 会計確定などのイベント | 詳細は要確認 |
  | `/orca51/masterlastupdatev3` | マスタの最終更新日 | – |
- つまり、**日次の材料・薬剤の使用量を出すには、来院患者一覧→患者ごとに診療行為を取得→集計、という流れになり、一時的に患者IDを扱うことになる**。
- 構成の課題: オンプレの日レセは院内LANにある。クラウドから直接は届かないので、**院内に置く小さな連携エージェント**（Windowsの常駐プログラムなど）が必要になる。WebORCA（クラウド版）のAPIを外部から使う条件は【未確認】。
- 日レセの統計帳票やCSV出力で「日別・コード別の使用量」を患者なしで出せるかは**【未確認】**（ユーザーが定義する月次統計などで可能性あり）。

### 5.2 他社レセコン・電子カルテ
- 主要メーカー（PHC/メディコム、富士通、BML、ダイナミクス、エムスリーなど）の出力仕様は非公開か、契約者だけに提供されることが多い【推定】。製品ごとのCSV出力機能は**【未確認】**。
- 共通の手段として、**レセプト電算処理システムの請求ファイル（UKE。医薬品レコードIY、特定器材レコードTOに、使用量・コードがある）** を月次で取り込む方法がある。記録条件仕様は公開されている（厚労省・支払基金）。ただし患者情報が入っているので、**院内のエージェントかブラウザ内で集計し、患者を落とした集計値だけを送る**。UKEの各レコードの細かい仕様の確認は【未確認】。

### 5.3 患者情報を持たないための設計
1. **集計はクライアント側（院内エージェントかブラウザのWASM/JS）で行う**。サーバーには「日付 × 品目コード（レセ電コード/特定器材コード/GTIN）× 数量」だけを送る。
2. 患者ID、氏名、生年月日、保険情報などのフィールドを**受け取るAPIを作らない**（スキーマで拒否する）。
3. 1日の件数が少ないと個人が推定できる懸念があるので、送るのは「日次合計」までにして、時刻や患者単位の明細は送らない。
4. 取り込んだ出庫は「理論出庫」として扱う。ロットの特定はできないので、**FEFO（期限が早い順）で自動的に引き当てる**。棚卸の差異で補正する。
5. 契約上も「患者情報を受領しない」ことを明記し、技術的な強制（スキーマ検証）とセットにする。

---

## 6. 全体構成の提案（AWS東京）

### 6.1 アーキテクチャ
```
[スマホ/PC: PWA (React等) + WASMスキャナ + IndexedDB送信キュー]
        │ HTTPS
[CloudFront + AWS WAF] ──> [S3: 静的配信 (PWA)]
        │
[API Gateway (HTTP API) + Cognito JWT Authorizer]
        │
[Lambda (Node.js/TypeScript, VPC外)] ──RDS Data API──> [Aurora Serverless v2 PostgreSQL (暗号化, RLS)]
        │                                     └─ AWS Backup (日次, 大阪へコピー)
        ├─> [S3: 発注書PDF / 監査ログアーカイブ (Object Lock) / マスタ原本]
        ├─> [SES: 期限アラート・発注メール]
        ├─> [FAX API (国内事業者)]  ※Secrets Manager にキーを保管
        └─> [Bedrock (任意): 納品書OCR / 品目登録補助]
[EventBridge Scheduler] ──> Lambda: 毎朝の期限チェック, 発注点チェック, 月次マスタ取り込み (Step Functions)
[CloudTrail / CloudWatch Logs / GuardDuty / Security Hub / IAM Access Analyzer]
```

**DBの選択**
| 案 | 長所 | 短所 | 判断 |
|---|---|---|---|
| **Aurora Serverless v2 PostgreSQL + Data API** | SQLで集計、棚卸差異、期限検索を書きやすい。RLSでテナント分離できる。Data API を使えば Lambda をVPCに入れずに済み、**NAT Gateway が要らない**。Claude Code はSQLが得意 | 最小0.5ACUで常時起動すると月$55程度の固定費。0ACUまで落とすと再開に約15秒かかり、業務アプリには不向き | **採用** |
| DynamoDB | 完全サーバーレスで従量課金。運用ゼロ | 集計や多条件検索（期限×保管場所×品目）、帳票に工夫が要る。台帳の整合性設計が難しい | 不採用（監査ログやアイドル状態の保存など補助用途で使うのはあり） |
| RDS PostgreSQL（t4g） | 安い | パッチ適用やストレージ管理などの運用が増える | 不採用 |

- Aurora Serverless v2 の東京リージョン単価は **$0.15/ACU時**（Aurora Standard、2024年11月に25%値下げ後）。出典: https://dev.classmethod.jp/articles/aurora-serverless-v2-25-percent-off-tokyo-osaka
- 0ACUへのスケールと自動一時停止に対応している。再開には約15秒かかる。出典: https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html 、 https://dev.classmethod.jp/articles/amazon-aurora-serverless-v2-supports-acu0-pause-resume/
- 開発環境とステージングは0ACUの自動停止にしてコストを抑える。本番は最小0.5ACUにする。

**IaC と運用**: AWS CDK（TypeScript）で全部をコード化する。GitHub Actions から OIDC でデプロイする。環境は dev / stg / prod の3つ。アラームは CloudWatch → SNS → メールかSlack。

### 6.2 マルチテナント設計
- **プール型**（全テナントが1つのDBを共有する）。すべての業務テーブルに `tenant_id` を持たせる。
- **PostgreSQL RLS**: Lambda はトランザクションの最初に `SET LOCAL app.tenant_id = …` を実行し、ポリシー `tenant_id = current_setting('app.tenant_id')::uuid` を全テーブルに適用する。Data API ではトランザクション内で SET LOCAL を実行する（実装時に要検証）。
- テナントIDは Cognito のカスタム属性かグループから取り、JWT の検証結果からだけ決める（リクエストボディの値は信用しない）。
- 1つの法人が複数の施設を持つ場合: `organization`（契約単位）→ `facility`（施設）の階層にする。テナント=organization、施設間移動を許す。
- S3 のキーは `tenant/{tenant_id}/…` にする。ダウンロードは署名付きURL（短い有効期限）だけ。
- 将来、大口顧客が専用環境を求めたら、同じCDKでサイロ型（専用アカウント）にデプロイする。

### 6.3 バックアップ・DR
- Aurora の自動バックアップ（PITR、保持は最大35日）と AWS Backup の日次・月次バックアップを**大阪リージョンにコピー**する。月次は1年保持する。
- S3 はバージョニングを有効にし、監査ログのバケットは **Object Lock（コンプライアンスモード）** にする。
- RPO 5分以内（PITR）、RTO 半日以内を目標にする。年1回はリストア訓練をする（Sprint 10 で手順書を作る）。
- テナント単位で戻す必要があれば、スナップショットから別クラスタに復元し、該当テナントの行だけ抽出する手順にする。

### 6.4 監査ログ
- **業務監査**: `audit_log` テーブルに、全ての更新APIについて「誰が、いつ、どのテナント・施設で、何を、前→後」を追記だけで書く（UPDATE/DELETE は権限で禁止）。日次で S3（Object Lock）に JSON Lines で書き出す。
- **アクセスログ**: CloudFront、WAF、API Gateway のアクセスログ、Cognito の認証イベント（成功・失敗・MFA）、CloudTrail（管理系とS3データ系）。
- 保存期間: 業務監査は5年【推定。顧客要件で調整】、アクセスログは1年以上。

### 6.5 3省2ガイドラインを意識したセキュリティ
- 該当するガイドライン:
  - 厚労省「医療情報システムの安全管理に関するガイドライン 第6.0版」（医療機関向け）: https://www.mhlw.go.jp/content/10808000/001102570.pdf
  - 総務省・経産省「医療情報を取り扱う情報システム・サービスの提供事業者における安全管理ガイドライン **第2.0版**」（2025年3月28日公表）: https://www.soumu.go.jp/menu_news/s-news/01ryutsu06_02000427.html
- **本サービスは患者情報を持たないので、厳密には「医療情報」を扱うシステムに当たらない可能性が高い【推定・要確認】**。ただしクリニックの情報システム担当や医師会のチェックリストで聞かれるので、**提供事業者ガイドラインに沿った「サービス仕様適合開示書」を作る**（営業資料として効く）。
- AWS は責任共有モデルの対応表として「医療情報システム向け AWS 利用リファレンス」を案内している: https://aws.amazon.com/jp/local/health/medical-information-guidelines-on-aws0
- 実装する対策:
  | 項目 | 対策 |
  |---|---|
  | 認証 | Cognito。**管理者はMFA必須（TOTP）**、一般ユーザーも任意でMFA。パスワードポリシー、アカウントロック、アイドル時の自動ログアウト。共有端末向けにPIN再認証をオプションで付ける |
  | 認可 | ロール（オーナー、施設管理者、発注担当、スタッフ、閲覧のみ）＋施設スコープ。RLS で二重に守る |
  | 暗号化 | 通信は TLS1.2以上。保存は Aurora、S3、バックアップを KMS（カスタマー管理キー）で暗号化 |
  | 境界 | WAF（AWSマネージドルール、レート制限、日本以外からのアクセス制限は任意）。テナントごとのIP許可リストはオプション |
  | 検知 | GuardDuty、Security Hub（基礎的なセキュリティベストプラクティス）、CloudTrail を全リージョンで有効化、ルートアカウントにMFA、IAM Identity Center |
  | 運用 | 本番データへの人のアクセスはサポート用のロール切り替えで行い、承認と記録を残す。脆弱性管理は Dependabot と CDK Nag |
  | 契約 | SLA、データの所在（国内）、退会時のデータ返却と削除（CSVエクスポートと削除証明） |

### 6.6 月額インフラ費の概算（USD、税別、東京リージョン）
前提【推定】: 1施設あたりユーザー5人、APIは1日2,000件（月6万件）、DBは1テナント200MB、発注書PDFは月20通、アラートメールは月100通。

| 項目 | 10テナント | 100テナント | 1000テナント | 根拠・単価 |
|---|---|---|---|---|
| Aurora Serverless v2（本番、最小0.5ACU） | 約$55〜80 | 約$110〜200（平均1〜2ACU） | 約$450〜900（平均4〜8ACU） | $0.15/ACU時（上記出典）＋ストレージ・I/O |
| Aurora ストレージ・バックアップ | $1 | $5 | $40 | 【推定】 |
| Lambda + API Gateway (HTTP) | ほぼ無料枠 | 約$10 | 約$80〜120 | 月6,000万リクエスト時【推定】 |
| CloudFront + S3 | $1〜3 | $5〜10 | $30〜60 | 【推定】 |
| WAF | 約$10 | 約$12 | 約$45 | Web ACL＋ルール＋リクエスト課金【推定】 |
| Cognito | 無料枠内 | 無料枠内 | 約$0〜75 | Essentials は月1万MAUまで無料と認識しているが**単価は【未確認】** |
| SES | <$1 | $1 | $5 | $0.10/1,000通（従量プラン）: https://aws.amazon.com/ses/pricing/ |
| CloudWatch / CloudTrail / GuardDuty / Security Hub / KMS / Secrets | $15〜25 | $25〜40 | $80〜150 | 【推定】 |
| AWS Backup（大阪コピー含む） | $2 | $5 | $30 | 【推定】 |
| dev/stg 環境（自動停止） | $10〜20 | $10〜20 | $20〜40 | 【推定】 |
| **合計（目安）** | **約$100〜150** | **約$190〜330** | **約$800〜1,500** | |
| （別枠）スキャナSDK | Dynamsoft $1,499〜/年（規模で増える） / STRICH €4,000〜/年 | 同左 | 見積もり | §3 |
| （別枠）FAX送信 | 1枚12円程度×枚数（利用者に転嫁） | | | §4 |
| （別枠）Bedrock | 使った分だけ（OCRなどを任意で） | | | |

※ DynamoDB を選んだ場合、DBの固定費（約$55）がほぼなくなり、10テナントでは月$50前後になる（参考: 東京のオンデマンドは書き込み$0.715/100万WRU、読み込み$0.1425/100万RRU。https://dev.classmethod.jp/articles/dynamo-db-reduces-prices-on-demand/ ）。ただし開発と保守の工数が増えるのでRDBを推奨する。

---

## 7. データモデル案（PostgreSQL）

共通: すべての業務テーブルに `tenant_id uuid NOT NULL`、`created_at`、`created_by`、`updated_at`、`updated_by` を持たせる。RLS を適用する。IDは UUID v7。

### 7.1 組織・ユーザー
| テーブル | 主な項目 | 備考 |
|---|---|---|
| `tenant`（法人・契約） | id, name, plan, status, billing_info, created_at | RLSの外（運営者だけが触る） |
| `facility`（施設） | id, tenant_id, name, address, phone, fax, 保険医療機関コード(任意), timezone | |
| `storage_location`（保管場所） | id, tenant_id, facility_id, parent_id, type（倉庫/棚/段/カート/往診バッグ/冷蔵庫/金庫）, name, temperature_class（常温/冷所/冷凍）, is_mobile, barcode_label | 階層構造。往診バッグは移動元・移動先として扱う |
| `app_user` | id, tenant_id, cognito_sub, name, email, status, mfa_required | |
| `user_role` | user_id, tenant_id, facility_id(null=全施設), role（owner/admin/purchaser/staff/viewer） | |

### 7.2 マスタ
| テーブル | 主な項目 | 備考 |
|---|---|---|
| `master_source`（マスタ出所） | id, name（MEDIS_HOT/MEDIS_KIKI/SHINRYO_IYAKU/SHINRYO_TOKUTEI/MEDIAS/PMDA/USER）, version, imported_at, license_note | ライセンスの追跡用 |
| `common_product`（共通品目、テナントなし） | id, kind（医薬品/医療機器/体外診断/消耗品/その他）, name, generic_name, standard（規格）, manufacturer, distributor, hot13, yj_code, yakka_code, receipt_code（レセ電）, tokutei_kizai_code, jmdn_code, approval_no, is_narcotic/is_psychotropic/is_poison/is_powerful（麻薬/向精神/毒/劇）, storage_condition, source_id, discontinued_at | 運営者が月次で更新する |
| `common_package`（共通の包装単位とGTIN） | id, common_product_id, **gtin14**（UNIQUE）, package_level（調剤/個装/販売/元梱）, contains_qty, contains_unit, base_qty（最小単位換算数）, base_unit, parent_package_id | 例: 販売包装1箱 = 調剤包装100シート = 1000錠 |
| `common_price`（価格） | common_product_id, price_type（薬価/償還価格/定価）, price, unit, effective_from, effective_to, source_id | 改定の履歴を持つ |
| `facility_item`（施設品目） | id, tenant_id, common_product_id（null可）, local_name, local_code, category, base_unit, track_lot（bool）, track_expiry（bool）, expiry_alert_days（例90/30/7）, is_active, memo | 施設独自品目は common_product_id が null |
| `facility_item_package`（施設独自の包装・GTIN） | id, tenant_id, facility_item_id, gtin14 または internal_code, package_level, base_qty, is_order_unit, is_default_scan | JANだけの品や院内ラベル用 |
| `item_stock_policy`（定数・発注点） | tenant_id, facility_id, facility_item_id, storage_location_id(任意), par_level（定数）, reorder_point, order_qty, preferred_supplier_id | |

### 7.3 取引先・発注
| テーブル | 主な項目 | 備考 |
|---|---|---|
| `supplier`（卸・ディーラー） | id, tenant_id, name, branch, contact_name（担当MS）, phone, fax, email, order_method（FAX/メール/Web/電話）, customer_code（得意先コード）, pdf_template_id, cutoff_time | |
| `supplier_item`（取引条件） | tenant_id, supplier_id, facility_item_id, order_package_id, supplier_item_code, unit_price（納入価）, effective_from | 納入価は施設の機密情報 |
| `purchase_order`（発注） | id, tenant_id, facility_id, supplier_id, order_no, status（下書き/承認待ち/送信済/一部入荷/完了/取消）, ordered_at, requested_delivery_date, send_channel, send_status, send_provider_ref, pdf_s3_key, approved_by | |
| `purchase_order_line` | id, tenant_id, po_id, facility_item_id, package_id, qty, unit_price, received_qty | |

### 7.4 在庫・トランザクション
| テーブル | 主な項目 | 備考 |
|---|---|---|
| `lot`（ロット） | id, tenant_id, facility_item_id, gtin14, lot_no, serial_no, expiry_date, expiry_precision（日/月）, UNIQUE(tenant_id, gtin14, lot_no, serial_no) | 期限 DD=00 は月末にして precision=月 |
| `inventory_txn`（在庫トランザクション、**追記のみ**） | id, tenant_id, facility_id, txn_type（入庫/出庫/移動出/移動入/廃棄/返品/棚卸調整/レセ連携出庫）, facility_item_id, lot_id(null可), storage_location_id, qty_base（符号付きの最小単位数）, package_id, package_qty, reason_code（期限切れ/破損/紛失/使用/…）, ref_type/ref_id（発注明細・棚卸・移動伝票など）, occurred_at, client_txn_id（冪等キー、UNIQUE）, device_id, scanned_raw（読み取り生データ） | **在庫の正（真実）はこのテーブル**。訂正は逆の仕訳で行う |
| `stock_balance`（ロット×場所の残高） | tenant_id, facility_id, storage_location_id, facility_item_id, lot_id, qty_base, last_txn_at | トランザクションから同期更新する（同じDBトランザクション内）。定期的に再計算して検証する |
| `transfer`（移動伝票） | id, tenant_id, from_location_id, to_location_id, status, moved_at | 往診バッグへの補充など |
| `stocktake`（棚卸） | id, tenant_id, facility_id, scope（全体/場所/カテゴリ）, status（実施中/確定）, started_at, closed_at | |
| `stocktake_line` | id, stocktake_id, storage_location_id, facility_item_id, lot_id, system_qty, counted_qty, diff_qty, counted_by | 確定すると差分を `inventory_txn`（棚卸調整）に起票 |
| `usage_import`（レセ連携の取り込み） | id, tenant_id, facility_id, source（ORCA/UKE/CSV）, period_from, period_to, status, file_hash | 患者情報は持たない |
| `usage_import_line` | import_id, code_type（レセ電/特定器材/GTIN）, code, qty, mapped_item_id, allocation_status | FEFO で自動引き当てして txn を作る |

### 7.5 アラート・監査
| テーブル | 主な項目 | 備考 |
|---|---|---|
| `alert_rule` | tenant_id, facility_id, type（期限/発注点/マイナス在庫/未送信）, threshold_days, recipients, channel（メール/アプリ内） | |
| `alert_event` | id, tenant_id, rule_id, target（lot/item）, fired_at, acknowledged_by, acknowledged_at | 同じ対象に同じ日に重複して出さない |
| `audit_log` | id, tenant_id, actor_user_id, actor_type（user/system/support）, action, entity, entity_id, before_json, after_json, ip, user_agent, occurred_at | 追記のみ。日次でS3（Object Lock）に書き出す |
| `master_import_job` | id, source_id, file_s3_key, file_hash, rows_added/updated/deleted, status, log | 月次のマスタ取り込み履歴 |

### 7.6 単位換算のルール
- 在庫数は常に**最小単位（base unit。錠、mL、本、枚、個など）の整数**で持つ。
- スキャンした GTIN から包装単位を決め、`base_qty` を掛けて数量にする（販売包装1箱をスキャン → 1000錠を入庫）。
- 発注は「発注単位（箱）」、払い出しは「シート」や「本」と、場面ごとに既定の包装単位を変えられるようにする。
- 端数（開封済みの箱）は残高で表す。期限は開封後期限を別に管理したい要望があるかもしれないので、Sprint で確認する【未確認・要件】。

---

## 8. 開発の順番（1スプリント2週間、全11スプリント＝約22週）

| Sprint | ゴール | 主な成果物 | **社長が確認すること** |
|---|---|---|---|
| **S0（1週間でも可）** | 準備と意思決定 | CDK の雛形、dev 環境、ドメイン、GitHub、CI。顧客候補3〜5院へのヒアリング計画 | ①ターゲット（内科・整形・皮膚科・在宅など）と価格帯の仮説 ②**MEDIS-DC への使用許諾申請、メディアス無料版の商用利用可否を確認する窓口の人を決める**（外部への問い合わせは社長側で） |
| **S1** | **バーコードPoC** | PWA の試作。zxing-wasm と Dynamsoft（トライアル）で、医薬品の箱（CC-A）、PTP、アンプル、医療材料（GS1-128/DataMatrix）、JAN を iPhone と Android で読み比べ。GS1パーサ | ①実物のサンプル集め（協力クリニックから空き箱をもらう） ②**有償SDKを採用するか（年$1,500〜）を決める** ③読み取りの操作感を実機で確認 |
| **S2** | 認証・テナント・マスタ基盤 | Cognito（MFA）、テナント・施設・ユーザー・ロール、RLS、監査ログの基盤、MEDIS HOT と診療報酬マスタの取り込みジョブ（Step Functions） | ①ロールと権限の表 ②マスタの出所表示（画面に「MEDIS-DC標準マスター使用」）でよいか |
| **S3** | 品目・保管場所・入庫 | 施設品目の登録（スキャンして共通マスタを検索し、なければ独自登録）、保管場所の階層、**箱をスキャンして入庫（ロット・期限）**、在庫一覧 | ①協力院1件で実際の品目を登録してみる（何品目、何分かかるか） ②保管場所の粒度 |
| **S4** | 出庫・移動・廃棄 | 払い出し（スキャンしてロットを自動選択するFEFO）、往診バッグへの移動、廃棄（理由コード）、マイナス在庫の警告、オフライン送信キュー | ①現場の動線どおりか（処置室、往診）②「出庫を毎回スキャンするか、定数補充方式にするか」の運用方針 |
| **S5** | 期限アラート・ダッシュボード | EventBridge で毎朝チェック（90/30/7日前、期限切れ）、メールとアプリ内通知、期限が近い一覧、廃棄金額の見える化 | ①アラートの日数と宛先 ②**MVPの価値（期限切れ削減）が伝わる画面になっているか** |
| **S6** | 発注 | 発注点・定数から発注候補を作る、発注書の作成・承認、**卸別PDFテンプレート**、メール送信（SES） | ①取引先の卸各社の発注書の書式（実物をもらう） ②承認フローの要否 |
| **S7** | FAX送信・入荷消込 | FAX API 連携（送信結果の反映）、発注に対する入荷スキャンの消込、分納 | ①FAX事業者の契約（社長が名義人）②送信料の課金方法 |
| **S8** | 棚卸 | 棚卸の作成→スキャンで数える→差異→確定（調整仕訳）、在庫評価額（薬価・納入価） | ①月次棚卸の運用を協力院でリハーサル ②帳票の形式（Excel出力） |
| **S9** | セキュリティ・運用の仕上げ | WAF、GuardDuty、Security Hub、バックアップの大阪コピー、リストア訓練、障害時の手順書、**サービス仕様適合開示書（提供事業者ガイドライン第2.0版）**、利用規約とプライバシーポリシー | ①利用規約の法務レビュー ②SLAと問い合わせ窓口の体制 ③開示書の内容 |
| **S10** | 課金・オンボーディング・β運用 | プラン管理、請求（Stripe など）、CSVでの一括インポート、ヘルプ、協力院3件でβ運用 | ①価格の最終決定 ②β院の評価（KPI: 登録時間、スキャン成功率、期限切れ廃棄額） |
| **S11（任意）** | レセコン連携の試作 | ORCA API の連携エージェントの試作（来院一覧→診療行為→**ローカルで集計**して患者なしで送信）、または UKE ファイルのブラウザ内集計 | ①ORCAユーザーの協力院を確保 ②患者情報を扱わない方式の説明資料（医師会や院長向け） |

**クリティカルパスとリスク**
| リスク | 影響 | 対応 |
|---|---|---|
| CC-A（医薬品のロット・期限）が読めない | 医薬品の価値が半減する | S1で有償SDKを決める。決めなければ写真OCR（Bedrock）か手入力の代替案 |
| MEDIS使用許諾の条件・費用 | 原価とスケジュール | S0で申請を始める。許諾が下りるまでは「医療機関（テナント）自身がダウンロードしてアップロードする」暫定運用も検討【推定・要法務確認】 |
| 診療材料マスタの網羅性 | 登録の手間で離脱 | 独自登録の操作を3タップで済むようにする。写真から品目候補を出す。テナント横断で学習 |
| iOS PWAのストレージ削除 | オフラインの未送信データが消える | ホーム画面への追加を必須にする。未送信の警告。こまめに送信 |
| 麻薬・向精神薬の法定帳簿 | 法令の要件 | **MVPでは法定帳簿の代わりにはしない**と明記する（区分の表示だけ）。将来対応は別途要件化 |

---

## 9. 未確認事項（今後の確認リスト）
1. MEDIS-DC 標準マスター（HOT）を SaaS で利用する際の使用許諾の条件と費用。製品情報コード（medhot.medd.jp）の項目と調剤包装単位GTINの収録。
2. MEDIS 医療機器データベース（kikidb.jp）の一括ダウンロードの可否と条件（調査時点でサイトが503）。
3. メディアス医療材料DB無料版の商用・SaaSでの利用条件。MEDIE の現在の提供状況。
4. zxing-wasm（zxing-cpp）の GS1 Composite（CC-A）対応の有無（READMEに記載なし）。Scandit Web と STRICH の合成シンボル対応。
5. GTIN-14 の先頭桁（0/1/2）と包装単位の対応が公式に規定されているか。
6. 卸各社（アルフレッサ、スズケン、東邦薬品など）の医療機関向けWeb発注の名称とCSV取込・APIの有無。「MeDIC」「MEDICODE」の実体。
7. クリニックの発注手段の比率（FAX、Web、電話）の統計。
8. 日レセの統計やCSV出力で、患者を含まない日別・コード別の使用量を出せるか。WebORCA の外部API接続の条件。主要メーカーのレセコンの出力仕様。
9. Cognito と WAF の東京リージョンの最新単価。faximoSilver の最新料金。
10. 患者情報を含まない在庫SaaSが3省2ガイドラインの対象になるか（解釈）。
11. 薬機法・麻薬及び向精神薬取締法上の帳簿要件との関係（MVPでは対象外とする）。

---

## 付録A. 主要出典一覧
- 厚労省 医療用医薬品の情報化進捗状況調査（R6.9）: https://www.mhlw.go.jp/content/10807000/001442471.pdf
- 厚労省 医療機器等の情報化進捗状況調査（R6.9）: https://www.mhlw.go.jp/content/10807000/001442481.pdf
- 医療用医薬品の符号表示 実施要項（R4.9.13）: https://www.pmda.go.jp/files/000248256.pdf
- 医療機器等の符号表示 実施要項（R4.9.13）: https://www.pmda.go.jp/files/000248255.pdf
- 医薬品・医療機器等製品データベース構築に関する検討会 報告書（R8.3.30）: https://www.mhlw.go.jp/content/001737200.pdf
- 製品データベースについて（厚労省資料）: https://www.mhlw.go.jp/content/001739364.pdf
- MEDIS HOTコードマスター: https://www2.medis.or.jp/hcode/ ／ 概要: https://www2.medis.or.jp/master/hcode/ ／ Q&A: https://www2.medis.or.jp/hcode/QA20260511.pdf ／ 使用条件: https://www.medis.or.jp/4_hyojyun/medis-master/riyou/index.html
- MEDIS 医療機器データベース: https://www2.medis.or.jp/master/kiki/
- 診療報酬情報提供サービス: https://shinryohoshu.mhlw.go.jp/shinryohoshu/downloadMenu
- メディアス 医療材料DB無料公開: https://www.logi-today.com/741230
- ORCA API: https://www.orca.med.or.jp/receipt/tec/api/overview.html ／ 診療行為API: https://www.orca.med.or.jp/receipt/tec/api/medicalinfo.html
- JD-NET: https://www.nttdata.com/jp/ja/lineup/jd_net
- Order-epi: https://www.lnews.jp/2026/08/s0828509.html
- BarcodeDetector の対応状況: https://caniuse.com/mdn-api_barcodedetector_barcodedetector
- zxing-cpp: https://github.com/zxing-cpp/zxing-cpp ／ zxing-js: https://github.com/zxing-js/library
- Dynamsoft の価格: https://www.dynamsoft.com/barcode-reader/pricing/ ／ 合成シンボル: https://www.dynamsoft.com/barcode-types/GS1-Composite-Code/
- Scandit の価格: https://scandit.com/pricing ／ STRICH: https://strich.io/
- faximoSilver: https://www.atpress.ne.jp/news/178465 ／ Twilio Fax 終了: https://twilio.com/en-us/changelog/programmable-fax-end-of-life-one-year-notice
- 提供事業者ガイドライン 第2.0版: https://www.soumu.go.jp/menu_news/s-news/01ryutsu06_02000427.html ／ 厚労省ガイドライン 第6.0版: https://www.mhlw.go.jp/content/10808000/001102570.pdf
- AWS 医療情報ガイドライン: https://aws.amazon.com/jp/local/health/medical-information-guidelines-on-aws0
- Aurora Serverless v2 の東京単価: https://dev.classmethod.jp/articles/aurora-serverless-v2-25-percent-off-tokyo-osaka ／ 0ACU: https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html
- DynamoDB の東京単価: https://dev.classmethod.jp/articles/dynamo-db-reduces-prices-on-demand/ ／ SES: https://aws.amazon.com/ses/pricing/
- WebKit のストレージ制限: https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/
