# 【2026/12/23】きのうのビットコイン

## きのうのニュース

### ⚡ Anthropic、BTC暗号アップグレード案の検証ノート公開

AI企業のAnthropicは、GitHubで暗号研究のノート集「crypto-notes」を公開しました。その中に、ビットコインの暗号アップグレード案を検証する一編が収められています。対象は、Antoine Poinsot氏ら10人がDelving Bitcoinで提案している新しい出力形式です。ふだんの支払いには楕円曲線P-521の小さな署名を使い、量子計算機への備えとして、ハッシュ関数をもとにした署名方式SHRINCSを予備の支払い経路に置く設計です。ノートは、予備経路があるだけでは決済チャネルの資金が凍結されうることや、ECC経路を止める仕掛け「Tripwire」がウォレット側の工夫で事実上任意になることを指摘し、追加のルールを提案しています。筆者欄には「Claude」と記されています。

[出典: GitHub（anthropics/crypto-notes）](https://github.com/anthropics/crypto-notes/blob/main/notes/000011-bitcoin-upgrade/README.md)

### 📈 KBW、暗号技術の不確実性理由にCoinbase格下げ

米証券会社KBWは、Coinbase（COIN）の投資判断を「アウトパフォーム」から「マーケットパフォーム」に引き下げました。目標株価も221ドルから104ドルへ、半分以下に下げています。理由は「暗号技術をめぐる不確実性」で、ビットコインが2027年を迎えるにあたっての懸念とされています。同じタイミングでBullishは格上げし、BitGoの目標株価は7ドルから4ドルに引き下げました。業績や相場ではなく、暗号技術そのものの不確実性を格下げの理由に挙げた点が目を引きます。ビットコインの基盤技術をめぐるリスクが、関連する上場企業の評価にも影響し始めたことを示す動きとして注目されます。

[出典: Bitcoin Magazine](https://bitcoinmagazine.com/news/kbw-downgrades-coinbase-coin-on)

### 📈 Coinbase CEO、大半のトークンは投機と認める

TFTCは、CoinbaseのCEOが「暗号資産トークンの大半は雑音と投機にすぎなかった」と述べたことを取り上げ、「大きな道しるべだ」と評価しました。ビットコイナーは10年以上前から、ビットコイン以外の多くのトークンは投機の産物にすぎないと言い続けてきました。記事は、その主張を大手交換業者のトップが事実上認めた形だとみています。記事のURLにもあるように、TFTCはこの発言を「カジノこそが問題だったと認めたもの」と受け止めています。業界の中心にいる経営者自身がトークン市場の実態をこう認めたことで、ビットコインとそれ以外の暗号資産を分けて考える見方が、今後さらに広がるかが注目されます。

[出典: TFTC](https://www.tftc.io/coinbase-admitted-the-casino-was-the-problem)

### 🇺🇸 Stripe傘下Bridge、OCCから信託銀行の最終承認

Stripe傘下のBridgeが設立するBridge National Trust Bankが、米通貨監督庁（OCC）から最終承認を受けました。これにより、ドルを裏付けとするステーブルコインの発行と、顧客資産を預かるカストディ型ウォレットの提供が認められます。Bridgeは今後、ステーブルコインの発行業務をこの銀行に移す計画です。大手決済企業の子会社が国法銀行の枠組みでステーブルコインを発行する道が開けたのは、米国の暗号資産規制が銀行制度に組み込まれつつあることを示す出来事です。今後、他の事業者が同じように銀行免許を取りにいくかどうかも注目点となります。

[出典: Bitcoin Magazine](https://bitcoinmagazine.com/news/stripes-bridge-wins-final-occ-approval-for-national-trust-bank-to-issue-stablecoins)

### 🏦 Galaxy、BitGoへ1億ドル支払い命令 買収破棄で

米デラウェア州の裁判所は、Galaxy Digitalが2022年にビットコインのカストディ企業BitGoの買収（総額12億ドル）を打ち切ったことを契約違反と認めました。そのうえで、Galaxyに契約解除料と利息を合わせた約1億ドルをBitGoへ支払うよう命じました。判決では、両社が買収条件を再交渉していた間に、GalaxyがSECから受け取った執行関連の書簡をBitGoに隠していたことも認定されています。機関投資家向けインフラを担う大手2社の争いに決着がつき、BitGoには大きな資金が入ります。また、M&A交渉で規制当局とのやり取りを開示しなかったことが厳しく問われた事例としても注目されます。

[出典: Decrypt](https://decrypt.co/385602/galaxy-must-pay-bitgo-100m-for-scrapping-1-2b-crypto-merger-judge-rules)

### 🏢 韓国Bitmax、保有551.5BTCを全量売却へ

韓国の上場企業Bitmaxは、保有している551.5BTCをすべて売却し、2577万USDTに換える計画を発表しました。売却は12月31日までに行う予定です。発表を受けて、同社の株価は火曜日に29.98％上がり、値幅制限の上限（ストップ高）に達しました。ビットコインを財務資産として持つ企業が保有分をすべて手放すのは目立つ動きで、市場がそれを好感して株価が急騰した点も特徴的です。企業がビットコインを持ち続けることに対して、株式市場の評価が分かれ始めている可能性を示す事例といえます。

[出典: Bitcoin Magazine](https://bitcoinmagazine.com/news/south-korean-bitmax-plans-to-sell-all)

### ⚡ 量子破りに備える休眠型緊急ルール「BQP」提案

開発者向け掲示板Delving Bitcoinで「Bitcoin Quantum Parachute（BQP）」という提案が公開されました。ビットコイン自身の耐量子アップグレードが終わる前に、現在の署名方式が破られたと判明した場合に、長く動いていないコインをどう扱うかを定める緊急時のルールです。ルールはあらかじめ書いておき、その事態が実際に起きない限りは無効のまま眠らせておくという設計になっています。提案者は、進行中の耐量子化の取り組みと競合するものではないとしています。量子計算機によるリスクが現実になった場合の「最後の備え」を前もって合意しておけるかどうかが、議論の焦点になります。

[出典: Delving Bitcoin](https://delvingbitcoin.org/t/bitcoin-quantum-parachute-bqp-a-dormant-emergency-plan-for-the-quantum-transition/3958)

### ⚡ P2MR移行に要するブロック空間の下限を厳密算出

Delving Bitcoinに、量子攻撃にさらされやすいメインネット上の出力を、BIP-360で提案されている新しい出力形式P2MRへ移す場合の試算が投稿されました。2026年8月4日（UTC）時点のブロック961,000のUTXOセットをもとに、移行を終えるまでにかかる最短時間をブロック単位で正確に計算しています。示された数字は、手数料がすべて肩代わりされ、ブロック空間の10％を移行に使えるという最も楽観的な前提での最短値です。耐量子化をめぐる議論は設計の話に偏りがちでしたが、移行にどれだけの時間と容量が必要かを実際のデータで示した点に意義があります。

[出典: Delving Bitcoin](https://delvingbitcoin.org/t/exact-blockspace-lower-bounds-for-mainnet-p2mr-migration-block-961-000-census/3951)
