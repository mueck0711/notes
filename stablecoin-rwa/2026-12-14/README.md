# 【2026/12/14】今週のステーブルコイン & RWA

## 今週のニュース

### 🏛️ 英FCAと英中銀、ホールセール市場のトークン化工程表

英国の金融行動監視機構（FCA）とイングランド銀行が、ホールセール市場のトークン化に向けた工程表を公表しました。5月に出した共同ビジョンを受けたもので、FCA・イングランド銀行・健全性規制機構（PRA）の3者による18の約束で構成されます。対象は担保と健全性上の扱い、顧客資産の保全、業務の強靭性、トークン化された決済です。期限も付いていて、トークン化証券の発行・決済の恒久制度は2028年半ば、イングランド銀行のライブの同期決済サービスは2028年の開始を予定しています。FCA は特定の暗号資産の保全規則について2027年上半期に協議文書を出す予定で、それまでは既存の CASS 6 の保管規則で審査します。並行して、トークン化した金をホールセールの担保に使う検討（9月に意見募集）や、清算機関がトークン化担保を受け入れるための協議も進んでいます。英国経済への効果は、2035年までに年最大330億ポンドという試算が示されています。

[出典: Bank of England](https://www.bankofengland.co.uk/news/2026/december/fca-and-bank-of-england-set-out-path-to-tranform-uk-wholesale-markets-through-tokenisation) ・ [参考: fca.org.uk](https://fca.org.uk/news/press-releases/fca-bank-england-transform-uk-wholesale-markets-tokenisation)

### 🏗️ Ondo と Cboe、上場株・ETF のトークン化で覚書

Ondo Finance と Cboe Global Markets が12月9日、トークン化証券の検討で覚書を結びました。柱は2つあります。1つは、Cboe に上場・売買される株式と ETF を、ETF の発行体と組んで Ondo のプラットフォーム上でトークン化し、米国外の適格投資家に出すことです。Cboe は、上場証券をオンチェーンに載せる前に発行体の承認を取るとしています。もう1つは、米国内にトークン化株の取引所を設ける実現可能性の評価です。ほかに、Cboe の市場データや指数をトークン化商品に使うライセンスや、原株が取引されていない時間にトークンだけが動く場合の価格とリスクの管理に、オプション・デリバティブの知見を生かすことも検討します。Ondo Stocks は11月25日時点で460超の株式・ETF を米国外向けにトークン化して扱っています。ただし今回はあくまで検討段階で、開始時期や条件は示されていません。実際の商品化には正式な契約、当局の承認、Cboe の上場基準を満たす必要があります。

[出典: Ondo Finance](https://ondo.finance/blog/ondo-finance-and-cboe-global-markets-collaborate) ・ [参考: theblock.co](https://theblock.co/news/business/2026-12-09-cboe-ondo-finance-tokenized-equities-etfs-mou-452638)

### 🏗️ トークン化国債 OUSG、ADGM の日中レポ試行で担保に

Ondo Finance が、アブダビ・グローバル・マーケット（ADGM）が呼びかけた業界の取り組み OASER に参加しました。OASER は、オンチェーンで行う有担保の米ドル資金調達に共通の参照金利をつくる構想で、アブダビ・ファイナンス・ウィークで立ち上がりました。最初の用途は有担保のドル貸借で、日中レポからより長い期間の取引までを試します。担保としては、トークン化した金やビットコインも将来の対象に入っています。その第1号の日中レポ取引で担保になるのが、Ondo の OUSG です。OUSG は、適格購入者に米国の短期国債と MMF への投資機会を提供するトークン化ファンドです。これまでトークン化国債は、保有して利回りを得る商品として広がってきました。今回は、資金を借りる際の担保という短期金融の基本的な機能に組み込もうとしています。ただし現段階はインフラの設計を探る段階で、オンチェーンのレポの指標が確立したわけではありません。試行の結果もまだ公表されていません。

[出典: Ondo Finance](https://ondo.finance/blog/ondo-finance-joins-adgm-oaser-initiative) ・ [参考: adgm.com](https://www.adgm.com/media/announcements/adgm-convenes-industry-initiative-to-advance-oaser-a-common-reference-for-onchain-secured-funding)

### 🪙 Aave、GHO の裏付け USDC を V4 で運用する提案

Aave のガバナンスで TokenLogic が12月11日、Aave V4 の Ethereum Core Hub に新しい USDC の GSM（GHO 安定化モジュール）を立ち上げる提案（ARFC）を出しました。GSM は、USDC などと GHO を一定の比率で交換して GHO のペッグを支える仕組みです。新しい GSM は、Core Hub の USDC TokenizationSpoke の持分（waCoreUSDC）を裏付けとして保有します。これにより、GHO の背後にある USDC が Core Hub の預け入れ金利を稼ぎ、同時に V4 Core Hub の流動性にもなります。裏付け資産がそのまま利回りの源になり、V4 の資金の厚みにも効く構成です。提案には Aave V3 側の調整も含まれていますが、候補の要約ではその中身までは読み取れません。今後は ARFC の段階で議論したうえで、オンチェーンの投票に進むことになります。

[出典: Aave Governance](https://governance.aave.com/t/arfc-launch-usdc-gsm-on-aave-v4-ethereum-core-hub/26735)

### 🪙 GHO、GSM 上限引き上げと未貸出分の焼却

Aave の GHO スチュワード（TokenLogic）が12月10日、GSM（GHO 安定化モジュール）の上限の引き上げと、未使用の GHO の焼却をまとめて提案しました。上限は Ethereum と Aave V4 Avalanche で引き上げます。Ethereum の USDT GSM は6,500万へ上がり、Ethereum の USDC GSM と Avalanche の USAT GSM も上限が広がります。狙いは、各モジュールに伸びしろを持たせることです。GSM は USDC・USDT などとの交換で GHO のペッグを支える窓口なので、上限は交換の需要を受け止められる量の天井になります。もう一方の焼却は、Prime と Horizon の市場で発行済みのまま借りられていない GHO が対象です。Horizon は Aave が実物資産向けに設けた市場です。交換の枠を広げつつ、実需の無い供給を減らすことになり、GHO の供給量と裏付けの構成が実際に動きます。

[出典: Aave Governance](https://governance.aave.com/t/gho-stewards-gsm-cap-increases-and-prime-and-horizon-gho-burn-december-2026/26728)

### 🏢 Tether、Ethena Labs への戦略投資を計画

Tether が12月8日、Ethena Labs に戦略投資する計画を発表しました。Ethena Labs は、分散型金融（DeFi）向けのインフラを構築するデジタル資産のフィンテック企業です。Tether はこの投資を、USD₮・USA₮・金連動の Tether Gold（XAU₮）を開かれた金融システムの中へ広げ、流動性を強めるための取り組みと位置づけています。最大のステーブルコイン発行体が DeFi の事業者に出資することで、自社の通貨がオンチェーンで使われる経路を押さえにいく形です。ただし発表は「計画」の段階で、候補の要約からは投資額・条件・時期は読み取れません。

[出典: Tether](https://tether.io/news/tether-announces-planned-strategic-investment-in-ethena-labs-to-expand-digital-asset-liquidity-across-decentralized-finance/)

### 💳 Wealthsimple、加ドル建て CADD の既定網に Tempo

決済向けブロックチェーンの Tempo がカナダへ広がりました。Wealthsimple が、カナダドル建てステーブルコイン CADD の送金で使う既定のネットワークに Tempo を採用したためです。Wealthsimple は、CADD を提供する初めての規制下の金融機関です。CADD を送る利用者は、特に何も選ばなくても Tempo 上で送金することになります。ステーブルコインの決済網は米ドル建てが中心でしたが、規制下の金融機関を通じて、他の法定通貨建ての送金にも決済特化のチェーンが使われ始めました。

[出典: Tempo](https://tempo.xyz/blog/wealthsimple-makes-tempo-the-default-network-for-cadd/)

### 🔗 Tempo Zones、銀行の私的台帳と公開チェーン決済を接続

Tempo が、規制対応の連載で Tempo Zones を取り上げました。銀行やカストディアンは顧客の残高と支払いを私的な台帳に置いたまま、他の金融機関との決済だけを Tempo のメインネットで行えます。決済は24時間動き、日々の締め時刻も、事前に資金を置いておく口座も要りません。金融機関がステーブルコインの決済網を使うには、顧客の残高や取引を公開チェーンにそのまま載せられないことが壁になってきました。Zones は、顧客ごとの記帳を私的な台帳に、機関どうしの決済を公開チェーンにと役割を分けて、この壁に応えるものです。同じ連載では、公開チェーンでは送金を止めたり隔離したりできないという問題について、受け取り側の方針（Receive Policies）で銀行の仮受金勘定に当たる機能をプロトコルに組み込む設計も示されています。

[出典: Tempo](https://tempo.xyz/blog/private-ledgers/)
