# 海外AIスクライブ／アンビエント臨床文書作成 競合調査

- 作成日: 2026-12-07
- 目的: 日本の小規模事業者（医師1人の会社）が、日本で同じ種類の製品を出すかを検討するための参考資料
- 記載方針: 公開情報で確認できた事実だけを書く。確認できなかった項目は「未確認」とする。各項目に出典番号 [n] を付け、出典URLは末尾にまとめた。
- 注意:
  - 価格・導入数・資金調達額は、時期や情報源によって数字が違うことが多い。食い違いがある場合は両方の数字を書いた。
  - 第三者サイト（競合ベンダーのブログやレビューサイト）の数字は「第三者情報」と明記した。
  - 2026年の出来事は、Web検索で得た報道・公式発表に基づく。原文を全部は読めていないものもある。

---

## 1. 全体の要点

1. **米国は「エンタープライズ（病院向け）」と「個人医師向けの低価格〜無料」に二極化している。** 病院向けは Abridge、Microsoft Dragon Copilot、Ambience、Epic AI Charting が中心。個人向けは Freed、Heidi、Tali、Lyrebird が月数十〜百数十ドルで売っており、Doximity と OpenEvidence は米国の認証済み医療者に**無料**で提供している。
2. **EHRベンダーが自社で機能を持ち始めた。** Epic は2026年2月に AI Charting を一般提供した（Microsoft の Dragon Ambient AI 技術を利用）。Oracle Health も Clinical AI Agent を持つ。単独のスクライブ企業にとっては、取引を打ち切られるリスクがあると報じられている [22][23]。
3. **規制の扱い:**
   - 米国FDA: 文書作成だけを目的とするスクライブを医療機器として審査した例は確認できなかった。FDAがスクライブだけを対象に出した声明も見つからなかった。診断や治療の提案をする機能が付くと、CDS（臨床判断支援）の枠組みで判断される。
   - 英国: 2025年4月の NHS England ガイダンスは「生成AIで要約する製品は医療機器に該当する可能性が高い」としていた。その後、2026年7月の MHRA ガイダンスは「転記・要約・下書きだけなら医療機器ではない。診断や治療の提案をすると医療機器（Class I または IIa）」と線を引き直した。
4. **エビデンス（効果の裏付け）:**
   - ランダム化比較試験（RCT）では、文書作成時間の短縮と燃え尽き（バーンアウト）の改善は「**小さいが統計的に有意**」という結果が多い。
   - 一方で、財務面の効果（ROI）は示されていない [PHTI]。
   - 誤記は「抜け落ち（記載漏れ）」が最も多く、次に「ハルシネーション（実際に言っていないことを書く誤り）」が報告されている。
5. **消化器・内視鏡に特化した例:** Provation の「Mira Documentation Assist」（2026年3月発表、話した内容から構造化された内視鏡レポートを作る）、ModMed の gScribe（消化器向けアンビエント）、DeepScribe の消化器向け機能、Mayo Clinic の内視鏡レポート向けアンビエントスクライブ試験（MAIA）がある。

---

## 2. 比較表（概要）

| # | 製品 | 提供会社（国） | 主な対象 | 公式の価格（個人医師向け） | 導入実績・資金調達 | 音声保存（既定） | 学習利用 |
|---|---|---|---|---|---|---|---|
| 1 | Abridge | Abridge AI（米） | 大規模病院（Epic と統合） | 非公開（未確認） | 2025年2月 Series D $250M（評価額 $2.75B）、2025年6月 Series E $300M（評価額 $5.3B）。150超の医療システム（2025年6月）、300超（2026年6月 Fortune 報道）[1][2][3] | 未確認（導入先の例: Kaiser は最長14日、UChicago は最長1週間）[34] | 匿名化した派生データを保持できると規約に記載 [34] |
| 2 | Microsoft Dragon Copilot（旧 DAX Copilot と Dragon Medical One を統合） | Microsoft／Nuance（米） | 病院・診療所・看護師 | 公式の一般価格なし。小規模診療所（100人まで）向けライセンスあり。再販業者の価格は月 $159.99〜$604.80 と幅がある（第三者情報）[36] | 2025年3月発表。英国は2025年9月に一般提供開始。看護師向けは米国で2025年12月から [4][5] | 音声・文字起こしは**最長90日保持** [37] | 匿名化したデータで自社モデルを学習（看護師向けFAQ）[37] |
| 3 | Ambience | Ambience Healthcare（米） | 病院（外来・救急・入院）。コーディングとCDI（診療記録の品質改善）も | 非公開（未確認） | 2025年7月 Series C $243M（評価額 $1.25B）。Cleveland Clinic など [6][38] | 未確認 | 匿名化データは制限なく利用できると規約に記載（第三者評価サイトの引用。2023年版）[39] |
| 4 | Suki | Suki AI（米） | 病院・診療所。Google「Gemini for Healthcare」のアンビエント機能を担当 | 公式価格ページに金額の記載なし。第三者情報では月 $299〜$399 [7] | 2026年10月 Series E $90M、累計 $250M超。顧客約450（報道）[8] | Zoom の資料では「7日間・米国内で保持（音声を含む）」、別資料では30日。食い違いあり [35] | 匿名化したデータを学習に使う（音声は元に戻せないよう細かく分割）[35] |
| 5 | Nabla | Nabla（仏／米） | 医療機関・個人 | 個人 $119/月（ヘルプセンター記載とされる。第三者経由）[33] | 2025年6月 Series C $70M、累計 $120M。130以上の医療組織 [9] | **既定では保存しない**。ただし症例ごとに同意すれば保存も可能 [10] | 未確認 |
| 6 | DeepScribe | DeepScribe（米） | 専門科（特に腫瘍科）、消化器 | 非公開（第三者推定 月 $350〜500）[11] | 2022年 Series A $30M。累計額は情報源によって $40M〜$95M とばらつく。Flatiron（OncoEMR）と提携 [11][12] | 未確認（保持期間を明示していないという第三者評価あり）[39] | 学習あり・オプトアウト可（第三者評価）[39] |
| 7 | Freed | Freed（米） | 個人医師・小規模診療所 | Starter $39（月40ノート）／Core $59〜79（ノート無制限）／Premier $104〜119（EHR連携・コーディング）。7日間無料トライアル [13] | 2025年3月 Series A $30M（Sequoia）。利用者2万人（報道）[14] | 生成後に削除（ヘルプでは「ソフト削除」と表現）[15] | 識別可能なデータは学習に使わない [15] |
| 8 | Heidi | Heidi Health（豪） | 個人から病院まで、各国 | 無料プランあり（文字起こし無制限・標準テンプレート）。有料の Clinician プランは公式ページに金額の記載なし。第三者情報では米国 $150/月（2026年2月に価格改定）[16][17] | 2025年10月 Series B $65M、累計約 $100M。週200万人以上の医療者が利用（同社発表）[18] | 保存しない（文字起こし後に破棄）。オフライン時と口述再生の機能を使うときは例外 [19] | 未確認 |
| 9 | Tali AI | Tali（加） | 個人医師（主にカナダ） | 無料（月5回）／Starter $60（月40回）／Pro $75（無制限・EHR連携）。いずれも年払い [20] | 2023年に資金調達（金額未確認）。Canada Health Infoway の AI スクライブ事業の事前認定ベンダー [21] | 文字起こし後に削除とする記述と、「最長48時間保持」とする記述があり、食い違いあり [40] | 未確認 |
| 10 | Augmedix（Commure） | Commure（米） | 病院（急性期） | 未確認 | 2024年 Commure が約 $139M で買収を発表。20以上の主要医療システム、2023年の売上 $45M [24] | 未確認 | 未確認 |
| 11 | Epic AI Charting | Epic Systems（米） | Epic を使っている病院だけ | 別料金の公表なし（未確認）| 2025年8月発表、2026年2月4日に一般提供。初日時点で7組織以上が稼働 [22][41] | 未確認 | 未確認 |
| 12 | Oracle Health Clinical AI Agent | Oracle（米） | Oracle Health（旧Cerner）のEHR利用者 | 未確認 | 30以上の診療科で文書作成時間の短縮（同社発表）。Billings Clinic などが利用 [25] | 未確認 | 未確認 |
| 13 | Doximity Scribe | Doximity（米） | 米国の認証済み医師・NP・PA・医学生 | **無料** [26] | 正式リリース前のベータ版利用者1万人以上 [26] | **保存しない**（ノート生成後に破棄）。ノートは29日後に削除 [27] | 未確認 |
| 14 | OpenEvidence Visits | OpenEvidence（米） | 米国の認証済み医療者 | **無料**（広告収入モデル）[28] | 2025年8月提供開始 [28] | 未確認 | 未確認 |
| 15 | Lyrebird Health | Lyrebird（豪） | 豪州の一般診療医（GP） | 無料（月50回）／Pro 月 A$160（年 A$1,920）。電子カルテ Best Practice の利用者は無制限で無料 [29] | 2025年6月 $12M調達（豪ドルか米ドルかは情報源で異なる）[30] | 保存しない（設定で最長6か月保存も可能）。データは豪州内で処理・保存 [31] | 未確認 |
| 16 | TORTUS | TORTUS AI（英） | NHS の病院・GP | 年間ライセンス（金額未確認）[32] | 2024年 シード £3.3M（Khosla）。英国で AVT として初の UKCA Class IIa 認証を取得（2026年7月、同社発表）[32] | 未確認 | 未確認 |
| 17 | Corti | Corti（デンマーク） | 開発者向け API（Symphony）、欧州の医療機関 | 未確認（第三者情報では音声認識が $0.0065/分）[42] | 2023年 Series B $60M [43] | EU の顧客データは EU 内で処理・保存（同社発表）[42] | 未確認 |
| 18 | AWS HealthScribe | Amazon Web Services（米） | 開発者（API） | **$0.10/分**（米国東部リージョン）[44] | 2023年7月発表 | **保持しない** [45] | **学習しない** [45] |
| 19 | Google Cloud（MedLM → Gemini for Healthcare） | Google（米） | 開発者・大規模組織 | 未確認 | MedLM は2023年12月発表（Augmedix、HCA が採用）。2026年11月「Gemini for Healthcare」をプレビュー公開（アンビエント部分は Suki）[46][47] | 未確認 | 未確認 |
| 20 | Provation Apex「Mira Documentation Assist」 | Provation（米） | 消化器内視鏡 | 未確認 | 2026年3月30日発表。2026年に豪州・NZへ展開 [48] | 未確認 | 未確認 |
| 21 | ModMed gScribe | Modernizing Medicine／gMed（米） | 消化器の診療所 | 未確認 | ModMed の資料は2025年9月公開 [49] | 未確認 | 未確認 |

---

## 3. 製品ごとの詳細

### 3.1 Abridge（米国）
- **機能:**
  - 診療中の会話からノートを自動作成する。
  - 「Linked Evidence」: ノートの語句を、元の文字起こしや音声と結び付けて確認できる [50]。
  - Epic の中で動く（Haiku、Hyperdrive。入院・救急の版もあり）。注文入力の支援も行う [50]。
  - 28以上の言語、50以上の診療科に対応（同社発表）[50]。
- **価格:** 公表なし（未確認）。
- **実績:**
  - 2025年2月 Series D $250M（評価額 $2.75B）。2025年6月 Series E $300M（a16z 主導、評価額 $5.3B）[2][3]。
  - 2026年4月に Series E を $316M 追加調達したと Fortune が報道 [1]。
  - 導入先: 2025年6月時点で150以上の医療システム。2026年6月時点で300以上（Fortune）[1][3]。
- **データの扱い:**
  - 自社を「Business Associate」（HIPAA上、医療機関に代わって患者情報を扱う事業者）と位置付けている [34]。
  - 患者向け規約では、機械学習で作った匿名化・集計済みの派生データはコンテンツに含まれないとしている（つまり Abridge が保持できる）[34]。
  - 録音の保持期間は導入先ごとに違う（Kaiser: 14日以内、UChicago: 1週間以内）[34]。
- **強み:** 大規模病院への導入で先行。Epic と深く統合。ノートの根拠を確認できる。
- **弱み:** Epic AI Charting と直接競合する [22]。保持期間などの条件は契約ごとで、外からは見えにくい [34]。

### 3.2 Microsoft Dragon Copilot（旧 Nuance DAX Copilot）
- **機能:**
  - 口述入力の Dragon Medical One と、アンビエント録音の DAX を1つにまとめた製品。
  - 医療情報の検索、オフライン録音にも対応。
  - 2025年10月に看護師向けと、パートナー企業による拡張機能を追加 [4][5]。
- **価格:**
  - 公式の一般価格はない。100人までの小規模診療所向けに「Physician Practice」ライセンスがある。
  - 再販業者が示す価格は月 $159.99（12か月契約）から $604.80 まで幅がある（いずれも第三者情報）[36]。
- **実績:** 2025年3月発表。英国では2025年9月4日に一般提供開始 [4]。
- **データの扱い:**
  - 音声・文字起こし・フローシートの値は最長90日保持する [37]。
  - 看護師向けFAQでは「90日以内に匿名化し、匿名化したデータだけでAIモデルを学習する」としている [37]。
- **強み:** 口述入力の大きな利用者基盤がある。Epic AI Charting に技術を提供している [22]。
- **弱み:** UCLA の RCT では、DAX 群の「ノート作成時間」は対照群と比べて有意な差がなかった [51]。Atrium Health の研究でも、全体として効率の改善は確認されなかった [52]。

### 3.3 Ambience Healthcare（米国）
- **機能:**
  - アンビエントでのノート作成に加えて、ICD-10 コードの提案、入院患者向けの CDI、診療報酬上の「Level of Service」助言を行う。
  - 外来・救急・入院に対応し、100以上の診療科をカバー（同社発表）。
  - 2025年8月に Epic Toolbox（Epic の連携製品の認定枠）に参加 [38]。
- **価格:** 未確認。
- **実績:** 2025年7月 Series C $243M（評価額 $1.25B、Oak HC/FT と a16z が主導）[6]。2025年2月に Cleveland Clinic が導入を発表 [38]。
- **データの扱い:** 2023年版の規約に「匿名化データは制限なく利用できる」とある（第三者評価サイトの引用で、最新版かは未確認）[39]。
- **強み:** コーディングや CDI まで扱い、病院の収益に直接関わる。
- **弱み:** 価格・データ条件の公開情報が少ない。

### 3.4 Suki（米国）
- **機能:**
  - アンビエントと口述入力の両方。紹介状や事前承認などの業務を自動化する「エージェント」機能にも広げている [8]。
  - Google Cloud「Gemini for Healthcare」のアンビエント機能を提供 [47]。
- **価格:** 公式ページに金額の記載なし。第三者情報では Compose が約 $299、Assistant が約 $399/月 [7]。
- **実績:** 2026年10月 Series E $90M、累計 $250M超。2026年の診療件数は前年比190%以上増加（報道）[8]。
- **データの扱い:**
  - BAA（HIPAA上の業務委託契約）を締結する。SOC 2 Type II 取得。
  - 学習には匿名化したデータを使う（音声は元に戻せないよう細かく分割する）。
  - 保持期間は資料によって7日間（音声を含む）と30日の記述があり、食い違っている [35]。
- **強み:** 大手プラットフォーム（Google、Zoom など）との提携。
- **弱み:** 価格が高め（第三者情報）。

### 3.5 Nabla（フランス／米国）
- **機能:** アンビエントでのノート作成。エージェント型AIへ広げる計画 [9]。
- **価格:** 個人 $119/月（ヘルプセンター記載とされるが、第三者経由での確認）。以前は無料枠（月30件）があったとされるが、現在あるかは未確認 [33]。
- **実績:** 2025年6月 Series C $70M、累計 $120M。130以上の医療組織 [9]。
- **データの扱い:**
  - 既定では音声を保存しない（音声を細かく区切って処理し、破棄する）。
  - 文字起こしとノートは一時的に保持（既定14日、設定で変更可）。
  - 医療機関の方針が許し、患者の同意がある場合に限り、症例ごとに音声保存を選べる [10]。
  - 口述入力のフィードバック用の音声は「無期限に保存」とする記述もある [10]。
- **強み:** 音声を保存しない設計。UCLA の RCT でノート作成時間の有意な短縮が示された [51]。
- **弱み:** 価格が公開資料ごとにばらつく。

### 3.6 DeepScribe（米国）
- **機能:** 専門科向けのアンビエントスクライブ。腫瘍科（Flatiron OncoEMR と連携）と消化器（過去の大腸内視鏡所見や検査値をノートに取り込む、消化器向けコーディング）に対応 [12][53]。
- **価格:** 非公開（第三者推定 月 $350〜500）[11]。
- **実績:** 2022年 Series A $30M。累計額は情報源によって違う。地域の腫瘍科診療組織の約90%で使われていると同社が主張（独立した確認なし）[11]。
- **データの扱い:** 保持期間の明示なし。学習にはオプトアウトあり（第三者評価）[39]。
- **強み:** 診療科に特化している。
- **弱み:** 価格が不透明（第三者情報）。

### 3.7 Freed（米国）
- **機能:** 個人医師向けのアンビエントスクライブ。診療科別テンプレート、エビデンス回答。上位プランでは EHR へのノート送信、ICD-10/CPT コーディング [13]。
- **価格（公式）:**
  - Starter $39/月（月40ノート）
  - Core $59 または $79/月（ページ上に両方の表示あり、ノート無制限）
  - Premier $104〜119/月
  - Groups は個別見積もり
  - 7日間無料。研修医・学生は割引あり [13]
  - 以前は $99/月の1プランだった [14]
- **実績:** 2025年3月 Series A $30M（Sequoia）。利用者2万人（VentureBeat 報道）[14]。
- **データの扱い:**
  - 音声はノート生成後に削除（ヘルプでは「ソフト削除」で、例外規定もある）。
  - 識別可能な患者データは学習に使わない。外部のAI事業者（OpenAI、Anthropic）とは「データを保持しない・学習しない」条件の BAA を結んでいる。
  - ノートは30日で自動削除する設定が可能 [15]。
- **強み:** 個人医師が自分で申し込める（セルフサーブ）。価格が分かりやすい。
- **弱み:** 無料製品（Doximity、OpenEvidence）と直接競合する。

### 3.8 Heidi Health（オーストラリア）
- **機能:**
  - 文字起こし、ノート作成、口述入力、質問応答（Ask）、コーディング、エビデンス回答。
  - エージェント、ルーティン、コンピュータ操作などの機能も追加している [16]。
- **価格:**
  - 無料プランあり（文字起こし無制限、標準テンプレート、一部機能は回数制限）[16]。
  - 有料の Clinician プランは公式ページに金額の記載なし。第三者情報では2026年2月に価格を改定し、米国で $150/月（以前は約 $99）[17]。
- **実績:** 2025年10月 Series B $65M（Point72 主導）、累計約 $100M [18]。2026年9月に Series C $100M（評価額 $900M）との第三者情報があるが、一次情報は未確認 [18]。
- **データの扱い:** 音声は保持しない（リアルタイムで文字起こしして破棄）。オフライン時の端末内保存と、口述再生の機能を使う場合は例外 [19]。データは収集した地域に置く方針（同社 NZ ページ）[19]。
- **強み:** 無料プランで利用者を集める戦略。複数の国で展開している。
- **弱み:** 有料プランの値上げ（第三者情報）。

### 3.9 Tali AI（カナダ）
- **価格（米国向け公式、年払い）:**
  - Free: 月5回、口述60分
  - Starter: $60
  - Pro: $75（無制限・EHR連携・患者への電話機能）
  - Enterprise: 6人以上 [20]
- **実績:** カナダの公的機関 Canada Health Infoway の AI スクライブ事業（プライマリケア医向けに最大1万ライセンスを1年間公費で負担）の事前認定ベンダー [21]。
- **データの扱い:** ブログでは「文字起こし後に音声を削除し、記録はカナダ国内に保管」。一方、プライバシーポリシーには「AIスクライブの音声は最長48時間、口述の音声は最長30日保持」とあり、食い違いがある [40]。
- **示唆:** 国が費用を負担してAIスクライブを広める例。

### 3.10 Augmedix（Commure）
- 2024年7月、Commure が約 $139M（1株 $2.35、全額現金）での買収を発表。Augmedix は急性期病院向けに強く、20以上の主要医療システムが利用。2023年の売上は $45M [24]。
- Google の MedLM を使ってノートを作っていた [46]。
- 価格とデータの扱いは未確認。

### 3.11 Epic AI Charting（EHR に組み込まれたスクライブ）
- 2025年8月の Epic ユーザー会議で発表され、2026年2月4日に一般提供開始。
- 仕組み: 録音は Epic のアプリ（Haiku／Canto）、文字起こしと話者の区別は Microsoft の Dragon Ambient AI、最終ノートは Epic が作る [22]。
- 他社のスクライブも引き続き併用できる [22]。
- 提供開始時点で7組織以上が稼働 [41]。別料金の公表はなし（未確認）。
- **意味:** 単独のスクライブ企業との契約見直しにつながりうると報じられている [23]。

### 3.12 Oracle Health Clinical AI Agent
- 機能: 音声でのノート作成と編集、患者情報への自然言語での質問、注文の自動作成（米国）。2026年8月に診療報酬コードの提案、任意の入力欄への口述、カルテレビューを追加 [25]。
- 30以上の診療科で文書作成時間が短縮したと同社が発表 [25]。
- KLAS（医療IT評価機関）の調査では、顧客はAIに期待している一方、Oracle との関係は悪化していると回答している [25]。

### 3.13 Doximity Scribe（無料）
- 米国の認証済み医師・NP・PA・医学生に無料で提供 [26]。
- 音声は保存しない（ノート生成後に破棄）。BAA は利用規約に含まれる。ノートは29日後に自動削除 [27]。
- EHR との連携はなく、ノートは手でコピーして貼り付ける（第三者情報）[54]。
- 2025年7月にAI診療参照ツールの Pathway を $63M で買収（Doximity GPT に統合）[26]。

### 3.14 OpenEvidence Visits（無料）
- 2025年8月に提供開始。米国の認証済み医療者は無料。
- 文字起こしに加えて、評価と計画の部分に最新のガイドラインや文献を補う。後に ICD-10 コードと E/M（診療報酬の区分）の提案も追加 [28]。
- 広告収入で無料ツールを支えているという分析がある（第三者）[28]。
- データの扱いは未確認。

### 3.15 Lyrebird Health（オーストラリア）
- 価格（公式、豪ドル）:
  - Free: 月50回
  - Best Practice Free: 電子カルテ Best Practice の利用者は無制限
  - Pro: 月 A$160（年 A$1,920）
  - 診療所向け: 月 A$299〜1,649（GST＝消費税は別）[29]
- 2025年6月に $12M を調達（Five V、Octopus）[30]。
- データ: 音声は保存しない（設定すれば最長6か月保存も可能）。文字起こしとノートは既定7日で削除。データは豪州内で処理・保存 [31]。
- **示唆:** 地元の電子カルテ大手と組み、その利用者には無料で配布する戦略。

### 3.16 TORTUS（英国）
- 循環器内科医が2022年に創業。2024年2月にシード £3.3M（Khosla Ventures 主導）[32]。
- 2024年6月に MHRA へ Class I 医療機器として登録。2026年7月に、AVT として初めて UKCA Class IIa 認証を取得したと同社が発表 [32]。
- NHS 向けには年額ライセンスで提供 [32]。

### 3.17 Corti（デンマーク）
- 開発者向け API「Symphony」と、アンビエント文書作成アプリ（2025年5月）を提供。ドイツの電子カルテ medatixx などと提携 [43]。
- 2023年 Series B $60M [43]。
- EU の顧客データは EU 内で処理・保存する、と同社は説明している。ただしサブプロセッサ（委託先）の所在地の記載と食い違いがある [42]。

### 3.18 AWS HealthScribe
- 文字起こし、話者の区別、ノートの要約、ノートの文と元の発話との対応付けを提供する API [45]。
- 価格: $0.10/分（米国東部）[44]。
- HIPAA の対象サービス（HIPAA eligible）。入力された音声も出力したテキストも保持せず、学習にも使わない [45]。
- **日本での利用への示唆:** 提供リージョンは米国東部と記載されていた（日本リージョンでの提供は未確認）。

### 3.19 Google Cloud
- MedLM（2023年12月）を Vertex AI で提供。Augmedix と HCA が早期の利用者 [46]。
- 2026年11月10日に「Gemini for Healthcare」を米国でプレビュー公開。アンビエント機能は Suki が担当 [47]。
- MedLM の提供終了の有無は未確認。

### 3.20 消化器・内視鏡に特化した例（詳しくは第7章）
- Provation「Mira Documentation Assist」[48]
- ModMed gScribe [49]
- DeepScribe 消化器版 [53]
- Mayo Clinic の MAIA 試験 [55]

---

## 4. 価格の下落と無料化の動き（米国）

### 確認できた事実
- **無料のもの:**
  - Doximity Scribe: 2025年7月〜、米国の認証済み医療者は無料 [26][54]
  - OpenEvidence Visits: 2025年8月〜、無料 [28]
  - Heidi: 無料プランあり [16]
  - Tali: 月5回まで無料 [20]
  - Lyrebird: 月50回まで無料。Best Practice の利用者は無制限 [29]
- **個人向けの値下げ:** Freed は月 $99 の1プランから、$39〜119 の3段階に分けた [13][14]。
- **値上げの例もある:** Heidi の Clinician プランは約 $99 から $150 になったとの第三者情報がある [17]。
- **病院向けは高値を維持:** DAX や Suki は1人あたり月 $200〜300 以上（第三者情報）[54]。Dragon Copilot の一部プランが値下げされたという再販業者の情報もある [36]。
- **EHR への組み込み:** Epic AI Charting は Epic の利用者向けに提供されている。別料金があるかは未確認 [41]。

### 意味（上の事実から言えること）
1. 「話した内容をノートにするだけ」の基本機能は、米国では**無料か低価格の機能になりつつある**。お金を取っている製品は、EHR との連携、コーディングや CDI（収益への貢献）、診療科ごとの対応、エージェント機能（紹介状、事前承認）などで差を付けている。
2. 無料で提供している会社は、別の収益源を持っている（Doximity は製薬・採用の広告、OpenEvidence は広告）。スクライブ単体の売上で事業を成り立たせる会社とは、事業構造が違う。
3. EHR ベンダーが自社で機能を持つと、単独のスクライブ企業は「EHR がまだ持っていない領域（診療科特化、小規模診療所、収益向上の機能）」に移る必要がある [22][23]。
4. 財務面の ROI がまだ実証されていない（PHTI）ことも、価格に下げ圧力がかかる要因になる [56]。

---

## 5. 規制

### 5.1 米国FDA
- **法的な根拠:** 21世紀治療法（21st Century Cures Act）第3060条で追加された FD&C法 第520(o)条が、一部のソフトウェアを医療機器の定義から外している。対象は「事務支援」や「紙カルテと同じ内容の電子カルテを転送・保存・形式変換・表示するもの」など。FDA は2019年9月のガイダンス（Changes to Existing Medical Software Policies Resulting from Section 3060）で、これを現在も自分たちの解釈として維持している [57]。
  - なお、スクライブがこの条文のどの号に当たるかを FDA が明示した文書は見つからなかった（未確認）。
- **スクライブだけを対象にしたFDAの声明:** 見つからなかった（未確認）。
  - 2024年11月の FDA デジタルヘルス諮問委員会では、生成AIを使う医療機器全般が議題になった。議事録の要約からは、スクライブを個別に扱った記述は確認できなかった [58]。
  - FDA の文書（docket）に寄せられたパブリックコメントには、アンビエント文書作成が生成AIの主な用途だという指摘がある（FDA の見解ではない）[58]。
- **CDS ガイダンス（2026年1月改訂）:** 推奨を1つだけ出すソフトウェアでも、医療者が推奨の根拠を自分で確認できるなら、規制を適用しない（執行裁量）範囲を広げた。条件付きで生成AIも対象。中身が見えない（ブラックボックスの）LLM、時間が切迫した場面で使うもの、指示的なものは、引き続き医療機器として規制されうる [59]。
- **整理（事実の組み合わせ）:**
  - 「会話を記録してノートの下書きを作り、医師が確認して署名する」だけなら、医療機器として審査された例は確認できない。
  - 診断の提案、治療の推奨、医師の確認なしの自動注文などを付けると、CDS ガイダンスの判断基準に入ってくる。
  - 生成AIを使った医療機器でFDAに承認された例はゼロという分析がある（Hogan Lovells の分析を二次情報で引用）[60]。

### 5.2 EU（MDR／AI Act）
- MDR（EU医療機器規則）では、ソフトウェアの「意図された使用目的」で医療機器かどうかが決まる。文書作成だけが目的なら対象外になりうる。診断や判断の支援を含めば Rule 11（ソフトウェアのクラス分類ルール）の対象になりうる。ただし、スクライブを名指しした EU の公式解釈は確認できなかった（未確認）[61]。
- AI Act（EU AI規則）: MDR で第三者認証機関（Notified Body）の審査が必要な医療機器に組み込まれた AI は「高リスクAI」になる。医療機器でないスクライブは、この基準では高リスクに当たらない、という整理が欧州委員会のガイドライン案に示されている [61]。
- 医療機器など Annex I の製品に組み込まれた高リスクAIの適用開始日は、2027年8月2日から2028年8月2日へ延期されたと報じられている [61]。

### 5.3 英国（NHS England／MHRA）
- **NHS England ガイダンス 第1版（2025年4月27日）[62][63]:**
  - 文字起こしだけの製品は、医療機器に該当しない可能性が高い。
  - 生成AIで処理・要約する製品は医療機器に該当する可能性が高く、MHRA への登録が必要。
  - 導入する組織に求めること: 臨床安全責任者の任命、DCB0160（導入側の臨床安全規格）、DPIA（データ保護影響評価）、監視の仕組み、データの持ち運びやすさとライフサイクル管理。
  - 出力を確認する責任は医療者にある。
- **その後の更新:** 2026年3月と7月に改訂（第3版）。2026年7月29日に AVT 供給業者の登録制度（NHS England AVT Supplier Registry）を開始 [63][64]。
- **MHRA ガイダンス（2026年7月29日）[65]:**
  - **医療機器に該当しない例:** 文字起こし、診断の示唆を含まない要約、構造化（問題リスト・薬剤リスト）、会話に出てきた語に対応するコードの提案、既にある情報からの退院サマリーや手紙の下書き。
  - **医療機器に該当する例:** 診断や治療の選択肢を提案するもの、「診断・治療計画を導く」と宣伝しているもの、医療者の確認なしに注文を出すもの。
  - **クラス分類:** 診断に決定的な情報を出すものは Class IIa（Rule 10）。それ以外は Class I（Rule 12）。
  - 「診断用ではありません」といった一般的な免責文だけでは、医療機器であることを否定できない。
- **日本への示唆:** 英国の線引き（文書作成だけなら医療機器ではなく、診断の提案をすると医療機器）は、日本で製品の機能範囲を設計するときの参考になる。ただし日本の薬機法上の扱いは本調査の範囲外で、未確認。

---

## 6. エビデンス（効果と誤記）

### 6.1 ランダム化比較試験・大規模研究
| 研究 | 設計 | 主な結果 |
|---|---|---|
| UCLA（NEJM AI、2025年11月）[51][66] | RCT。外来医238人、14診療科、約7.2万件の受診。DAX vs Nabla vs 通常診療 | Nabla はノート作成時間を対照群より9.5%多く短縮（有意。4分30秒→3分49秒）。DAX は有意差なし。燃え尽き指標は両群で約7%改善。臨床的に重要な誤りが「ときどき」あり（主に記載漏れと代名詞の誤り）。軽度の患者安全事象が1件。同意しなかった患者は10%未満 |
| 2州のステップウェッジ試験（NEJM AI、2025年）[67] | 医療者66人 | 仕事による消耗・対人関係からの離脱は改善。仕事のやりがいは有意な改善なし。ノート作成時間は1日あたり0.36時間短縮（二次評価項目） |
| JAMIA 2026 クロスオーバー RCT [67] | 医療者160人、2製品を比較 | 両製品とも燃え尽きを減らした。製品間の差は小さい |
| Mass General Brigham／Emory（JAMA Netw Open、2025年8月）[68] | 調査研究、約1,430人 | MGB: 84日後に燃え尽きが21.2ポイント減少。Emory: 文書作成に関する幸福感が60日後に30.7ポイント増加。回答率が低いという限界あり |
| 品質改善研究（2025年10月、PubMed 41037268）[68] | 外来医 | 30日後に燃え尽きの割合が51.9%→38.8% |
| Kaiser Permanente（NEJM Catalyst）[69] | 実際の利用状況。医師7,260人、約250万件 | 推計15,791時間の文書作成時間を削減。ハルシネーションの報告は少数 |
| Atrium Health（NEJM AI）[52] | DAX の導入有無を比較 | 全体として EHR 利用時間・財務指標に有意差なし。一部の群（家庭医、外来数の少ない医師、よく使う医師）では短縮 |
| Atrium Health（JAMA Netw Open、2024年9月）[52] | 非ランダム化試験 | 自宅での EHR 作業時間が減ったと答えた割合: 47.1% vs 14.5% |
| PHTI 報告書（2025年3月）[56] | 8医療システム、ベンダー10社 | 燃え尽き・認知負荷は軽くなるが、財務面の ROI は未実証。約60のAIスクライブ製品が使われている |

### 6.2 誤記・ハルシネーション
- **Biro ほか（JMIR 2025、模擬診療）[70]:**
  - 市販の2製品を検証。44件中31件（70%）のノート下書きに誤りがあった。誤りは合計127件（1ノートあたり平均2.9件）。
  - 製品によって誤りの傾向が違った。
- **Taylor ほか（JMIR Med Inform 2026、実地のパイロット）[70]:**
  - 356件のノートを医師が確認。
  - 記載漏れ18%、ハルシネーション11.5%、不要な記載9.3%。
  - 重大または差し迫ったリスクがあると判定されたノートは5.3%。
- **UCLA の RCT:** 臨床的に重要な不正確さが「ときどき」あった [51]。
- **Kaiser:** ハルシネーションは少数 [69]。
- **英国 NHS ガイダンス:** 生成AIは「意図しない新機能を生む可能性がある」と注意し、医療者が確認する責任を強調している [62]。
- **患者への同意・説明の問題:** 米国では、同意の取り方が受付の質問や問診票に含まれる形になっていて、データの扱いが十分に説明されていないという報道がある（Kaiser のメンタルヘルス診療をめぐる報道、2026年6月）[34]。

---

## 7. 診療科に特化した例（特に消化器・内視鏡）

| 事例 | 内容 | 出典 |
|---|---|---|
| Provation Apex「Mira Documentation Assist」 | 2026年3月30日発表。内視鏡医の話した内容を、処置中にリアルタイムで構造化された処置記録にする。コーディング・報告・品質管理プログラムに必要なデータ構造を保つと同社は説明。利用した医師1人が「症例の合間の記録時間が約75%減った」と述べている（自己申告）。2026年に豪州・NZへ展開し、整形外科向けにも広げた | [48] |
| ModMed gScribe | 消化器の診療所向けのアンビエントスクライブ（ModMed の資料、2025年9月）。具体的な数字の公表なし | [49] |
| DeepScribe 消化器版 | 過去の大腸内視鏡所見や検査値をノートに取り込み、消化器向けのコーディングを支援。「ICD-10 コードの生成が34%増えた」との同社の主張あり | [53] |
| Mayo Clinic「MAIA」試験 | 大腸内視鏡を受ける患者を対象に、アンビエントスクライブで内視鏡レポートの作成時間が Epic Lumens の通常の流れより短くなるかを検証中。結果は未公表 | [55] |
| 研究段階 | カナダ: 音声＋画像取得で大腸内視鏡を記録する実証（項目によって検出精度が違い、内視鏡医の協力度に左右される）。中国: 内視鏡室に合わせた音声認識の論文（2026年のプレプリント。騒音が課題）。日本: 以前から音声認識の内視鏡レポートシステムの研究あり | [71] |
| 腫瘍科（参考） | DeepScribe と Flatiron（OncoEMR、約4,200人の医療者）の提携 | [12] |

**事実から言えること:** 内視鏡の分野は「外来の会話を記録する」形ではなく、**処置中に医師が話す所見を構造化された記録（項目入力）にする**方向で製品化が進んでいる（Provation）。外来向けのスクライブとは、求められる機能が違う。

---

## 8. 日本での検討に向けた観察（事実の整理であり、推奨ではない）
- 海外の製品はほぼすべて英語圏が中心。日本語・日本の電子カルテに対応しているかは、本調査では確認できなかった（未確認）。
- 個人医師向けの価格の目安（米・豪・加）は、無料から月 $39〜160 程度。病院向けは非公開か、それより高い。
- データの扱いでは「音声は保存しない・学習に使わない・データは国内に置く・BAA（または同等の契約）」が、個人向けでの一般的な売り文句になっている（Nabla、Freed、Heidi、Doximity、Lyrebird、AWS）。
- 規制は「文書作成だけ」なら多くの国・地域で医療機器の対象外として扱われている。一方で、診断や治療の提案を付けると医療機器になる、という線引きが英国 MHRA で明文化された。

---

## 9. 出典一覧
1. Fortune（2026-06-11）Abridge: https://fortune.com/2026/06/11/abridge-operating-system-medicine-nvidia-eli-lilly-artsight/
2. Fortune（2025-02-17）Abridge Series D: https://fortune.com/2025/02/17/exclusive-abridge-raises-250-million-series-d-led-by-elad-gil-and-ivp/
3. Becker's Abridge Series E $5.3B: https://www.beckershospitalreview.com/healthcare-information-technology/innovation/abridge-closes-300m-in-series-e-funding-hits-5-3b-valuation/ ／ MobiHealthNews: https://www.mobihealthnews.com/news/abridge-secures-300m-boosts-valuation-53b
4. Microsoft Dragon Copilot 発表（2025-03-03）: https://news.microsoft.com/2025/03/03/microsoft-dragon-copilot/ ／ 英国での一般提供: https://www.microsoft.com/en-gb/health-solutions/clinical-workflow/dragon-copilot
5. Microsoft 看護師向け（2025-10-16）: https://news.microsoft.com/source/2025/10/16/microsoft-extends-ai-advancements-in-dragon-copilot-to-nurses-and-partners-to-enhance-patient-care/
6. Ambience Series C: https://ambiencehealthcare.com/blog/ambience-healthcare-announces-243-million-series-c-to-scale-its-ai-platform-for-health-systems ／ Becker's: https://www.beckershospitalreview.com/healthcare-information-technology/ai/ambience-healthcare-reaches-1-25b-valuation/
7. Suki 価格ページ: https://www.suki.ai/pricing/ ／ 第三者: https://www.lemonfox.ai/blog/suki-ai-pricing
8. Suki Series E: https://www.fiercehealthcare.com/finance/suki-secures-90m-series-e-funding-accelerate-growth-expand-ai-capabilities ／ https://thehealthcaretechnologyreport.com/suki-secures-90-million-as-patient-encounters-grow-more-than-190/
9. Nabla Series C: https://nabla.com/press-release/nabla-raises-70m-series-c-to-deliver-agentic-ai-to-the-heart-of-clinical-workflows-bringing-total-funding-to-120m
10. Nabla プライバシー: https://nabla.com/blog/privacy-security ／ https://trust.nabla.com/ ／ https://nabla.com/blog/how-nabla-uses-whisper
11. DeepScribe 資金調達（TechCrunch 2022）: https://techcrunch.com/2022/01/12/ai-powered-transcription-platform-deepscribe-raises-30m-to-unburden-doctors-from-tedious-data-entry/ ／ 第三者価格: https://www.deepcura.com/resources/deepscribe-review
12. Flatiron × DeepScribe: https://resources.flatiron.com/press/deepscribe-and-flatiron-health-announce-partnership-to-bring-oncology-specific-ambient-ai-to-flatirons-4200-providers
13. Freed 価格: https://getfreed.ai/pricing
14. Freed 2万人（VentureBeat）: https://venturebeat.com/ai/freed-says-20000-clinicians-are-using-its-medical-ai-transcription-scribe-but-competition-is-rising-fast ／ Sacra: https://sacra.com/c/freed/
15. Freed プライバシー: https://help.getfreed.ai/en/articles/9016873-freed-privacy-and-security-hipaa ／ https://www.getfreed.ai/security
16. Heidi 価格: https://www.heidihealth.com/pricing
17. Heidi の価格改定（第三者）: https://www.trytwofold.com/compare/heidi-health-pricing-2026-guide
18. Heidi Series B: https://heidihealth.com/blog/heidi-series-b ／ Sacra: https://sacra.com/c/heidi-health/
19. Heidi のデータ: https://support.heidihealth.com/en/articles/8885107-data-security-at-heidi-health ／ https://www.heidihealth.com/en-nz/blog/healthcare-data-sovereignty
20. Tali 価格: https://tali.ai/us/pricing
21. Tali × Infoway: https://sales.tali.ai/en/articles/11516608-canada-health-infoway-ai-scribe-summary ／ 資金調達: https://tali.ai/resources/tali-ai-the-leading-ai-medical-scribe-financing-october-2023
22. STAT（2026-02-04）Epic AI Charting: https://www.statnews.com/2026/02/04/epic-ai-charting-ambient-scribe-abridge-microsoft/
23. HIT Consultant（市場への影響）: https://hitconsultant.net/2026/02/05/epic-releases-ai-charting-ambient-ai-market-implications/
24. Augmedix 8-K: https://www.sec.gov/Archives/edgar/data/1769804/000121390024062747/ea020961401ex99-1_augmedix.htm ／ Fierce: https://www.fiercehealthcare.com/ai-and-machine-learning/augmedix-acquired-commure-valuation-139-mil
25. Oracle Clinical AI Agent: https://www.oracle.com/health/clinical-suite/clinical-ai-agent/ ／ 2025-03-04 発表: https://www.oracle.com/news/announcement/physicians-reduce-documentation-time-with-oracle-health-clinical-ai-agent-2025-03-04/ ／ 2026-08-19 発表: https://www.oracle.com/news/announcement/oracle-health-expands-clinical-ai-agent-with-coding-dictation-chart-review-2026-08-19/ ／ Fierce: https://www.fiercehealthcare.com/ai-and-machine-learning/oracle-ramps-healthcare-ai-tech-unveils-new-features-patients-prior-auth
26. Doximity（Fierce, Pathway 買収・Scribe 無料）: https://www.fiercehealthcare.com/health-tech/doximity-acquires-pathway-medical-63m-bolster-ai-tools-doctors ／ TechTarget: https://www.techtarget.com/virtualhealthcare/news/366629094/Doximity-acquires-AI-powered-clinical-decision-support-tool
27. Doximity Scribe ブログ: https://blog.doximity.com/articles/meet-doximity-scribe ／ サポート: https://support.doximity.com/hc/en-us/articles/32360427066387-How-To-Use-Doximity-Scribe
28. OpenEvidence Visits: https://www.openevidence.com/announcements/visits-real-time-medical-intelligence ／ Fierce: https://www.fiercehealthcare.com/ai-and-machine-learning/openevidence-launches-hands-free-voice-ai-feature-expands-hospital ／ Sacra: https://sacra.com/research/openevidence-vs-doximity/
29. Lyrebird 価格: https://www.lyrebirdhealth.com/au/pricing
30. Lyrebird 資金調達: https://www.mobihealthnews.com/news/anz/aussie-ai-scribe-startup-go-global-12m-funding ／ https://www.lyrebirdhealth.com/au/blogs/going-all-in-announcing-our-first-venture-round-and-whats-next-for-lyrebird-health
31. Lyrebird のデータ: https://lyrebirdhealth.com/patient ／ https://www.lyrebirdhealth.com/au/blogs/ai-scribes-and-patient-data-privacy-in-australia ／ https://www.healthdirect.gov.au/privacy-policy/healthdirect-helpline-collection-notice
32. TORTUS: https://tortus.ai/about ／ https://tortus.ai/medical-ai-assistant-startup-tortus-raises-3-3m ／ https://tortus.ai/hospitals/green-book-business-case
33. Nabla 価格（第三者）: https://www.eesel.ai/blog/nabla-ai-pricing
34. Abridge のデータ・同意: https://www.abridge.com/privacy ／ https://www.abridge.com/terms/patient ／ CalMatters: https://calmatters.org/health/mental-health/2026/06/kaiser-mental-health-artificial-intelligence/ ／ UChicago: https://www.uchicagomedicine.org/forefront/patient-care-articles/2025/january/ai-ambient-clinical-documentation-what-to-know ／ The Markup: https://themarkup.org/2026/06/16/your-medical-provider-might-be-recording-your-mental-health-care-visits
35. Suki セキュリティFAQ: https://developer.suki.ai/documentation/faqs/security ／ Zoom 資料: https://static.carahsoft.com/concrete/files/6017/7133/9092/Zoom_for_Healthcare_AI_Explainer.PDF
36. Dragon Copilot の価格（第三者）: https://www.myabt.com/blog/dragon-copilot-physician-practices-deployment-guide ／ https://bastiongpt.com/bastiongpt-vs/dax-copilot ／ Microsoft ライセンス: https://www.microsoft.com/licensing/guidance/Dragon-Copilot
37. Dragon Copilot FAQ: https://learn.microsoft.com/en-gb/industry/healthcare/dragon-copilot/about/faqs ／ 看護師向けFAQ: https://support.microsoft.com/en-us/dragon-copilot/nurses/dragon-copilot-experience-for-nurses-faqs ／ セキュリティ: https://learn.microsoft.com/en-us/industry/healthcare/dragon-copilot/about/security
38. Cleveland Clinic × Ambience: https://newsroom.clevelandclinic.org/2025/02/19/cleveland-clinic-announces-the-rollout-of-ambience-healthcares-ai-platform ／ 入院患者向けCDI: https://www.businesswire.com/news/home/20250930600029/en
39. 第三者評価（VerifyWise）: https://verifywise.ai/ai-trust-index/deepscribe ／ https://verifywise.ai/ai-trust-index/ambience-healthcare
40. Tali プライバシー: https://webflowstaging.tali.ai/privacy-policy ／ https://webflowstaging.tali.ai/resources/how-does-tali-use-data
41. TechTarget Epic AI Charting の稼働開始: https://www.techtarget.com/searchhealthit/news/366638795/Epics-AI-Charting-goes-live ／ Epic: https://www.epic.com/epic/post/epic-ai-charting-rolls-out-alongside-an-expanding-set-of-built-in-ai-capabilities/
42. Corti EU データ: https://corti.ai/stories/eu-data-residency-what-european-healthcare-builders-need-to-know ／ 第三者価格: https://europeanpurpose.com/tool/corti
43. Corti Series B（TechCrunch 2023）: https://techcrunch.com/2023/09/20/corti-an-ai-co-pilot-for-healthcare-clinicians-raises-60m
44. AWS HealthScribe 価格: https://aws.amazon.com/healthscribe/pricing/
45. AWS HealthScribe FAQ: https://aws.amazon.com/healthscribe/faqs/ ／ 機能: https://aws.amazon.com/healthscribe/features
46. Google MedLM: https://cloud.google.com/blog/topics/healthcare-life-sciences/introducing-medlm-for-the-healthcare-industry/ ／ Fierce: https://www.fiercehealthcare.com/ai-and-machine-learning/google-unveils-medlm-generative-ai-models-healthcare-hca-augmedix-and
47. Gemini for Healthcare（2026-11-10）: https://www.googlecloudpresscorner.com/2026-11-10-Google-Cloud-Launches-Gemini-for-Healthcare
48. Provation Mira（2026-03-30）: https://www.businesswire.com/news/home/20260330865344/en/ ／ 豪州・NZ: https://www.businesswire.com/news/home/20260712307687/en/
49. ModMed gScribe: https://www.modmed.com/resources/ai/gscribe-harnessing-ai-to-streamline-gi-documentation
50. Abridge Inside（Epic）: https://www.businesswire.com/news/home/20240213503774/en ／ https://www.abridge.com/press-release/abridge-inside-for-inpatient-and-outpatient-orders
51. UCLA プレスリリース: https://www.uclahealth.org/news/release/ucla-study-finds-ai-scribes-may-reduce-documentation-time
52. Atrium Health: JAMA Netw Open https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2823302 ／ NEJM AI の報道: https://healthcareitnews.com/node/555566
53. DeepScribe 消化器: https://www.deepscribe.ai/specialties/gastroenterology
54. STAT（Doximity 無料参入）: https://www.statnews.com/2025/07/24/doximity-enters-crowded-ai-scribe-market-with-free-offering/ ／ 価格比較（第三者）: https://www.trytwofold.com/blog/free-ai-scribe-for-clinicians-2026
55. Mayo MAIA 試験: https://www.mayo.edu/research/clinical-trials/cls-20608560
56. PHTI 報告書の報道: https://www.fiercehealthcare.com/ai-and-machine-learning/early-evaluation-ai-scribes-finds-decreased-burnout-limited-financial-roi ／ https://healthcaredive.com/news/ai-scribes-provider-burnout-financial-impact-peterson-health-technology-institute/743517
57. FDA 第3060条ガイダンス: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/changes-existing-medical-software-policies-resulting-section-3060-21st-century-cures-act ／ https://fda.gov/media/109622/download
58. FDA デジタルヘルス諮問委員会: https://www.fda.gov/medical-devices/digital-health-center-excellence/fda-digital-health-advisory-committee ／ パブリックコメント: https://downloads.regulations.gov/FDA-2024-N-3924-0009/attachment_1.pdf
59. Orrick（2026-01 CDS ガイダンス改訂）: https://www.orrick.com/ja-JP/Insights/2026/01/FDA-Eases-Oversight-for-AI-Enabled-Clinical-Decision-Support-Software-and-Wearables ／ FDA CDS: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
60. 二次情報（生成AI医療機器の承認ゼロ）: https://ai2.work/blog/ambient-ai-scribes-escape-fda-oversight-as-clinical-roles-grow
61. EU: RAPS https://www.raps.org/resource/eu-commission-drafts-guidelines-on-classifying-high-risk-systems-under-the-ai-act.html ／ Taylor Wessing https://www.taylorwessing.com/de/international-life-sciences-newsletter/life-sciences-legal-lens-vol-2/update-ai-enabled-medical-devices-and-ivds-confirmed-as-high-risk
62. HTN（NHS England 2025年4月ガイダンス）: https://htn.co.uk/2025/04/28/ambient-voice-technology-guidance-launched-by-nhse-to-support-adoption/
63. NHS England ガイダンス: https://www.england.nhs.uk/long-read/guidance-on-the-use-of-ai-enabled-ambient-scribing-products-in-health-and-care-settings/
64. NHS England 医療機器規制ページ: https://www.england.nhs.uk/long-read/medical-device-regulation-for-ambient-voice-technology-products/ ／ Bird & Bird: https://biotalk.twobirds.com/post/102nfao/ambient-scribing-in-the-nhs-a-compliance-framework-suppliers-cannot-ignore
65. MHRA AVT ガイダンス（2026-07-29）: https://www.gov.uk/government/publications/ambient-voice-technology-enabled-products/ambient-voice-technology-enabled-products ／ https://www.gov.uk/government/news/mhra-clarifies-regulatory-status-of-ambient-voice-technologies-used-in-the-nhs
66. PubMed（UCLA の RCT）: https://pubmed.ncbi.nlm.nih.gov/41497288/ ／ NCT06792890: https://clinicaltrials.gov/study/NCT06792890
67. ステップウェッジ試験・JAMIA: https://pmc.ncbi.nlm.nih.gov/articles/PMC12858090 ／ https://www.consultant360.com/exclusive/ambient-ai-scribes-linked-lower-work-exhaustion-multistate-pragmatic-trial
68. MGB／Emory: https://pubmed.ncbi.nlm.nih.gov/40839265/ ／ 品質改善研究: https://pubmed.ncbi.nlm.nih.gov/41037268/
69. Kaiser（AMA）: https://www.ama-assn.org/practice-management/digital-health/ai-scribes-save-15000-hours-and-restore-human-side-medicine ／ https://divisionofresearch.kaiserpermanente.org/ai-assisted-notetaking-gains-steady-support-from-kaiser-permanente-physicians/
70. 誤記の研究: Biro（JMIR 2025）https://www.jmir.org/2025/1/e64993 ／ Taylor（JMIR Med Inform 2026）https://medinform.jmir.org/2026/1/e86474/PDF ／ https://escholarship.org/uc/item/9r89g3sp
71. 内視鏡の音声関連研究: https://arxiv.org/abs/2604.01705 ／ https://pmc.ncbi.nlm.nih.gov/articles/PMC9908383 ／ https://experts.mcmaster.ca/scholarly-works/3781587
