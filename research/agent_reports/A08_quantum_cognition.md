# A08 / D4c: Quantum Cognition（量子認知）

担当: D4c
作成日: 2026-08-28
ルール適用: **R8（quantum cognition＝数学的形式の応用 vs quantum brain＝脳内物理的量子現象の主張 の峻別）を本レポートの中心軸とする**。R4（捏造禁止）に従い、確認できなかった項目はすべて「**確認できず**」と明記した。

---

## ⚠️ 本調査の技術的制約（先に明示）

本セッションの実行環境では以下の制約があり、**R6（原論文/出版社ページまでの確認）を完全には満たせなかった**。

| 制約 | 内容 |
|---|---|
| WebFetch 全面遮断 | `pnas.org`, `cambridge.org`, `arxiv.org`, `doi.org`, `api.crossref.org`, `pmc.ncbi.nlm.nih.gov`, `onlinelibrary.wiley.com`, `en.wikipedia.org`, 著者個人サイト等、**試行した全ドメインが network egress proxy によりブロック**（`EGRESS_BLOCKED`）。 |
| 直接 HTTP 不可 | Bash からの `curl` も全ドメインで接続不可（HTTP コード 000 / CONNECT tunnel 403）。 |
| WebSearch 予算枯渇 | セッション共有の WebSearch 予算（200回）を消費済みのため、追加検索も不可。 |

したがって本レポートの各記述には、以下の**検証レベル・タグ**を付す。

- **[V-検索確認]** … 検索結果に出版社/PubMed/arXiv の該当ページが実在し、書誌情報が一致したもの（＝論文の実在と書誌は確認済み。本文精読は未達）
- **[V-要約]** … 検索エンジンの要約経由で得た内容。**原文直接確認は未達**。数値・引用文は再確認が必須
- **[未確認]** … 確認できず
- **[分析]** … 本レポート執筆者の論理的分析であり、文献からの引用ではない

**Phase 2 以降でネットワーク制約が解けた場合、[V-要約] タグの全項目を原論文で再確認すること。**

---

## 1. 概要

quantum cognition（量子認知）は、**量子力学の数学的形式（ヒルベルト空間、射影測定、非可換オブザーバブル、干渉項）を、人間の判断・意思決定データの記述モデルとして流用する認知科学の一分野**である。

本ミッション（「意識が外部の物理的現実に影響するか」）との関係で、最も重要な結論を先に述べる：

> **quantum cognition は「意識が物理現実に作用する」という主張の証拠には一切ならない。**
> **その理由は懐疑派の批判ではなく、この分野の主導的研究者自身（Busemeyer, Bruza, Pothos, Wang）が「脳が量子コンピュータであるとは主張していない」「物理には関心がない」と繰り返し明言しているからである。**

つまりこの分野は、Reality Transurfing / Law of Attraction 系の言説が援用する際に**最も典型的に誤用される領域**でありながら、**著者自身が誤用を封じる注記を付けている**という構造を持つ。R8 が要求する区別は、本分野においては懐疑派の解釈ではなく**当事者の公式見解**である。

---

## 2. 何をしている分野か

### 2.1 数学的にやっていること

古典確率論（Kolmogorov）は、事象を**集合**として表し、可換な代数構造を持つ。すなわち：

- 全確率の法則 `P(B) = Σ_i P(A_i)P(B|A_i)` が成立する
- 事象の交わりは順序に依存しない `P(A∩B) = P(B∩A)`
- すべての事象は単一の標本空間上の同時分布を持つ（joint distribution が存在）

量子確率論（von Neumann）は、事象を**ヒルベルト空間の部分空間への射影作用素**として表す。この結果：

- 射影作用素が非可換（`P_A P_B ≠ P_B P_A`）の場合、**測定順序が結果を変える**（order effect が自然に出る）
- 経路の重ね合わせにより**干渉項**が生じ、全確率の法則が破れうる
- 非可換なオブザーバブル間には**同時分布が存在しない**（＝ contextuality）

quantum cognition の主張は、「人間の信念状態を単一の同時確率分布で表せない（＝質問は文脈を作り、前の質問が後の質問の意味を変える）」という認知的直観を、この形式で数式化すると**古典モデルより簡潔かつ制約の強い記述が得られる**、というものである。

### 2.2 やっていないこと（R8 の核心）

- 脳内でニューロンが量子重ね合わせ状態を保つ、とは主張していない（＝ Penrose–Hameroff の Orch-OR とは**別物**）
- プランク定数 ħ も、物理的な量子系も、デコヒーレンス時間も、モデルに登場しない
- 「観測者の意識が外界の物理系を collapse させる」という主張とは**無関係**
- ここでの「測定」＝**被験者に質問すること**、「状態」＝**被験者の認知的信念状態のモデル表現**、「collapse」＝**回答後にモデル上の状態ベクトルが更新されること**

[分析] つまり本分野の「観測」も「崩壊」も、**その人の頭の中の表現に閉じている**。外部の物理系は一切登場しない。

### 2.3 主要研究者と系統

| 系統 | 主要人物 | 特徴 |
|---|---|---|
| Indiana / Ohio State 系 | Jerome R. Busemeyer, Zheng (Joyce) Wang, Richard M. Shiffrin | 意思決定・判断、QQ equality、干渉効果。心理学寄り |
| City/Warwick 系 | Emmanuel M. Pothos | BBS target article。認知モデリング一般 |
| QUT 系 | Peter D. Bruza | 情報検索・意味論への応用 |
| Brussels 系 | Diederik Aerts ほか | 概念結合（conceptual combination）、Hampton の over/under-extension データ、"Guppy effect"。ヒルベルト空間を超える枠組みも提案 [V-検索確認: arXiv 1604.08268 "Quantum Cognition Beyond Hilbert Space I: Fundamentals", arXiv 1807.11036 "Modeling Human Decision-making: An Overview of the Brussels Quantum Approach"] |
| Växjö 系 | Andrei Khrennikov ほか | quantum instrument / open system への一般化。後述の RRE 問題の指摘元 |

**[未確認]** Aerts 系の個別実験の N・effect size・査読誌の詳細は、本セッションでは原論文にアクセスできず確認できなかった。Hampton (1988) の概念結合データの再解析が中心であり、Aerts 自身による新規の大規模実験の有無は要確認。

---

## 3. 主要研究（表）

### 3.1 一次文献の書誌

| # | 文献 | 書誌 | DOI | 検証 |
|---|---|---|---|---|
| S1 | Busemeyer, J. R., & Bruza, P. D. (2012). *Quantum Models of Cognition and Decision* | Cambridge University Press | **[未確認]**（書籍 DOI 未確認。ペーパーバック ISBN 9781107419889 [V-要約]） | [V-検索確認] Cambridge Core に書籍ページ実在 |
| S2 | Pothos, E. M., & Busemeyer, J. R. (2013). Can quantum probability provide a new direction for cognitive modeling? | *Behavioral and Brain Sciences*, **36**(3), 255–274 | **10.1017/S0140525X12001525** | [V-検索確認] Cambridge Core / PhilPapers で一致 |
| S3 | Wang, Z., & Busemeyer, J. R. (2013). A quantum question order model supported by empirical tests of an a priori and precise prediction | *Topics in Cognitive Science*, **5**(4), 689–710 | **10.1111/tops.12040** | [V-検索確認] Wiley / PubMed 24027203 |
| S4 | Wang, Z., Solloway, T., Shiffrin, R. M., & Busemeyer, J. R. (2014). Context effects produced by question orders reveal quantum nature of human judgments | *PNAS*, **111**(26), 9431–9436 | **10.1073/pnas.1407756111** | [V-検索確認] PNAS ページ実在 |
| S5 | Pothos, E. M., & Busemeyer, J. R. (2013). Quantum principles in psychology: the debate, the evidence, and the future（BBS 著者応答） | *Behavioral and Brain Sciences*, 36(3) | **[未確認]** | [V-検索確認] PubMed 23814869 |
| S6 | Busemeyer, J. R., & Wang, Z. (2015). What is quantum cognition, and how is it applied to psychology? | *Current Directions in Psychological Science*, **24**(3), 163–169 | **[未確認]**（SAGE 掲載を確認） | [V-検索確認] |
| S7 | Wang, Z., & Busemeyer, J. R. (2016). Interference effects of categorization on decision making | *Cognition*（ScienceDirect PII S0010027716300191） | **[未確認]** | [V-検索確認] |
| S8 | （近年レビュー）An overview of the quantum cognition research program | *Psychonomic Bulletin & Review* | **10.3758/s13423-025-02675-9** | [V-検索確認] 著者名 **[未確認]** |

### 3.2 現象別の整理

#### (a) Question order effects（質問順序効果）

| 項目 | 内容 |
|---|---|
| 代表研究 | S4: Wang, Solloway, Shiffrin & Busemeyer (2014) PNAS |
| データ | **70件の全米規模世論調査**（過去約10年分のアーカイブ）＋ **2件の実験室実験** [V-要約] |
| N（個人） | **[未確認]** — 各調査の個票 N の合計は確認できず。「70 national surveys」は調査**件数**であり被験者数ではない点に注意 |
| 予測 | **QQ equality**（quantum question equality）：2つの二値質問 A, B について、`q = [p(Ay,Bn) + p(An,By)] − [p(By,An) + p(Bn,Ay)] = 0`。**自由パラメータ 0 個**のノンパラメトリック予測 ※この式形は文献知識に基づく記載であり、**原文での確認は未達 [未確認]** |
| 予測の事前性 | **a priori**（データを見る前に量子形式から導出）と著者は主張。ただし **preregistration（事前登録）ではない**。70件の調査は既存アーカイブからの選択であり、**選択基準の事前登録は確認できず [未確認]** |
| 主要な統計結果 | 順序効果ペア間の相関 **r = −0.82**（QQ equality は切片 0・傾き −1 の直線を予測）[V-要約] |
| effect size | **[未確認]** — 各調査での順序効果そのものの大きさ（%ポイント差）、q の平均値と CI、検定統計量は原文未確認 |
| 競合モデルとの比較 | 著者は「既知の認知的制約からは導けない予測」と主張 [V-要約]。**古典ベイズモデル / anchoring-adjustment モデルとの AIC/BIC/Bayes factor による定量比較の有無は確認できず [未確認]** |

[分析] **方法論上の重大な注意点**：QQ equality は `q = 0` という**帰無仮説型の予測**である。「70件で棄却されなかった」は、統計的には**帰無仮説を棄却できなかった**ことを意味し、**検出力（power）が示されない限り強い支持証拠にならない**。世論調査データはノイズが大きく、小さな q の逸脱を検出する力は限られる。R11（absence of evidence ≠ evidence of absence）がここでも効く。原論文が equivalence test や power analysis を報告しているかは **[未確認]** であり、Phase 2 で最優先で確認すべき点。

#### (b) Conjunction / disjunction fallacy（連言・選言錯誤）

| 項目 | 内容 |
|---|---|
| 元現象 | Tversky & Kahneman の Linda 問題（連言錯誤）。古典確率の単調性 `P(A∩B) ≤ P(A)` の破れ |
| 量子的説明 | 質問順序に依存した射影の連鎖で `P(A then B) > P(B)` を許す構成 |
| 代表研究 | Busemeyer, Pothos, Franco & Trueblood (2011) *Psychological Review*「A quantum theoretical explanation for probability judgment errors」**書誌詳細・DOI 確認できず [未確認]**（本セッションでは検索到達せず） |
| **反証的研究** | **Boyer-Kassem, T., Duchêne, S., & Guerci, E. (2016). Quantum-like models cannot account for the conjunction fallacy. *Theory and Decision*, 81(4), 479–510. DOI 10.1007/s11238-016-9549-9** [V-検索確認] |
| その内容 | 「信念を量子状態で表現する主要な quantum-like モデル群を、従来の連言錯誤実験とは異なる question order effect 配置で3通りに検証。**得られた実験結果は quantum-like モデルの予測と食い違う**」[V-要約] |
| N / effect size | **[未確認]**（原文アクセス不可） |

#### (c) Violations of the sure-thing principle（確実性原理の破れ／disjunction effect）

| 項目 | 内容 |
|---|---|
| 元現象 | Tversky & Shafir (1992) の二段階ギャンブル・囚人のジレンマ。A が起きても起きなくても x を選ぶのに、不明だと x を選ばない |
| 量子的説明 | 「不明」条件では経路の重ね合わせによる**破壊的干渉**で選択確率が下がる、とモデル化 |
| **再現性の実態** | **Kühberger, Komunska & Perner (2001) は「choice under risk」問題の再現に4回失敗し、反復ギャンブルにおいて人は sure-thing principle を破らないと結論**［V-要約］。掲載誌・巻号 **[未確認]** |
| 反論 | 「両再現チームとも disjunction effect を検出する検出力が不十分だった可能性」/ Li et al. (2012) はワールドカップ・シナリオの概念的追試で支持、二段階ギャンブル改変版では支持は限定的 [V-要約]、書誌 **[未確認]** |
| 追加の追試 | 「Revisiting Disjunction Effect: Replication of Tversky and Shafir (1992) and extension comparing between and within subject designs」（ScienceDirect PII S0167487020301070、2020年頃）[V-検索確認]、**掲載誌名・結果 [未確認]** |
| モデル比較研究 | 「The Disjunction Effect in two-stage simulated gambles. An experimental study and comparison of a heuristic logistic, Markov and quantum-like model」*Cognition*（PII S001002851930252X, PubMed 31865226, 2019/2020）[V-検索確認]。**heuristic logistic / Markov / quantum-like の3モデル比較を明示的に行った重要文献だが、結果は [未確認]** |
| 批判 | Lambdin & Burdsall「The disjunction effect reexamined: relevant methodological issues and the fallacy of unspecified percentage comparisons」（*OBHDP*, PII S0749597806000409）[V-検索確認]：**方法論的問題と「未指定パーセンテージ比較の誤り」を指摘** |

[分析] **これは quantum cognition にとって深刻な問題である。** disjunction effect は量子モデルの旗艦的な説明対象の一つだが、**元現象自体の再現性が争われている**。説明対象の存在が不安定なら、それを説明するモデルの評価も不安定になる。

#### (d) Interference in categorization–decision（カテゴリ判断→意思決定の干渉）

| 項目 | 内容 |
|---|---|
| 代表研究 | Townsend et al. (2000) の paradigm を Busemeyer, Wang & Lambert-Mogiliansky (2009) が追試し、干渉の「方向」を発見。**3実験で干渉効果を再現** [V-要約]、書誌詳細 **[未確認]**（*Journal of Mathematical Psychology* と思われるが確認できず） |
| 主張 | 「**量子認知モデルのみが**、カテゴリ判断が後続の意思決定に及ぼす干渉効果を a priori に予測し、それが実験で系統的に生じた」[V-要約] |
| 理論的対比 | Markov 理論は全確率の法則に従うが doubly stochastic 則には従わない。量子理論は逆（全確率の法則を破るが doubly stochastic 則に従う）[V-要約] — **これは検証可能な弁別的予測であり、この分野で最も falsifiable な主張のひとつ** |
| 追加検証 | Wang & Busemeyer (2016) *Cognition*（S7）が新しい「X-D」試行型を導入して頑健性・感度を検証 [V-要約] |
| **独立追試** | **[未確認]** — Busemeyer グループ**外**による直接的独立追試の有無を確認できなかった。Phase 2 の最重要確認事項 |
| N / effect size | **[未確認]** |

---

## 4. 著者自身による「非物理的主張」の明言（R8 の核心）

### 4.1 確認できた明言

**(1) Busemeyer & Bruza (2012), *Quantum Models of Cognition and Decision*（S1）**

> "does not assume a physics background or **a quantum brain**"
> （物理学の予備知識も**量子的な脳**も前提としない）

[V-要約] この文言は Cambridge University Press の書籍説明／序論的記述として複数のソースに現れることを確認した。**ただし「序文（preface）の何ページの何行目か」までは特定できていない [未確認]**。Phase 2 で原書 preface の確認が必要。

**(2) Busemeyer による明示的な否定（帰属先の特定が必要）**

> "We are not interested in physics; neither do we claim the brain is a quantum computer. Our interest lies solely in the application of mathematical principles from quantum probability theory to behavioral data observed in social and behavioral sciences."
> （我々は物理学に関心はない。脳が量子コンピュータであるとも主張しない。我々の関心はもっぱら、量子確率論の数学的原理を、社会科学・行動科学で観測される行動データに応用することにある。）

[V-要約] **⚠️ 重要な注意**：この一文は検索エンジンの要約経由で得たものであり、**どの文献の何ページかを特定できていない [未確認]**。Busemeyer & Wang (2015, *Current Directions*, S6)、Busemeyer らの *Annual Review of Psychology* 論文、または Busemeyer & Bruza (2012) のいずれかの可能性が高いが、**R4 の観点から、出典を特定するまで「Busemeyer の逐語引用」として最終報告書に載せてはならない**。

**(3) Pothos & Busemeyer (2013) BBS target article（S2）の趣旨**

> "The research is not concerned with whether the brain is a quantum computer, and instead uses quantum theory as a fresh conceptual framework and a coherent set of formal tools for explaining puzzling empirical findings in psychology."
> （この研究は脳が量子コンピュータかどうかには関わらない。代わりに量子理論を、心理学の不可解な経験的知見を説明するための新鮮な概念枠組みおよび首尾一貫した形式的道具立てとして用いる。）

[V-要約] **同上、逐語性の確認が未達 [未確認]**。ただしこの趣旨（＝量子脳仮説に依拠しない）が target article の中心的な自己規定であることは、複数の二次文献で一貫している。

**(4) 分野全体の自己規定**

> "all current quantum cognitive models do not rely on a quantum brain hypothesis, which has been heatedly contested"
> （現行の量子認知モデルはいずれも、激しく論争されてきた量子脳仮説に依拠していない）

[V-要約] 出典 **[未確認]**。

### 4.2 [分析] R8 の適用結論

上記のいずれの逐語引用が最終的に確定するかにかかわらず、**この分野の自己規定は一貫している**：

| | quantum cognition | quantum brain（Orch-OR 等） |
|---|---|---|
| 主張の種類 | **数学的形式の応用**（記述モデル） | **物理的実在の主張**（脳内で量子過程が起きている） |
| ħ・物理定数 | 登場しない | 必須 |
| デコヒーレンス問題 | 無関係 | 致命的争点（Tegmark 批判） |
| 「測定」の意味 | 被験者への質問 | 物理的測定 |
| 「状態」の実在性 | モデル上の表現。実在主張なし | 物理的実在の主張 |
| 反証の仕方 | 行動データとのフィット | 神経生物学的実験 |
| 本ミッションとの関係 | **意識→物理現実 の主張とは無関係** | 仮に真でも「意識→**外部**物理現実」は導けない |

**したがって R8 に従い、以降のすべての章で「quantum cognition の成功／失敗」を「意識が物理現実に作用する証拠」として扱ってはならない。**

---

## 5. 批判とモデル比較

### 5.1 BBS peer commentary（2013, Vol. 36 Issue 3）

BBS は target article に多数のオープンピア論評を併載する形式であり、S2 にも懐疑的論評が多数付いた。本セッションで**実在を確認できた**論評：

| 論評 | 出典 | 論旨（[V-要約]） |
|---|---|---|
| **Lee, M. D., & Vanpaemel, W. — "Quantum models of cognition as Orwellian newspeak"** | *BBS*, 36(3), 295–296 [V-検索確認]（Cambridge Core にページ実在、著者は UC Irvine の M. D. Lee の publication list でも確認）。DOI **[未確認]** | タイトルが示す通り、**量子形式の導入が説明力を増やさず、既存の説明を新しい語彙で言い換えているだけではないか**という批判。詳細な論証内容は **[未確認]** |
| "The implicit possibility of dualism in quantum probabilistic cognitive modeling" | *BBS*, 36(3) [V-検索確認]。著者・ページ **[未確認]** | 量子確率的認知モデリングに**心身二元論が暗に入り込む可能性**の指摘。**本ミッションにとって極めて重要な論評**（＝まさに誤用のリスクを内部から指摘） |
| "Cold and hot cognition: Quantum probability theory and realistic psychological modeling" | *BBS*, 36(3) [V-検索確認]。著者 **[未確認]** | 現実的な心理学的モデリングとの整合性への疑義 |
| "Quantum probability and cognitive modeling: Some cautions and a promising direction in modeling physics learning" | *BBS*, 36(3), PubMed 23673031 [V-検索確認]。著者 **[未確認]** | 「いくつかの警告」を明示 |
| "Can quantum probability help analyze the behavior of functional brain networks?" | *BBS*, 36(3), PubMed 23673025 [V-検索確認]。著者 **[未確認]** | 脳ネットワーク解析への適用可能性の検討 |
| 著者応答: Pothos & Busemeyer, "Quantum principles in psychology: the debate, the evidence, and the future" | *BBS*, 36(3), PubMed 23814869 [V-検索確認] | 論評への反論 |

**[未確認]** BBS 36(3) の論評は全部で数十本あるとみられるが、本セッションでは上記以外のタイトル・著者を確認できなかった。**Phase 2 で BBS 36(3) の目次を取得し、懐疑的論評を網羅すべき。**

### 5.2 「柔軟すぎて反証不可能」批判

これは quantum cognition への最も繰り返される批判である。

- 「量子力学の形式は、古典的集合論的形式に対して**モデリングの柔軟性**を提供する。しかしこの柔軟性には重大な批判が伴う：**モデルの柔軟性は、弁別的な予測を生まないまま既存データに適合してしまう可能性があり、反証可能性への懸念を生む**」[V-要約]
- Lee & Vanpaemel の "Orwellian newspeak" というタイトル自体が、この系統の批判を象徴する [V-検索確認]

[分析] **ただし公平を期すため、この批判が当たらないケースも明記する必要がある**：
- **QQ equality は自由パラメータ 0 個**であり、原理的にはこの批判の例外である。1個の逸脱例で反証されうる形をしている。
- 逆に、conjunction fallacy や disjunction effect を説明する量子モデルは、初期状態ベクトルと複数の回転角（自由パラメータ）を持ち、**この批判が直撃する**。
- したがって「quantum cognition は反証不可能」は**過度な一般化**であり、モデルごとに評価すべきである（R11）。

### 5.3 「そもそも量子である必要があるのか」批判

**Moreira, C., & Wichert, A. "Are Quantum Models for Order Effects Quantum?" *International Journal of Theoretical Physics*, DOI 10.1007/s10773-017-3424-5 / arXiv:1706.05080** [V-検索確認]（年は DOI から 2017 と推定、**[未確認]**）

> 「射影のみを含むモデルに、量子的原理が本当に必要なのかを問う。**量子的射影モデルが古典的射影に対して何らかの優位性を持つのか**を検討する」[V-要約]

[分析] これは形式論として最も切れ味のある批判である。もし順序効果が**任意の非可換な射影／状態更新規則**で説明できるなら、「量子」というラベルは説明的仕事をしていない（＝ Lee & Vanpaemel の批判と接続する）。

### 5.4 内部整合性の問題：QOE と RRE の両立不能

**「Beyond-Quantum Modeling of Question Order Effects and Response Replicability in Psychological Measurements」（arXiv:1508.03686）** [V-検索確認]、著者 **[未確認]**（Khrennikov / Basieva 系と推定）

> 「**質問順序効果（QOE）と応答再現性（RRE）は、Hilbert 空間量子認知を認知心理学の普遍的に妥当なパラダイムとして受け入れることに対する深刻な挑戦である**」[V-要約]

**「Modeling combination of question order effect, response replicability effect, and QQ-equality with quantum instruments」*Journal of Mathematical Psychology*（ScienceDirect PII S0022249620301152 / arXiv:2010.10444）** [V-検索確認]、著者 **[未確認]**（Ozawa & Khrennikov と推定）

> 「**射影公準に基づく従来の量子測定理論は、質問順序効果（QOE）と応答再現性効果（RRE）の組み合わせを説明できない**。この困難は quantum instrument に基づく一般測定理論を用いることで解決できる」[V-要約]

[分析] これは**分野内部からの、しかし極めて重い批判**である。RRE（同じ質問を繰り返せば同じ答えが返る）は自明な行動的事実だが、**Wang–Busemeyer 型の射影モデルはこれと QOE を同時に満たせない**。「一般化された quantum instrument に移行すれば解決する」という応答は、**モデルの自由度をさらに増やすことで解決している**ため、5.2 の「柔軟性ゆえの反証困難」批判を強化する側面がある。

### 5.5 実証的反証

| 研究 | 結果 |
|---|---|
| Boyer-Kassem, Duchêne & Guerci (2016), *Theory and Decision* 81(4), 479–510, DOI 10.1007/s11238-016-9549-9 | 「実験結果は quantum-like モデルの予測と**食い違う**」[V-要約] |
| Boyer-Kassem, Duchêne & Guerci (2016), *Mathematical Social Sciences* **80**, 33–46（"Testing quantum-like models of judgment for question order effect" / arXiv:1501.04901） [V-検索確認] | 具体的結論 **[未確認]**。タイトルと同一著者グループの姿勢から批判的検証と推定されるが、**推定で書いてはならない** |
| Brody, D. C. (2024). "Yes, Prime Minister, question order does matter — and it's certainly not classical! But is it quantum?" arXiv:2409.08930（SSRN abstract_id=5213878）[V-検索確認] | Ipsos 世論調査データを用い、**古典確率では説明できないが、量子確率で説明できるか**は疑問符付き、というスタンス（タイトルより）。査読誌掲載の有無 **[未確認]** |

### 5.6 モデル比較（AIC / BIC / Bayes factor）— 本タスクの重要要求項目

**結論：本セッションでは、quantum モデルが古典モデルに AIC/BIC/Bayes factor で勝っていることを示す具体的数値を、原論文で確認できなかった [未確認]。**

確認できたのは以下のみ：

1. **QQ equality（S4）は自由パラメータ 0 個**であり、そもそも AIC/BIC のようなパラメータ数ペナルティ型の比較を要さない形式の予測である [V-要約]。これは著者側の最強の論拠。
2. 「The Disjunction Effect in two-stage simulated gambles. An experimental study and comparison of a **heuristic logistic, Markov and quantum-like model**」*Cognition*（PubMed 31865226）が明示的な3モデル比較を行っている [V-検索確認] が、**結果は確認できず [未確認]**。
3. 一般論として「量子確率的アプローチは、連言・選言錯誤、概念の over-/under-extension、unpacking effect、期待効用パラドクスのモデリングにおいて古典 Kolmogorov 確率論アプローチに対して有意な優位を示す」[V-要約] という記述はあるが、**具体的な情報量規準の数値を伴っていない**。

[分析] **これは本レポートで最も重要な「確認できなかった事項」である。**「量子モデルが古典モデルに勝つ」という主張が、
- (i) 同じ自由度で比較されているのか、
- (ii) 交差検証や予測精度で比較されているのか、
- (iii) 単に「フィットが良い」だけなのか、

が確定しない限り、**Level 判定を L3 以上に引き上げることはできない**。Phase 2 で最優先に確認すべき。

---

## 6. 再現性

| 論点 | 状況 |
|---|---|
| **元現象の再現性** | 質問順序効果そのもの（世論調査における順序効果）は、認知心理学・調査方法論で**確立した現象**であり、量子認知とは独立に頑健。ここは L5–L6 相当。連言錯誤も頑健。**一方、disjunction effect（sure-thing 違反）は再現性が争われている**（Kühberger et al. 2001 の4回の再現失敗 [V-要約]） |
| **QQ equality の事前登録追試** | **確認できず [未確認]**。本セッションの検索範囲では、QQ equality を対象とした **preregistered replication は発見できなかった** |
| **QQ equality の独立検証** | 限定的に存在すると見られる。Brody (2024, arXiv:2409.08930) が Ipsos データで独立に検討 [V-検索確認]。Boyer-Kassem ら (2016, *MSS* 80:33–46) が独立に検証 [V-検索確認]（結果 **[未確認]**）。**Busemeyer/Wang グループ外による、QQ equality を明示的に確認した査読済み追試の有無は確認できず [未確認]** |
| **興味深い派生検証** | 「Auditing Question-Order Effects in Large Language Models with the QQ Equality: Mechanism Characterization and a Saturation Caveat」（arXiv:2607.17219）[V-検索確認]。**LLM に QQ equality を適用する研究が存在する**。[分析] これは R8 にとって決定的に示唆的である：**QQ equality は「脳」でなくても、Transformer でも成立しうる形式的性質**であり、基質（substrate）に対して中立である。「QQ equality が成り立つ＝人間の判断が量子的である」という推論は成立しない |
| **カテゴリ判断→意思決定干渉の独立追試** | **確認できず [未確認]**。Busemeyer グループによる内部追試（2009年3実験、2016年追加実験）は確認 [V-要約] だが、**外部グループによる直接追試は未確認** |
| **一般的な再現性文脈** | S2〜S4 はいずれも心理学の replication crisis 以前〜同時期の研究であり、preregistration・open data の慣行が確立する前のもの。S4 の70調査は**アーカイブデータの二次分析**であり、調査の選択基準の事前規定が確認できない限り、selection bias の可能性を排除できない [分析] |

---

## 7. 誤用パターン

本ミッションの文脈（Reality Transurfing / Law of Attraction）で観察される、quantum cognition の典型的誤用を分解する。

### 誤用 A：「科学が人間の心は量子的だと証明した」
- **実際**：量子確率論という**数学**が、一部の行動データの**記述**に有用な場合がある、というだけ。「心が量子的である（物理的実在として）」は主張されていない。
- **著者の否認**：§4 参照。

### 誤用 B：「量子認知 → 脳は量子コンピュータ → 意識が波動関数を collapse させる → 思考が現実を作る」
- **[分析] この連鎖には最低3つの飛躍がある**：
  1. quantum cognition → quantum brain：**著者自身が明示的に否定**（R8）。
  2. quantum brain →「意識が collapse を起こす」：仮に脳内量子過程があっても、von Neumann–Wigner 型の「意識が collapse を起こす」解釈は導かれない（D4a/D4b 領域の論点）。
  3. 「意識が collapse を起こす」→「思考が**外部**の現実を作る」：仮に (2) を認めても、collapse するのは**観測者が相互作用した系**であって、離れた場所の出来事や自分の人生の展開ではない（R9）。
- 誤用 B は 3 段の飛躍を 1 本の矢印に潰す。

### 誤用 C：「量子モデルは古典確率より正しい。だから量子的世界観が正しい」
- **実際**：モデル選択の議論であり、存在論の議論ではない。しかも §5.6 の通り、**定量的なモデル比較の勝敗自体が本セッションでは確認できていない**。
- さらに §5.3（Moreira & Wichert）の通り、**「量子である必要があるのか」自体が争われている**。

### 誤用 D：「観測が結果を変える（順序効果）＝ 観測者が現実を作る」
- **実際**：順序効果で変わるのは「**その人が報告する意見**」であって、外界の事実ではない。質問 A の後に質問 B を聞くと B への回答が変わるのは、**A を考えたことがその人の思考の文脈を変える**という、完全に心理学的な現象である。**因果経路は「質問 → 本人の認知 → 本人の発話」であり、本人の内部で閉じている**（R9, R10）。

### 誤用 E：タイトルの独り歩き
- S4 の論文タイトルは "…reveal **quantum nature** of human judgments"（人間の判断の**量子的本性**を明らかにする）である。**このタイトル自体が、本文の慎重な自己限定より強い印象を与える**。一般向け言説はタイトルだけを引用する（R6 が禁じるパターン）。
- [分析] 本ミッションの最終報告書では、**「著者のタイトル」と「著者の主張」を分けて提示する**必要がある。

---

## 8. Level 判定・A–E 分類

主張ごとに分けて判定する（混同厳禁）。

| # | 主張 | Level | 分類 | Evidence | 根拠 |
|---|---|---|---|---|---|
| QC-1 | 質問順序効果・連言錯誤といった、古典確率で扱いにくい判断現象が実在する | **L5** | **A** | ★★★★☆ | 現象そのものは調査方法論・認知心理学で確立。ただし disjunction effect は例外（後述 QC-1b） |
| QC-1b | disjunction effect（sure-thing 原理違反）が頑健に存在する | **L2** | **C** | ★★☆☆☆ | Kühberger et al. (2001) が4回再現失敗 [V-要約]。追試結果が混在 |
| QC-2 | 量子確率の**数学的形式**が、これらの現象を簡潔に記述できる | **L3〜L4** | **A/B** | ★★★☆☆ | 形式的に可能なことは自明に近い。QQ equality は70調査で支持 [V-要約]。ただし独立追試・事前登録追試は未確認 |
| QC-3 | 量子確率モデルが**古典モデルより優れている**（情報量規準・予測精度で） | **L2** | **C** | ★★☆☆☆ | §5.6 の通り**具体的なモデル比較数値を確認できず**。Moreira & Wichert・Boyer-Kassem らの反証的研究が存在。QOE/RRE 両立不能問題も未解決（quantum instrument への一般化を要する） |
| QC-4 | **脳が量子物理過程で情報処理している**（quantum brain） | **L1**（quantum cognition 文献はこれを主張していない） | **D** | ☆☆☆☆☆ | **著者自身が明示的に否定**（§4）。quantum cognition の成否とは論理的に独立 |
| QC-5 | **quantum cognition は「意識が外部の物理的現実に作用する」ことの証拠である** | **該当なし（L0）** | **E** | ☆☆☆☆☆ | **カテゴリー錯誤**。この分野に外部物理系は登場しない。反証可能な物理的主張ですらない |

### 8.1 QC-5 の論理的明示（本タスク要求項目 6）

**「quantum cognition は意識が物理現実に作用する証拠にならない」ことの証明：**

1. **前提1**：quantum cognition のモデルにおける「状態」は、**被験者の信念に関する研究者の記述装置**であり、物理的実在の主張を伴わない（§2.2、§4）。
2. **前提2**：モデルにおける「測定／観測」とは、**実験者が被験者に質問すること**であり、物理系への物理的介入ではない（§2.2）。
3. **前提3**：モデルにおける「collapse／状態更新」とは、**被験者が回答した後にモデル上の状態ベクトルを射影すること**であり、外部世界で何かが変化することではない（§2.2）。
4. **前提4**：モデルの検証データは、**すべて被験者自身の言語的・行動的応答**である（世論調査の回答、実験室での選択）。外部の物理測定装置の出力ではない。
5. **前提5**：分野の主導的研究者は、脳が量子物理過程で動くとは主張しないと**明言している**（§4）。
6. **前提6**：同じ QQ equality 形式が、脳を持たない大規模言語モデルに対しても適用・検証されている（arXiv:2607.17219）[V-検索確認]。すなわちこの形式的性質は**基質中立的**であり、量子物理を含意しない。

**∴ 結論**：quantum cognition が仮に完全に成功したとしても、その内容は「**人間の判断の文脈依存性を記述するには、可換な確率論より非可換な確率論のほうが便利な場合がある**」に尽きる。これは、**意識が本人の行動を介さずに外部の物理的現実に影響する**という主張とは、**論理的に一切接続しない**。

**さらに**：quantum cognition が仮に完全に**失敗**したとしても、それも「意識が物理現実に作用しない」ことの証拠にはならない。両者は独立の命題である（R11: absence of evidence ≠ evidence of absence を双方向に適用）。

**要するに、quantum cognition は本ミッションの中心的問いに対して、肯定材料としても否定材料としても中立である。この分野の唯一の関連性は、「誤用の主要な源泉である」という点にある。**

---

## 9. 確認できなかった事項（Phase 2 での必須確認リスト）

環境の egress 制限により未達だった項目を、優先度順に列挙する。

### 優先度 最高
1. **S4（Wang et al. 2014 PNAS）の本文**：QQ equality の正確な数式、個票の総 N、q の平均値と信頼区間、検定統計量、検出力分析／等価性検定の有無、70調査の**選択基準**。
2. **モデル比較の具体的数値**：quantum vs. classical Bayes / Markov / heuristic の AIC・BIC・Bayes factor・交差検証結果。特に *Cognition* の PubMed 31865226（3モデル比較論文）。
3. **§4 の引用文の出典特定**：「We are not interested in physics; neither do we claim the brain is a quantum computer…」の正確な出典・ページ。**特定できるまで逐語引用として使用禁止**。
4. **Busemeyer & Bruza (2012) の preface 原文**：「does not assume … a quantum brain」が preface 本文なのか出版社の書籍説明なのかの峻別。

### 優先度 高
5. **BBS 36(3) の論評リスト全体**：懐疑的論評の網羅。特に Lee & Vanpaemel の論証内容と DOI、「The implicit possibility of dualism…」の著者。
6. **QQ equality の独立追試・事前登録追試の有無**。Boyer-Kassem ら (2016, *MSS* 80:33–46) の結論。
7. **カテゴリ判断→意思決定干渉の、Busemeyer グループ外による独立追試の有無**。
8. **Busemeyer, Pothos, Franco & Trueblood (2011) *Psychological Review*** の正確な書誌・DOI（本セッションで検索到達せず）。

### 優先度 中
9. **Aerts 系の研究**：概念結合実験の N、effect size、査読誌。Hampton データの再解析の位置づけ。
10. **Kühberger, Komunska & Perner (2001)** の正確な書誌・N・結果。
11. **Moreira & Wichert (2017?)** の正確な出版年・巻号・ページ、および結論。
12. **Khrennikov/Ozawa 系（arXiv:1508.03686, 2010.10444）** の正確な著者・掲載誌・巻号。
13. **Lee & Vanpaemel (2013)** の DOI。

---

## 10. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"Context effects produced by question orders reveal quantum nature of human judgments",2014,"Wang Z., Solloway T., Shiffrin R.M., Busemeyer J.R.","Quantum cognition","質問順序効果はQQ equality（自由パラメータ0のa priori予測）に従う","Archival analysis of national surveys + 2 lab experiments","70 national surveys + 2 lab experiments（個票総N: 確認できず）","順序効果ペア間の相関 r=-0.82（QQ equalityは切片0・傾き-1を予測）[要原文確認]","確認できず","確認できず","No（a prioriだがpreregistrationではない。調査選択基準の事前規定も確認できず）","Yes","著者グループ内で複数データセット","確認できず（Brody 2024 arXiv:2409.08930 とBoyer-Kassem et al. 2016 MSS が独立検証を試行、結論は確認できず）","No","意識→物理現実の主張は支持しない（無関係）。行動データの記述モデルとしては支持","質問Aを考えたことが本人の思考文脈を変えるという純粋に心理学的な機構（anchoring/belief-adjustment等）。Moreira & Wichert 2017は古典的射影でも説明可能と主張","★★★☆☆","10.1073/pnas.1407756111","https://www.pnas.org/doi/10.1073/pnas.1407756111","R8該当。タイトルの'quantum nature'は数学的形式の意味であり脳内量子物理現象の主張ではない。原文精読は環境のegress制限により未達"
"Can quantum probability provide a new direction for cognitive modeling?",2013,"Pothos E.M., Busemeyer J.R.","Quantum cognition","量子確率論は古典確率で説明困難な認知現象の記述枠組みとして有用","Theoretical target article (BBS, with open peer commentary)","N/A（理論論文）","N/A","N/A","N/A","No","Yes","N/A","N/A","No","量子確率の数学的有用性を主張。脳の量子性は明示的に主張していない","柔軟性ゆえの過剰適合／既存説明の言い換え（Lee & Vanpaemel 2013）","★★★☆☆","10.1017/S0140525X12001525","https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/can-quantum-probability-provide-a-new-direction-for-cognitive-modeling/6F36FF614A8B06BDC0F2BB878E0C9105","R8核心文献。BBS形式で多数の懐疑的peer commentaryが併載。著者応答はPubMed 23814869"
"Quantum Models of Cognition and Decision",2012,"Busemeyer J.R., Bruza P.D.","Quantum cognition","量子確率形式による認知・意思決定モデリングの体系化","Book (monograph)","N/A","N/A","N/A","N/A","N/A","Yes（学術書、CUP）","N/A","N/A","No","数学的形式の応用を主張。'does not assume a physics background or a quantum brain'と明記（原文preface確認は未達）","N/A","★★★☆☆","確認できず","https://www.cambridge.org/core/books/quantum-models-of-cognition-and-decision/75909428F710F7C6AF7D580CB83443AC","R8の一次的根拠。'quantum brain'を前提としないことを明言"
"Quantum models of cognition as Orwellian newspeak",2013,"Lee M.D., Vanpaemel W.","Quantum cognition (critique)","量子認知モデルは説明力を増やさず既存説明を新語彙で言い換えているにすぎない","Peer commentary (BBS)","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","No（批判側）","N/A","★★★☆☆（批判として）","確認できず","https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/quantum-models-of-cognition-as-orwellian-newspeak/A0BCF96EAF076146E8FC177E2CCC0121","BBS 36(3):295-296。論証の詳細は原文未確認"
"Quantum-like models cannot account for the conjunction fallacy",2016,"Boyer-Kassem T., Duchêne S., Guerci E.","Quantum cognition (critique)","主要なquantum-likeモデルは連言錯誤を説明できない","Experimental (experimental economics methodology, 3 tests)","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","N/A","No","No（実験結果はquantum-likeモデルの予測と食い違うと報告）","古典的／ヒューリスティック説明","★★★☆☆（批判として）","10.1007/s11238-016-9549-9","https://link.springer.com/article/10.1007/s11238-016-9549-9","Theory and Decision 81(4):479-510。原文未確認"
"Testing quantum-like models of judgment for question order effect",2016,"Boyer-Kassem T., Duchêne S., Guerci E.","Quantum cognition (critique)","質問順序効果に対するquantum-likeモデルの経験的妥当性の検証","Experimental","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","N/A","No","確認できず（結論を原文で確認できていない）","確認できず","確認できず（原文未確認のため判定保留）","確認できず","https://arxiv.org/pdf/1501.04901","Mathematical Social Sciences 80:33-46。QQ equalityの独立検証として重要だが結論未確認"
"Are Quantum Models for Order Effects Quantum?",2017,"Moreira C., Wichert A.","Quantum cognition (critique)","射影のみを含むモデルに量子的原理は必要か。量子的射影は古典的射影に対し優位性を持つか","Theoretical / formal analysis","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","No（'量子'ラベルの必要性に疑義）","古典的射影モデルで同等の説明が可能という主張","★★★☆☆（批判として）","10.1007/s10773-017-3424-5","https://arxiv.org/abs/1706.05080","International Journal of Theoretical Physics。出版年はDOIから2017と推定、要確認"
"Modeling combination of question order effect, response replicability effect, and QQ-equality with quantum instruments",2020,"確認できず（Ozawa M., Khrennikov A. と推定）","Quantum cognition (internal critique)","射影公準に基づく従来型量子測定理論はQOEとRREを同時に説明できず、quantum instrumentへの一般化が必要","Theoretical / modeling","N/A（Clinton-Goreポールデータを再現）","N/A","N/A","N/A","No","Yes","N/A","N/A","No","部分的（一般化すれば説明可能だが、標準的な射影型量子認知モデルの限界を示す）","モデルの自由度増加による解決であり、反証可能性を下げる側面","★★★☆☆（内部批判として）","確認できず","https://arxiv.org/abs/2010.10444","Journal of Mathematical Psychology掲載（PII S0022249620301152）。著者名・巻号は確認できず"
"The Disjunction Effect in two-stage simulated gambles: comparison of heuristic logistic, Markov and quantum-like model",2019,"確認できず","Quantum cognition (model comparison)","3モデル（ヒューリスティック・ロジスティック／Markov／quantum-like）の比較","Experimental + model comparison","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","N/A","No","確認できず","N/A","確認できず（結果未確認のため判定保留）","確認できず","https://pubmed.ncbi.nlm.nih.gov/31865226/","Cognition掲載。明示的モデル比較を行う最重要文献のひとつだが結果未確認"
"Replication attempts of the disjunction effect (sure-thing principle violation)",2001,"Kühberger A., Komunska D., Perner J.","Decision making (replication)","二段階ギャンブルにおいてsure-thing principleの違反は再現されない","Replication (4 attempts)","確認できず","確認できず（有意な disjunction effect を検出せず）","確認できず","確認できず","No","Yes","Yes（4回の再現試行）","Yes（Tversky & Shafir とは独立）","No","No（元現象を支持しない）","元のTversky & Shafir 1992の効果は方法論的アーティファクトの可能性","★★☆☆☆（元現象への反証として）","確認できず","確認できず","quantum cognitionの主要説明対象のひとつの再現性が争われていることを示す。書誌詳細は要確認"
"Auditing Question-Order Effects in Large Language Models with the QQ Equality",2026,"確認できず","Quantum cognition (substrate-neutrality)","QQ equalityは大規模言語モデルの応答にも適用・検証できる","Computational audit of LLMs","N/A（LLM）","確認できず","確認できず","確認できず","確認できず","確認できず（プレプリント）","N/A","N/A","No","中立（ただしQQ equalityが基質中立的な形式的性質であることを示唆）","形式的性質は物理的量子性を含意しない","★★☆☆☆","確認できず","https://arxiv.org/abs/2607.17219","R8にとって示唆的: 脳を持たないシステムでもQQ equalityが議論可能。査読状況未確認"
```

**CSV 使用上の注意（Phase 2 への申し送り）**：上記の「確認できず」セルは、**空欄やゼロで埋めてはならない**（R4）。原文確認後に埋めるか、確認できずのまま残すこと。特に Evidence_Strength を「確認できず」としている行は、結果を確認するまで星評価を付与しないこと。

---

## 11. 他エージェントへの申し送り

- **D4a/D4b（consciousness causes collapse / Orch-OR）担当へ**：quantum cognition は貴領域と**明確に切り離して**記述されたい。両者を同じ「量子と意識」の節に並べると、読者に誤用 B の連鎖を作らせる。本レポート §4.2 の対比表をそのまま使用可。
- **D1（Reality Transurfing）/ D2（LoA）担当へ**：一般向け言説が「量子認知」を援用している場合、**§7 の誤用 A–E** で分解できる。特に、著者自身が否定している（§4）ことを示すのが最も効果的な反論となる。
- **15章（Final Verdict）へ**：quantum cognition は「4分類」のうち **(2) ある程度証拠はあるが議論が続いていること**（＝数学的形式としての有用性）に置き、**(1) にも (4) にも置かない**。そして「これは**意識→物理現実**の問いとは無関係な領域である」と明記すること。
- **17章（Red Team）へ**：本レポートは原論文本文にアクセスできていない。**「原論文を確認したふりをしていないか」を最優先でチェックされたい。** [V-要約] タグの付いた数値・引用は、すべて再確認対象である。
