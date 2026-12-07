# 海外参考事例調査：病院どうしの転院打診・調整 / 退院先調整（post-acute referral・transfer）

調査日: 2026-12-07 ／ 調査方法: Web検索とWebページ閲覧のみ（外部への連絡なし）
表記ルール: 出典で確認できた事実だけを書き、出典URLを付けた。確認できなかったものは「未確認」とした。「（考察）」と書いた部分は事実ではなく、調査担当の解釈である。
注意: ベンダーの自社サイトやプレスリリースの数値は自己申告で、第三者による検証はしていない。

---

## 0. 要約（5行）

1. 米国の大手は「病院（送り手）が有料、受け手（SNF・在宅等）は無料の基本機能」という分け方で網を広げた（Aidin は利用規約に明記している）。受け手に課金して「早く受け取れる」優位を売るモデルについて、OIG は 2011年（AO 11-06）と 2026年6月（AO 26-15）の2回、Anti-Kickback Statute（AKS）上不可とする判断を出している。
2. 規模の拡大は、単独の成長より買収による統合と EHR への組み込みで進んだ。CarePort は Allscripts（2016）→ WellSky（2020年、13.5億ドル）と移り、Curaspan も吸収した。2025年12月には Epic Toolbox に入っている。Aidin は 2026年9月に LeanTaaS が買収した。
3. 打診段階で送る患者情報について、米国の主要製品は実名と EHR 由来の情報、診療文書一式を送る作りになっている。HIPAA 上、治療目的の施設間開示は本人の承諾なしで認められる。匿名で打診する例は、コロラドの小規模スタートアップ Carenector 1件しか確認できなかった。
4. 英国・カナダ（オンタリオ、BC）・豪州 NSW の公的な仕組みは、民間のマッチング市場ではなく、行政が持つ中央窓口とルールで運用されている。中央窓口は Capacity Tracker、Care Transfer Hub、CritiCall、Patient Flow Portal など。加えて「受入拒否禁止」「下り（帰院）転院は24〜48時間以内に受ける」といった受け手側の義務を政策で定めている点が共通する。
5. 日本への示唆としては、受け手を無料にすること、課金を受入件数や受け手の属性に連動させないこと、送り手側（病院・自治体・保険者）が払う構造にすること、が規制面でも米国の先例と整合する（詳細は §6）。

---

## 1. 米国の前提となる制度（製品の設計を規定しているもの）

| 制度 | 内容 | 出典 |
|---|---|---|
| 退院計画の CoP（2019年最終規則） | 病院は患者が post-acute 事業者（HHA・SNF・IRF・LTCH）を選ぶ際、品質指標と資源利用指標のデータを使って支援する義務を負う（§482.43(a)(8)に再配置）。病院が財務的利害を持つ HHA・SNF に紹介する場合はその開示も求められる。 | https://www.govinfo.gov/content/pkg/FR-2019-09-30/html/2019-20732.htm ／ https://www.federalregister.gov/documents/2019/09/30/2019-20732/medicare-and-medicaid-programs-revisions-to-requirements-for-discharge-planning-for-hospitals |
| HHA リストの提示義務 | 自宅退院で在宅医療に紹介される患者には、地域で利用可能な Medicare 参加 HHA のリストを提示する。HHA は自らリスト掲載を申請する必要がある（AO 26-15 が規則を引用）。 | AO 26-15（下記 §4）|
| ADT 電子通知 CoP（42 CFR 482.24(d)） | EHR 要件を満たす病院は、ED 受診、入院、退院、転院の各イベントを post-acute 事業者などへ電子通知するよう「合理的努力」をする義務がある。適用開始は 2021年4月30日／5月1日。 | https://www.cms.gov/priorities/burden-reduction/overview/interoperability/frequently-asked-questions/admission-discharge-transfer-patient-event-notification-conditions-participation-cop-42-cfr-482-24d ／ https://www.law.cornell.edu/cfr/text/42/482.24 |
| HIPAA（治療目的の開示） | HHS の FAQ は「転院先の病院やナーシングホームへ患者の承諾なしに連絡してよいか」に対し「Yes」と回答している。治療目的で他の医療者へ開示する場合、minimum necessary（必要最小限）要件は適用されない（ただし受け手側の利用には適用される）。 | HHS FAQ: https://www.hhs.gov/hipaa/for-professionals/faq/can-a-hospital-contact-another-hospital-without-authorization/index.html （閲覧時403、検索結果の抜粋で確認）／ CDC: https://cdc.gov/nhsn/hipaa/fp-fp-comms-under-hippa.html |

（考察）米国では「複数の受け手候補へ実名の情報を一斉に送る」ことが法的に許容されているため、匿名打診の需要が生じにくい。日本で個人情報保護法上の第三者提供の整理（同意取得や黙示の同意の範囲）が米国より厳しいなら、そこは差別化要素にも障壁にもなり得る。日本側の法解釈は本調査の範囲外。

---

## 2. 米国の製品別プロファイル

### 2.1 CarePort Health（WellSky）

- **機能**: CarePort Discharge（病院側の退院調整と紹介送信）、Intake（受け手側の受付）、Guide（患者の選択支援と品質スコア表示）、Connect（過去の post-acute 利用データ）、Insight、Referral Management、Transition。EHR 非依存（"EHR-agnostic"）。
  - https://hitconsultant.net/2020/10/14/wellsky-acquires-careport-health/ ／ https://careporthealth.com/who-we-serve/post-acute-providers/ ／ https://careporthealth.com/?p=7280
- **受け手に届く情報**: Intake FAQ（2025-03-21）によると、Patient Details 画面には「急性期施設の EMR から事前入力された情報」が表示される。病院のケースマネージャーが臨床文書から紹介パケットを作り、電子送付する。従来の FAX パケットに代わるもの。ベッド空き状況の表示もある。
  - https://info.wellsky.com/rs/596-FKF-634/images/CarePort%20Intake%20FAQs.pdf
- **誰が払うか・料金**: 公開価格は**未確認**。受け手が無料で受信できるかも**未確認**（公式ページはデモ申込のみ。Referral Management の30日無料トライアルとモバイルアプリが無料であることは確認できた）。
- **規模（自己申告、時点で差がある）**: 2021年は病院1,000超・PAC 100,000超。CarePort のページでは病院約2,000・PAC 約130,000。2024〜2025年の WellSky 発表では「病院・ACO・診療所 2,500、事業者130,000超」。
  - https://careporthealth.com/?p=6798 ／ https://businesswire.com/news/home/20250225564497/en/WellSky-Drives-Momentum-With-New-Innovations-and-Breakthrough-Growth-in-2024
- **買収歴**:
  - 2012年創業（Lissy Hu、HBS のビジネスプランコンテストで優勝）。https://chiefexecutive.net/careport-health-ceo-solving-complex-problems-american-healthcare/
  - 2016年 Allscripts が買収（条件非開示）。2018年4月には Allscripts の Care Management 製品群の運営も引き継いだ。https://careporthealth.com/careport-health-becomes-an-allscripts-company/ ／ https://hitconsultant.net/2018/04/10/allscripts-care-management-merges-with-careport-health
  - 2020年10月 WellSky への売却で合意（13.5億ドル。過去12か月売上の13倍超、調整後EBITDAの約21倍）。2020年12月31日完了。https://hitconsultant.net/2020/10/14/wellsky-acquires-careport-health/ ／ https://beckershospitalreview.com/ehrs/allscripts-finalizes-1-35b-careport-health-sale.html
  - Curaspan（naviHealth Care Transition Platform）を WellSky が取得し CarePort に統合。2023-04-20 のリリースに "recently" 取得と記載。取得日、価格、売り手は**未確認**。https://careporthealth.com/?p=7280
  - 2025年12月、CarePort Community Referral Network が Epic Toolbox（Community Resource Network カテゴリ）に入った。Epic Case Management から直接紹介を送れる。平均応答24分（自己申告）。https://hitconsultant.net/2025/12/10/streamlining-discharge-wellsky-integrates-130000-providers-directly-into-epic-case-management
- **成功要因（出典で確認できた範囲）**: 創業者自身が「両面ネットワーク（two-sided network）」と表現し、病院と受け手の双方の参加が必要だと述べている。Allscripts の傘下に入ったことで、親会社の病院・PAC 網と営業部隊を使えた。
  - https://chiefexecutive.net/careport-health-ceo-solving-complex-problems-american-healthcare/ （検索結果の抜粋で確認）
- **失敗要因**: 未確認。

### 2.2 Aidin（2026年9月に LeanTaaS が買収）

- **機能**: 両面マーケットプレイス。送り手（Senders＝病院）が紹介や事前承認を起票し、受け手（Receivers＝PAC・地域事業者・保険者）が応答する。保険、提供サービス、地域で候補を絞り込む。患者選択リストの作成、品質に基づく表示、受信箱（FAX・メッセージ・電話の一元化）、事前承認（2021年開始）、搬送手配。
  - https://docs.myaidin.com/ ／ https://www.myaidin.com/post-acute-care-providers/ ／ https://www.globenewswire.com/news-release/2021/08/17/2282034/0/en/Aidin-Introduces-Prior-Authorization-Solution-to-Accelerate-and-Streamline-Discharge-Planning.html
- **誰が払うか（料金構造の設計が最も明確な事例）**: 利用規約は次のとおり。
  - 4.1「Aidin makes a basic version of the Service available to Customers at no charge (the "Basic Service")」。基本サービスだけを使う顧客は料金を払わない。
  - 5「Access to Aidin's core referral-matching functionality is free and equally available to all Customers, regardless of whether a Customer purchases Paid Services…」
  - 5「Aidin's Fees do not vary based on the volume or value of referrals」
  - 5「Aidin intends for the Service and its fee structure to comply with the federal Anti-Kickback Statute」
  - https://www.myaidin.com/terms/
  - 受け手は「FAX番号か、ネット接続とメールアドレスがあれば受信開始できる」「登録不要」とされる（Plans ページ。検索結果の抜粋で確認、ページ本体は取得時404）。有料の Verified プランは、ワークフロー機能と信頼性の確認を提供する。FAX は上限を超えると1ページ0.11ドル（検索結果の抜粋で確認）。https://www.myaidin.com/plans/
  - 病院側の料金は**未確認**（公開価格なし）。
- **規模**: 200超の病院（約20の医療システム）。PAC ネットワーク21,000超。年間200万件超の紹介。効果として在院日数0.86日短縮、配置までの時間50%短縮、病院あたり年170万ドルの節減（いずれも自己申告）。
  - https://dealroom.co/news/148203-leantaas-buys-aidin-to-link-hospital-flow-with-patient-discharge/ ／ https://leantaas.com/aidin/
- **買収歴**: 2026-09-01、LeanTaaS（Bain Capital が過半を保有）が買収を発表。条件は非開示。iQueue for Inpatient Flow に統合される予定。https://hitconsultant.net/2026/09/01/leantaas-acquires-aidin/
- **成功要因（考察）**: 受け手のハードルを「FAX番号だけで可・無料」まで下げたことで、受け手側の網を一気に広げられる設計になっている。課金は送り手と、任意で受け手のプレミアム機能に置き、AKS 対応を規約に明記している。院内の病床フロー製品（LeanTaaS）に吸収されたことから、単体の「紹介ネットワーク」より「院内フロー＋院外移行」の一体製品が評価されたとも読める（考察）。

### 2.3 naviHealth（Optum／UnitedHealth Group）

- **概要**: post-acute 管理のプラットフォーム兼サービス事業者。予測ツール nH Predict を持つ。2024年に「Home & Community Care」へ改称したと報じられている。https://www.healthcaredive.com/news/unitedhealth-algorithm-lawsuit-care-denials/699834/ （検索結果の抜粋で確認）
- **買収歴**:
  - 2015年 RightCare Solutions を取得、2016年4月 Curaspan の取得で合意（当時 Curaspan は600超の病院と8,000超の退院先顧客を持ち、米国の急性期退院の約20%が同社基盤を使っていたとされる）。https://hitconsultant.net/2016/04/19/navihealth-acquire-curaspan ／ https://www.pharmacytimes.com/view/navihealth-announces-agreement-to-acquire-curaspan
  - 2018年 Cardinal Health が55%を CD&R に6.5億ドルで売却。2020年5月 OptumHealth が買収（条件非開示、10億ドル超との報道）。https://medcitynews.com/2020/05/navihealth-trades-hands-again-with-optum-acquisition ／ https://www.beckershospitalreview.com/digital-transformation/optum-buys-navihealth-5-details.html
  - 旧 Curaspan（naviHealth Care Transition Platform）は WellSky／CarePort に移った（§2.1）。
- **誰が払うか**: 主な顧客は保険者（Medicare Advantage）とリスクを負う事業者とみられるが、料金体系は**未確認**。
- **失敗要因・リスク事例**: 2023年11月、UnitedHealth と naviHealth が nH Predict を使って post-acute の給付を不当に打ち切ったとして集団訴訟を起こされた（ミネソタ連邦地裁、Lokken 事件）。7訴因のうち5つが却下されたものの、訴訟は継続している。2024年の上院報告は、nH Predict 導入後に post-acute 請求の拒否率が倍以上になったと指摘した。Humana にも同様の訴訟がある。Optum は「AIが給付判断をしているという主張は誤り」と反論している。
  - https://www.beckershospitalreview.com/legal/judge-orders-unitedhealth-to-hand-over-broad-discovery-in-ai-coverage-denial-case/ ／ https://www.healthcaredive.com/news/unitedhealth-algorithm-lawsuit-care-denials/699834/
  - （考察）保険者側に立つ調整ツールは、提供者と患者から「給付抑制の道具」と見られる評判リスクを抱える。中立性の担保が成否を分けうる。

### 2.4 Ensocare（→ Central Logic → ABOUT Healthcare）

- **機能**: 入院患者の post-acute 紹介プロセスを自動化する。50,000超の PAC 事業者からなる管理されたネットワークを持ち、受入確認は通常約30分（自己申告）。
  - https://www.healthcareittoday.com/2020/11/17/central-logic-acquires-ensocare-to-ease-transitions-from-hospital-to-post-acute-care/ ／ https://prnewswire.com/news-releases/central-logic-acquires-ensocare-to-ease-transitions-from-hospital-to-post-acute-care-301174398.html
- **買収歴**: 2020-11-17 に Central Logic（病院間の急性期転院、いわゆる transfer center のソフトウェア）が買収。2021年10月に Central Logic は ABOUT（ABOUT Healthcare, Inc.）へ改称し、Ensocare と Acuity Link（搬送調整）を統合した。
  - https://hitconsultant.net/2021/10/05/central-logic-integrates-offering-and-rebrands-to-about
- **病院間転院（日本の「転院打診」に最も近い領域）**: ABOUT の基盤は Arizona Surge Line を支えている。紹介元病院は「一つの電話番号」で適切な医療レベルにつながり、搬送調整とリアルタイム追跡も行う。所有形態や EHR の異なる100超の病院が参加し、各医療システムの既存 transfer center の前段に置かれる。
  - 同上 hitconsultant 2021-10-05
- **誰が払うか・料金**: **未確認**（病院向けソフトと報じられているが、受け手の課金有無は不明）。

### 2.5 Epic（EHR 内の紹介機能）

- 依頼文にある「Aidet」という名称の Epic 製品は**確認できなかった**。確認できたものは次のとおり。
  - **EpicCare Link**: 医療システムが外部施設に提供する Web ポータル。例として Baylor Scott & White では、post-acute 施設の看護師や医師がこのポータルで退院時の受入依頼を電子的に受諾できる。University Health は地域の利用者に無料で提供している。費用は各医療システムの方針次第で、Epic の一般方針は**未確認**。https://www.bswhealth.com/Medical-Professionals/Referrals/EpicCare-Link ／ https://www.universityhealth.com/healthcare-professionals/epic-link
  - **Epic Toolbox**: 第三者の紹介ネットワークを Epic の公式枠組みに組み込む仕組み。CarePort が 2025年12月に参加した（§2.1）。
  - **Care Everywhere**: Epic のデータ交換機能。post-acute 紹介ワークフローとして使われている事例は**未確認**。
  - Epic の post-acute ページは「post-acute 施設とのシームレスなデータ交換」を掲げるが、具体的な仕組みや価格の記載はない。https://www.epic.com/software/post-acute/
  - Epic は院内に Transfer Center モジュールも持つ（病院間転院の管理）。顧客数は**未確認**。https://healthit.vumc.org/sites/default/files/2021-06/Powering%20Excellence_Leveraging%20the%20Integrated%20Power%20of%20Epic%20with%20Transfer%20Center.pdf

### 2.6 Oracle Health（旧 Cerner）

- 院内のリファラル管理は EHR の「core feature」として提供されている。https://oracle.com/health/clinical-suite/referrals
- post-acute 紹介は CarePort と連携する例がある。Cerner の Case Management Worklist から CarePort Discharge を起動できる。2018年の Jackson Health では SSO 連携に加え、最終配置先を Cerner に書き戻している。https://careporthealth.com/cerner-clients/ ／ https://beckershospitalreview.com/ehrs/jackson-health-system-to-integrate-tools-from-allscript-s-careport-health-with-cerner-ehr.html
- 院内の病院間転院用に CareAware Transfer Center がある。顧客数は**未確認**。
- （考察）米国の EHR 大手は紹介ネットワーク自体を持たず、外部ネットワークを EHR 内に「埋め込む」形をとっている。

### 2.7 Bamboo Health（旧 PatientPing + Appriss Health）

- **機能**: 病院の ADT（入退院・転院）イベントを post-acute、ACO、保険者へリアルタイムに通知する（Pings）。紹介マッチングではなく、ケアの移行を「可視化」する仕組み。
- **誰が払うか**: PatientPing は参加病院の ADT データアップロードを無料にしていた。SNF 向けの有料版は月500〜2,000ドル（2018年の報道）。現在の料金は**未確認**。
  - https://skillednursingnews.com/2018/01/opentable-inspired-one-skilled-nursing-software-provider/
- **規模（2021年8月、自己申告）**: 病院2,500超、post-acute 施設7,800、薬局25,000、保険者37、州政府45。https://bhbusiness.com/2021/08/31/appriss-rebrands-as-bamboo-health-following-patientping-acquisition/
- **買収歴**: 2021年に Appriss Health が PatientPing を買収（報道で約5億ドル）し、2021年8月に Bamboo Health へ改称。完了日は3月説と5月説がある。https://hitconsultant.net/2021/03/23/appriss-health-acquires-patientping ／ https://pitchbook.com/profiles/company/481269-70
- **成功要因（考察）**: データを出す側（病院）を無料にし、データを受け取って価値を得る側（SNF・ACO）から課金した。ADT 通知 CoP（2021年）が病院側に送信の動機を与えた。

### 2.8 Kno2

- **機能**: 「Interoperability as a service」。クラウド FAX、Direct メッセージ、Carequality、FHIR、紹介ネットワークを一つの送受信ワークフローに束ねる。post-acute の FAX を置き換えた事例として、PMMA が全拠点の FAX 機を撤去し、月平均1万通超を処理している。
  - https://hitconsultant.net/2022/05/24/interoperability-staffing-challenges ／ https://www.matrixcare.com/wp-content/uploads/2023/05/MatrixCare-CaseStudy-Kno2-v1_compressed-1.pdf
- **普及経路**: SNF や在宅向け EMR（Casamba、Net Health、MatrixCare、Forcura 等）に組み込むパートナー戦略をとっている。https://kno2.com/resources/blog/net-health-expands-strategic-partnership-with-kno2/
- **料金・規模・買収歴**: いずれも**未確認**（第三者ディレクトリに約16万組織との記載があるが未検証）。

### 2.9 Real Time Medical Systems

- **機能**: SNF の EHR データを使ったリアルタイム分析で、再入院リスクを抽出する（interventional analytics）。紹介マッチングではなく、病院と、病院が選んだ SNF ネットワークの間で「退院後」の質を管理するツール。
- **規模**: 2019年時点で SNF 500・病院30（約6万人の入所者）、2019年に1,000万ドルを調達。後年の記事では750超の施設。2026年には Allina Health と40超の SNF が採用。
  - https://skillednursingnews.com/2019/03/real-time-medical-raises-10m-to-expand-skilled-nursing-software-platform ／ https://www.beckershospitalreview.com/healthcare-information-technology/western-maryland-health-system-selects-real-time-medical-systems-as-their-post-acute-care-analytics-tool ／ https://www.businesswire.com/news/home/20260428075859/en/
- **導入形態**: 病院主導（UMMS、Western Maryland）と、SNF 業界団体主導の州単位ネットワーク（Maryland LifeSpan、2019年）。https://www.prnewswire.com/news-releases/lifespan-and-real-time-medical-systems-announce-statewide-snf-network-300897567.html
- **誰が払うか・料金・買収歴**: **未確認**。

### 2.10 参考：匿名打診の唯一の確認例 Carenector（コロラド州）

- 2024年創業、従業員5名、コロラド州のみで運営。臨床側は診断、リハビリの必要性、必要機器、保険種別、地域を、**患者を特定できる情報なしで**入力する。施設は自ら空床を更新し、AI が保険、ニーズ、距離で候補を絞り込む。紹介を完了しない施設は順位が下がる。1日約200件の推薦を出している。
- **課金**: 「Facilities using the clinician app pay a flat fee for each successful referral」（成約1件ごとの定額）。患者向けアプリは無料。どちら側の施設が払うのかは記事の書き方が曖昧で、受け手課金かどうかは**未確認**。HIPAA 適合は監査を受けている途中。
  - https://spectrum.ieee.org/carenector-health-care-startup （2026-02-26）
  - （考察）受け手が成約課金を払うのであれば、AO 11-06／26-15 の論理（§4）に照らして AKS 上のリスクが高い構造になる。

### 2.11 その他確認したもの（概要のみ）

- PointClickCare: 同社は「米国の97%の病院が PointClickCare を使って SNF へ退院させている」と自己申告している。Collective Medical（2020年、評価額6.5億ドル）などを買収。https://pointclickcare.com/press-releases/pointclickcare-technologies-announces-closing-of-collective-medical-acquisition/
- TigerConnect Transfer、Teleologic（英国）、TeleTracking TransferCenter: 病院間転院（transfer center）用のソフトウェア。顧客数は**未確認**。https://tigerconnect.com/products/transfer/

---

## 3. 英国・カナダ・豪州の公的な仕組み

### 3.1 英国（イングランド）

- **Care Transfer Hub（旧 Transfer of Care Hub）**: 保健、社会ケア、住宅、ボランタリー部門の多職種チームが、物理的またはバーチャルに組む拠点。退院後に新たな支援が必要な患者（pathway 1〜3）の退院調整を一元化する。trust、place、system のどの単位でも設置できる。患者ごとに担当のケースマネージャーを置き、退院当日の安全確認を行う。
  - ガイダンス最終更新 2024-01-26: https://www.gov.uk/government/publications/hospital-discharge-and-community-support-guidance/hospital-discharge-and-community-support-guidance
- **退院 pathway**: 0（支援不要で自宅へ）、1（新たな支援を受けて自宅へ）、2（地域の回復期病床）、3（新規の介護・ナーシングホーム。例外的な場合のみ）。長期入所は直接決めず、まず一時的な入所で評価する（Discharge to Assess）。
- **患者選択の扱い**: 選択肢は提示するが、提示を拒んだ場合は別の適切な行き先へ退院する。ガイダンスは「People do not have the legislative right to remain in a hospital bed if they no longer require care in that setting.」と明記している。（考察）米国の「患者選択の尊重」と比べ、病床回転を優先する設計になっている。
- **費用**: 地域ごとに保健と社会ケアの間で協定を結ぶ（section 75、Better Care Fund）。自治体が提供する中間ケアは最長6週間無料。送り手や受け手が仲介料を払う市場モデルではない。
- **Capacity Tracker（空床の全国データベース）**: NHS England と NECS が開発。介護施設が空床を登録し、退院チームや Care Transfer Hub が検索する。2022-07-31 から、CQC 登録の成人社会ケア事業者に中核データ（定員、使用中、空床、確保中の床）の提出を義務化した（Health and Care Act 2022、section 277A に基づく通知）。7日ごとの報告期間がある。
  - https://www.gov.uk/government/publications/adult-social-care-provider-information-provisions-formal-notice/formal-notice-of-a-mandate-for-all-adult-social-care-providers ／ https://www.dorsetcouncil.gov.uk/information-for-adult-social-care-professionals/national-capacity-tracker
- **地域版の BedFinder**: Hertfordshire では介護施設が空床を掲載し、NHS や社会ケアの職員が検索して予約依頼を送り、施設が即時に承諾または拒否する。https://www.england.nhs.uk/2019/04/digital-tool-to-help-reduce-avoidab...（検索結果の抜粋で確認）
- **患者情報**: ウェールズの自治体のプライバシー通知では、退院調整に氏名、生年月日、郵便番号、住所、NHS 番号を使うとしている。匿名打診の公的事例は**確認できなかった**。https://www.gwynedd.llyw.cymru/en-gb/council-and-democracy/information/council-services-privacy-notices/hospital-discharges-privacy-notice
- **NHS の病院間転院やベッド管理の全国システム**: イングランドの全国統一システムは**未確認**（今回の調査範囲では見つからなかった）。

### 3.2 カナダ

- **オンタリオ CritiCall Ontario**: 州保健省が資金を出す、24時間の救急コンサルテーションと紹介サービス。病院勤務医が対象。コールエージェントが紹介元医師と受入医師の電話会議を設定し、搬送も手配する。医学的判断はしない。
  - Ontario Life or Limb Policy（2025、2025-09-29版）: 生命や四肢に関わる症例と確認されれば、受入病院は「priority and no-refusal basis」で受け入れる。「The absence of hospital beds, including intensive care unit beds … is not a consideration.」とされ、4時間以内の搬送を目標とする。急性期を過ぎた後の**帰院（repatriation）も「no-refusal」**で、搬送手配に最大48時間を認める。遵守率の期待値は100%。
  - https://www.ontario.ca/files/2025-10/moh-ontario-life-or-limb-policy-en-2025-10-30.pdf
- **オンタリオ RM&R（Resource Matching & Referral）**: 急性期からリハビリや Complex Continuing Care（慢性期）病床へ紹介するための、州標準の電子紹介。2014-03-14 に州の紹介標準が施行された。地域により FAX 様式（Form 550）も残る。緩和ケアは Strata Pathways の RM&R を使う。
  - https://ontariohealthathome.ca/wp-content/uploads/2024/07/WW-Acute-Care-to-Rehab-and-Complex-Continuing-Care-Referral-550.pdf ／ https://sinaihealth.ca/areas-of-care/hennick-bridgepoint-referrals ／ https://collections.ola.org/ser/317123/201405may.pdf
- **BC Patient Transfer Network（PTN）**: BCEHS の配下にある。送り手と受け手の医師・施設と救急搬送を中央で結ぶ。PTN は受入側や保健当局の代理人からの病床提供（bed offer）しか受け付けない。上位医療機関への転院には時間枠のガイドラインがある。
  - https://leadersresource.providencehealthcare.org/sites/leadersresource.providencehealthcare.org/files/20180925_001%20PPTSAC%20-%20Role%20of%20PTS%20and%20the%20Health%20Authorities%20in%20Patient%20....pdf ／ https://www.phsa.ca/health-professionals-site/Documents/BCEHS%20Updated%20IFT%20Clinical%20Response%20Model%20Feb%2010%202026.pdf

### 3.3 オーストラリア（NSW）

- **Patient Flow Portal（PFP）**: NSW Health の全 LHD・SHN が日々の病床管理に使う州の基幹システム。
- **PD2025_002「Adult Critical and Specialist Care Inter-Hospital Transfer」（2025年1月、遵守は補助金の条件）**:
  - 病院間転院（IHT）のたびに PFP で依頼を出すことが必須。ただし受入医師の承諾と、医師間の申し送りは別途必要。
  - 生命や四肢に関わる症例では、救急航空管制センター（ACC）が、紹介ネットワーク上で指定された三次病院へ「regardless of bed availability」で搬送できる。受入側の病床管理者は「cannot refuse these patients」。
  - **帰院・近隣への転院（下り転院）**: 依頼を受けてから24時間または1営業日以内に行う。「The return transfer must not be refused on the basis that the receiving hospital does not have the same specialist service」とされ、同じ専門科がないことを理由に拒否できない。受入病院は紹介から24時間以内に受け入れるべきとされる。
  - https://www1.health.nsw.gov.au/pds/ActivePDSDocuments/PD2025_002.pdf
- PFP の「Waiting for What」機能が転院の遅延理由を記録する。https://www.health.nsw.gov.au/Performance/Documents/srfb-pfp-neat.pdf （検索結果の抜粋で確認）

---

## 4. 規制：受け手から料金を取るモデルと米国 AKS

### 4.1 OIG Advisory Opinion 11-06（2011-05-13、不利な判断）

- **スキーム**: オンラインの退院紹介サービス。州の免許データベースから全国の SNF、HHA、ALF を一覧化する。病院が事業者を選ぶと、患者名と診療記録などを転送する。**受け手（post-acute 事業者）が初期費用と月額を払うと電子で受信・応答でき、払わない事業者は掲載はされるが FAX で受信し FAX か電話で応答する**。
- **OIG の判断**: 病院は先着順で退院先を決めることが多く、有料の事業者が競争上優位に立つ。費用回収の圧力からアップコーディング、長期滞在、不要サービスにつながるおそれがある。referral services safe harbor については、料金が一律でないこと、運営コストのみに基づいていないことから要件を満たさない。結論は「could potentially generate prohibited remuneration」。
- 出典（OIG 原文は取得時503、法律事務所の要約で確認）: https://www.taftlaw.com/news-events/law-bulletins/oig-disapproves-payment-for-on-line-hospital-to-nursing-home-referral-service/ ／ 原文 https://www.oig.hhs.gov/documents/advisory-opinions/619/AO-11-06.pdf

### 4.2 OIG Advisory Opinion 26-15（2026-06-25、不利な判断）

- **スキーム**: 依頼者は HHA 事業者。ベンダーの紹介管理ソフトに**購読料を払う HHA だけが病院から電子紹介を受信・受諾できる**。病院には購読の有無に関係なく地域の全 HHA が表示されるが、非購読の HHA には FAX、メール、電話、手渡しで届き、受諾も電話になる。購読料は地域や複数拠点割引によって変わり、ベンダーのコストだけには基づかない。ベンダーは病院からも料金を受け取っている（Polsinelli の解説）。
- **OIG の判断（原文の引用）**:
  - 「Requestor is paying remuneration to the Vendor in return for the Vendor, through the Software, arranging for the furnishing of home health services」なので AKS の対象になる。
  - referral services safe harbor の要件は「(i) be assessed uniformly against all participants; (ii) be based only on the cost of operating the referral service; and (iii) not vary with the volume or value of referrals」。本件は一律性を欠くなど複数の要件を満たさない。
  - 不当な誘導（steering）と不公正競争のリスクがある：「HHAs paying the Vendor's fees would get patients because they paid for the opportunity rather than on the basis of the quality of care they offer.」
  - 過剰利用のリスクがある：「could face pressure to recoup the costs」
  - 結論：「would generate prohibited remuneration … if the requisite intent were present」
- 出典: AO 本文の抜粋 https://aahomecare.org/files/galleries/OIG_Advisory_Opinion_Online_Referral_Management_071626.pdf ／ 原文 https://oig.hhs.gov/documents/advisory-opinions/11724/AO-26-15.pdf （取得時503）／ 解説 https://www.polsinelli.com/health-care/publications/oig-raises-anti-kickback-concerns-about-subscription-based-referral-management-platforms ／ https://www.clarkhill.com/news-events/news/oig-advisory-opinion-healthcare-referral-platform-aks-risks/
- 論点として、2020年に改正された personal services safe harbor（総額の事前固定要件の削除）で類似スキームを保護できる可能性は、AO 26-15 で検討されていない（Polsinelli、Brown & Fortunato の指摘）。

### 4.3 対照：有利な判断が出たオンライン医療者ディレクトリ（AO 19-04／23-04）

- 患者が自分で予約するディレクトリ（受け手は患者）。AO 23-04 では、事業者が**新規患者の初回予約1件ごとに Per-Booking Fee を払う**モデルについて、制裁を科さないと判断した。
- 判断を支えた事実は次のとおり。料金が公正市場価値を超えない。保険の種類や連邦プログラムの取引量・額に連動しない。検索順位が支払いではなく利用者中心の基準で決まる。依頼者は特定の事業者を推奨しない。広告は明示され、連邦受給者を狙わない。
- https://www.dlapiper.com/en-am/insights/publications/2023/07/oig-releases-advisory-opinion-re-analyzing ／ https://oig.hhs.gov/compliance/advisory-opinions/23-04
- （考察）OIG の線引きは、課金そのものではなく「支払いが紹介の獲得（速度、順位、可視性）を左右するか」と「料金が紹介の量や価値に連動するか」にある。AO 11-06／26-15 は、医療者（病院の退院調整者）が紹介先を決める場面で、払った受け手だけが速く届く構造だったため否定された。

### 4.4 業界の対応例

- Aidin は利用規約で「中核のマッチングは全顧客に無料かつ平等」「料金は紹介の量や価値で変わらない」「AKS 遵守を意図」と明記している（§2.2）。
- （考察）CarePort などで、受け手が非購読だと FAX でしか届かない構造が残っているかどうかは**未確認**。AO 26-15 はまさにその構造を問題にしており、今後の業界への影響が論点になる（Polsinelli は「新たな精査を招きうる」と指摘）。

### 4.5 日本（療養担当規則）と比較するための論点整理（事実ではなく比較の枠組み）

| 観点 | 米国 AKS の扱い（上記で確認できた事実） | 日本側で確認すべき点（本調査では未確認） |
|---|---|---|
| 規制の対象 | 連邦医療プログラムの対象サービスについて、紹介を誘引するための報酬の授受（刑事罰あり。「one purpose」テスト） | 療養担当規則の「患者紹介の対価」禁止の対象者（保険医療機関同士か、仲介業者も含むか） |
| 仲介者への支払い | 受け手から仲介プラットフォームへの支払いも「arranging for」として対象になる | 仲介業者に受け手病院が払う利用料が「対価」と評価されるか |
| セーフハーバー | 一律の料金、運営コストのみに基づくこと、紹介の量や価値に連動しないこと | 同様の基準（定額、実費相当、件数非連動）で整理できるか |
| 決定的な事実 | 払った者だけが速く・上位に届く／払わない者が実質的に排除される | 有料の受け手が表示順位や通知速度で優遇されないか |
| 送り手からの課金 | 送り手（病院）が払うモデルは AO の否定対象になっていない（AO 26-15 ではベンダーは病院からも料金を得ていた） | 送り手課金は「紹介の対価」の問題が生じにくいか |

---

## 5. 「特に知りたい学び」への回答

### 5.1 ネットワーク効果の立ち上げ方

| 事例 | 無料の側 | 有料の側 | 立ち上げの手段 | 出典 |
|---|---|---|---|---|
| Aidin | 受け手（基本機能。FAX番号だけで受信可、登録不要） | 病院（送り手）と、受け手のプレミアム機能（Verified） | 受け手の参加コストを限りなくゼロにした | §2.2 |
| PatientPing | 病院（データ提供側） | SNF・ACO・保険者（通知を受け取って価値を得る側） | ADT 通知の CoP（2021年）が後押し | §2.7, §1 |
| CarePort | 未確認 | 病院（推定。公開価格なし） | 親会社（Allscripts）の網と営業、その後 WellSky、さらに Curaspan 吸収で統合、Epic Toolbox 掲載 | §2.1 |
| Kno2 | 未確認 | 未確認 | SNF・在宅 EMR ベンダーへの組み込み（B2B2B） | §2.8 |
| 英国 Capacity Tracker | （公的資金） | — | **空床登録を法令で義務化**（2022年） | §3.1 |
| NSW PFP | （公的資金） | — | 病院間転院の依頼を PFP で出すことを**政策で義務化** | §3.3 |

- 統合の流れ（事実）: Curaspan（600超の病院、2016年）→ naviHealth → WellSky に入り、CarePort（Allscripts 経由）と統合された。Ensocare は Central Logic（病院間転院）に入り ABOUT になった。Aidin は LeanTaaS（院内病床フロー）に入った。米国の市場は「院内フローか EHR」と「院外紹介網」を結合する方向に集約している。
- EHR 連携: Epic は自前の網を持たず、外部網（CarePort）を Toolbox で正式に組み込む。Cerner も CarePort を SSO と結果の書き戻しで連携している。

### 5.2 打診段階で送る患者情報

- 米国の主要製品（CarePort）は実名の患者情報（EMR から事前入力）と臨床文書のパケットを送る（§2.1）。AO 11-06 のスキームも、病院が選ぶと患者名と診療記録を転送する設計だった。HIPAA 上、治療目的の開示は承諾不要で、minimum necessary も適用されない（§1）。
- 英国（ウェールズの自治体）も退院調整に氏名と NHS 番号などを使う（§3.1）。
- **匿名での打診**: 確認できたのは Carenector（コロラド、5名規模）の「個人を特定できる情報なしで条件を入力して候補を推薦する」1例だけ（§2.10）。大手や公的機関での匿名打診の実例は**未確認**。
- 「空床だけ先に確認し、その後に実名パケットを送る」二段階方式について、標準化された実装は**未確認**。ONC のプロジェクトページは、急性期と SNF の間の電子データ交換には確立された標準がないと記している（検索結果の抜粋）。CarePort には空床表示はあるが、パケットとの段階分けは未確認。

### 5.3 受け手からの送客手数料と規制

- §4 のとおり、受け手が払うと速く届く、あるいは優遇されるモデルは、OIG が 2011年と 2026年の2回否定している。成果報酬（成約1件ごと）で受け手から取るモデルは、safe harbor の「紹介の量や価値に連動しない」要件に正面から抵触する構造である（考察。成約課金そのものに対する OIG の判断は、患者自身が予約する AO 23-04 以外では未確認）。

---

## 6. 未確認事項一覧

- CarePort・Ensocare/ABOUT・Kno2・Real Time Medical Systems・naviHealth の料金体系（誰が、いくら払うか）
- CarePort で受け手が無料で電子受信できるか
- Aidin の病院向け料金、Verified プランの価格
- Epic の「Aidet」という名称の機能（存在を確認できず）、Care Everywhere を使った post-acute 紹介の事例
- WellSky が Curaspan を取得した日付・価格・売り手
- Kno2 の買収歴と規模
- イングランドの病院間転院やベッド管理の全国システム
- CritiCall Ontario の取扱件数
- 大手や公的制度での匿名打診の実例
- 日本の療養担当規則の条文と解釈（本調査の範囲外）
