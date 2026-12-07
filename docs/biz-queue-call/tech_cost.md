# 受付番号表示・スマホ呼び出し通知SaaS（クリニック向け） 技術・コスト調査

- 作成: 2026-12-07 / 合同会社レジノバ 新規事業開発部（技術・コスト調査）
- 前提: 製品コードは書かない。外部連絡なし（公開ページ閲覧と公開価格表APIのみ使用）。
- 為替は概算で **1 USD = 150円** として円換算（換算値は参考）。
- 「未確認」と書いた項目は、公式の一次情報で数字や条件を確かめられなかったもの。比較サイトの数値は「二次情報」と明記した。
- AWS東京リージョンの単価は、AWS公式の価格表API（`pricing.us-east-1.amazonaws.com/offers/v1.0/aws/<Service>/current/ap-northeast-1/index.json`、2026-12-07取得）から読み取った。AWSの価格はすべて**税抜（USD、別途消費税）**。

---

## 0. 結論サマリ

| 項目 | 結論 |
|---|---|
| 主チャネル | **Web Push＋ページを開いたままの画面内アラーム**（追加費用ほぼゼロ）。Androidはブラウザのままでも届く。iPhoneは「ホーム画面に追加」した場合しか届かない |
| 補助チャネル | **SMS（希望者だけ・1通約6〜13円）**。LINEは規約と費用の両面で初期は見送り。採用するなら「各院が自院の公式アカウントを持つ」方式に限る |
| インフラ月額 | 300院・1院150組/日の規模で**約120 USD/月（約1.8万円、税抜）**。10院なら無料枠内に収まりほぼWAF代だけで**月10〜20 USD程度** |
| 機材1院セット | Androidタブレット＋43型モニター＋表示端末＋感熱プリンターで**約11万円〜**。iPadにすると約16万円。呼び出しベル（10台）を足すと＋約20万円 |
| iOSの制約 | Web Pushは**iOS 16.4以降で、ホーム画面に追加したWebアプリだけ**。購読はユーザー操作が起点のときだけ要求できる。Safariのタブのままでは届かない。Vibration APIはiOS非対応 |

---

## 1. 通知チャネルの仕様と単価

### 1-1. チャネル別 1通単価表（確認できたもののみ）

| チャネル | 1通単価 | 初期・月額 | 税 | 出典・確度 |
|---|---|---|---|---|
| Web Push（VAPID、自前送信） | **0円**（送信はLambdaの実行費用だけ。1通あたり0.001円未満） | なし | − | Push Serviceは無料（ブラウザベンダー運営）。費用はインフラに含めた |
| メール（Amazon SES） | **0.10 USD / 1,000通**（1通約0.015円） | なし。添付は0.12 USD/GB | 税抜 | [AWS SES料金](https://aws.amazon.com/ses/pricing/)。東京の価格表APIにもMessage 0.00015 USD/件の項目あり |
| LINE（公式アカウント・スタンダード） | 無料枠超過分は**約3円/通**（「~¥3」、段階制の詳細は画像のみで本文テキストからは読めず） | 月15,000円で30,000通まで込み | **税別** | [LINEヤフー for Business 料金プラン](https://www.lycbiz.com/jp/service/line-official-account/plan/) |
| LINE（ライト） | 追加送信は不可 | 月5,000円で5,000通 | 税別 | 同上 |
| LINE（コミュニケーション） | 追加送信は不可 | 0円で200通 | 税表記なし | 同上 |
| LINE Reply API／応答メッセージ | **無料（通数にカウントされない）** | − | − | 同上 |
| LINEミニアプリ サービスメッセージ | 無料とする解説が多い（**公式の料金記載は未確認**） | 認証済ミニアプリが必要 | − | [LINE Developers サービスメッセージ](https://developers.line.biz/ja/docs/line-mini-app/develop/service-messages/)、[Classmethod記事](https://dev.classmethod.jp/articles/line-mini-app-service-message/) |
| LINE通知メッセージ（電話番号ベース） | **未確認**（料金は画像のみ。月額固定の3プラン＋超過分は従量） | 認証済アカウント・認定パートナー経由での発注が必須 | 未確認 | [LINEヤフー ニュース 2025-06-16](https://www.lycbiz.com/jp/news/line-notification-messages/20250616-01) |
| SMS：AWS End User Messaging | **0.07451 USD/パート**（約11.2円。70字以内なら1パート） | 送信者ID利用なら初期・月額なし。専用ショートコードは初期1,750 USD＋月1,150 USD、準備に約12週 | 税抜 | 単価は[Classmethod 2026-05-18](https://dev.classmethod.jp/articles/aws-end-user-messaging-sms-japanese-message-parts-pricing/)（**AWS公式の国別CSVは未確認**）。ショートコード料金は[AWS公式](https://aws.amazon.com/end-user-messaging/pricing/) |
| SMS：Twilio | 英数字送信者ID **0.089 USD**、ロングコード0.089、ショートコード0.080（セグメント単位） | 番号費は別 | 税抜（USD） | [Twilio SMS Pricing JP](https://www.twilio.com/en-us/sms/pricing/jp)（2026年11月時点） |
| SMS：SMSLINK | 6円〜/通（成功課金） | 初期・月額0円 | 未確認 | 二次情報（[BOXIL](https://boxil.jp/mag/?p=24711)）。公式サイトは本環境から接続できず |
| SMS：空電プッシュ | 6円〜/通。月の利用額が1,000円未満なら最低料金1,000円 | 従量プランは0円。スタンダード月3,000円、専用番号プラン月30,000〜33,000円 | 未確認 | 二次情報（[アイミツ](https://saas.imitsu.jp/cate-sms-sending/service/2729/price)） |
| SMS：KDDI Message Cast | 6円〜/通、または9.35円/通（情報源によって食い違う） | 初期・月額0円。無料トライアルは最大3,000通 | 未確認 | 二次情報（[アイミツ](https://saas.imitsu.jp/cate-sms-sending/service/3194/price)、[strate](https://strate.biz/?p=51379)） |
| SMS：アクリート | 6円〜/通 | 未確認 | 未確認 | 二次情報（[アイミツ](https://saas.imitsu.jp/cate-sms-sending/service/4407/price)） |
| SMS：メディアSMS | **未確認**（要問い合わせ） | 初期・月額0円（二次情報） | − | 二次情報（BOXIL） |
| SMS：CM.com | 11円〜/通（70字）。メタ情報には8.68円とあり、ページ内で食い違う | 初期0円 | 未記載 | [CM.com 料金](https://www.cm.com/ja-jp/pricing/sms/) |
| 自動音声：Twilio Voice | 日本の固定 **0.0746 USD/分**、携帯 **0.1850 USD/分**（約28円/分） | 050番号（National）月4.75 USD、0ABJ番号は月20 USD | 税抜（USD） | [Twilio Voice Pricing JP](https://www.twilio.com/en-us/voice/pricing/jp) |
| 自動音声：Amazon Connect | サービス料 **0.038 USD/分**＋通話料（日本向けの通話料は未確認） | 番号日額は未確認 | 税抜 | [Amazon Connect料金](https://aws.amazon.com/connect/pricing/) |
| 自動音声：国内（MediaVoiceの例） | 固定15円／携帯25円（1コール） | 初期5万円〜、月額3万〜5万円（記事内でも食い違う） | 税抜 | 二次情報（[kigyolog](https://kigyolog.com/service.php?id=429)） |

**ポイント**
- 1回の呼び出しに「まもなく」と「呼出」の2通を送ると、SMSは**1組あたり約12〜25円**になる。1院150組/日×22日でSMSを全員に送ると、月**4〜8万円/院**。そのため**SMSは希望者だけのオプション**（従量で転嫁するか、月の上限通数つき）にするのが妥当。
- 海外ルートのSMS（AWS・Twilioの英数字送信者ID）は、国内直収より到達率が低め（各社の見解では国内98%前後、国際93〜95%）。受信者が「海外事業者からのSMSを拒否」に設定していると届かない、とされる（[CM.com ブログ](https://www.cm.com/ja-jp/blog/international-sms-things/)、二次情報）。医療の呼び出し用途なら、**国内直収の事業者を第一候補**とする。

### 1-2. Web Push

| 項目 | 内容 | 出典 |
|---|---|---|
| iOS/iPadOSの条件 | **iOS 16.4以降**、かつ**ホーム画面に追加したWebアプリ**に限られる。購読の許可要求は「ボタンをタップする」などユーザーの直接操作への応答としてのみ可能 | [WebKit Blog](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) |
| iOSのロック画面 | ネイティブアプリと同様に**ロック画面・通知センター・Apple Watchに表示**される | 同上 |
| iOS 26の変更 | ホーム画面に追加したサイトは、既定で「Webアプリとして開く」がONになった（manifestがなくてもWebアプリ扱い）。ホーム画面のアイコンを削除すると購読も消える | [heise](https://heise.de/-10749652)、[OneSignal docs](https://documentation.onesignal.com/docs/web-push-for-ios) |
| Android Chrome | ホーム画面に追加しなくても購読できる。Service Workerはサイトやブラウザを閉じていても動き、端末がオフラインの間はPush Serviceがメッセージを保持する（有効期限あり） | [web.dev Push overview](https://web.dev/articles/push-notifications-overview) |
| バックグラウンドタブ | Push自体はService Worker経由なのでタブの状態に関係なく届く（Android、デスクトップ、iOSのホーム画面Webアプリ） | 同上 |

**ホーム画面に追加していないiPhoneユーザーへの代替手段**
1. **ページを開いたままにしてもらう**: WebSocketで状態を受け取り、画面全体の色を変える・大きく表示する・音を鳴らす。
   - 音: iOSは自動再生に制限があるため、受付直後の「通知を有効にする」タップで AudioContext を解除しておく必要がある（一般仕様。**実機検証が必要**）。
   - バイブ: **Vibration APIはiOS Safariで非対応**、Android Chromeは対応（[caniuse vibration](https://caniuse.com/vibration)）。
   - **Screen Wake Lock API**: iOS Safari 16.4以降で対応（[caniuse wake-lock](https://caniuse.com/wake-lock)）。画面の自動消灯を防げる。ただし手動でロックしたり別アプリに切り替えると、JSやWebSocketが止まって取りこぼす。「画面を開いたままでお待ちください」と案内する。
2. **ホーム画面への追加を案内する**: 共有メニュー→「ホーム画面に追加」の手順を画像つきで出す。高齢者には難しいので、受付スタッフが手伝える導線を用意する。
3. **SMSを選べるようにする**（電話番号は送信後すぐ破棄。4章参照）。
4. **戻り時刻の目安を表示する**（「あと約○分・○番目」）とともに、紙の番号札にQRと番号を印字して、外出中に自分で状況を確認できるようにする。

### 1-3. LINE

- **料金と課金の対象**: Push・Multicast・Broadcast・Narrowcast APIは課金対象。**Reply APIと応答メッセージは無料**。通数は「送信回数×友だち数」で数える（[料金プラン](https://www.lycbiz.com/jp/service/line-official-account/plan/)）。呼び出しはこちらから送るPushになるため、課金対象になる。
- **友だち追加**: Messaging APIで送るには、相手のuserIdが必要。userIdはfollowイベントなどで取得する。**userIdはプロバイダーごとに異なり、同じプロバイダー配下のチャネル間では共通**（[LINE Developers ユーザーID](https://developers.line.biz/ja/docs/messaging-api/getting-user-ids/)）。
- **LINEミニアプリのサービスメッセージ**: ユーザー操作に対する確認・応答としてだけ送れる。トークン1つの有効期限は1年で、送れるのは最大5回。**認証済ミニアプリでのみ使える**。テンプレートは審査が必要で、1チャネル20個まで。広告的な内容は禁止（[公式](https://developers.line.biz/ja/docs/line-mini-app/develop/service-messages/)）。友だち追加が必要かどうかと料金は、公式ページでは**未確認**。「受付したら最大5回まで通知」は順番待ちの用途に合う。
- **LINE通知メッセージ（電話番号ベース）**: 認証済アカウント、認証プロバイダー、認定パートナー経由での発注がすべて必須。料金は**未確認**。2025年6月の刷新で送れるメッセージの種類が約70種類に増えたが、「順番待ち・呼び出し」が含まれるかは**未確認**（[LINEヤフー](https://www.lycbiz.com/jp/news/line-notification-messages/20250616-01)）。初期の対象外。
- **各院が自院のアカウントを持つ方式と、弊社の1アカウントで束ねる方式**
  - LINE公式アカウントガイドラインは「本サービスをお客様以外の第三者のための広告媒体として使用する行為」と「関係のない第三者の情報」の発信を原則禁止している。商品・サービスの訴求は「自社製品・自社サービス」の場合に限られる（[ガイドライン](https://terms2.line.me/official_account_guideline_jp)）。
  - 呼び出し通知は広告ではないが、弊社名義のアカウントから複数院の情報を流すことがガイドライン上許されるかは**グレー（未確認）**。LINEヤフーへの確認が必要だが、外部連絡はしない前提のため未実施。
  - **推奨は「各院が自院の公式アカウントを持ち、弊社はMessaging APIのチャネルアクセストークンを預かって送る」方式**（院が契約者・料金負担者）。この場合、プロバイダーが院ごとに分かれるとuserIdも院ごとになる。
  - 費用感: 1院150組×2通×22日＝**6,600通/月**で、ライト（5,000通）を超えるためスタンダード（月15,000円税別）になる。院の負担が大きいので、LINEは「通知1通のみ」にする、または「希望者のみ」にする前提が要る。

### 1-4. SMS（AWS End User Messaging SMS の日本宛）

- 日本は **ショートコード: 対応 / ロングコード: 非対応 / 送信者ID: 対応 / 双方向: 対応**。登録必須の国としては記載されていない（[AWS 対応国一覧](https://docs.aws.amazon.com/sms-voice/latest/userguide/phone-numbers-sms-by-country.html)）。日本固有の送信者ID登録ページは見つからなかった。**本番前にAWSサポートへの確認を推奨**。
- 日本語の文字数: 70字以内なら1パート、71字以上は67字ごとに分割。631字以上は送信エラー（[Classmethod](https://dev.classmethod.jp/articles/aws-end-user-messaging-sms-japanese-message-parts-pricing/)）。
- AWS自身も、SMSは国ごとに1つのキャリアパートナー経由で単一障害点になると注記し、複数チャネルを併用するよう推奨している（同上の対応国一覧ページ）。

---

## 2. インフラ費用の概算（AWS東京）

### 2-1. 構成案
- **静的フロント**: S3＋CloudFront（患者用ページ、受付用ページ、待合室表示用ページ。いずれもPWA）
- **API**: API Gateway HTTP API＋Lambda（Arm）
- **リアルタイム更新**: API Gateway WebSocket API（院ごとに接続を管理。呼び出し時にLambdaから `postToConnection` で配信）
  - AppSync Eventsも候補。今回は価格表APIで確認できたAPI Gateway WebSocketで試算した。
- **データ**: DynamoDB オンデマンド（受付票・接続ID・Push購読。すべてTTL付き）
- **通知**: Lambdaから送るWeb Push（VAPID）。オプションでSMS（AWS End User Messaging、または国内事業者のAPI）
- **監視**: CloudWatch Logs（最小限の出力＋データ保護ポリシー）、WAF

### 2-2. 東京リージョンの単価（価格表APIから取得、税抜USD）

| サービス | 単価 |
|---|---|
| API Gateway WebSocket メッセージ | 1.26 USD / 100万（10億まで。32KB単位で課金） |
| API Gateway WebSocket 接続時間 | 0.315 USD / 100万接続分 |
| API Gateway HTTP API | 1.29 USD / 100万（3億まで） |
| API Gateway REST API | 4.25 USD / 100万（参考） |
| Lambda | リクエスト 0.20 USD/100万、Arm 0.0000133334 USD/GB秒（無料枠は毎月100万リクエスト＋40万GB秒、[Lambda料金](https://aws.amazon.com/lambda/pricing/)） |
| DynamoDB オンデマンド | 書き込み 0.715 USD/100万WRU、読み込み 0.1425 USD/100万RRU、ストレージは25GBまで無料、超過分0.285 USD/GB月 |
| DynamoDB TTL削除 | **書き込み容量を消費しない（無料）**。期限切れ後、通常は数日以内に削除される（[DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)） |
| CloudFront（日本） | 転送 0.114 USD/GB（最初の10TB）、HTTPS 0.012 USD/1万リクエスト（無料枠は毎月1TB・1,000万リクエスト。無料枠は一般知識で、**今回の取得データでは未確認**） |
| S3 | 0.025 USD/GB月 |
| CloudWatch Logs | 取り込み 0.76 USD/GB、保存 0.033 USD/GB月、データ保護スキャン 0.12 USD/GB |

### 2-3. 試算（最大ケース: 300院 × 150組/日 × 22日 ＝ 約99万件/月）

| 項目 | 計算 | 月額(USD) |
|---|---|---|
| WebSocketメッセージ | 1回の呼び出しで待合中の平均15人と表示端末に配信 → 150×15×22＝約5万通/院 → 300院で1,485万通 × 1.26 | 約18.7 |
| WebSocket接続時間 | 患者の待ち時間 平均40分 × 99万件＝3,960万分。表示・受付端末 3台×10時間×60分×22日×300院＝1,188万分。合計5,150万分 × 0.315 | 約16.2 |
| HTTP API | 患者1件あたり10リクエストで990万。スタッフ操作 150×5×22×300＝495万。合計約1,500万 × 1.29 | 約19.2 |
| Lambda | 3,000万回呼び出し（無料枠100万を除く）× 0.2＝5.8。実行は3,000万×0.1秒×0.25GB＝75万GB秒、無料枠40万を除いた35万 × 0.0000133334＝4.7 | 約10.5 |
| DynamoDB | 書き込み 約700万WRU×0.715＝5.0。読み込み（配信先の取得など）約5,000万RRU×0.1425＝7.1。ストレージは無料枠内 | 約12.1 |
| CloudFront | ページ初回読み込み300KB×99万＝約300GB（無料枠内）。リクエスト約2,000万のうち無料枠超過分1,000万 × 0.012/1万＝12 | 約12〜25 |
| Web Push送信 | Lambda費用に含む。Push Serviceは無料 | 0 |
| CloudWatch Logs | 5GB取り込み×0.76＋データ保護スキャン5GB×0.12 | 約4.4 |
| WAF・Route 53など | WAFの単価は**今回未取得**。一般的にはWeb ACL 5 USD＋ルール1 USD/個＋リクエスト課金 | 約15（仮） |
| **合計** | | **約110〜125 USD/月（約1.7〜1.9万円、税抜）** |

- 10院のときは上記のおよそ1/30。Lambda・DynamoDB・CloudFrontは**ほぼ無料枠内**で、**WAFなど固定費の10〜20 USD/月**が中心になる。
- 1院200組のときは、変動部分が約1.33倍になる。
- 1院あたりのインフラ原価は**0.4 USD/月程度**で、SMSやLINEの通信費のほうがはるかに大きい。

### 2-4. 代替: Cloudflare
- Workers Paid **月5 USD〜**: 1,000万リクエストと3,000万CPUミリ秒込み。超過は0.30 USD/100万リクエスト（[Workers料金](https://developers.cloudflare.com/workers/platform/pricing/)）。
- Durable Objects: 100万リクエスト込み、超過は0.15 USD/100万。**受信WebSocketメッセージは20:1で換算し、送信メッセージは無料**。1院を1オブジェクトにして全員へ配信する構成と相性がよい（[DO料金](https://developers.cloudflare.com/durable-objects/platform/pricing/)）。
- 同じ規模でも**月10〜30 USD程度**になる見込み（概算。Durable Objectsの実行時間課金は試算していない）。
- 一方で、既存事業はAWS（Bedrock利用）で運用ノウハウと請求をまとめられる。データの所在を日本国内と説明できる点も、医療機関向けには説明しやすい。**AWS東京を推奨**。

---

## 3. 機材（価格はいずれも販売店の掲載価格。価格.comの表示は通常税込）

| 機材 | 候補・価格 | 出典 |
|---|---|---|
| 受付タブレット（iPad） | iPad（A16）Wi-Fi 128GB **74,800円**（256GBは91,800円）。Apple JPの表示は通常税込だが、ページ上の明記は確認できず | [Apple JP](https://www.apple.com/jp/shop/buy-ipad/ipad) |
| 受付タブレット（Android） | LUCA 10.1型 19,800円、aiwa tab AB10 20,938円、NEC LAVIE Tab Lite 25,254円、Lenovo Tab 27,610円 | [価格.com検索](https://search.kakaku.com/Android%E3%82%BF%E3%83%96%E3%83%AC%E3%83%83%E3%83%88%2010%E3%82%A4%E3%83%B3%E3%83%81/) |
| 待合室モニター 43型 | APEX AP43APXB 34,065円〜、JAPANNEXT JN-IPS43FHD2-U 35,570円〜。32型の価格は未取得 | [価格.com検索](https://search.kakaku.com/43%E3%82%A4%E3%83%B3%E3%83%81%20%E3%83%A2%E3%83%8B%E3%82%BF%E3%83%BC/) |
| 表示端末 | Fire TV Stick HD 6,180円〜、4K Select 5,380円〜、4K Max 11,400円〜 | [価格.com検索](https://search.kakaku.com/Fire%20TV%20Stick/) |
| 感熱プリンター（スター精密） | mC-Print3 MCP31LB 44,000円〜、MCP31CI 70,760円、MCP31CBI 76,660円 | [価格.com検索](https://search.kakaku.com/mC-Print3/) |
| 感熱プリンター（エプソン） | TM-m30III-H 45,100円〜、TM-m30III（LAN/Bluetooth）61,939円〜 | [価格.com検索](https://search.kakaku.com/TM-m30III/) |
| SIIのプリンター | **未調査（価格未確認）** | − |
| ロール紙 80mm×φ80 | 50巻 10,164円（約203円/巻）〜10巻 2,950円（約295円/巻） | [価格.com検索](https://search.kakaku.com/%E3%83%AD%E3%83%BC%E3%83%AB%E7%B4%99%2080mm%20%E6%84%9F%E7%86%B1/) |
| 呼び出しベル（ゲストレシーバーZERO） | 受信機単品 20,900円、10台セット 196,900〜254,955円、20台セット 346,602円 | [価格.com検索](https://search.kakaku.com/%E3%82%B2%E3%82%B9%E3%83%88%E3%83%AC%E3%82%B7%E3%83%BC%E3%83%90%E3%83%BC/) |

**表示端末の注意**
- 2025年以降のFire TV Stick（4K Selectなど）は **Vega OS（非Android）** を搭載している。Amazon Appstore以外からアプリを入れられず、既存のAndroid APKも動かない（[Tom's Guide](https://www.tomsguide.com/entertainment/streaming-devices/amazons-new-usd40-fire-stick-is-the-illegal-streamer's-nightmare-heres-why)、[Android Authority](https://www.androidauthority.com/amazon-vega-os-fire-tv-stick-3602647/)）。
- Silkブラウザで表示用URLを開く運用は可能とみられるが、**起動時の自動表示（キオスク化）や長時間の安定動作は未確認**。
- サイネージ用途では、①Android搭載の小型PC・スティック（価格未調査）、②中古の小型PC＋Chromeのキオスクモード、③Android TVを内蔵したモニターも比較し、**実機での検証が必要**。
- ChromecastはGoogle TV Streamerに置き換わり、販売が終了したと認識している（**今回は未確認**）。

**印刷方法**
- **Star WebPRNT**: mC-Print3はWebPRNTにそのまま対応する。ブラウザのJavaScriptからプリンタへHTTP(S)で送る方式。HTTPSのページからHTTPのプリンタへ送ると、ブラウザの混在コンテンツ制限で失敗する。プリンタ側のSSL対応はファームウェアや機能によって記述が食い違う（[Star webPRNT manual](https://star-m.jp/products/s_print/mcprint3/manual/en/settings/settingsWebPRNT.htm)、[Star webPRNT sample](https://star-m.jp/products/s_print/sdk/webprnt/manual/en/_sampleProgram.htm)）。
- **Star CloudPRNT**: mC-Print3はCloudPRNTに対応する。プリンタがサーバーへHTTPでポーリングし、ファームウェア5.1以降はMQTTにも対応する（[スター精密 製品ページ](https://www.star-m.jp/products/s_print/mcprint3/index.html)）。**SaaSにはCloudPRNTが最も相性がよい**。サーバーから印刷ジョブを出す方式なので、混在コンテンツやLAN内の証明書の問題を避けられる。
- **Epson ePOS SDK for JavaScript**: TM-m30III / -H に対応。ただしSDK 2.27.0d（2025年1月）の対応環境は、**iOS Safariについて16.0までしか記載がない**。HTTPS接続ではプリンタに自己署名証明書を入れるなどの対応が必要という二次情報がある（[ePOS SDK JS v2.27.0d PDF](https://download3.ebz.epson.net/dsc/f/03/00/16/62/49/81ee744a1b4847f8a109141db8c303cb87ac5c6d/ov_ePOS_SDK_JavaScript_2.27.0d.pdf)、[Odoo docs](https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/hardware_network/epos_ssc.html)）。エプソンにはServer Direct Print（サーバー側からの印刷）もあるが、**今回は未調査**。
- **ブラウザ印刷（window.print）**: 印刷ダイアログが毎回出るため、受付の運用には向かない。AirPrint対応の感熱プリンタは未調査。

**1院あたりの機材セット目安（税込想定）**

| 構成 | 内訳 | 合計 |
|---|---|---|
| 最小 | Androidタブレット 約2.5万＋43型モニター 約3.5万＋表示端末 約0.6万＋プリンター 約4.5万 | **約11万円** |
| iPad版 | iPad 7.5万＋43型 3.5万＋端末 0.6万＋プリンター 4.5万 | **約16万円** |
| ＋呼び出しベル（10台） | ＋約20万円 | 約31〜36万円 |

- ロール紙は1枚40mmとして1巻（75m）で約1,800枚、1枚あたり約0.1〜0.2円（概算）。1院150組/日なら月1〜2巻程度。

---

## 4. 患者情報を持たない設計の技術的論点

| 論点 | 設計方針 |
|---|---|
| 番号だけで運用する | 受付票は「院ID＋日付＋連番＋状態＋時刻」だけにする。氏名・診察券番号・症状は入力させない（自由記述欄を作らない）。院内の照合は、スタッフが手元の紙やカルテで番号と患者を対応させる |
| 推測できないURL | 患者用URLは `/t/<128bit以上のランダムトークン>`。連番を露出しない。トークンはDynamoDBのキーにし、TTLは当日の診療終了＋数時間 |
| QRの使い回し防止 | 院内掲示QR（受付用）は**日替わり、または数分ごとに変わるワンタイムトークン**にして、自宅からの空受付や大量受付を防ぐ（受付タブレットに動的QRを表示する）。番号札に印字する個人用QRは受付票トークンで、呼び出し完了または当日終了で無効にする |
| Push購読情報 | endpoint・p256dh・authは**受付票に紐づけて同じTTL（当日中）**で削除する。患者を識別するデータではないが、端末を識別できるため短期保持にする |
| LINE userId | 受付票との紐づけは当日TTLで削除する。院のアカウントの友だち関係はLINE側に残る（院の管理）。弊社DBではuserIdを長期保持しない |
| 電話番号（SMS） | API呼び出しの引数としてだけ渡し、**DBに保存しない**。ただし「呼び出し時に送る」には受付から呼び出しまでの保持が必要になる。そのため①KMSで暗号化した上で、呼び出し完了時か当日TTLで削除、または②受付時に「まもなく」通知の送信予約だけ行う、のどちらかにする |
| AWS SMS側のログ | イベント送信先（配信ステータスのイベント）を有効にすると、宛先番号が含まれると想定される（**未確認**）。必要最小限にして保持期間を短くする |
| DynamoDB TTL | 削除は「通常数日以内」。表示や参照の側でも期限切れをフィルタで除外する（[公式](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)）。厳密に削除したい場合は、呼び出し完了時にアプリ側で明示的に削除する |
| ログ | アプリはトークン・電話番号・Pushのendpointをログに出さない（構造化ログで許可した項目だけ出力）。API Gatewayのアクセスログでは、パスのトークン部分を出さない形式にする。CloudWatch Logsのデータ保護ポリシーで取り込み時にマスキングし、閲覧には `logs:Unmask` 権限が必要（[公式](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html)）。**マネージド識別子のPhoneNumberは日本（JP）に非対応**（対応はBR/DE/ES/FR/GB/IT/US。[PII一覧](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/protect-sensitive-log-data-types-pii.html)）。そのため**日本の携帯番号の正規表現をカスタム識別子として定義**する。ログの保持期間は短く（例: 14〜30日） |
| その他 | CloudFrontやWAFのログにもURLのトークンが残るため、ログの保持期間とマスクを設計する。Bedrockは使わない（患者データを扱わない）。説明資料には「保存項目一覧と保持期間」を載せる |

---

## 5. 電子カルテ・レセコン連携（将来の選択肢）

- **ORCA（日医標準レセプトソフト）API**: 受付登録・取消 `/orca11/acceptmodv2`、受付一覧 `/api01rv2/acceptlstv2`、患者情報取得 `/api01rv2/patientgetv2` などが公開されている。PUSH通知の一括取得 `/api01rv2/pusheventgetv2` もある（[ORCA API一覧](https://www.orca.med.or.jp/receipt/tec/api/overview.html)）。受付一覧をポーリングすれば「レセコン受付時に番号を自動発行」が技術的には可能。ただし患者情報が弊社側に流れ込む設計になるため、方針と衝突する点に注意する。
- **各社の電子カルテ**: PHC「Medicom Cloud Connect API」（2022年公開、予約・問診との連携）など、一部は公開APIがある（[PHC](https://www.phchd.com/jp/phc/news/2022/0331)）。CLINICS・エムスリーデジカルなどのAPI公開状況は**未確認**。
- **国の動向**: 厚労省の「医科診療所向け電子カルテ標準仕様書」に、部門システムとの間のAPI仕様例や業務効率化サービス向けAPIの実装ガイド（令和8年暫定版）が付属している（[MHLW PDF](https://www.mhlw.go.jp/content/10800000/001683680.pdf)）。中期的には標準APIが連携先の第一候補になる。
- **現実的な初期案**: 連携はしない。番号は弊社システムで独立して発行し、スタッフが手で対応付ける。将来は①受付CSVの取り込み、②ORCA受付一覧のポーリング（番号と受付IDの対応だけを保持）、③標準APIの順で検討する。

---

## 6. オフライン・障害時

| 事象 | 対策 |
|---|---|
| 院内のネット断 | 受付タブレットのPWAを**ローカルで動かせるようにする**（Service Workerでのキャッシュ＋IndexedDBで採番を続ける）。表示用モニターは同じLAN内のタブレットから直接配信できないため、「最後の状態を表示＋オフライン表示」にする。プリンタはLAN接続（WebPRNTまたはePOS）ならローカルで印刷を続けられる。CloudPRNTはネット断で止まる。**この点は一長一短** |
| 弊社クラウドの障害 | 受付は**紙の番号札（事前に印刷した連番の札束）**で運用し、口頭とホワイトボードで呼び出す手順書を院に配布する。復旧後は、番号の続きから再開できる「開始番号指定」機能を用意する |
| 通知チャネルの障害 | Push・SMS・LINEの送信結果を受付画面に表示し、届かなかった人には院内アナウンスで呼び出す。SMSは単一キャリアに依存するとAWS自身が注記している（1-4参照） |
| 患者側の電波 | 戻り時刻の目安を札に印字する。「○番前になったら戻る」というルールを掲示する |
| 停電 | タブレットはバッテリーで動く。プリンタとモニターは止まるため、紙運用に切り替える |

---

## 7. 未確認事項（次に確認すべきもの）
1. AWS End User Messaging SMSの日本宛単価（AWS公式の国別CSV）と、日本の送信者ID登録が必要かどうか
2. LINE通知メッセージとミニアプリサービスメッセージの料金、および「順番待ち・呼び出し」が送れるメッセージ種類に含まれるか
3. 弊社1アカウントで複数院へ配信することのLINE規約上の可否（LINEヤフーへの照会が必要。今回は外部連絡なしの方針のため未実施）
4. 国内SMS事業者の公式単価（SMSLINK、メディアSMS、空電プッシュ、アクリート。いずれも二次情報か問い合わせ制）
5. Amazon Connectの日本向け通話料と、国内オートコールサービスの公式単価
6. WAFの東京単価、CloudFrontの無料枠と定額プランの現行条件
7. Vega OS版Fire TVのSilkブラウザで、サイネージ表示（自動起動・長時間稼働）ができるか。SIIのプリンター価格、32型モニター価格
8. iOSで、Webアプリを開いたままの状態とロック時に、音・Wake Lock・WebSocketがどう動くか（実機検証）
