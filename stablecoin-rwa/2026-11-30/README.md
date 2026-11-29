# 【2026/11/30】今週のステーブルコイン & RWA

## 今週のニュース

### 🪙 Spark、spUSDTを独立のDiamond PAUへ移管を提案

Sky のガバナンスフォーラムに、2026年12月3日のスペル（オンチェーンで実行される変更の束）に向けた Spark の変更案が出ました。対象は Ethereum・Arbitrum・X Layer・Base の4チェーンで、全部で7項目あります。最も大きいのは、Ethereum 上の貯蓄商品 Spark Savings USDT（spUSDT）を Spark Liquidity Layer から切り離し、専用の Diamond PAU（並列配分ユニット）へ移す案です。移管後の spUSDT は、Spark Liquidity Layer が持つ sUSDS と、USDS/USDT のスワップを裏付けにします。つまり、USDT を預けた人の資金が最終的にどの資産で支えられ、どこで管理されるのかが変わります。同じ週には、SwapAssetFacet を Core Beacon に登録し、Spark の DPAU のレート上限をスペルを待たずに調整できるようにする技術スコープも出ています。配分の単位を分け、権限を細かく切っていく流れの一部と読めます。採否は12月3日のスペルで決まります。

[出典: Sky Governance](https://forum.skyeco.com/t/december-3-2026-proposed-changes-to-spark-for-upcoming-spell/28472)

### 🏗️ Aave、Coinbaseトークン化株の担保掛目を引き下げへ

Aave のガバナンスフォーラムに、Coinbase が発行するトークン化株の担保掛目（collateral factor）を見直す ARFC（Aave Request for Final Comment）が提出されました。対象は Base 上の Aave V4 Equities Hub に上場している8銘柄で、現行の掛目算定手法を最新の市場データに当て直す内容です。提案によると、上場銘柄の多くは2026年初めから値動きが大きくなっており、8銘柄中6銘柄で掛目が下がります。METAc と TSLAc は現在の水準を保ちます。掛目は、担保1ドルあたりいくらまで借りられるかを決める数字です。これが下がると、同じ株を預けても借りられる額が減ります。トークン化株は、オンチェーンで持てるだけでなく、融資の担保として使える点が利点とされてきました。今回の提案は、その担保価値が株式市場の実際の変動に合わせて機械的に見直されることを示しています。暗号資産と同じ手法で株式のリスクを測る運用が始まっていると言えます。次の段階はスナップショット投票で、可決されれば掛目が変更されます。

[出典: Aave Governance](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482)

### 🏗️ Ondoのトークン化株、Tangemのハードウェア財布に対応

Ondo Finance は、ハードウェアウォレットの Tangem が Ondo Stocks と Intelligent Portfolios の注目パートナーとして対応を始めたと発表しました。Ondo は Tangem を、世界で最も急速に伸びているハードウェアウォレットの一つと紹介しています。これまでトークン化株は、取引所やアプリの中で持つ使い方が中心でした。今回の対応で、利用者は自分で鍵を管理するハードウェアウォレットにトークン化株とポートフォリオ商品を置けるようになります。オンチェーンの請求権を本人が直接持てることはトークン化の利点とされてきましたが、それを日常の保管手段に落とし込む一歩です。

[出典: Ondo Finance](https://ondo.finance/blog/ondo-assets-live-on-tangem)

### 💳 Deel、契約者向けにステーブルコイン決済カード

国際的な給与・人事サービスの Deel が Deel Card の提供を始めたと、Tempo が発表しました。カードの発行基盤は Stripe Issuing で、26の市場の対象契約者が、手元の DLUSD 残高を Visa が使える店ならどこでも使えます。DLUSD の残高は、Deel が運営する非公開のブロックチェーン「Zone」に置かれています。Zone は Tempo とつながっています。海外の契約者に報酬をステーブルコインで払う仕組みは、これまでも受け取りの手段としては広がっていました。ただ、日常の支払いに使うには法定通貨へ換える手間が残っていました。今回の仕組みでは、受け取った残高をそのままカード網で使えるので、その段差がなくなります。事業者が自前の非公開チェーンに残高を持ち、決済チェーンの Tempo と既存のカード網を経由して外へ出す、という組み方も示されました。給与サービスがステーブルコインの発行と支出の両方を自社の製品に組み込んだ例になります。

[出典: Tempo](https://tempo.xyz/blog/deel-card-stablecoin-spending-for-contractors/)

### 💳 Visa CLI、TempoでAIエージェント決済に本人確認

Visa がエージェント向けに出したコマンドライン型のウォレット「Visa CLI」が、決済チェーンの Tempo で使えるようになりました。Visa CLI は、機械どうしの支払いの規格 Machine Payments Protocol（MPP）と、Visa の Trusted Agent Protocol（TAP）を組み合わせています。これにより、サービスを提供する側は、支払ってくるエージェントが検証済みかどうかを確かめたうえで受け付けられます。AI エージェントが自分で支払う仕組みでは、相手が誰の代理で動いているのか、信頼してよいのかが分からないことが課題でした。今回の組み合わせは、その確認を Visa の仕組みに任せ、支払いそのものは Tempo 上で済ませる形です。カード網を運営してきた事業者が、ステーブルコインの決済チェーン上でエージェント決済の本人確認を担う構図になります。

[出典: Tempo](https://tempo.xyz/blog/visa-cli-brings-verified-agents-to-mpp-with-trusted-agent-protocol/)

### 🏢 Tether、アルゼンチンのフィンテックLemonに出資

Tether は2026年11月25日、アルゼンチンのデジタル資産フィンテック Lemon に出資したと発表しました。目的は、中南米で USD₮ と、金を裏付けにした XAU₮ の使い道を広げることです。Tether は出資を通じて、Lemon がデジタル資産を使った金融商品を開発するのを支援します。発表では、従来より低いコストと滑らかな利用体験を目指すとしています。発行体が流通の担い手に直接出資する形なので、自社のステーブルコインが現地の利用者に届く経路を自分で押さえにいく動きと読めます。ドル建てのステーブルコインと金の裏付けトークンを並べている点も特徴です。出資額や持ち分の比率は発表の要約には書かれていません。

[出典: Tether](https://tether.io/news/tether-invests-in-argentine-fintech-company-lemon-to-expand-digital-asset-use-cases-across-latin-america/)

### 🏛️ ECB、トークン標準化のための「参照モデル」を公表

欧州中央銀行（ECB）が「Introduction to the ECB Token Reference Model」という文書を公表しました。副題は「標準化の議論のための枠組み（a framework for standardisation discussions）」です。同じ11月には、ECB・ESMA・欧州委員会の3者が European Tokenisation Standards Group（ETSG）の立ち上げを発表しています。Ledger Insights によると、ETSG はトークン化の分野で目立つ断片化を、共通の標準で解消することを狙っています。参加の締め切りは11月27日で、標準は2028年初めまでにまとめる計画です。この時期は、ECB の Appia 構想の設計図が出る予定と重なります。ECB はすでに DLT 決済の仕組み Pontes を始めており、Appia の工程表の最初の柱も標準と資産の相互運用です。参照モデルの文書そのものの中身はここでは確かめられていませんが、当局がトークンの分類や記述の共通の土台を示し、業界の標準づくりに臨む構図ははっきりしています。

[出典: ECB 刊行物](https://www.ecb.europa.eu//pub/pdf/other/ecb.introproposalTRM2026.en.pdf) ・ [参考: ledgerinsights.com](https://www.ledgerinsights.com/ecb-esma-eu-commission-open-tokenization-standards-working-group-to-industry/)
