# A17 / D10a: 自己成就予言・期待効果・Pygmalion —「引き寄せ」の心理学的本体

担当: D10a（自己成就予言 / 期待効果 / Pygmalion / self-efficacy）
作成日: 2026-08-28

---

## ⚠️ 最重要: 本レポートの検証ステータス（先に読むこと）

**本セッションでは原論文の一次確認が物理的に不可能だった。**

| 項目 | 状態 |
|---|---|
| WebSearch | **使用不可** — セッションの検索予算を使い切った（200/200 calls）|
| WebFetch | **使用不可** — 組織のegressポリシーにより全ドメインがCONNECT 403でブロック |
| 試行して遮断されたドメイン | `doi.org`, `api.crossref.org`, `api.openalex.org`, `pubmed.ncbi.nlm.nih.gov`, `journals.sagepub.com`, `www.semanticscholar.org`, `en.wikipedia.org` |
| curl直叩き | `curl: (56) CONNECT tunnel failed, response 403` |

`/root/.ccr/README.md` の指示（403は迂回せず報告する）に従い、迂回は試みていない。

したがって本レポートの記述は **すべてモデル内部知識（training knowledge）由来であり、ブリーフ R6「原論文まで確認」を満たしていない。**
ブリーフ R4（存在しないDOI・数値を生成しない）を守るため、以下の三段階タグを全項目に付す。

- **【要検証-高】** … ランドマーク論文の書誌情報レベル。存在・著者・誌名・年について高い確信があるが、本セッション未確認。
- **【要検証-中】** … 数値（effect size 等）を概ね記憶しているが、小数点以下・CI・k・N は誤りうる。**引用時は必ず原典に当たること。**
- **【確認できず】** … 記憶が不確実。**Phase 2 で確認するまで本文・CSVに数値を書いてはならない。**

**Phase 2 への申し送り: 本レポートの数値は「確認待ちの候補値」であって確定値ではない。§9 の検証TODOリストを消化してから 11章／evidence_database.csv に転記すること。**

---

## 1. 概要

### 1.1 このドメインが「引き寄せ」議論で持つ位置

D10a は、「思ったことが現実になる」という主張のうち **超常的経路をまったく必要としない部分** を扱う。
自己成就予言（self-fulfilling prophecy, SFP）と期待効果（expectancy effects）は、
「信念 → 本人と周囲の行動 → 結果」という **完全に古典的・物理的な因果経路** で作動する。

ブリーフ R10 の適用: 本ドメインで何が実証されようと、それは
**「引き寄せを信じると結果が変わりうる」の証拠であって、「宇宙・量子が願望に反応する」の証拠には一切ならない。**
むしろ本ドメインの知見は、超常経路を仮定せずに「引き寄せ体験」を説明しうる **対抗仮説（alternative explanation）** の主要供給源である。

### 1.2 本ドメインの結論（先出し）

1. **自己成就予言は実在する。** これは主流心理学で確立した現象であり、否定は誤り（L4–L5, 分類A）。
2. **しかしその大きさは小さい。** 教師期待効果で典型的に r ≈ .1–.2（分散の1–4%程度）。「期待が現実を作る」レベルではない。
3. **期待効果は通常、累積せず時間とともに減衰する**（Smith, Jussim & Eccles 1999）。「信じ続ければ雪だるま式に大きくなる」は支持されない。
4. **期待と結果の相関の大部分は「期待効果」ではなく「期待の正確さ（accuracy）」で説明される**（Jussim & Harber 2005; Jussim 2012）。これは引き寄せ論にとって最も痛い知見である。
5. **例外的に効果が大きくなる条件は存在する**（低学力層、スティグマ化された集団、期待の信憑性が高い導入条件）。ただし「大きい」といっても d ≈ .3–.6 程度で、劇的ではない。
6. **実験者期待効果（experimenter expectancy）は方法論的に極めて重要**であり、psi 研究（D5–D9）の結果を評価する際の第一級の対抗仮説になる。
7. **self-efficacy と成果の相関は堅牢だが、因果の向きは片側通行ではない。** 個人内（within-person）分析では「過去の成績 → 自己効力感」の方が強く、自己効力感の上昇がむしろ努力を減らす場合がある（Vancouver ら）。

---

## 2. 主要研究

### 2.1 概念の起源 — Merton 1948

| 項目 | 内容 |
|---|---|
| 文献 | Merton, R. K. (1948). "The Self-Fulfilling Prophecy." *The Antioch Review*, 8(2), 193–210. 【要検証-高】 |
| DOI | 10.2307/4609267 【要検証-中：JSTOR由来DOIの番号は未確認】 |
| 査読 | 学術誌掲載だが現代的な査読とは異なる（1948年の総合誌） |
| デザイン | 理論論文。実証データなし |
| effect size | 該当なし |

**中身:**
- 定義（趣旨）: 自己成就予言とは、**はじめは「誤った」状況定義**であり、その定義が新たな行動を呼び起こし、その行動が当初は誤りだった観念を**真にしてしまう**過程。【要検証-中：正確な原文引用は未確認。原文の逐語引用は Phase 2 で確認するまで使用禁止】
- 基礎: Thomas theorem（W. I. Thomas & D. S. Thomas, 1928, *The Child in America*）「人が状況を real と定義すれば、その帰結において real である」【要検証-高】
- 中心例: 架空の Last National Bank（Cartwright Millingville）の取り付け騒ぎ。「銀行が危ない」という誤った噂 → 預金者の一斉引き出し → 実際に破綻。
- Merton の応用: 人種・民族差別、労働組合からの黒人排除。「黒人はスト破りをする」という偏見 → 組合排除 → 排除された黒人が非組合労働に就く → 偏見が「確認」される。
- **重要な注意**: Merton の原概念は **「誤った信念」が出発点**であることを要件としている。つまり **正しい期待が正しい結果を生むのは SFP ではない**。これは §4 の accuracy 問題に直結する決定的な定義上の論点であり、後年の引き寄せ言説はここを完全に無視している。

**「引き寄せ」への含意（重要）:** Merton の SFP は個人の願望実現の話ではなく、**社会構造レベルの信念-制度ループ**の話である。銀行取り付け・差別の再生産という「悪循環」が原型であり、「望むものが手に入る」機構ではない。この誤流用は D2/D3 章で明記すべき。

---

### 2.2 Pygmalion 原研究 — Rosenthal & Jacobson 1968

| 項目 | 内容 |
|---|---|
| 主著 | Rosenthal, R., & Jacobson, L. (1968). *Pygmalion in the Classroom: Teacher Expectation and Pupils' Intellectual Development.* New York: Holt, Rinehart & Winston. 【要検証-高】 |
| 先行短報 | Rosenthal, R., & Jacobson, L. (1966). "Teachers' expectancies: Determinants of pupils' IQ gains." *Psychological Reports*, 19(1), 115–118. 【要検証-中】 |
| 同名論文 | Rosenthal, R., & Jacobson, L. (1968). "Pygmalion in the classroom." *The Urban Review*, 3(1), 16–20. DOI 10.1007/BF02322211 【要検証-中】 |
| N | Oak School（南サンフランシスコの公立小）全校児童。18学級（1–6年、各学年3学級）。分析対象児童数は **【確認できず】**（約320–650名の範囲で記憶が割れる。原典で確認要） |
| デザイン | 学級内無作為割当。事前に TOGA（Flanagan *Tests of General Ability*）を実施し、**"Harvard Test of Inflected Acquisition"**「知的開花（intellectual blooming）を予測するテスト」と偽って教師に説明。各学級で **約20%** の児童を**無作為に**「開花予定者(bloomers)」として教師に告知。1学期後・1年後・2年後に再テスト |
| 主結果 | 1年後、実験群の総IQ利得が対照群を **約4ポイント** 上回った（実験群 ≈ +12点 vs 対照群 ≈ +8点）【要検証-中：12.22 / 8.42 という具体値を記憶しているが未確認】 |
| 学年差 | 効果は **1・2年生に集中**。1年生で約15ポイント差、2年生で約10ポイント差。**3–6年生では有意差なし** 【要検証-中】 |
| effect size | 原著は effect size を報告していない（1968年当時の慣行）。後年 Raudenbush 1984 等が d に換算 |
| p-value / CI | **【確認できず】** — 原典の該当表を確認すること |
| preregistration | なし（時代的に概念自体が存在しない） |

**なぜ影響力が巨大だったか:** 「教師の期待だけで児童のIQが上がる」という主張は、教育政策・組織行動論・自己啓発の全域に波及した。今日の「引き寄せ」言説が持ち出す「科学的根拠」の筆頭がこれである。

---

### 2.3 Pygmalion への方法論的批判（これが決定的に重要）

#### (a) Thorndike 1968 の書評

| 項目 | 内容 |
|---|---|
| 文献 | Thorndike, R. L. (1968). Review of *Pygmalion in the Classroom*. *American Educational Research Journal*, 5(4), 708–711. 【要検証-高】 |
| 続報 | Thorndike, R. L. (1969). "But you have to know how to tell time." *American Educational Research Journal*, 6(4), 692. 【要検証-中】 |

**批判の核心:**
1. **測定用具が不適切。** TOGA の reasoning 下位検査を、読字がまだできない1年生に事前実施している。その結果、**学級平均の reasoning IQ が 30〜60 台**という、知的障害域どころかテストの床（floor）を割る無意味な値になっている学級が複数あった。【要検証-中：具体的な学級平均値は原典で確認要】
2. **したがって「IQ の伸び」は平均への回帰（regression to the mean）の産物**でありうる。無意味に低い事前値から測れば、誰でも「伸びる」。
3. Thorndike の有名な結語（趣旨）: この研究は技術的に欠陥がありすぎ、原著者の目を離れて世に出たこと自体が遺憾である。【要検証-中：逐語引用は原典確認まで使用禁止。趣旨は確実】

#### (b) Elashoff & Snow 1971 の再分析

| 項目 | 内容 |
|---|---|
| 文献 | Elashoff, J. D., & Snow, R. E. (1971). *Pygmalion Reconsidered: A Case Study in Statistical Inference — Reconsideration of the Rosenthal-Jacobson Data on Teacher Expectancy.* Worthington, OH: Charles A. Jones. 【要検証-高】 |
| 先行 | Snow, R. E. (1969). "Unfinished Pygmalion." *Contemporary Psychology*, 14(4), 197–199. 【要検証-中】 |

**再分析の結論（趣旨）:**
1. 全体効果は頑健でない。統制のしかた・分析単位（児童 vs 学級）の選択によって結果が変わる。
2. **効果は 1・2年生の、しかも極少数の外れ値児童によって駆動されている。** 数名の異常に大きなIQ上昇を除くと効果はほぼ消える。
3. 多重比較（学年 × 追跡時点 × 下位尺度）の統制がない。
4. 分析単位の誤り：無作為化は児童レベルだが教師の期待は学級レベルで働くはずで、統計モデルが対応していない。

【要検証-中：上記は Elashoff & Snow の主要論点として広く引用されるものだが、逐語的主張は原典で確認要】

#### (c) 直接追試の失敗

- Claiborn, W. L. (1969). "Expectancy effects in the classroom: A failure to replicate." *Journal of Educational Psychology*, 60(5), 377–383. 【要検証-中】DOI 10.1037/h0027997 【確認できず】
- Fleming, E. S., & Anttonen, R. G. (1971). *Monographs of the Society for Research in Child Development* での大規模研究 — 期待操作の効果を支持せず。【要検証-中／詳細は確認できず】
- José, J., & Cody, J. J. (1971). *American Educational Research Journal* — 追試失敗。【確認できず】

**評価:** Pygmalion 原研究は **今日の基準では方法論的に信用できない**。ただし「Pygmalion がダメ = 期待効果が存在しない」ではない。より良い研究群が別に存在する（次節）。ここを混同しないことがブリーフ R11 の要請である。

---

### 2.4 メタ分析 (1) — Rosenthal & Rubin 1978（345研究）

| 項目 | 内容 |
|---|---|
| 文献 | Rosenthal, R., & Rubin, D. B. (1978). "Interpersonal expectancy effects: the first 345 studies." *Behavioral and Brain Sciences*, 1(3), 377–386（オープン・ピアコメンタリ付き）【要検証-高】 |
| DOI | 10.1017/S0140525X00075506 【要検証-中：末尾番号は未確認】 |
| k | 345研究 |
| 分野区分 | 8領域に分類（反応時間、インクブロット、動物学習、実験室面接、精神物理判断、学習と能力、対人認知、日常場面）【要検証-中】 |
| 全体 effect size | **【確認できず】** — d ≈ 0.7 前後という値を記憶しているが確信が持てない。**Phase 2 で必ず原典確認。未確認のまま数値を書かないこと** |
| 有意率 | 全研究の約1/3 が有意（偶然期待値5%に対して）という要約を記憶【要検証-中】 |
| 領域差 | **極めて重要**: 効果量は領域で大きく異なり、動物学習・反応時間で大きく、**「学習と能力（＝教室の期待効果）」では小さい**。全体平均を教室に当てはめるのは誤り 【要検証-中】 |
| publication bias | Rosenthal は fail-safe N（file drawer N）で頑健性を主張。ただし fail-safe N は今日では publication bias 指標として不適切とされる（Becker 2005 等の批判）【要検証-中】 |

**批判点（ブリーフ §7 チェック）:**
- fail-safe N は「欠落研究の効果量が厳密にゼロ」を仮定するため過度に楽観的。現代の PET-PEESE / selection model による再評価は **【確認できず】**。
- BBS 形式ゆえ、同号に多数の批判コメンタリが付いている。Phase 2 でコメンタリ側も確認すべき。

#### 媒介メカニズムのメタ分析（付随して重要）
- Harris, M. J., & Rosenthal, R. (1985). "Mediation of interpersonal expectancy effects: 31 meta-analyses." *Psychological Bulletin*, 97(3), 363–386. DOI 10.1037/0033-2909.97.3.363 【要検証-中】
- 4因子理論: **climate（情緒的雰囲気）/ feedback / input（教える量・難度）/ output（応答機会）**。期待 → 教師行動 の各リンクで概ね r ≈ .2 前後。【要検証-中：具体値は確認できず】
- これは §8 の「リンクごとの証拠強度」で使う。

---

### 2.5 メタ分析 (2) — Raudenbush 1984【本ドメイン最重要】

| 項目 | 内容 |
|---|---|
| 文献 | Raudenbush, S. W. (1984). "Magnitude of teacher expectancy effects on pupil IQ as a function of the credibility of expectancy induction: A synthesis of findings from 18 experiments." *Journal of Educational Psychology*, 76(1), 85–97. 【要検証-高】 |
| DOI | 10.1037/0022-0663.76.1.85 【要検証-中：APAのDOI規則(ISSN.巻.号.開始頁)から導出。書誌が正しければ正しい】 |
| k | 18の**実験**（相関研究ではない） |
| デザイン | メタ分析。従属変数は **IQ**（学業成績ではない） |
| 全体 effect size | 加重平均 **d ≈ 0.11** 【要検証-中】 — すなわち **全体としてはほぼ無視できる** |
| **調整変数（核心）** | **期待操作の前に教師が生徒をどれだけ知っていたか（prior contact）** |
| 事前接触なし／2週間未満 | **d ≈ 0.32** 【要検証-中】 |
| 事前接触2週間以上 | **d ≈ 0.00（実質ゼロ）** 【要検証-中】 |
| CI | **【確認できず】** — 原典で必ず確認 |

**解釈（これが引き寄せ論に対する最も重要な反証の一つ）:**

教師期待効果は、**教師が生徒について何も知らないときにだけ**生じる。
実生活で教師（あるいは上司・親・友人）が対象者を数週間でも観察すれば、**外から植え付けられた期待は実際の観察に上書きされ、効果は消える。**

言い換えれば、**期待効果が働くのは「情報の真空」においてのみ**である。
「強く期待し続ければ他者の反応が変わり現実が動く」という引き寄せ的モデルは、**まさにこの調整変数によって否定される**。現実場面では他者はあなたを実際に観察しており、期待は現実に負ける。

**注意:** Raudenbush は「期待効果は存在しない」とは言っていない。**存在するが、条件が非常に限定的**、が正確な要約である（R11: absence of evidence の誤用に注意）。

---

### 2.6 現代の到達点 — Jussim & Harber 2005 / Jussim 2012

| 項目 | 内容 |
|---|---|
| 文献 | Jussim, L., & Harber, K. D. (2005). "Teacher Expectations and Self-Fulfilling Prophecies: Knowns and Unknowns, Resolved and Unresolved Controversies." *Personality and Social Psychology Review*, 9(2), 131–155. 【要検証-高】 |
| DOI | 10.1207/s15327957pspr0902_3 【要検証-中】 |
| 種別 | 統合レビュー（narrative + 定量的総括）。査読あり |
| 単著書 | Jussim, L. (2012). *Social Perception and Social Reality: Why Accuracy Dominates Bias and Self-Fulfilling Prophecy.* Oxford University Press. 【要検証-高】DOI 10.1093/acprof:oso/9780195366600.001.0001 【要検証-中】 |

**Jussim & Harber の6つの結論（趣旨・順序は記憶に基づく整理）【要検証-中】:**

1. **教室の自己成就予言は実在する（Resolved）。** Rosenthal & Jacobson が方法論的に弱かったことは、SFP の非存在を意味しない。より良い実験・自然観察研究で SFP は繰り返し検出されている。
2. **しかし効果は典型的に小さい。** 標準化係数／相関で **r ≈ .1–.2**。分散説明率にすると **1–4%程度**。
3. **効果は通常、累積しない（dissipate する）。** 学年をまたいで積み上がり巨大化する、という「雪だるまモデル」は支持されない。
4. **教師期待が生徒の成績を予測するのは、主として期待が「正確」だからである（accuracy > self-fulfilling prophecy）。** 期待-成績相関の大部分は、教師が生徒の実力を正しく見抜いていることの反映であって、期待が成績を作ったからではない。
5. **強力な SFP は、特定条件で選択的に生じうる** — 特にスティグマ化された社会集団の生徒、低学力の生徒。
6. **未解決問題**: 累積/減衰の一般法則、集団差への寄与の大きさ、自然場面での長期効果。

**関連する原研究（Jussim らの自然観察研究）:**
- Jussim, L., & Eccles, J. S. (1992). "Teacher expectations II: Construction and reflection of student achievement." *JPSP*, 63(6), 947–961. DOI 10.1037/0022-3514.63.6.947 【要検証-中】。ミシガン州の6年生数学クラス、N ≈ 1,700 前後【要検証-中／正確なNは確認できず】。教師知覚 → 将来成績の予測力の大半は accuracy、SFP 由来の標準化βは **概ね .1–.2**【要検証-中】。
- Jussim, L., Eccles, J., & Madon, S. (1996). "Social perception, social stereotypes, and teacher expectations: Accuracy and the quest for the powerful self-fulfilling prophecy." *Advances in Experimental Social Psychology*, 28, 281–388. 【要検証-中】
- Madon, S., Jussim, L., & Eccles, J. (1997). "In search of the powerful self-fulfilling prophecy." *JPSP*, 72(4), 791–809. DOI 10.1037/0022-3514.72.4.791 【要検証-中】 — **低学力生徒で SFP がより強い**（高期待は低学力層により効く）。
- Smith, A. E., Jussim, L., & Eccles, J. (1999). "Do self-fulfilling prophecies accumulate, dissipate, or remain stable over time?" *JPSP*, 77(3), 548–565. DOI 10.1037/0022-3514.77.3.548 【要検証-中】 — 結論は **dissipate（減衰）**。

**「効果はあるが控えめ」という結論の正確な表現（本レポートの推奨文言）:**

> 教師の期待は生徒の成績に因果的影響を与える。しかしその影響は小さく（相関にして .1–.2 程度）、多くの場合時間とともに減衰し、累積しない。教師期待と成績の観察される相関の大部分は、期待効果ではなく、教師の期待が生徒の実力を正確に反映していることによる。

---

### 2.7 実験者期待効果（experimenter expectancy）— psi 評価に直結

| 項目 | 内容 |
|---|---|
| 主著 | Rosenthal, R. (1966). *Experimenter Effects in Behavioral Research.* New York: Appleton-Century-Crofts.（1976 拡張版, Irvington）【要検証-高】 |
| 原型実験 | Rosenthal, R., & Fode, K. L. (1963). "The effect of experimenter bias on the performance of the albino rat." *Behavioral Science*, 8(3), 183–189. 【要検証-高】 |
| 理論論文 | Rosenthal, R. (1963). "On the social psychology of the psychological experiment." *American Scientist*, 51, 268–283. 【要検証-中】 |

**Rosenthal & Fode 1963 の内容:** 学生実験者に、遺伝的に同一のラットを「maze-bright（迷路が得意な系統）」「maze-dull」と偽って割り当てた。すると「bright」群のラットの方が実際に成績が良かった。実験者の取り扱い（丁寧さ、接触量）の差が媒介と解釈された。【要検証-中：数値は確認できず】

**Clever Hans（賢いハンス）— 1907/1911**
- Pfungst, O. (1907, 独) / (1911, 英訳) *Clever Hans (The Horse of Mr. von Osten): A Contribution to Experimental Animal and Human Psychology.* 【要検証-高】
- Wilhelm von Osten の馬ハンスは計算・綴りができるとされたが、Pfungst は **質問者が答えを知らない場合、または馬から見えない場合に正答率が崩壊する**ことを示した。馬は質問者の無意識的な姿勢・頭部の微小動作を読んでいた。
- **これが二重盲検（double-blind）の必要性の原点**であり、「意図・期待が結果に反映される」現象の **既知の物理的（感覚的）経路** による説明の原型である。

**批判側:**
- Barber, T. X., & Silver, M. J. (1968). "Fact, fiction, and the experimenter bias effect." *Psychological Bulletin*, 70(6, Pt. 2), 1–29. 【要検証-中】 — Rosenthal の研究群を精査し、**有意な効果を示したのは一部にすぎず、データ解析上の問題（多重比較、分析単位）がある**と論じた。
- Barber, T. X. (1976). *Pitfalls in Human Research: Ten Pivotal Points.* Pergamon. 【要検証-中】

**psi 研究（D5–D9）への含意 — 必ず本文に明記すること:**

1. 実験者期待効果は、**「実験者が望んだ結果が出る」ことを超常経路なしで説明できる、確立した既知メカニズム**である。したがって Ganzfeld・RNG・二重スリット等で報告される小効果を評価するとき、**第一に排除すべき対抗仮説**である。
2. 皮肉なことに、Rosenthal 自身が超心理学のメタ分析評価に関与している。**Harris, M. J., & Rosenthal, R. (1988)**、米国学術研究会議（NRC）*Enhancing Human Performance*（Druckman & Swets 編, National Academy Press, 1988）向けの背景論文で、期待効果と人間パフォーマンス研究を評価した。この過程で「NRC委員会の結論と委託研究者の評価が食い違った」という論争が生じたとされる。【要検証-中：経緯の詳細と文献情報は確認できず。Phase 2 で D9 担当と突き合わせること】
3. **超心理学側は「experimenter psi（実験者自身のpsiが結果を作る）」を持ち出すことがあるが、これは反証不可能化の典型**であり、ブリーフ分類 E に該当する（成功も失敗も説明できてしまう）。

---

### 2.8 stereotype threat — 期待効果の再現性問題の実例

| 項目 | 内容 |
|---|---|
| 原研究 | Steele, C. M., & Aronson, J. (1995). "Stereotype threat and the intellectual test performance of African Americans." *JPSP*, 69(5), 797–811. DOI 10.1037/0022-3514.69.5.797 【要検証-高】 |
| メタ分析(1) | Flore, P. C., & Wicherts, J. M. (2015). "Does stereotype threat influence performance of girls in stereotyped domains? A meta-analysis." *Journal of School Psychology*, 53(1), 25–44. DOI 10.1016/j.jsp.2014.10.002 【要検証-中】 |
| Flore & Wicherts の k | 約47 の効果量【要検証-中】 |
| Flore & Wicherts の d | ランダム効果モデルで **d ≈ 0.22**、95%CI **【確認できず】** 【要検証-中】 |
| publication bias | **強い証拠あり。** trim-and-fill 等の補正後、効果は**有意でなくなる／ほぼゼロに縮む** 【要検証-中：補正後の具体値は確認できず】 |
| 事前登録追試 | Flore, P. C., Mulder, J., & Wicherts, J. M. (2018). "The influence of gender stereotype threat on mathematics test scores of Dutch high school students: a registered report." *Comprehensive Results in Social Psychology*, 3(2), 140–174. 【要検証-中】→ **効果を支持しない** |
| メタ分析(2) | Shewach, O. R., Sackett, P. R., & Quint, S. (2019). "Stereotype threat effects in settings with features likely versus unlikely in operational test settings: A meta-analysis." *Journal of Applied Psychology*, 104(12), 1514–1534. DOI 10.1037/apl0000420 【要検証-中】 |
| Shewach らの核心 | **実際の試験場面に似た条件（成績が本人に帰結する、監督付き、脅威の明示的活性化なし）では効果はほぼゼロ。** 大きな効果は、実験室特有の非現実的条件でのみ出る 【要検証-中：条件別の具体的 d は確認できず】 |
| 関連 | Sackett, P. R., Hardison, C. M., & Cullen, M. J. (2004). "On interpreting stereotype threat as accounting for African American–White differences on cognitive tests." *American Psychologist*, 59(1), 7–13. 【要検証-中】— stereotype threat が人種間テスト差を**説明する**という誤読を正した |

**本調査にとっての意味:**
「他者からの期待・自己に向けられた期待が成績を左右する」というタイプの主張は、**社会心理学の中でも再現性危機の直撃を受けた領域**である。
初期の大きな効果 → メタ分析で中程度 → publication bias 補正と事前登録追試で縮小、という **典型的な減衰曲線（decline effect）** をたどっている。
D2/D10 で「期待の力」を語るときは、この減衰パターンを必ず併記すること（ブリーフ R2, §7）。

---

### 2.9 self-efficacy（自己効力感）

#### (a) 理論と相関的証拠

| 項目 | 内容 |
|---|---|
| 理論 | Bandura, A. (1977). "Self-efficacy: Toward a unifying theory of behavioral change." *Psychological Review*, 84(2), 191–215. DOI 10.1037/0033-295X.84.2.191 【要検証-高】 |
| メタ分析 | Stajkovic, A. D., & Luthans, F. (1998). "Self-efficacy and work-related performance: A meta-analysis." *Psychological Bulletin*, 124(2), 240–261. DOI 10.1037/0033-2909.124.2.240 【要検証-高】 |
| k / N | **114研究 / N = 21,616** 【要検証-中】 |
| effect size | 加重平均補正相関 **G(r) = .38** 【要検証-中：課題指定値と一致】。これは「平均で約28%のパフォーマンス向上に相当」と著者らは表現【要検証-中】 |
| CI | **【確認できず】** |
| 調整変数 | **課題複雑性**（単純課題で強く、複雑課題で弱い）、**実施場面**（実験室 > 現場）【要検証-中】 |
| デザイン上の限界 | **含まれる研究の多くは横断相関**。因果を示さない |

Bandura の4つの自己効力感の源: (1) 熟達経験 (mastery experience), (2) 代理経験 (vicarious experience), (3) 社会的説得 (verbal persuasion), (4) 生理的・情動的状態。
**重要:** Bandura 自身の理論でも **最強の源は「実際にやって成功した経験」** であり、想像や説得は弱い源とされている。これは「イメージするだけで効力感が上がり結果が変わる」という引き寄せ的読み替えに対する、理論内部からの制約である。

#### (b) 因果の向きの問題（公正な扱いのため必須）

| 文献 | 内容 |
|---|---|
| Vancouver, J. B., Thompson, C. M., & Williams, A. A. (2001). "The changing signs in the relationships among self-efficacy, personal goals, and performance." *JAP*, 86(4), 605–620. 【要検証-中】 | 個人間では正、**個人内では負**の関係が現れうる |
| Vancouver, J. B., Thompson, C. M., Tischner, E. C., & Putka, D. J. (2002). "Two studies examining the negative effect of self-efficacy on performance." *JAP*, 87(3), 506–516. DOI 10.1037/0021-9010.87.3.506 【要検証-中】 | 自己効力感を**実験的に操作**すると、後続のパフォーマンスが**下がる**条件がある |
| **Vancouver, J. B., & Kendall, L. N. (2006).** "When self-efficacy negatively relates to motivation and performance in a learning context." *JAP*, 91(5), 1146–1153. DOI 10.1037/0021-9010.91.5.1146 【要検証-中】 | 大学の実科目で、**個人内（within-person）で自己効力感が高い時ほど、学習時間が短く、試験成績が低かった。** N・具体値は **【確認できず】** |
| Bandura, A., & Locke, E. A. (2003). "Negative self-efficacy and goal effects revisited." *JAP*, 88(1), 87–99. DOI 10.1037/0021-9010.88.1.87 【要検証-中】 | Bandura 側の反論。9研究を挙げ、自己効力感の正の効果を再主張 |
| Sitzmann, T., & Yeo, G. (2013). "A meta-analytic investigation of the within-person self-efficacy domain: Is self-efficacy a product of past performance or a driver of future performance?" *Personnel Psychology*, 66(3), 531–568. 【要検証-中】DOI **【確認できず】** | **決定的**。個人内メタ分析。結論は「自己効力感は主として**過去の成績の産物**であり、将来の成績の駆動因としての効果は、過去の成績を統制すると**ほぼゼロ**」【要検証-中：具体値は確認できず】 |
| Talsma, K., Schüz, B., Schwarzer, R., & Norris, K. (2018). "I believe, therefore I achieve (and vice versa): A meta-analytic cross-lagged panel analysis of self-efficacy and academic performance." *Learning and Individual Differences*, 61, 136–150. 【要検証-中】 | 交差遅延パネルのメタ分析。**双方向だが「成績 → 自己効力感」の方が「自己効力感 → 成績」より強い**【要検証-中：具体値は確認できず】 |

**理論的説明（Vancouver の主張の中身）:**
知覚制御理論（perceptual control theory）に基づけば、自己効力感は「目標達成に必要な資源投入量」の推定に使われる。
**「もう十分できる」と感じれば、資源（努力・準備時間）の投入を減らすのが合理的**である。
したがって **過大な自信は、努力の減少を通じてパフォーマンスを下げうる。**

**「引き寄せ」への含意（極めて重要）:**
「成功をありありとイメージして『もう達成した気持ち』になる」という典型的な引き寄せ実践は、
**Vancouver 系の知見が予測する「努力の減少」条件そのもの**である。
これは D11（visualization: outcome simulation vs process simulation）および mental contrasting/WOOP（Oettingen）の知見と整合する。
すなわち **結果イメージ単独はむしろ有害でありうる**。

---

## 3. 効果の大きさの正直な見積り

| 主張 | 正直な見積り | 根拠 | 注意 |
|---|---|---|---|
| 教師期待 → 生徒IQ（実験的操作） | **d ≈ 0.1**（全体）／事前接触なしなら **d ≈ 0.3**／事前接触ありなら **≈ 0** | Raudenbush 1984【要検証-中】 | 従属変数はIQ。学業成績ではない |
| 教師期待 → 生徒成績（自然場面） | **r ≈ .1–.2**（β） | Jussim & Harber 2005; Jussim & Eccles 1992【要検証-中】 | 観察される期待-成績相関の**大部分は accuracy**。SFP 部分はこの小さい残差 |
| 期待効果の時間的挙動 | **累積しない／減衰する** | Smith, Jussim & Eccles 1999【要検証-中】 | 「信じ続ければ増幅」は支持されない |
| 対人期待効果一般（345研究） | **【確認できず】** — 領域差が大きく単一の数字を出すべきでない | Rosenthal & Rubin 1978 | 全体平均を教室・人生に外挿するのは誤用 |
| stereotype threat（女子×数学） | 生の **d ≈ 0.22** → **publication bias 補正後ほぼ 0** | Flore & Wicherts 2015; Flore et al. 2018【要検証-中】 | 事前登録追試は不支持 |
| stereotype threat（現実的試験場面） | **≈ 0** | Shewach et al. 2019【要検証-中】 | 実験室固有条件でのみ効果 |
| self-efficacy ↔ 仕事成績（相関） | **G(r) = .38** | Stajkovic & Luthans 1998【要検証-中】 | ほぼ横断相関。因果ではない |
| self-efficacy → 後続成績（個人内・因果） | **≈ 0、条件により負** | Vancouver & Kendall 2006; Sitzmann & Yeo 2013【要検証-中】 | 「自信を持てば結果が出る」は単純には成立しない |

**分散説明率での直感的表現（重要）:**
r = .15 は分散の約 **2.25%**。すなわち **結果のばらつきの98%近くは期待以外の要因**で決まっている。
「小さいが実在する効果」を「現実を作る力」と読み替えることが、引き寄せ言説の最大の跳躍である（ブリーフ R11 該当）。

**ただし公平のために:** 小さい effect size が実務的に無意味とは限らない。低コストで大集団に適用でき、長期に及び、累積するなら小効果でも重要になりうる（Abelson のパラドックス的議論）。
**しかし本ドメインの証拠は、まさにその「累積する」という前提を否定している**（Smith et al. 1999）。したがってこの救済論法は本件では使えない。

---

## 4. 調整変数（いつ効果は大きくなるか）

Jussim らの知見を中心に整理。**すべて【要検証-中】。**

### 4.1 効果を大きくする条件

| 条件 | 説明 | 主な根拠 |
|---|---|---|
| **期待導入の信憑性が高く、対象者への事前接触がない** | 教師が生徒を知らない時期に期待を植え付けると d ≈ .3。知ってからでは ≈ 0 | Raudenbush 1984 |
| **低学力・低成績の生徒** | 高期待が低学力層により強く効く。伸びしろと、既存の自己評価の低さによる可塑性 | Madon, Jussim & Eccles 1997 |
| **スティグマ化された社会集団** | 人種的マイノリティ、低SES、女子（数学領域）などで SFP が選択的に強くなりうる | Jussim & Harber 2005 |
| **対象者が期待者に依存的／力関係の非対称が大きい** | 幼い子ども、新人、患者 | Jussim & Harber 2005（一般論） |
| **対象者に自己に関する明確な情報がない領域** | 自己概念が未確立な新規領域ほど、他者の期待に影響されやすい | 同上 |
| **期待者が行動を実際に変える裁量を持つ** | 教える量・機会を実際に配分できる（Harris & Rosenthal の input/output 因子） | Harris & Rosenthal 1985 |

### 4.2 効果を消す条件

| 条件 | 説明 |
|---|---|
| **期待者が対象者を既に十分観察している** | 最強のモデレータ。現実の観察が植え付けられた期待を上書きする（Raudenbush 1984） |
| **対象者の自己概念が確立している** | 外部期待に抵抗する |
| **客観的で機械的な評価基準がある** | 標準化テスト、数値目標。期待者の裁量が働く余地が小さい |
| **時間経過** | 減衰する（Smith et al. 1999） |
| **現実的な試験・評価場面** | stereotype threat 型の効果は消える（Shewach et al. 2019） |

**まとめ:** 期待効果は **「情報が乏しく、力関係が非対称で、対象者の自己概念が未確立で、期待者に裁量がある」** という条件が重なったときに、控えめな大きさで生じる。
これは「個人が自分の願望を強く念じれば世界が応じる」という構図とは **ほぼ無関係**である（願望者と期待の受け手が同一人物であり、力の非対称も情報の真空もない）。

---

## 5. 因果の向きの問題

本ドメインで最も重大な方法論的争点。

### 5.1 Accuracy vs Self-Fulfilling Prophecy（Jussim の中心命題）

観察される「期待 ↔ 結果」の相関には、少なくとも3つの経路がある。

```
(1) SFP:      期待 ──→ 行動 ──→ 結果            （期待が現実を作る）
(2) Accuracy: 実力 ──→ 期待  かつ  実力 ──→ 結果  （期待は現実を映す鏡）
(3) Bias:     期待 ──→ 評価                      （結果ではなく評価が歪む）
```

Jussim の結論（趣旨）: 現実データでは **(2) accuracy の寄与が圧倒的に大きく**、(1) SFP は小さい残差である。【要検証-中】
教師が「この子は伸びる」と思い、実際に伸びるとき、その大半は **教師が正しく見抜いていた**からである。

**引き寄せ言説への直撃:** 「期待した通りになった」という体験の大部分は、**期待が現実を作ったのではなく、現実が期待を作っていた**（実力・状況・傾向を無意識に読んでいた）可能性が高い。これは D12（認知バイアス）と接続する。

### 5.2 self-efficacy の逆因果

上述の通り、Sitzmann & Yeo 2013 は「自己効力感は過去の成績の産物」という方向が主であることを示唆する【要検証-中】。
Talsma et al. 2018 の交差遅延メタ分析も「成績 → 効力感」の方が強い【要検証-中】。

### 5.3 逆因果を切り分けられる/切り分けられないデザイン

| デザイン | 因果同定力 | 本ドメインでの例 |
|---|---|---|
| 横断相関 | **なし** | Stajkovic & Luthans 1998 に含まれる研究の多く |
| 交差遅延パネル | 弱〜中（未測定交絡に脆弱） | Talsma et al. 2018 |
| 個人内固定効果 | 中（個人差交絡を除去） | Vancouver & Kendall 2006; Sitzmann & Yeo 2013 |
| **無作為化期待操作実験** | **強** | Rosenthal & Jacobson 1968（実施は劣悪）; Raudenbush 1984 のメタ分析対象18実験 |
| 事前登録・大標本RCT | 最強 | Flore et al. 2018（stereotype threat, 不支持） |

**要点:** 因果同定力が高いデザインほど、効果は小さくなる。これは publication bias と QRP の存在を示唆する典型パターンである（ブリーフ §7）。

---

## 6. 心理学的経路のリンクごとの証拠強度

要求された「信念 → 注意 → 判断 → 行動 → 他者の反応 → 結果」を分解し、リンクごとに評価する。
**評価は本レポート範囲（D10a）の証拠に基づく暫定判定。D10b/D11/D12 の知見と Phase 2 で統合すること。**

| # | リンク | 証拠の強さ | Level | 根拠 | 弱点 |
|---|---|---|---|---|---|
| L1 | **信念・期待 → 注意配分/知覚** | ★★★☆☆ | L4 | 期待による知覚バイアス・確証バイアスは頑健。ただし本ドメイン外（D12担当） | 効果は「見え方」であり「事実」ではない |
| L2 | **信念 → 対象者への判断・評価の歪み** | ★★★★☆ | L4–L5 | 評価バイアスは実験的に安定して出る | **判断が歪むことは、現実が変わることではない**。混同厳禁 |
| L3 | **期待 → 期待者自身の行動変化（climate/feedback/input/output）** | ★★★☆☆ | L4 | Harris & Rosenthal 1985（31メタ分析）【要検証-中】 | 個々のリンクの d は小さい（概ね .2 前後）【要検証-中】 |
| L4 | **期待者の行動変化 → 対象者の行動・成績変化** | ★★☆☆☆ | L4 だが小 | Raudenbush 1984 (d≈.1〜.3); Jussim & Harber 2005 (r≈.1–.2) | **事前接触があると消える**。減衰する。累積しない |
| L5 | **自己期待（self-efficacy）→ 自分の努力・持続** | ★★☆☆☆ | L2–L3（争点） | 相関は強い(.38) が、個人内では**ゼロ〜負** | 逆因果が主。過信は努力を減らしうる（Vancouver） |
| L6 | **努力・行動 → 結果** | ★★★★☆ | L5 | 本ドメイン外だが自明に近い（練習・準備と成績の関係） | 領域依存。運・構造的制約が大きい領域では弱い |
| L7 | **信念 → （行動を介さず）外部物理現象** | ☆☆☆☆☆ | — | **本ドメインには証拠が一切ない。そもそも扱っていない** | D5–D9 の管轄。R10 の分離を厳守 |

### 経路全体としての評価

```
信念 ──(★★★)──→ 注意/知覚 ──(★★★★)──→ 判断 ──(★★★)──→ 自他の行動
                                                        │
                                                    (★★)  ← ここが最弱
                                                        ▼
                                          他者の反応・対象者の変化 ──(★★★★)──→ 結果
```

**最も強いリンク:** L2（判断・評価が期待で歪む）と L6（行動 → 結果）。
**最も弱いリンク:** L4（期待者の行動変化が実際に対象者のパフォーマンスを変える）と L5（自己効力感 → 努力の因果）。

**構造的な結論:**
経路の両端（信念が認知を変える／行動が結果を変える）は強いが、**その2つを繋ぐ「対人的現実化」の環が弱い。**
鎖の強度は最弱リンクで決まるため、**「信念 → 現実」の総合効果は小さい**。これが r ≈ .1–.2 という観測値と整合する。

さらに **L2 の強さは罠である**: 「期待通りに見える」効果が強いため、**主観的には引き寄せが機能しているように感じられる**。
体験的説得力（L2 が担う）と実際の因果効果（L4 が担う）の乖離こそが、引き寄せ信念が persistent である理由の中核的説明になる。これは 11章の主要論点として使える。

---

## 7. Level判定・A–E分類・星評価

| # | 主張 | Level | A–E | 星 | 一行根拠 |
|---|---|---|---|---|---|
| 1 | 自己成就予言という現象が存在する | **L5** | **A** | ★★★★☆ | 実験・メタ分析で再現。ただし小効果 |
| 2 | 教師の期待は生徒の成績に因果的影響を持つ | **L4** | **A** | ★★★☆☆ | Raudenbush 1984, Jussim & Harber 2005。効果は小 |
| 3 | 期待効果は大きく、人生の結果を左右する | L2 | **D** | ★☆☆☆☆ | r ≈ .1–.2、分散1–4%。累積せず減衰 |
| 4 | Rosenthal & Jacobson 1968 は妥当な証拠である | L1 | **D** | ★☆☆☆☆ | Thorndike 1968, Elashoff & Snow 1971 により方法論的に破綻 |
| 5 | 教師が既に生徒を知っている場合、期待操作効果は消える | **L4** | **A** | ★★★★☆ | Raudenbush 1984 の中核的知見 |
| 6 | 期待-成績相関の大半は SFP でなく accuracy | **L4** | **A/B** | ★★★☆☆ | Jussim 2012。ただし単一研究群への依存度が高い |
| 7 | SFP はスティグマ化集団・低学力層で強まる | L3–L4 | **B** | ★★★☆☆ | Madon et al. 1997。効果は中程度で、独立追試の量が不足 |
| 8 | 実験者期待効果は実在し、盲検化が必要 | **L5** | **A** | ★★★★☆ | Clever Hans 以来。Barber の批判はあるが二重盲検の必要性は主流の合意 |
| 9 | stereotype threat は現実の試験場面で成績を下げる | L2 | **D** | ★★☆☆☆ | Flore & Wicherts 2015（bias補正で消失）, Flore et al. 2018, Shewach et al. 2019 |
| 10 | self-efficacy は成果と相関する | **L4** | **A** | ★★★★☆ | Stajkovic & Luthans 1998, G(r)=.38 |
| 11 | self-efficacy を高めれば成果が上がる（因果） | L2 | **C** | ★★☆☆☆ | 個人内ではゼロ〜負。逆因果が主（Vancouver, Sitzmann & Yeo） |
| 12 | 「結果を鮮明にイメージして達成感を得る」ことが成果を高める | L1–L2 | **D** | ★☆☆☆☆ | Vancouver 系の予測は逆（努力減少）。D11 と統合すること |
| 13 | 期待・信念が **行動を介さず** 外部物理現実を変える | — | — | ☆☆☆☆☆ | **本ドメインには一切の証拠なし。D10a は当該主張を扱っていない** |

**ドメイン総合判定: L4 / 分類 A（ただし効果は小さい）/ ★★★☆☆**

---

## 8. 「引き寄せ」への含意（R10 を厳守した整理）

### 8.1 残る有用部分（第8問への素材）

1. **他者に対する期待の表明は、限定条件下で相手のパフォーマンスをわずかに改善しうる。** 特に相手が新規参入者で、あなたが指導資源の配分裁量を持つ場合。
2. **自己効力感は、熟達経験（実際にやって成功する）によって形成される。** 逆ではない。したがって実践可能な処方は「小さな成功を積む」であり「強く念じる」ではない。
3. **期待は評価を歪める。** これは「引き寄せが効いた」という体験の主要な供給源であり、**成果ではなく体験を説明する**。

### 8.2 支持されない部分

1. 「強く信じれば信じるほど効果が増幅・累積する」→ **減衰する**（Smith et al. 1999）。
2. 「期待した通りになったのは期待のおかげ」→ **大半は accuracy**（Jussim 2012）。
3. 「達成した気分になることが鍵」→ **努力を減らしうる**（Vancouver & Kendall 2006）。
4. 「Pygmalion 実験が科学的裏付け」→ **原研究は方法論的に信用できない**（Thorndike 1968; Elashoff & Snow 1971）。
5. 「期待・意図が物理世界に直接作用」→ **本ドメインは一切そのような主張を支持しない。**

---

## 9. 確認できなかった事項（Phase 2 検証TODO）

### 9.1 構造的問題
- **本レポートの全citationは本セッションで一次確認できていない。** WebSearch予算枯渇 + egress 403。
- ブリーフ R6 未達。**Phase 2 で以下を機械的に潰すこと。**

### 9.2 優先度・高（数値を本文/CSVに書く前に必須）

| # | 検証項目 | 対象文献 |
|---|---|---|
| T1 | 全体 d と prior-contact 別 d（0.32 / 0.00）、および CI | Raudenbush 1984 |
| T2 | 全体平均 effect size、領域別 effect size、fail-safe N | Rosenthal & Rubin 1978 |
| T3 | 「r ≈ .1–.2」「dissipate」「accuracy dominates」の逐語的表現と該当頁 | Jussim & Harber 2005 |
| T4 | 分析対象児童数 N、IQ利得の実数値（12.22 / 8.42?）、学年別値 | Rosenthal & Jacobson 1968 |
| T5 | 学級平均 reasoning IQ の異常低値の実数、逐語引用 | Thorndike 1968 |
| T6 | d = 0.22 の CI、k、bias補正後の値 | Flore & Wicherts 2015 |
| T7 | 条件別 d（operational vs non-operational）の実数値 | Shewach et al. 2019 |
| T8 | G(r) = .38、k = 114、N = 21,616、CI | Stajkovic & Luthans 1998 |
| T9 | N、個人内係数の符号と大きさ | Vancouver & Kendall 2006 |
| T10 | 「自己効力感は過去成績の産物」の定量的結論、DOI | Sitzmann & Yeo 2013 |
| T11 | 全DOIの実在確認（特に 10.2307/4609267, 10.1017/S0140525X00075506, 10.1007/BF02322211, 10.1016/j.jsp.2014.10.002） | 全件 |

### 9.3 未着手・未確認の論点

- Rosenthal & Rubin 1978 に付いた BBS ピアコメンタリの批判内容（未確認）。
- Rosenthal & Rubin 1978 の現代的再評価（PET-PEESE / selection model による publication bias 補正）が存在するか **確認できず**。
- Harris & Rosenthal (1988) の NRC 向け背景論文の正確な書誌情報と、NRC *Enhancing Human Performance*（1988）との論争経緯 — **確認できず。D9 担当と要突合**。
- 教師期待効果に関する **2000年代以降の新しいメタ分析**（例: de Boer, Bosker & van der Werf 2010, *JEP*? / Wang, Rubie-Davies & Meissel 2018 のレビュー）— **存在するはずだが書誌・数値とも確認できず。Phase 2 で必ず探索すること**（Raudenbush 1984 だけに依拠すると40年前の証拠になる）。
- Merton 1948 の原文逐語引用 — **未確認のため本文で引用符付き引用をしてはならない**。
- Jussim 2012 (OUP) の該当章・頁 — 未確認。
- Elashoff & Snow 1971 は入手困難な単行本。二次引用に頼らざるを得ない可能性が高い。**その場合は「二次引用」と明記すること**。
- 期待効果と placebo 効果の関係（D2 と重複領域）— 本レポートでは未扱い。

---

## 10. CSV行案（evidence_database.csv）

**列**: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

**⚠️ 以下の Effect_Size 値はすべて未確認候補値。T1–T11 を消化してから確定すること。未確認のまま採用する場合は Notes に UNVERIFIED を残すこと。**

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
The Self-Fulfilling Prophecy,1948,Merton R K,Sociology / SFP,誤った状況定義が行動を通じて自己を実現させる,Theoretical essay,N/A,N/A,N/A,N/A,No,Journal (pre-modern peer review),N/A,N/A,No,Partial (concept only),N/A,★★★☆☆,10.2307/4609267 (UNVERIFIED),確認できず,概念の起源。実証データなし。原概念は「誤った信念」が要件。個人の願望実現ではなく社会的悪循環が原型
Pygmalion in the Classroom,1968,Rosenthal R & Jacobson L,Educational psychology / expectancy,教師の期待が児童のIQを上昇させる,Field experiment (randomized labeling),確認できず,約4 IQ点差 (UNVERIFIED),確認できず,確認できず,No,Book + journal report,Failed (Claiborn 1969 etc),Yes (failed),No,Claimed Yes,平均への回帰／床効果／外れ値／多重比較,★☆☆☆☆,10.1007/BF02322211 (UNVERIFIED),確認できず,Thorndike 1968 と Elashoff & Snow 1971 により方法論的に否定。単独では証拠にならない
Review of Pygmalion in the Classroom,1968,Thorndike R L,Methodology critique,Pygmalion研究は技術的に欠陥がある,Book review / critique,N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,No (refutes),測定用具の床効果・回帰,★★★★☆,確認できず,確認できず,1年生のreasoning IQ が測定不能域。逐語引用は要確認
Pygmalion Reconsidered,1971,Elashoff J D & Snow R E,Statistical reanalysis,Pygmalionの効果は頑健でない,Reanalysis,同上,効果はほぼ消失 (UNVERIFIED),確認できず,確認できず,No,Book (academic),N/A,Yes (independent reanalysis),No,No (refutes),外れ値駆動／分析単位の誤り,★★★★☆,確認できず,確認できず,入手困難。二次引用になる場合は明記
Interpersonal expectancy effects: the first 345 studies,1978,Rosenthal R & Rubin D B,Expectancy effects,対人期待効果は広範に存在する,Meta-analysis,345 studies,確認できず,確認できず,確認できず,No,Yes (BBS, with commentary),N/A,Yes,Yes,Yes (with caveats),publication bias／領域間異質性,★★★☆☆,10.1017/S0140525X00075506 (UNVERIFIED),確認できず,全体平均を教室に外挿するのは誤り。fail-safe N は現代基準では不適切な bias 指標
Mediation of interpersonal expectancy effects: 31 meta-analyses,1985,Harris M J & Rosenthal R,Expectancy mediation,期待はclimate/feedback/input/outputを介して伝達される,Meta-analysis (31),確認できず,概ね r≈.2 (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Yes,Yes (mechanism),—,★★★☆☆,10.1037/0033-2909.97.3.363 (UNVERIFIED),確認できず,経路L3の主要根拠
Magnitude of teacher expectancy effects as a function of credibility of expectancy induction,1984,Raudenbush S W,Educational psychology / expectancy,教師期待のIQ効果は事前接触があると消失する,Meta-analysis,18 experiments,d≈0.11 overall / 0.32 (no prior contact) / ≈0.00 (prior contact) (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Yes,Partial (小効果かつ条件限定),期待は実際の観察に上書きされる,★★★★☆,10.1037/0022-0663.76.1.85 (UNVERIFIED),確認できず,本ドメイン最重要の調整変数。引き寄せ的モデルへの直接的反証
Teacher expectations and self-fulfilling prophecies: knowns and unknowns,2005,Jussim L & Harber K D,Social psychology / SFP,SFPは実在するが小さく累積せずaccuracyが優越する,Integrative review,複数研究,r≈.1-.2 (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Partial,Yes (小効果として),accuracy（期待が正確なだけ）,★★★★☆,10.1207/s15327957pspr0902_3 (UNVERIFIED),確認できず,本ドメインの現代的到達点。「効果はあるが控えめ」の典拠
Do self-fulfilling prophecies accumulate dissipate or remain stable,1999,Smith A E Jussim L & Eccles J,Educational psychology / SFP,SFPは時間とともに減衰する,Longitudinal,確認できず,確認できず,確認できず,確認できず,No,Yes,N/A,確認できず,No,No (refutes accumulation),—,★★★☆☆,10.1037/0022-3514.77.3.548 (UNVERIFIED),確認できず,「信じ続ければ増幅」の否定
In search of the powerful self-fulfilling prophecy,1997,Madon S Jussim L & Eccles J,Educational psychology / SFP,SFPは低学力生徒でより強い,Longitudinal / moderation,確認できず,確認できず,確認できず,確認できず,No,Yes,N/A,確認できず,No,Yes (conditional),—,★★★☆☆,10.1037/0022-3514.72.4.791 (UNVERIFIED),確認できず,効果が大きくなる条件の主要根拠
Experimenter Effects in Behavioral Research,1966,Rosenthal R,Methodology / experimenter expectancy,実験者の期待が被験者・被験動物の成績に影響する,Book (program of experiments),多数,確認できず,確認できず,確認できず,No,Book (academic),Mixed (Barber & Silver 1968),Yes (partly failed),Later meta-analyzed,Yes,不適切な多重比較・分析単位（Barberの批判）,★★★★☆,確認できず,確認できず,psi研究における第一の対抗仮説。二重盲検の根拠
Clever Hans,1911,Pfungst O,Methodology / unintentional cueing,馬の計算能力は質問者の無意識的手掛かりによる,Controlled observation / experiment,1 horse,N/A,N/A,N/A,No,Book (academic),Yes (classic),Yes,No,No (refutes psychic claim),微小な身体的手掛かり（既知の感覚経路）,★★★★★,確認できず,確認できず,「意図が伝わる」現象の既知経路による説明の原型
Does stereotype threat influence performance of girls: a meta-analysis,2015,Flore P C & Wicherts J M,Social psychology / stereotype threat,女子の数学成績への脅威効果,Meta-analysis,約47 effect sizes (UNVERIFIED),d≈0.22 raw / ≈0 after bias correction (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Yes,No (after correction),publication bias,★★☆☆☆,10.1016/j.jsp.2014.10.002 (UNVERIFIED),確認できず,期待効果領域の再現性問題の代表例
Gender stereotype threat registered report,2018,Flore P C Mulder J & Wicherts J M,Social psychology / stereotype threat,脅威操作は数学成績を下げない,Registered report (RCT),確認できず,効果なし,確認できず,確認できず,Yes,Yes,N/A,Yes,No,No (refutes),—,★★★★☆,確認できず,確認できず,事前登録による不支持。減衰曲線の実例
Stereotype threat effects in operational vs non-operational settings,2019,Shewach O R Sackett P R & Quint S,I/O psychology / stereotype threat,現実的試験場面では脅威効果はほぼゼロ,Meta-analysis,確認できず,≈0 in operational settings (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Yes,No (refutes practical relevance),実験室特有条件,★★★★☆,10.1037/apl0000420 (UNVERIFIED),確認できず,外的妥当性の観点からの決定的批判
Self-efficacy: Toward a unifying theory of behavioral change,1977,Bandura A,Social cognitive theory,自己効力感が行動変容を媒介する,Theoretical,N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,Partial (theory),—,★★★☆☆,10.1037/0033-295X.84.2.191 (UNVERIFIED),確認できず,最強の効力感の源は熟達経験（実際の成功）であり想像ではない
Self-efficacy and work-related performance: A meta-analysis,1998,Stajkovic A D & Luthans F,I/O psychology / self-efficacy,自己効力感は仕事成績と相関する,Meta-analysis,114 studies / N=21616 (UNVERIFIED),G(r)=0.38 (UNVERIFIED),確認できず,確認できず,No,Yes,N/A,Yes,Yes,Yes (correlational only),逆因果（成績→効力感）／能力の交絡,★★★★☆,10.1037/0033-2909.124.2.240 (UNVERIFIED),確認できず,横断相関中心。因果の証拠ではない
When self-efficacy negatively relates to motivation and performance,2006,Vancouver J B & Kendall L N,I/O psychology / self-efficacy,個人内では自己効力感が高いほど努力と成績が下がる,Within-person longitudinal (field),確認できず,負の個人内係数 (UNVERIFIED),確認できず,確認できず,No,Yes,Contested (Bandura & Locke 2003),Partial,No,No (refutes simple causal claim),資源配分の合理的削減（知覚制御理論）,★★★☆☆,10.1037/0021-9010.91.5.1146 (UNVERIFIED),確認できず,「達成した気分になる」型の実践への直接的反証
A meta-analytic investigation of the within-person self-efficacy domain,2013,Sitzmann T & Yeo G,I/O psychology / self-efficacy,自己効力感は主に過去成績の産物である,Meta-analysis (within-person),確認できず,確認できず,確認できず,確認できず,No,Yes,N/A,Yes,Yes,No (reverses causal direction),逆因果,★★★★☆,確認できず,確認できず,因果の向きに関する最重要証拠。DOI・数値とも要確認
```

---

## 11. Red Team セルフチェック（ブリーフ §11）

| 項目 | 自己評価 |
|---|---|
| 肯定側に偏っていないか | 偏っていない。SFPの実在は認めつつ効果量を正直に小さく報告 |
| 否定側に偏っていないか | **やや注意が必要**。Pygmalion批判を強調したが、SFP自体は L5/A と判定しており全否定はしていない。§4.1 で効果が大きくなる条件も明示した |
| cherry picking | Rosenthal側（肯定）と Jussim/Raudenbush/Vancouver側（抑制的）の双方を収録。ただし **2000年代以降の教師期待メタ分析を探索できておらず、これは意図せぬ選択の可能性がある**（§9.3 T参照） |
| absence of evidence の誤用 | 回避。Raudenbush の「事前接触ありで d≈0」は「効果がない証明」ではなく「その条件では検出されない」と記述 |
| correlation と causation | §5 で全面的に扱った |
| 有意性 と effect size | §3 で分散説明率まで換算 |
| 量子力学用語の誤用 | 本ドメインでは量子用語を一切使用していない（正しい） |
| 心理学 → 物理学の飛躍 | §6 L7 と §8.2 で明示的に遮断（R10遵守） |
| replication failure の無視 | Claiborn 1969、Flore et al. 2018 を明記 |
| publication bias の確認 | Flore & Wicherts で明示。Rosenthal & Rubin の fail-safe N の不適切性も指摘 |
| **一次資料確認** | **未達（§冒頭の通り、ネットワーク遮断）。これが本レポート最大の欠陥である** |

---

## 12. 11章（Psychology of Manifestation）への申し送り

1. Merton の SFP は「誤った信念による悪循環」の概念であり、「願望実現」の概念ではない。**この誤流用を明示的に指摘すること。**
2. 「Pygmalion 効果」を科学的根拠として引く自己啓発言説に対しては、Thorndike 1968 / Elashoff & Snow 1971 を必ず併記すること。
3. **Raudenbush 1984 の prior-contact モデレータは、本調査全体で最も「使える」反証の一つ**。「期待は情報の真空でのみ働く」と一行で言える。
4. **Jussim の accuracy 優越命題は、D12（認知バイアス）と接続すると強力**: 「期待通りになった」体験の大半は、期待が現実を作ったのではなく、現実が期待を作っていた。
5. **Vancouver 系の知見は D11（visualization）と統合すべき**: 結果イメージ単独 → 努力減少 → 成果低下、という具体的な有害経路が示されている。
6. 最終章の「科学的引き寄せモデル」（注意→解釈→期待→意思決定→行動→継続→周囲との相互作用→機会の発見→結果）を書く際は、**§6 のリンク別強度表をそのまま骨格に使えるが、「周囲との相互作用」リンクが最弱であることを正直に書くこと。**
