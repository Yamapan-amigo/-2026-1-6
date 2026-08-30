# A11 / D7: Global Consciousness Project (GCP)

担当: D7 / 作成日: 2026-08-28 / 準拠: `research/00_RESEARCH_BRIEF.md`

---

## ⚠️ 本レポートの調査制約（最重要・必読）

本セッションでは以下の技術的制約により、**依頼された「原論文確認必須」を完全には履行できなかった**。

| 制約 | 内容 |
|---|---|
| WebFetch | 環境の egress proxy により **全ドメインで遮断**（springer / sciencedirect / pubmed / europepmc / crossref / doi.org / semanticscholar / ADS / noosphere.princeton.edu / global-mind.org / jsasoc.com / psi-encyclopedia / journals.sfu.ca / scientificexploration.org / wikipedia / arxiv すべて `EGRESS_BLOCKED`）。`curl` も CONNECT tunnel 403。 |
| WebSearch | セッション共有の検索予算（200/200）を消化済みで **追加検索不能**。実行できたのは 5 クエリのみ。 |

したがって本レポートの記述には次の3段階のラベルを **必ず** 付す。R4（捏造禁止）を厳守し、確認できない数値・DOI・巻号は一切生成していない。

- **[確認A]** … 本セッションの検索結果が返した当該ページ本文の要約により確認できたもの（＝検索ツールが原ページを読んだ二次的確認。出版社ページ原文の直接確認ではない）
- **[未確認]** … 依頼文または一般に流通する情報だが、本セッションでは原典確認できなかったもの
- **[背景知識・要検証]** … 一次資料に当たれておらず、記述の正確性が保証されないもの。**引用禁止・再調査必須**

> **Phase 2 への申し送り**: 本レポートの [未確認] / [背景知識・要検証] 項目は、ネットワーク制約が解消された環境で再調査すること。特に §主要結果の数値と §事前登録の実態は原典確認が必須。

---

## 1. 概要

Global Consciousness Project（GCP、別名 EGG project / Noosphere Project）は、Princeton Engineering Anomalies Research（PEAR）由来の Roger D. Nelson が主導する長期実験プロジェクト。

- **[確認A]** 「a long-term experiment using a world-spanning network of physical random number generators to collect data continuously, 24/7, since 1998」（noosphere.princeton.edu の記述として検索結果が返した文）
- **[確認A]** 主要データセット期間は **1998年8月 – 2015年12月**、この期間が「formal experiment」（形式実験）に対応。
- **[確認A]** 形式実験は **約500件（"nearly 500 events" / "500 replications"）** のイベント予測から成る。
- **[未確認]** ノード（"egg"）数が世界60–70箇所という数値。依頼文の記載であり、本セッションでは一次資料で確認できず。GCP 公式は時期により稼働ノード数が変動すると説明しているとされるが**未確認**。
- **[確認A]** 2015年末で形式実験は区切られたが、データ収集自体は継続しているとされる（依頼文の前提と整合するが、継続状況の原典確認は**未確認**）。

**基本仮説**（GCP 側の定式化）: **[確認A]** 「a subtle connection between the collective mental activity of humans and the physical behavior of systems in the surrounding environment ... relates the output of true random number generators (RNGs) to times of intense, collective mental attention during major world events」（Bancel 2017 抄録）。

---

## 2. 実験設計と統計量

### 2.1 プロトコル（GCP 公式手続き）

**[確認A]** GCP 公式（noosphere.princeton.edu/event-based.html）の記述として検索結果が返した二段階手続き:

> "The experimental protocol is based on a two part procedure: **A. identify a global event**, and **B. specify a statistical measure to be calculated**. This constitutes an **event prediction**."

すなわち「イベントの同定」＋「統計量の指定」の組が1件の *event prediction* を構成し、これが形式レジストリに登録される。

### 2.2 デバイスとデータ

以下は **[背景知識・要検証]**（一次資料未確認、Phase 2 で必ず原典確認のこと）:

- 各ノードは物理乱数発生器（Mindsong MicroREG / Orion RNG 等）を PC に接続したもの。
- 1秒ごとに 200 ビットのトライアル和を記録（帰無仮説下で平均 100、分散 50 の二項分布）。
- 各ノード i・各秒 t の標準化値 `Z(i,t) = (x(i,t) − 100) / sqrt(50)`。
- 全ノードのデータを Princeton のサーバに集約し公開。

### 2.3 主統計量 netvar（network variance）

**[背景知識・要検証]**（構造の記述であり、定義式・自由度の扱いは一次資料で再確認が必要）:

- 各秒について全稼働ノードの Z を合成: `Zs(t) = Σ_i Z(i,t) / sqrt(N(t))`
- これを二乗して秒方向に加算: `χ² = Σ_t Zs(t)²`（自由度 = 秒数）
- 帰無仮説では `E[Zs(t)²] = 1`。**この統計量が検出するのは「ノード間相関（inter-egg correlation）」の増加**であり、個々のノードの平均シフトではない。
- 派生統計量として "device variance"（各ノードの分散）、"covariance" 系がある。
- イベントごとに χ² → 単一の composite Z に変換し、全イベントを **Stouffer 法**（`Z_cum = ΣZ_k / sqrt(K)`）で合成して累積 Z を得る。

> **方法論上の要点**: netvar は「相関の増加」を測るため、直感的な「乱数が偏る」という素朴な描像とは異なる。またこの選択自体（netvar vs device variance vs covariance）が解析自由度の一部を成す。批判者が問題視する点でもある（§5）。

---

## 3. 主要結果（表）

| # | 文献 | 書誌 | 報告内容 | 数値 | 検証状態 |
|---|---|---|---|---|---|
| R1 | Nelson, R. D., Radin, D. I., Shoup, R., & Bancel, P. A. (2002) "Correlations of continuous random data with major world events" | *Foundations of Physics Letters* **15**(6), 537–550. DOI **10.1023/A:1023981519179** | 4年分の連続アーカイブ。任意サンプルは厳密なランダム性基準を満たすが、事前指定された広域・世界的重要イベント対応サンプルは分布パラメータの有意な逸脱を示す。逸脱は日次ニュース強度の定量指標とも相関。9/11 の集中解析では複数の統計量で期待からの逸脱 | **具体的な Z / p 値は本セッションでは確認できず** | 抄録・書誌 **[確認A]**（DOI は springer 記事 URL 由来）／数値 **[未確認]** |
| R2 | Bancel, P. A., & Nelson, R. D. (2008) "The GCP: Identifying the source of psi" | *Journal of Scientific Exploration* **22**(3), 309–?（依頼文は 22:309） | 効果の源が「グローバルな場」か「実験者/解析者」かを識別する構造解析 | — | 書誌・内容とも **[未確認]**（本セッションで検索到達できず） |
| R3 | Nelson, R. D., & Bancel, P. A. (2011) "Effects of mass consciousness: changes in random data during global events" | *Explore*（巻号・頁 未確認） | GCP 累積結果の提示 | — | **[未確認]**。※検索結果に同題の academia.edu PDF の存在は現れたが、書誌・数値は未確認 |
| R4 | Bancel, P. A. (2017) "Searching for Global Consciousness: A 17-Year Exploration" | *Explore (NY)* **13**(2)（2017年3–4月号）. DOI **10.1016/j.explore.2016.12.003**（Ovid URL 由来）. PubMed 28279629. 依頼文の頁 94–101 は**未確認** | 17年・約500イベントで検定。累積結果は帰無仮説を **7標準偏差** で棄却。しかし「データはグローバル意識仮説を支持しない」。結果は **個人に結びついた goal-oriented effect** による、と結論 | "rejects the null hypothesis by **seven standard deviations**"、"**nearly 500 events**" | 抄録 **[確認A]**／頁 **[未確認]** |
| R5 | Nelson, R. D. "Weighting the Parameters, a Response to Bancel's 'Searching for Global Consciousness: A Seventeen Year Exploration'" | *Explore* 同号（ScienceDirect pii S1550830716302312、PubMed 28108111）。*Journal of Nonlocality* にも掲載（journals.sfu.ca, article/view/71） | Bancel の解釈への Nelson 側反論 | — | 存在 **[確認A]**／内容・DOI **[未確認]** |
| R6 | Nelson, R. D. "Global Consciousness: Manifesting Meaningful Structure in Random Data" | *Journal of Anomalous Experience and Cognition*（journals.lub.lu.se/jaex/article/view/25553）年・巻号 **未確認** | 「17年、**500 replications of fully specified and pre-registered event analyses**、一般仮説を検定。合成結果は仮説を確認（**Z = 7.31**）」 | **Z = 7.31** | 記述 **[確認A]**（検索が返した本文要約）／書誌詳細 **[未確認]** |

### 3.1 累積結果（統合値）

**[確認A]**（検索結果が返した記述、ただし出典に Grokipedia を含むため R5 に照らし**要原典確認**）:

- 期間: 1998年8月 – 2015年12月
- 形式イベント数: **約500件**
- **Stouffer Z = 7.31**
- **p = 1.333 × 10⁻¹³**（片側。odds against chance > 1 in a trillion）

> **⚠️ 依頼文との数値不整合の指摘**
> 依頼文には「累積 Z ≈ 7 前後、**p ≈ 10⁻⁶ 台**」とあるが、**Z = 7.31 の片側 p は約 1.3 × 10⁻¹³ であり、10⁻⁶ 台にはならない**（Z ≈ 4.75 で p ≈ 10⁻⁶）。本調査では「p が 10⁻⁶ 台」とする GCP の統合値は確認できなかった。10⁻⁶ 台の数値は、(a) 初期（2002年頃・イベント数が少ない段階）の中間結果、(b) 別統計量、(c) 二次資料の誤伝、のいずれかの可能性があるが **確認できず**。Phase 2 で必ず原典照合すること。

> **⚠️ effect size の注意**: Z = 7.31 は **500イベント合成後**の値であり、1イベントあたりの平均 Z は概算で `7.31 / sqrt(500) ≈ 0.33`。相関係数換算では極小（PEAR の micro-PK と同様、統計的有意性は膨大なデータ量に由来し、実効果量は極めて小さい）。R11（統計的有意 ≠ 実用的 effect size）に該当。**この 0.33 は上記 Z=7.31 と N=500 からの単純計算であり、原論文の記載値ではない。**

---

## 4. 事前登録の実態

### 4.1 GCP 側の主張

- **[確認A]** GCP は形式実験を「**fully specified and pre-registered event analyses**」の 500 回の反復と位置づけている（R6 の記述）。
- **[確認A]** 手続きは「イベント同定 → 統計量指定」の2段階で *event prediction* を構成し、これがレジストリに記録される。
- **[背景知識・要検証]** 予測はデータ解析前に公開レジストリ（formal event registry）へ登録され、事後の追加・削除は行われないと GCP は説明している。登録には通常、イベント名、開始・終了時刻（時間窓）、使用統計量が含まれる。

### 4.2 実態評価（批判的検討）

以下は上記の設計記述から論理的に導かれる評価であり、**個々の主張の裏付け文献は §5 に示すもの以外は [未確認]**。

| 論点 | 評価 |
|---|---|
| **誰がイベントを選ぶか** | Nelson および少数の協力者・外部提案者。**明文化された事前アルゴリズム（例:「特定通信社の見出しトップに X 時間以上載った事象」等）は存在しない**とされる。→ **selection の裁量が構造的に残る** |
| **選択基準の客観性** | 「多数の人々の深い関心を集める事象」という定性的基準。閾値がない以上、**どのイベントを登録し、どれを見送るかに主観が介在**する。決定的に重要なのは「登録されなかったイベント」が記録されていない点（file-drawer の内部版） |
| **時間窓の統一性** | イベントごとに数分から24時間超まで大きく異なる。**一律ルールがない**ため、窓長選択が自由度を生む。May & Spottiswoode の 9/11 批判はまさにこの点（§5） |
| **統計量の選択** | netvar が標準だが、代替統計量が存在し、イベントによって選択が異なりうる。**統計量 × 時間窓の組合せは実質的な多重比較空間**を形成 |
| **exploratory / confirmatory の分離** | **部分的にしか成立していない**。形式イベント系列は confirmatory を意図した設計だが、(i) イベント選定に裁量、(ii) 窓・統計量が非統一、(iii) 9/11 解析をはじめ多数の事後探索的解析が並行して発表され、両者が同じデータプールを共有している。→ **厳密な分離は不可能** |
| **登録の第三者検証** | 登録タイムスタンプの独立監査（第三者機関による registry の改変不能性保証）については **確認できず**。事前登録の「厳密さ」を外部から検証する仕組みの有無が未確認である点は、評価上重大 |

**結論**: GCP の事前登録は、**当時の心理学・医学の標準（2010年代の OSF 型 preregistration）に照らせば「予測登録あり・しかし選択規則は未固定」の中間段階**にある。「事前登録済み」という語を、現代的な preregistration（仮説・除外基準・解析計画・停止規則をすべて事前固定）と同一視してはならない。R7 に該当。

---

## 5. 批判（表）

| 批判者 | 文献 | 論点 | 結論 | 検証状態 |
|---|---|---|---|---|
| **Jeffrey D. Scargle**（NASA Ames、天体物理学者・時系列統計の専門家） | *Journal of Scientific Exploration* **Vol. 16, No. 4, pp. 571–578 (2002)**。Nelson 論文と Radin 論文に併載されたコメンタリー | **publication bias / selection bias**、実験手続きの「key limiting feature」、事後解析の柔軟性 | 「Nelson の『異常効果が疑問の余地なく確立された』との結論には**同意しない**」 | **[確認A]**（巻号・頁・立場）／論証の詳細 **[未確認]** ⚠️ **依頼文の「JSE 16:1」は誤りの可能性**。検索結果は **16(4), 571–578**。Phase 2 で確定のこと |
| **Edwin C. May & S. James P. Spottiswoode**（Laboratories for Fundamental Research, Palo Alto） | "Global Consciousness Project: An Independent Analysis of the 11 September 2001 Events"（jsasoc.com/docs/Sep1101.pdf、noosphere.princeton.edu/papers/Sep1101.pdf）。**掲載誌・年（2001 技術報告か 2011 JSE か）は確認できず** | 9/11 データの**独立再解析**。**解析窓の任意性** | 「9/11 中の GCP データのランダム性に**統計的に有意な変化はなかった**」「見かけの有意な逸脱は**彼らが選んだ時間窓の中にのみ存在**した」「**窓が数分短ければ、あるいは30分長ければ、データは平均的偶然と整合していた**」 | 結論 **[確認A]**／具体的な z・χ²・df 等の数値 **[未確認]** |
| **May & Spottiswoode**（第2の批判） | "The Global Consciousness Project: Identifying the Source of Psi" に対する批判。Bancel & Nelson による "Reply to May and Spottiswoode's ..." が academia.edu に存在 | Bancel & Nelson 2008 の psi 源同定論への反論 | — | 存在のみ **[確認A]**／内容・書誌 **[未確認]** |
| **Peter A. Bancel（内部者・自己批判）** | *Explore* 13(2), 2017 | 17年データの構造解析。グローバル意識（場）仮説が予測する構造がデータに無い | 「**データはグローバル意識の提案を支持しない**。GCP 結果は**個人に結びついた goal-oriented effect** による」 | **[確認A]**（抄録） |
| **一般的方法論批判**（本レポートの整理） | — | ①**multiple comparisons**（イベント × 時間窓 × 統計量の組合せ空間）②**the flexibility of the analysis**（窓・統計量の事後選択余地）③**event selection bias**（登録されなかった事象の不可視性）④ノード稼働数の時間変動と非独立性⑤**post-hoc の 9/11 解析が代表例として流通**していること | — | 論点整理は本レポートの帰結。個別の裏付け文献は §5 の上記4件 |
| **Nelson の反論** | "Weighting the Parameters..."（*Explore* 13(2) / *Journal of Nonlocality*） | Bancel の解析におけるパラメータ重み付けへの異議 | 詳細 **[未確認]** | 存在 **[確認A]** |

### 5.1 Scargle 批判の核心（構造の整理）

**[背景知識・要検証]** Scargle の議論の骨子は「**GCP のようなイベント駆動型解析では、"有意でなかったイベント" の完全なカタログが検証可能な形で存在しない限り、publication/selection bias を排除できない**」という点にあるとされる。GCP はレジストリの完全性でこれに応答しているが、レジストリ自体が GCP 内部管理である以上、**外部からの独立検証は成立していない**（§4.2 最終行）。

### 5.2 May & Spottiswoode 批判の核心

9/11 は GCP の最も有名な「証拠」として一般流通しているが、**独立再解析によって「有意性は選ばれた窓にのみ存在する」ことが示された**。これは単なる一事例の問題ではなく、**GCP の解析枠組み全体に内在する自由度の実証的デモンストレーション**である。R11（correlation ≠ causation、および有意性の脆弱性）に直結する。

---

## 6. Bancel の experimenter psi 転換の含意

**これは本ドメインで最も重要な発見である。**

### 6.1 何が起きたか

**[確認A]** Bancel は GCP の中核メンバー（2002年論文の共著者、2008年論文の筆頭著者）でありながら、2017年の17年総括論文で次のように結論した:

> 累積結果は帰無仮説を7標準偏差で棄却し、「一見グローバル意識の提案を強く支持するように見える（apparently lending strong support）」。**しかしこれらの解釈を検討すると、データはグローバル意識の提案を支持しない。むしろ GCP の結果は、個人に結びついた goal-oriented effect によるものであることを示している。**

### 6.2 論証構造（**[背景知識・要検証]** — 一次資料未確認、Phase 2 必須）

「場」としてのグローバル意識が原因であれば、データは以下の構造を示すはずである:
- イベント中の効果がノードの地理的位置・人口密度・イベント発生地からの距離に依存する
- イベントの「規模／関心度」と効果量が単調に対応する
- 効果が指定時間窓の内部に時間的に局在する

Bancel は、これらの構造がデータに見出せず、代わりに **「解析者が何をどう予測したか」に効果が依存する構造**（＝ goal-oriented / experimenter psi）が見出されると論じたとされる。**この論証の詳細（どの検定でどの構造を棄却したか）は本セッションでは確認できていない。**

### 6.3 含意（3点）

**含意1: 「グローバル意識」仮説に対する、内部からの実質的反証**
GCP を「集合意識が物理現実に影響する証拠」として引用することは、**プロジェクト中枢の解析者自身によって否定されている**。D2（引き寄せ）・D1（Tufti）文脈で GCP を援用する言説は、この時点で一次資料的裏付けを失う。→ **最終報告書ではこの点を明示すべき**。

**含意2: experimenter psi 仮説は反証可能性を失う（分類 E）**
「効果は実験者/解析者の目標志向的な psi による」という仮説は、
- 効果が出れば → 実験者 psi
- 効果が出なければ → 実験者が動機づけられていなかった
と、**あらゆる結果を事後的に説明できてしまう**。これは Popper 的意味で反証不能であり、ブリーフの分類 **E（反証可能性がなく科学的仮説として扱いにくい）** に該当する。R7 に該当。

**含意3: 懐疑的説明との観測的識別不能性**
「goal-oriented experimenter psi」が予測するデータ構造（＝効果が解析者の選択に依存する）は、**懐疑側の説明（解析自由度＋選択バイアス＋多重比較）が予測する構造と同一**である。すなわち Bancel の発見は、**より単純な非 psi 説明で完全に説明可能**であり、Occam の剃刀は非 psi 説明を選ぶ。Bancel 自身のデータが、皮肉にも懐疑側の主張（Scargle, May & Spottiswoode）を裏付けている。

**判定への影響**: この3点により、GCP は「グローバル意識の証拠」としては **D（現在の証拠では支持されない）**、「experimenter psi の証拠」としては **E（反証可能性なし）** となる。どちらの読み方でも、Q3（意識が既知の物理経路を介さず外部物理現象に影響する再現可能な証拠）への肯定的回答にはならない。

---

## 7. 独立再解析

| 項目 | 内容 | 検証状態 |
|---|---|---|
| データ公開 | GCP は全生データを公開（noosphere.princeton.edu / global-mind.org）。**公開性そのものは GCP の方法論的美点**であり、正当に評価すべき | **[未確認]**（公開の事実は広く知られるが、本セッションでは当該サイトに到達できず） |
| May & Spottiswoode（9/11） | **唯一確認できた真に独立な再解析**。結論は**否定的**（有意性は選択窓に依存、独立には再現されず） | 結論 **[確認A]** |
| Scargle 2002 | 方法論批判であり、独立な数値再解析ではない | **[確認A]** |
| Bancel 2008 / 2017 | プロジェクト内部者による再解析。独立ではないが、**結論はグローバル意識仮説に否定的** | **[確認A]**（2017の結論） |
| 全期間（1998–2015）の第三者独立再解析 | **本調査では、GCP 外部の独立研究者による全期間再解析で肯定的結果を確認したものを一件も特定できなかった** | **確認できず**（＝存在しないことの証明ではない。R11 に留意） |
| 別ネットワークによる概念的追試 | GCP と独立に構築された RNG ネットワークによる同種実験の存在は **確認できず** | **確認できず** |

> **L3 判定にとって決定的**: GCP は **単一プロジェクト・単一ネットワーク・単一解析チーム**による単一の長期データセットである。「500回の反復」は同一装置・同一解析者による内部反復であり、**独立追試（independent replication）ではない**。R7（「論文がある」≠「科学的に支持されている」）に該当。

---

## 8. Level 判定・A–E 分類・星評価

### 8.1 Level ladder

| Level | 判定 | 根拠 |
|---|---|---|
| **L1** その主張を報告する論文が存在する | **✓ 達成** | Found. Phys. Lett. 15:537（2002）ほか、査読誌に複数掲載 |
| **L2** 統計的に有意な結果が報告されている | **✓ 達成** | 累積 Stouffer Z = 7.31、p = 1.333×10⁻¹³（500イベント合成）**[確認A]** |
| **L3** 独立研究者による追試が成功している | **✗ 不達成（厳格判定）** | ①500件は同一装置・同一チームの内部反復であり独立追試ではない ②確認できた唯一の独立再解析（May & Spottiswoode, 9/11）は**否定的** ③独立ネットワークによる概念的追試を確認できず |
| **L4** メタ分析でも効果が残る | **✗ 該当なし／不達成** | GCP の「累積 Z」は同一データセット内の Stouffer 合成であり、独立研究群のメタ分析ではない。独立研究群が存在しない以上、真のメタ分析は原理的に構成不能 |
| **L5** バイアス・デザイン・再現性を考慮しても頑健 | **✗ 不達成（強い否定）** | ①イベント選択の裁量が構造的に残る（§4.2）②時間窓・統計量の自由度（May & Spottiswoode が実証）③Scargle の publication/selection bias 批判が未解決 ④**プロジェクト内部の主任解析者 Bancel 自身が「グローバル意識仮説は支持されない」と結論**（§6）⑤事前登録レジストリの外部独立監査が確認できない |
| **L6** 主流科学で現象そのものが広く認められている | **✗ 不達成** | 物理学・神経科学の主流で認知されていない。既知の物理学に、意識がノード間の乱数相関を生じさせる機構は存在しない |

**到達 Level: L2（L3 以降はすべて不達成）**

### 8.2 A–E 分類

| 読み方 | 分類 | 理由 |
|---|---|---|
| 「集合意識が RNG に影響する」（GCP の当初仮説） | **D — 現在の証拠では支持されない** | 内部解析者 Bancel 2017 が明示的に否定。独立再解析は否定的。バイアス考慮後の頑健性なし |
| 「goal-oriented / experimenter psi による」（Bancel 2017 の代替仮説） | **E — 反証可能性がなく科学的仮説として扱いにくい** | あらゆる結果を事後説明可能。かつ懐疑側の非 psi 説明と観測的に識別不能（§6.3） |
| 「GCP データには帰無仮説からの統計的逸脱がある」（現象記述に限定） | **C — 検証可能だが証拠不足** | 逸脱の存在自体は検証可能だが、選択・解析自由度を統制した独立検証が欠落 |

### 8.3 Evidence 星評価

**★☆☆☆☆（Very Weak）**

**理由**:
- 表面的な統計量（Z = 7.31, p ≈ 10⁻¹³）は極めて強く見えるが、**L3（独立追試）と L5（バイアス頑健性）の両方が不達成**であり、統計量の大きさは証拠の強さに変換されない。
- 決定打は **Bancel 2017 の内部反証**。プロジェクトの主要解析者が「このデータはグローバル意識を支持しない」と査読誌に発表した以上、GCP を当該主張の証拠として提示することはできない。
- ☆☆☆☆☆（Unsupported）としない理由: 公開データが存在し、統計的逸脱の報告自体は査読を経ており、現象記述レベル（C）での検証可能性は残るため。

### 8.4 Red Team セルフチェック（ブリーフ §11）

- [x] **肯定側に偏っていないか** → Z=7.31 を額面通りに扱わず、内部反証と独立再解析を対置した
- [x] **否定側に偏っていないか** → データ公開の美点、査読掲載の事実、事前予測登録の存在を明記。「独立再解析が確認できない」を「存在しない」と断定していない
- [x] **cherry picking** → Nelson 側の反論（"Weighting the Parameters"）を明示。Nelson の反論内容が未確認である点も明記
- [x] **absence of evidence ≠ evidence of absence** → §7 で明記
- [x] **統計的有意 ≠ 実用的 effect size** → §3.1 注記（1イベントあたり平均 Z ≈ 0.33 の概算、計算由来を明示）
- [x] **replication failure を無視していないか** → May & Spottiswoode を中核に据えた
- [x] **メタ分析の publication bias** → GCP の「累積 Z」がメタ分析ではないことを明示

---

## 9. 確認できなかった事項（Phase 2 必須調査リスト）

**技術的原因**: WebFetch 全ドメイン egress-blocked ＋ WebSearch 予算枯渇（§冒頭）。

### 9.1 書誌情報
1. **Nelson & Bancel (2011) "Effects of Mass Consciousness"** — 掲載誌（*Explore* か *Journal of Scientific Exploration* か）、巻・号・頁、DOI、年 — **すべて未確認**
2. **Bancel & Nelson (2008) "The GCP: Identifying the source of psi"** — JSE 22(3) 309–? の終了頁、DOI/URL — **未確認**
3. **Bancel (2017)** — 頁 94–101（依頼文記載）の**確認未了**。DOI 10.1016/j.explore.2016.12.003 は Ovid の URL 由来であり、**Crossref 等での直接確認は未了**
4. **Scargle (2002)** — 依頼文「JSE 16:1」と検索結果「JSE 16(4), 571–578」が**矛盾**。正確な巻号・頁・正式タイトルの確定が必要
5. **May & Spottiswoode** — 発表年（2001 技術報告 / 2011 JSE 掲載）、掲載誌、巻号頁、DOI — **すべて未確認**
6. **Nelson "Weighting the Parameters"** — *Explore* 13(2) の頁、DOI — **未確認**
7. **Nelson, JAEX 論文**（Z=7.31 の出典候補）— 年・巻号・頁・DOI — **未確認**

### 9.2 数値・事実
8. **Nelson et al. 2002 の具体的な統計値**（各イベントの Z、当時のイベント数、当時の累積 Z）— **未確認**
9. **依頼文の「p ≈ 10⁻⁶ 台」の出典** — Z=7.31 と数学的に整合しない。原典照合必須
10. **ノード数「世界60–70箇所」** — 一次資料未確認。時期別の稼働ノード数推移も未確認
11. **netvar の正式な定義式・自由度の扱い・代替統計量の一覧** — §2.3 は [背景知識・要検証]。**GCP 公式ドキュメントまたは Bancel & Nelson 2008 での確認必須**
12. **May & Spottiswoode の再解析の具体的数値**（検定統計量、窓長、p 値）— **未確認**
13. **Scargle の論証の具体的内容**（どのバイアス機構をどう定量したか）— **未確認**
14. **Bancel 2017 の論証の詳細**（グローバル意識仮説のどの予測を、どの検定で棄却したか）— **未確認。§6.2 は要検証**
15. **Nelson の反論の内容**（"Weighting the Parameters" の主張）— **未確認**
16. **形式イベントレジストリの実装詳細** — 登録タイムスタンプの改変不能性、第三者監査の有無、「検討したが登録しなかった事象」の記録の有無 — **未確認だが評価上最重要**
17. **GCP 外部の独立研究者による全期間再解析の有無** — **確認できず**（不在の証明ではない）
18. **2015年以降のデータ収集継続状況と、それを用いた解析の有無** — **未確認**

---

## 10. CSV 行案（`evidence_database.csv`）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"Correlations of continuous random data with major world events",2002,"Nelson RD; Radin DI; Shoup R; Bancel PA","GCP / RNG network","世界的重大事象の時間帯に世界分散RNGネットワークの出力が期待値から逸脱する","Observational event-based RNG network study","4年分の連続データ; 事前指定イベント数は本調査で確認できず","確認できず","確認できず","確認できず","Partial(イベント予測は事前登録とされるが選択規則は未固定)","Yes","Internal(同一データセット内の反復)","No","No","Yes(著者側)","解析自由度/イベント選択バイアス/多重比較","★☆☆☆☆","10.1023/A:1023981519179","https://link.springer.com/article/10.1023/A:1023981519179","抄録のみ確認。具体的Z/p値は未確認。9/11集中解析は事後的(exploratory)"
"The GCP: Identifying the source of psi",2008,"Bancel PA; Nelson RD","GCP / RNG network","GCP効果の源(場かexperimenterか)の識別","Reanalysis / structural analysis","確認できず","確認できず","確認できず","確認できず","N/A(再解析)","Yes","Internal","No","No","部分的","experimenter psi / 解析自由度","★☆☆☆☆","確認できず","確認できず","JSE 22:309(依頼文)。本調査で書誌・内容とも確認できず"
"Effects of mass consciousness: changes in random data during global events",2011,"Nelson RD; Bancel PA","GCP / RNG network","集合意識がRNG出力に影響する","Observational event-based RNG network study","確認できず","確認できず","確認できず","確認できず","Partial","Yes","Internal","No","No","Yes(著者側)","解析自由度/イベント選択バイアス","★☆☆☆☆","確認できず","確認できず","掲載誌(Explore/JSE)・巻号・頁すべて未確認"
"Searching for Global Consciousness: A 17-Year Exploration",2017,"Bancel PA","GCP / RNG network","17年の累積結果はグローバル意識仮説を支持せず、個人に結びついたgoal-oriented effectによる","Structural reanalysis of 17-year dataset","約500イベント(1998-08〜2015-12)","累積Z=7.31(=約7標準偏差); 1イベント平均Z≈0.33(単純計算)","1.333e-13(片側、二次情報。要原典確認)","確認できず","Partial(pre-registered event predictionsとされる)","Yes","Internal","No","No","No(グローバル意識仮説を否定)","goal-oriented/experimenter psi、および解析自由度+選択バイアス(非psi説明と識別不能)","★☆☆☆☆","10.1016/j.explore.2016.12.003","https://pubmed.ncbi.nlm.nih.gov/28279629/","内部者による実質的反証。GCPを『集合意識の証拠』とする引用の根拠を崩す最重要文献"
"Commentary: Was There Evidence of Global Consciousness on September 11, 2001?",2002,"Scargle JD","GCP / 批判","GCPの9/11解析はpublication/selection biasを排除できていない","Methodological critique","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","N/A","No","publication bias / selection bias / 実験手続きのkey limiting feature","N/A(批判文献)","確認できず","https://journalofscientificexploration.org/","JSE 16(4) 571-578(検索確認)。依頼文の『16:1』と矛盾、要確定。Nelsonの『確立された』との結論に不同意"
"Global Consciousness Project: An Independent Analysis of the 11 September 2001 Events",確認できず,"May EC; Spottiswoode SJP","GCP / 独立再解析","9/11期間のGCPデータのランダム性に統計的に有意な変化はない","Independent reanalysis","9/11前後のGCPネットワークデータ","有意差なし","非有意(具体値は確認できず)","確認できず","No","確認できず","N/A","Yes(独立再解析)","No","No(否定的)","時間窓の任意性。窓が数分短いか30分長ければ偶然と整合","N/A(批判文献)","確認できず","https://www.jsasoc.com/docs/Sep1101.pdf","本調査で確認できた唯一の真に独立な再解析。結果は否定的。発表年・掲載誌は未確認"
"Weighting the Parameters, a Response to Bancel's Searching for Global Consciousness",2017,"Nelson RD","GCP / 著者側反論","Bancelのgoal-oriented解釈への反論","Commentary / reply","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","N/A","Yes(著者側)","—","N/A(反論文献)","確認できず","https://pubmed.ncbi.nlm.nih.gov/28108111/","Explore 13(2)同号。Journal of Nonlocalityにも掲載。反論内容は本調査で未確認"
```

> **CSV 取り込み時の注意**: 上記で `確認できず` としたセルは、Phase 2 で原典確認が取れるまで**推測値で埋めてはならない**（R4）。

---

## 11. Phase 2 への要約提言

1. **GCP を「意識が物理現実に影響する証拠」として提示してはならない。** プロジェクト中核の解析者 Bancel 自身が 2017年の査読論文で当該仮説を否定している。これは外部懐疑論より強い否定である。
2. **Z = 7.31 / p ≈ 10⁻¹³ という数字を単独で示さないこと。** 500イベント合成値であり、1イベント平均では Z ≈ 0.33 に過ぎず、かつ L3・L5 不達成のため証拠の強さに変換されない（R7, R11）。
3. **9/11 の事例は、GCP 肯定論の代表例であると同時に、最も明確な反証事例でもある**（May & Spottiswoode の独立再解析で有意性消失）。第08章ではこの対比を中心に据えるとよい。
4. **experimenter psi への退避は、反証可能性の放棄である**ことを明記（分類 E）。かつ非 psi 説明と観測的に識別不能。
5. **本レポートの [未確認] 項目は再調査必須。** 特に §9.1 の書誌7件と §9.2 の数値項目。
