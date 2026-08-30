# A06 — Consciousness Causes Collapse / von Neumann–Wigner / Wigner's Friend

担当: D4a
作成日: 2026-08-28
準拠: `research/00_RESEARCH_BRIEF.md`（R1–R11、Level 1–6、A–E 分類）

---

## ⚠ 本レポートの検証条件（最初に読むこと）

本セッションでは以下のネットワーク制約が発生した。**これは結論の確度に直接影響するため、
以降のすべての記述に付した「確度ラベル」と併せて読むこと。**

| 手段 | 状態 |
|---|---|
| WebSearch | 使用可（ただしセッション共有の検索予算 200 件を使い切って途中で停止） |
| WebFetch | **全ドメインで egress proxy により 403 ブロック**（nature.com / mdpi.com / science.org / arxiv.org / export.arxiv.org / doi.org / philpapers.org / philsci-archive.pitt.edu / plato.stanford.edu / pmc.ncbi.nlm.nih.gov / link.springer.com / sciencedirect.com / core.ac.uk / semanticscholar.org / unil.ch / faculty.up.edu / mdpi-res.com など、試したすべて） |
| curl 直接 | 同上（`CONNECT tunnel failed, response 403`）。api.crossref.org / api.openalex.org / api.semanticscholar.org も 403 |

したがって **PDF 本文を1本も開けていない**。書誌情報（誌名・巻・号・論文番号・DOI）は
検索結果メタデータで相互に一致したものだけを採用し、本文内容は検索エンジンが返した
要約・スニペット由来である。R6（タイトル・AI要約だけで結論を出さない）を完全には
満たせていないため、**確度ラベル**を全項目に付す:

- **[V1]** 書誌情報が複数の独立ソース（出版社ページ・機関リポジトリ・ADS/bibcode 等）で一致。原文本文は未読。
- **[V2]** 検索結果のスニペット／要約に基づく内容記述。原文未読。
- **[V3]** 本セッションで一切照合できず。担当者の背景知識にすぎない。**根拠として使用不可。**

**確認できなかった事項は §8 に全て列挙した。Phase 2 の統合執筆時には、
[V2]/[V3] 項目を必ず原典で再確認すること。**

---

## 1. 概要

### 1.1 何が問われているか

「意識が波動関数を収縮させる（consciousness causes collapse, CCC）」＝
フォン・ノイマン–ウィグナー解釈は、引き寄せ／タフティ系の言説で
**「量子力学が『意識が現実を作る』を裏づけている」**という主張の中核的な典拠として
繰り返し引用される。本レポートはその典拠が実際に何を言い、何を言っていないかを検証した。

### 1.2 結論（先取り）

1. **歴史的系譜は実在する。** von Neumann (1932) → London & Bauer (1939) → Wigner (1961)
   という系譜は捏造ではない。ただし von Neumann への「意識が収縮を起こすと主張した」という
   帰属は、最新の科学史研究（Laudisa 2025）が明確に否定している。[V1/V2]
2. **提唱者本人（Wigner）が後年この立場を放棄した。** 理由は (a) 独我論（solipsism）への転落、
   (b) Zeh (1970) の decoherence。この点は引き寄せ系言説でまず引用されない。[V2]
3. **現代の Wigner's friend no-go 定理・実験は「意識」について何も述べていない。**
   Proietti et al. (2019) の「観測者」は**単一光子**、Bong et al. (2020) の「friend」は
   **光子のパス自由度（フォトニック量子ビット）**である。著者自身がその限界を明記している。[V1/V2]
4. **CCC は原理的には検証可能だが、現時点で検証実験は一つも実施されていない。** [V2/V3]
5. **物理学者コミュニティの支持率は極小。** Schlosshauer–Kofler–Zeilinger (2013) の調査で、
   観測者が「特別な物理的役割（意識による収縮など）」を持つとする回答は
   ごく少数にとどまる。[V1（書誌）/V2（数値の一部）]

### 1.3 一行判定

> **「量子力学は意識が現実を作ることを支持する」は、Level 1（そう主張した論文が存在する）で止まり、
> Level 2 以降に一切到達していない。分類は D（現在の証拠では支持されない）〜E（反証可能性が乏しい）。
> Evidence: ☆☆☆☆☆〜★☆☆☆☆。**

---

## 2. 歴史的系譜

### 2.1 von Neumann 1932 — psycho-physical parallelism と von Neumann chain

**書誌** [V1]
- Johann von Neumann, *Mathematische Grundlagen der Quantenmechanik*, Springer, Berlin, 1932.
- 英訳: *Mathematical Foundations of Quantum Mechanics*, trans. R. T. Beyer, Princeton University Press, 1955（新版: ed. N. A. Wheeler, Princeton UP, 2018）。
- 該当箇所: 第VI章「測定過程（Der Meßprozeß / The Measuring Process）」、とくに測定過程の議論の節（VI.3）。

**主張の要約** [V2]

(1) **二種類の時間発展の区別**
von Neumann は状態変化を二つに分ける:
- *Prozess 1*（過程1）: 測定に伴う不連続・非因果的・非可逆な状態変化（射影）
- *Prozess 2*（過程2）: シュレーディンガー方程式による連続的・因果的・ユニタリな発展

(2) **von Neumann chain（フォン・ノイマン鎖）と「切断（Schnitt）」の任意性**
被測定系 → 測定装置 → 増幅器 → 実験者の網膜 → 視神経 → 脳 → 主観的知覚、という連鎖を
全部量子力学的に記述してよい。過程1（切断）をこの鎖のどこに置いても
**観測される統計的予言は変わらない**、というのが von Neumann の中心的結果である。

(3) **心理物理平行論（psycho-physical parallelism）**
検索で確認できた英訳の記述 [V2]:

> "it is a fundamental requirement of the scientific viewpoint – the so-called principle of
> psycho-physical parallelism – that it must be possible so to describe the extra-physical
> process of the subjective perception as if it were in reality in the physical world –
> i.e., to assign to its very parts equivalent processes in the objective environment,
> in ordinary space."

> "subjective perception leads us into the intellectual inner life of the individual,
> which is extra-observational by its very nature (since it must be taken for granted
> by any conceivable observation or experiment)."

> "It is inherently correct that the measurement or the related process of the subjective
> perception is a new entity relative to the physical environment and is not reducible to the latter."

**重要な解釈上の注意（誤用防止の核心）** [V2]

これらの文は「意識が物理的に波動関数を壊す」という**因果的主張ではない**。
von Neumann の議論の構造は次の通り:
- 主観的知覚は本来「観測の外側」にある。
- しかし科学的観点の要請（心理物理平行論）により、それを**あたかも物理世界の内部にあるかのように
  記述できなければならない**。
- ゆえに切断は主観的知覚のすぐ手前まで押し出せる。
- そして、どこに置いても予言が同じである以上、**理論は無矛盾である**。

すなわちこれは「切断の位置の任意性＝理論の整合性」を示す論証であって、
「意識という物理的作用因が収縮を引き起こす」という主張ではない。

**最新の科学史研究による帰属の否定** [V1/V2]
- Federico Laudisa, "Between myth and history: von Neumann on consciousness in quantum mechanics",
  *Studies in History and Philosophy of Science*, Vol. 114 (2025), article 102083.
  プレプリント: arXiv:2508.15871 / philsci-archive.pitt.edu 26289。
- 検索で確認できた要旨 [V2]:
  > "The von Neumann attitude on such a deep interpretational question as the role of a human
  > observer in order for the quantum description of measurement to be consistent has been
  > long misrepresented."

  文献の多くが von Neumann に「収縮は真に物理的過程であり、測定を説明するには人間の意識を
  『因果的』要因として導入する必要がある」というラディカルな見解を帰属させてきたが、
  Laudisa はこれを退け、von Neumann の態度は**はるかに慎重**であったと論じる。

→ **したがって「von Neumann が意識収縮説を唱えた」という引用は、
現在の科学史的評価では不正確である。** これは引き寄せ系の言説だけでなく、
物理学の教科書・啓蒙書にも広く残る誤りである。

### 2.2 London & Bauer 1939 — 「内省の能力」が鎖を切る

**書誌** [V1]
- Fritz London & Edmond Bauer, *La théorie de l'observation en mécanique quantique*,
  Actualités Scientifiques et Industrielles 775（Exposés de Physique Générale）, Hermann & Cie, Paris, 1939.
- 全 51 ページの小冊子。
- 英訳: Wheeler & Zurek (eds.), *Quantum Theory and Measurement*, Princeton UP, 1983 に収録
  （収録ページは本セッションで未確認 [V3]）。

**主張の要約** [V2]
- 対象系・測定装置・観測者を**一つの複合系**として扱い、ユニタリ発展させると、
  三者はもつれ合ったまま、**複合状態のどこにも確定した結果が存在しない**ことを示す。
- 解決を、観測者だけが持つもの ——「**内省の能力**（faculté d'introspection / faculty of introspection）」
  —— に求める。観測者はこの能力により**自分自身の状態を直接に知る**ことができ、
  そこで相関の鎖（chain of correlations）が切られる、とする。
- **「意識が収縮を終端させる」というテーゼが最初に活字になったのは、この 1939 年の小冊子である。** [V2]

**再評価: 彼らも誤読されてきた** [V2]
- London はフッサール現象学の伝統で訓練を受けていた。
- 近年の科学史・科学哲学研究（Steven French らによる *Studies in History and Philosophy of Science* の
  特集号。関連論題: "London and Bauer Revisited"、"A Phenomenological Approach to Quantum Mechanics:
  Cutting the Chain of Correlations"、"A Phenomenological Approach to Quantum Mechanics:
  The London–Bauer–French Interpretation"、および arXiv:2510.11544 "French on London and Bauer, and QBism"）は、
  London & Bauer の「内省の能力」は**現象学的・認識論的**な概念であり、
  「心が物質に因果的に作用する」という意味ではなかった、と論じている。
- 検索で確認できた記述 [V2]: 彼らの説明は物理学者に広く誤解され、
  "consciousness causes collapse" の支持と読まれてしまったが、その主因は
  著者らが "characteristic faculty of introspection" で何を意味していたかについての混乱であった。

### 2.3 Wigner 1961 — "Remarks on the mind-body question"

**書誌** [V1/V2]
- Eugene P. Wigner, "Remarks on the mind-body question", in I. J. Good (ed.),
  *The Scientist Speculates: An Anthology of Partly-Baked Ideas*, Heinemann, London, 1961.
  （収録ページは本セッションで未確認。一般に pp. 284–302 とされる [V3]）
- 再録: Wigner, *Symmetries and Reflections*, Indiana University Press, 1967;
  Wheeler & Zurek (eds.), *Quantum Theory and Measurement*, Princeton UP, 1983。

**主張の要約** [V2]
1. 論文の主題は**量子力学における意識の役割**である。Wigner は、意識こそが波動関数を
   収縮させうる唯一の系である、と考えた。
2. **Wigner's friend 思考実験**: 友人が閉じた実験室内で測定を行う。室外の Wigner にとって、
   友人＋装置＋対象系の複合状態は依然として重ね合わせ
   （|友人は↑を見た⟩ + |友人は↓を見た⟩）である。しかし後で友人に
   「私が尋ねる前、君は何を見ていたか」と問えば、友人は確定した答えを返す。
   Wigner は、友人が「私が尋ねるまで仮死状態（suspended animation）の重ね合わせにあった」
   と考えるのは**不合理（absurd）**だと論じた。
3. ゆえに、**意識を持つ存在は、無生物の測定装置とは異なる役割を量子力学において果たすはずだ**、と結論した。
4. Wigner 自身、この論証を **reductio ad absurdum**（帰謬法）として捉えていた —— すなわち
   「量子力学の公準は何らかの形で改訂されねばならない」ことの証明として。[V2]
5. Wigner 自身の言葉 [V2]:
   > "Solipsism may be logically consistent with present quantum mechanics."

   これは支持表明ではなく、**自説が独我論に転落しうるという自認**である。

**論理構造の注意** [V2]
- Wigner の論証は「意識が収縮を起こす」ことの**実験的証拠ではない**。
  実験は一切行われていない。純粋な**思考実験＋整合性論証**である。
- したがって Evidence Level は **L1（そう主張する論文が存在する）** に留まる。

---

## 3. Wigner の撤回

> **⚠ 確度ラベル [V2]。** 本セッションでは Esfeld 1999 の PDF（unil.ch）も
> Wigner 後期論文も **一次で開けなかった**。以下は検索結果由来の二次情報である。
> Phase 2 で必ず原典照合すること。

### 3.1 撤回の一次／二次典拠

| 典拠 | 書誌 | 確度 |
|---|---|---|
| Michael Esfeld, "Essay Review: Wigner's View of Physical Reality" | *Studies in History and Philosophy of Modern Physics* **30B** (1999), pp. 145–154 | [V1] 書誌一致（PhilPapers, Semantic Scholar, unil.ch）。本文未読 [V3] |
| 上記が書評した対象 | Jagdish Mehra (ed.), *The Collected Works of Eugene Paul Wigner*, Part B: Historical, Philosophical, and Socio-Political Papers, **Vol. 6: Philosophical Reflections and Syntheses**, Springer, Berlin, 1995 | [V1] |
| H. D. Zeh, "On the interpretation of measurement in quantum theory" | *Foundations of Physics* **1** (1970), pp. 69–76 | [V3] 本セッション未照合 |
| A. Shimony, "Role of the observer in quantum theory" | *American Journal of Physics* **31** (1963), p. 755 | [V3] 本セッション未照合 |
| Wigner, "Review of the quantum mechanical measurement problem" | in P. Meystre & M. O. Scully (eds.), *Quantum Optics, Experimental Gravity, and Measurement Theory*, Plenum, 1983 | [V3] 本セッション未照合 |
| Jay Lawrence, "The original Wigner's friend scenarios" | *American Journal of Physics* **94**(4), p. 298; プレプリント arXiv:2509.13470 | [V1] 書誌一致。本文未読 [V3] |

### 3.2 撤回の内容（検索結果に基づく記述）[V2]

検索結果が一致して報告する内容は以下:

1. **時期**: Wigner は 1960 年代に意識収縮説を書いたが、**1970 年代〜1980 年代にこの解釈を退けた**。
2. **契機**: **Zeh の仕事（1970）を知って、意識仮説を放棄し、客観的収縮（objective collapse）へ移行した。**
3. **公の場での距離取り**: Leslie Ballentine の報告によれば、**1987 年の公開討論**で
   Wigner はこの見解を大幅に改訂し、「意識が直接に収縮を生む」という主張から距離を取った。

### 3.3 撤回の理由

**理由 A — 独我論（solipsism）問題** [V2]
- 「意識が収縮を起こす」を厳密に取ると、**誰の意識が**という問いが生じる。
- 私の意識が収縮させるなら、あなたは私が観測するまで重ね合わせにある。あなたの意識には
  同等の地位が与えられない。
- Wigner 自身が "Solipsism may be logically consistent with present quantum mechanics" と認めた通り、
  この立場は独我論と論理的に整合してしまう。Wigner はこれを**受け入れがたい帰結**と見なした。
- （注: Wigner's friend パラドクスは、まさにこの「二人目の意識」の問題を先鋭化させたものである。
  つまり Wigner は**自分の思考実験によって自説を掘り崩された**。）

**理由 B — Zeh の decoherence** [V2]
- Zeh (1970) は、マクロ系が環境ともつれることで、その成分間の干渉が
  **極めて急速に抑圧される**ことを示した。
- 帰結1: **確定した結果が現れるように見えることは、収縮なしに、かつ観測者なしに再現できる。**
- 帰結2: そもそもマクロな「閉じた実験室」は存在しない。Wigner's friend 思考実験の前提
  （友人を含む実験室を完全にコヒーレントに保つ）は物理的に非現実的である。
- したがって「人間の意識という特別な物理的遷移点」を置く動機が大幅に失われた。

**理由 C — Shimony 由来の論点** [V2/V3]
- 意識に特別な物理的役割を与えるには、量子力学の**線形性を破る**必要がある。
- そうであるなら、収縮は意識ではなく**物理的・客観的**なメカニズム（非線形修正）に
  帰すべきだ、という方向へ Wigner は移った。これが「objective collapse への移行」の中身である。

### 3.4 この事実の議論上の重み

- 引き寄せ／スピリチュアル系の言説は「ノーベル賞物理学者ウィグナーが意識が現実を作ると言った」を
  権威づけに使う。**しかし提唱者本人が撤回している**。
- 加えて §2.1 の通り、von Neumann への帰属自体が科学史的に不正確である。
- すなわち「von Neumann–Wigner 解釈」という名前で呼ばれるものは、
  **(a) von Neumann が主張していなかった可能性が高く、(b) Wigner は撤回した**、
  という二重の意味で権威づけとして機能しない。

---

## 4. 現代 Wigner's friend の no-go 定理と実験

### 4.1 一覧表

| # | 研究 | 書誌 [V1] | 種類 | 仮定 | **示されたこと** | **示されていないこと** | 「observer / friend」の実体 |
|---|---|---|---|---|---|---|---|
| 1 | Brukner 2018 | Č. Brukner, "A No-Go Theorem for Observer-Independent Facts", *Entropy* **20**(5), 350 (2018). DOI: 10.3390/e20050350. 公開 2018-05-08 | 理論（no-go 定理） | 量子論の普遍的妥当性 / 局所性 / 自由選択 / 観測者独立な事実の存在 | これら4つは同時に成立しえない。Wigner と friend が観測した事実に**同時確率分布を割り当てられない**。事実は観測者に相対的にしか定義できない | 意識については何も述べていない。どの仮定を捨てるべきかは**決定していない**。実験ではない | 抽象的な「観測者」（数学的エージェント） |
| 2 | Frauchiger & Renner 2018 | D. Frauchiger & R. Renner, "Quantum theory cannot consistently describe the use of itself", *Nature Communications* **9**, 3711 (2018). DOI: 10.1038/s41467-018-05739-8 | 理論（入れ子型 Wigner's friend 思考実験） | 3つの「自然に見える」仮定（文献上 **(Q)** 量子論を適用するエージェントの推論の妥当性、**(C)** エージェント間の推論の整合性・推移性、**(S)** 単一世界＝測定は一つの結果しか持たない） | 入れ子の Wigner's friend プロトコルで、3仮定は**同時には成り立たない**。既存のどの解釈も一貫した記述を与えられず、いずれかを放棄せざるをえない | 「量子論が誤り」を示したのではない。「意識」は登場しない。**エージェントは計算機／機械でよい**。実験ではない | 理想化された推論エージェント（人間である必要なし） |
| 3 | Proietti et al. 2019 | M. Proietti, A. Pickston, F. Graffitti, P. Barrow, D. Kundys, C. Branciard, M. Ringbauer, A. Fedrizzi, "Experimental test of local observer independence", *Science Advances* **5**(9), eaaw9832 (2019-09-20). DOI: 10.1126/sciadv.aaw9832. プレプリント arXiv:1902.05080 | **実験**（6光子） | 局所性 / 自由選択 / 観測者独立な事実（Brukner 型不等式） | 拡張 Wigner's friend シナリオを実装し、対応する Bell 型不等式を **5標準偏差**で破った。局所性と自由選択を保持するなら、量子論は観測者依存的に解釈されねばならない | **意識とは無関係。**「観測者」が光子であるという前提を受け入れて初めて結論が出る（著者の条件つき言明 "accepting the photons' status as observers"）。ボルン則の統計は破れていない | **単一光子**（偏光を測定・複製することで「観測」とみなす） |
| 4 | Bong et al. 2020 | K.-W. Bong, A. Utreras-Alarcón, F. Ghafari, Y.-C. Liang, N. Tischler, E. G. Cavalcanti, G. J. Pryde, H. M. Wiseman, "A strong no-go theorem on the Wigner's friend paradox", *Nature Physics* **16** (2020)（ページ番号未確認）. DOI: 10.1038/s41567-020-0990-x. プレプリント arXiv:1907.05607 | 理論（**Local Friendliness** 定理）＋**実験** | **Absoluteness of Observed Events (AOE)** / **Locality** / **No-Superdeterminism** | 3仮定から **LF 不等式**を導出。これは Bell 不等式より**厳密に強い**制約。光子実験でこれを破った。ゆえに AOE・局所性・非超決定性のいずれかが偽 | 意識について何も述べていない。**どの仮定を捨てるかは決めていない**（多世界、関係論的解釈、QBism、超決定論などが残る）。CCC を支持しない | **フォトニック量子ビット（光子のパス自由度）**が friend の役を演じる |

### 4.2 no-go 定理の論理形式（誤読防止の要）

4件すべてに共通する形式は次である:

```
仮定A ∧ 仮定B ∧ 仮定C ∧ 仮定D  →  矛盾（あるいは不等式の成立）
実験: 不等式が破れた
∴  A, B, C, D のうち少なくとも1つは偽
```

**これは「どれが偽か」を特定しない。** 残る選択肢には、意識をまったく必要としないものが多数含まれる:

- **多世界解釈**（AOE／単一世界 S を捨てる）
- **関係量子力学 (RQM)**（事実は関係的、観測者は物理系でよい）
- **QBism**（測定結果はエージェントの経験であり観測者独立な事実ではない）
- **超決定論 / retrocausality**（自由選択・非超決定性を捨てる）
- **客観的収縮理論（GRW / CSL / Diósi–Penrose）**（量子論の普遍的妥当性を捨てる。意識不要）
- **ボーム力学**（局所性を捨てる）

**意識収縮説はこの選択肢集合の中の一つにすぎず、しかも最も支持されていないものである。**

### 4.3 Frauchiger–Renner に対する批判（R2 対応: 肯定側だけを集めない）[V1 書誌 / V2 内容]

FR 論文は発表直後から強い論争を呼び、**論証の健全性そのもの**が争われている。
本セッションで書誌を確認できた反論・再解釈:

- N. Nurgalieva & L. del Rio 系の「マルチエージェント論理」による整理。
- 「Understanding the Frauchiger–Renner Argument」, *Foundations of Physics* (2021),
  DOI: 10.1007/s10701-021-00420-5（プレプリント arXiv:2008.08538）。
- 「Consistency in the description of quantum measurement: Quantum theory **can** consistently
  describe the use of itself」, arXiv:2107.02193。
- 「How Quantum Mechanics can consistently describe the use of itself」, *Scientific Reports*
  （nature.com/articles/s41598-018-37535-1）。
- 「Agents governed by quantum mechanics can use it intersubjectively and consistently」, arXiv:2010.01167。
- QBism からの応答: 「Respecting One's Fellow: QBism's Analysis of Wigner's Friend」, arXiv:2008.03572。
- 「Wigner and his many friends: A new no-go result?」, arXiv:1904.07412。
- 「A single space-time is too small for all of Wigner's friends」, arXiv:2312.11759。

→ **FR の結論を「量子論は自己矛盾する／だから何でもあり」と読むのは、
   専門家間の論争状況を無視した誤読である。**

### 4.4 「friend が量子ビットでよいのか」という争点 [V1 書誌 / V2 内容]

Bong et al. の実験に対する最大の批判は「光子のパス自由度を観測者と呼べるのか」である。
**著者側（Wiseman）自身がこの問題を正面から扱っている**:

- H. M. Wiseman, "**Can a qubit be your friend? Why experimental metaphysics needs a quantum computer**",
  Perimeter Institute 講演 PIRSA:21040019 (2021)。
  検索で確認できた要旨 [V2]: 真に説得力のある実験が実現しうるのは、その系が
  **「十分に高度な人工知能ソフトウェアが非常に大きな量子コンピュータ上で走っている」**
  場合であり、そのとき初めて**それを本当に friend と見なせる**、と論じている。
- 関連: "A 'thoughtful' Local Friendliness no-go theorem: a prospective experiment with new
  assumptions to suit", *Quantum* **7**, 1112 (2023-09-14)。
- 関連: "Towards violations of Local Friendliness with quantum computers", arXiv:2409.15302。
- 批判側: "attempting to model 'Wigner's friend'" (philsci-archive 19367),
  "Wigner's friend's memory and the no-signaling principle", *Quantum* (2024-09-25)。

→ すなわち **著者自身が「現行実験の friend は本物の観測者ではない」と認めている。**
   そして、その先に彼らが構想するのも**人間の意識ではなく AI である**。
   意識収縮説の検証を目指しているのではない。

---

## 5. 誤用パターンと著者の但し書き

### 5.1 典型的な誤用パターン一覧

| # | 誤用パターン | 実際に論文が述べていること | ブリーフ該当ルール |
|---|---|---|---|
| M1 | **「observer」＝人間の意識、とすり替える** | Proietti 2019 の observer は**単一光子**。Bong 2020 の friend は**光子のパス自由度**。Brukner 2018・FR 2018 は**抽象的な推論エージェント**（計算機でよい） | R9 |
| M2 | **「事実は観測者依存」→「現実は各人の思い込みで作られる」** | 定理が言うのは「AOE・局所性・自由選択・量子論の普遍性が同時に成り立たない」という**制約**。個人の**信念や願望**が測定統計を変えるという主張は一切含まれない | R9, R10 |
| M3 | **no-go 定理を CCC の**積極的**支持として読む** | no-go 定理は「いずれかの仮定を捨てよ」としか言わない。残る選択肢の大半（多世界・RQM・QBism・客観的収縮・超決定論）は**意識を一切必要としない** | R7 |
| M4 | **「von Neumann もそう言った」** | Laudisa 2025 が帰属自体を否定。von Neumann の議論は「切断の位置の任意性＝理論の整合性」であり、意識の因果的作用の主張ではない | R5, R6 |
| M5 | **「Wigner もそう言った」（現在形で）** | Wigner は 1970–80 年代に撤回。1987 年の公開討論で明確に距離を取ったと報告される | R2（cherry picking 禁止） |
| M6 | **FR 2018 を「量子論は自己矛盾＝科学は当てにならない」と読む** | FR の結論は「解釈の選択が強制される」。しかも論証の健全性自体が §4.3 の通り強く争われている | R6, R7 |
| M7 | **「実験で意識が現実を変えた」** | 4件のいずれにおいても、**得られたデータは量子論のボルン則の予言通り**である。実験者の意図・期待・意識と相関する逸脱は**報告されていない** | R11 |
| M8 | **「論文がある」＝「科学的に支持されている」** | Wigner 1961 は査読論文ですらなく、思考実験を含むアンソロジー寄稿である。Level 1 に留まる | R7 |
| M9 | **メディア見出しの二次利用** | 一般報道が Proietti 2019 を「客観的現実は存在しない」型の見出しで扱った例が広く知られる（**具体的媒体・見出しは本セッションで未確認 [V3]**）。見出しは論文の主張ではない | R5 |
| M10 | **London & Bauer の「内省」を心的因果と読む** | 近年の科学史研究（French ら）は、これが**現象学的・認識論的**概念であり、物理的作用の主張ではないと論じる。当時から誤解されてきた | R5, R6 |

### 5.2 著者自身の但し書き（検索で確認できたもの）[V2]

- **Proietti et al. 2019**: 結論は条件つきで述べられる ——
  「**光子が観測者であるという地位を受け入れるならば**（accepting the photons' status as observers）」、
  不等式の破れは自由選択・局所性・観測者独立な事実の少なくとも1つが失敗することを意味する。
  さらに「**局所性と自由選択を堅持するならば**、量子論は観測者依存的に解釈されるべきだ」——
  すなわち**条件節つきの解釈的帰結**であって、無条件の事実主張ではない。

- **Bong et al. 2020 / Wiseman**: 実験は「原理実証（proof-of-principle）」であり、
  **光子のパスが観測者と見なされている**。真に説得力ある実験には
  「非常に大きな量子コンピュータ上で走る十分に高度な AI ソフトウェア」が必要であり、
  そのとき初めて「本当に friend と見なせる」と述べている（PIRSA:21040019）。

- **Frauchiger & Renner 2018**: エージェントは量子論を適用して推論する主体であればよく、
  人間の意識である必要はない（機械・計算機でよい）。論文の主題は**理論の自己適用の整合性**であり、
  心身問題ではない。[V2]

- **Brukner 2018**: 導かれるのは「事実は観測者に相対的にしか定義できない」という
  **解釈上の帰結**であって、意識に関する主張ではない。[V2]

### 5.3 決定的な非対称性

> **4件の現代研究は、どれ一つとして「意識」という変数を測定していない。**
> 測定されたのは光子の偏光・パスと、そこから計算された相関関数だけである。
> 意識が独立変数としても従属変数としても登場しない実験は、
> **原理的に「意識が現実を作る」ことの証拠になりえない。**

---

## 6. 検証可能性 — CCC は実験的に区別できるか

### 6.1 原理的には可能

CCC が単なる「解釈」ではなく**物理的主張**であるためには、次を予言しなければならない:

- 意識を持つ系（あるいは意識に「観測された」系）では、**ユニタリ発展が破れる**。
- したがって、意識が関与する場合としない場合とで、**干渉パターン・統計に差が出る**はずである。

この意味で CCC は**経験的に区別可能**であり、分類 **E（反証不能）**ではなく
**C（原理的に検証可能だが証拠不足）**に置きうる —— ただしそれは
「意識」に定量的な定義（例: 統合情報量 Φ）を与えた**具体的モデル**に限る。
定義を与えない漠然とした「意識が現実を作る」は **E** である。

### 6.2 Chalmers & McQueen の分析 [V3 — 本セッション未検証]

> **⚠ 重大な限界:** 検索予算切れとネットワークブロックにより、
> **David J. Chalmers & Kelvin J. McQueen, "Consciousness and the Collapse of the Wave Function"
> について、本セッションでは書誌・本文とも一切照合できなかった。**
> 一般に、Shan Gao (ed.), *Consciousness and Quantum Mechanics*, Oxford University Press, 2022
> 所収、およびプレプリント（arXiv）として流通しているとされるが、
> **巻・章・ページ・DOI・arXiv 番号のいずれも本レポートでは確認できていない。**
> Phase 2 で必ず一次確認すること。以下に記す論点は担当者の背景知識であり、
> **根拠として引用してはならない [V3]。**

背景知識として想定される論点（要検証）:
- CCC を厳密な物理モデルとして定式化しようとすると、**量子ゼノ問題**に直面する:
  意識が連続的に「監視」するなら、収縮が繰り返し起こり、系の時間発展が凍結してしまい、
  観測される物理と矛盾する。
- これを避けるには、収縮を離散的・確率的にするか、意識と収縮の結合を弱くする必要があるが、
  そうすると理論が微調整的になる。
- 「意識の重ね合わせ」が可能かという問題も生じる。
- 統合情報理論（IIT）の Φ を収縮のトリガーに使う路線が検討されるが、
  Φ の定義自体が論争的である。
- 総じて、CCC は**内的に一貫させることは可能だが、深刻な難点を抱えており、
  現時点で経験的支持はない**、という評価。

**→ 上記はすべて [V3]。Phase 2 で原典に当たるまで、レポート本文で断定に用いないこと。**

### 6.3 実験提案 [V3 — 本セッション未検証]

> **⚠** Kremnizer & Ranchin, "Integrated Information-Induced Quantum Collapse" についても、
> **本セッションでは書誌・本文とも一切照合できなかった。**
> *Foundations of Physics* に掲載されたとされるが、**巻・年・ページ・DOI は未確認 [V3]**。
> Phase 2 で必ず一次確認すること。

想定される内容（要検証 [V3]）: 統合情報量 Φ がある閾値を超えた系で収縮が起こる、という
客観的収縮モデル。原理的には干渉実験で検証可能な予言を与える。

### 6.4 実際に行われた／行われていないこと

| | 状況 |
|---|---|
| **CCC の直接検証実験** | **一件も実施されていない**（本セッションで確認できた範囲で。[V2/V3]） |
| **なぜ行われないか（1）** | **decoherence**。意識を持つ系（人間・脳）を、干渉が見えるほどコヒーレントに保つことは、既知の物理では絶望的に困難。Wigner's friend 思考実験の前提そのものが実現不能 |
| **なぜ行われないか（2）** | **「意識」の操作的定義がない**。何が意識を持つのか（人間／動物／AI／光子）を独立に決められないと、実験のプロトコルが書けない |
| **なぜ行われないか（3）** | 収縮を起こす対象が「意識」だとしても、**それを持たない対照条件**を用意する方法が確立していない |
| **間接的制約** | 巨大分子干渉計・オプトメカニクス等による**マクロ重ね合わせ実験**は、GRW/CSL/Diósi–Penrose 等の**客観的収縮**モデルのパラメータを制約する。ただしこれらは意識を含まないモデルであり、**CCC を直接検証するものではない**。（具体的な実験の書誌は本セッションで未確認 [V3]） |
| **最も近いロードマップ** | Wiseman らの「量子コンピュータ上の AI を friend とする Local Friendliness テスト」（PIRSA:21040019, arXiv:2409.15302）。ただしこれが検証するのは **Absoluteness of Observed Events** であって、**意識収縮ではない** |

### 6.5 判定

> **CCC は、定量的モデルとして定式化された場合には原理的に検証可能（分類 C）。
> しかし検証実験は一つも実施されておらず、Level 1 を超えていない。
> 定式化されない一般向けの「意識が現実を作る」は反証不能（分類 E）。**

---

## 7. Level 判定・A–E 分類

### 7.1 主張ごとの判定

| # | 主張 | Level | A–E | Evidence | 根拠 |
|---|---|---|---|---|---|
| C1 | 「人間の意識が波動関数を収縮させ、外部の物理的現実を決定する」（一般向け定式化） | **L1** | **E** | ☆☆☆☆☆ | Wigner 1961 という「主張する文献」は存在するが（L1）、統計的検証（L2）が一件もない。操作的定義がなく反証不能 |
| C2 | 同上を、Φ 等の定量指標で定式化した客観的モデル（IIT 型収縮など） | **L1** | **C** | ★☆☆☆☆ | 原理的に検証可能な予言を与えうるが、実験は未実施。書誌自体が本セッション未確認 [V3] |
| C3 | 「von Neumann は意識が収縮を起こすと主張した」 | — | **D** | ☆☆☆☆☆ | Laudisa 2025 が科学史的に否定。帰属自体が誤り |
| C4 | 「Wigner は意識収縮説を（現在も）支持している」 | — | **D** | ☆☆☆☆☆ | 本人が 1970–80 年代に撤回したと報告される（[V2]、要原典確認） |
| C5 | 「量子論・局所性・自由選択・観測者独立な事実は同時に成り立たない」（Brukner / LF 定理） | **L3** | **B** | ★★★☆☆ | 独立した2グループ（Proietti 2019 / Bong 2020）の実験で不等式の破れを確認。ただし「observer」の定義に強い前提。メタ分析は存在せず（L4 未到達） |
| C6 | 「C5 の実験結果は、人間の意識が現実を作ることの証拠である」 | — | **D** | ☆☆☆☆☆ | 実験の observer は光子・パス自由度。意識は測定されていない。著者自身が但し書きを付している |
| C7 | 「量子力学は『思考が現実を作る』を支持する」（Q4 への直接回答） | — | **D** | ☆☆☆☆☆ | 主流解釈の大半は意識を必要としない。物理学者の支持率も極小（§7.2） |

### 7.2 物理学者コミュニティでの支持率

**主要データ: Schlosshauer, Kofler & Zeilinger (2013)** [V1 書誌 / V2 数値]

- M. Schlosshauer, J. Kofler, A. Zeilinger, "A snapshot of foundational attitudes toward quantum mechanics",
  *Studies in History and Philosophy of Modern Physics* **44**(3) (2013), pp. 222–230.
  プレプリント arXiv:1301.1069。ADS bibcode: 2013SHPMP..44..222S。
  （DOI は本セッションで未確認 [V3]）
- **方法**: 量子基礎論の会議参加者 **33名**（物理学者・哲学者・数学者）に
  **16問の多肢選択式**アンケート。
- **本セッションで確認できた結果** [V2]:
  - 好みの解釈: **コペンハーゲン解釈が 42%** で最多。
  - 観測者の役割について: **観測者が特別な物理的役割（例: 意識による波動関数の収縮）を果たす**
    とする回答は **ごく少数（"very few"）** にとどまった。
  - 著者らのコメント: コペンハーゲン解釈への比較的強い支持（42%）があるにもかかわらず
    この結果が出たことは、**コペンハーゲン解釈の支持が必ずしも意識の根本的役割への信念を
    含意しない**ことを示している。
- **⚠ 「意識による収縮」選択肢の正確なパーセンテージは、PDF を開けなかったため本セッションで
  確定できなかった [V3]。**（一般に一桁パーセントと報告される）
  Phase 2 で arXiv:1301.1069 または出版社版で必ず数値を確定すること。

**重大な方法論的限界（R2/R11 対応）**:
- **n=33 は極めて小さい**。単一会議の参加者であり、母集団を代表しない。
- 著者ら自身が「snapshot（スナップショット）」と題している通り、決定的な世論調査ではない。
- **この調査を「物理学者の総意」として引用するのは過剰解釈である。**
  ただし「意識収縮説が主流でない」という定性的結論は、後続調査でも一貫している（下記）。

**後続・関連調査** [V1 書誌のみ]
- C. Sivasundaram & K. H. Nielsen, "Yet Another Snapshot of Foundational Attitudes Toward
  Quantum Mechanics", arXiv:1306.4646 (2013)。
- "Has Anything Changed? Tracking Long-Term Interpretational Preferences in Quantum Mechanics",
  *Foundations of Science* (2025), DOI: 10.1007/s10699-025-09993-0（プレプリント arXiv:2507.09988）。
  → 長期的な解釈選好の追跡。**内容は本セッションで未確認 [V3]。**
- Nature ニュース記事 "Experts still split about what quantum theory means"
  (nature.com/articles/nature.2013.12198)。[V1 書誌のみ]

**定性的まとめ**:
> 意識収縮説（von Neumann–Wigner 解釈）は、現代の量子基礎論コミュニティにおいて
> **歴史的解釈として扱われ、支持者はごく少数である。**
> decoherence 理論の確立により、マクロに区別可能な選択肢間の干渉が環境相互作用で
> 急速に抑圧されることが示され、**人間の意識に特別な物理的遷移点を置く動機は大きく減退した。** [V2]

---

## 8. 確認できなかった事項

> **R4 準拠: 以下は本セッションで確認できなかった。存在しない情報を補完していない。**

### 8.1 環境要因（最重要）

- **WebFetch および curl による外部 HTTPS 取得が、egress proxy の組織ポリシーにより
  全ドメインで 403 ブロックされた。** 試行して全て失敗したホスト:
  `www.nature.com`, `www.mdpi.com`, `mdpi-res.com`, `www.science.org`, `arxiv.org`,
  `export.arxiv.org`, `ar5iv.labs.arxiv.org`, `doi.org`, `philpapers.org`,
  `philsci-archive.pitt.edu`, `plato.stanford.edu`, `pmc.ncbi.nlm.nih.gov`,
  `link.springer.com`, `www.sciencedirect.com`, `core.ac.uk`, `files01.core.ac.uk`,
  `scholar.archive.org`, `www.semanticscholar.org`, `www.unil.ch`, `faculty.up.edu`,
  `api.crossref.org`, `api.openalex.org`, `api.semanticscholar.org`, `www.ebi.ac.uk`。
  **→ 原論文 PDF を1本も開いていない。**
- **WebSearch のセッション共有予算（200件）が調査途中で枯渇した。**
  そのため §6（Chalmers & McQueen、Kremnizer & Ranchin）は検索すら実行できなかった。

### 8.2 未確認の個別項目

| # | 項目 | 状態 |
|---|---|---|
| U1 | **Chalmers & McQueen, "Consciousness and the Collapse of the Wave Function"** の書誌（収録書・出版社・年・章・ページ・DOI・arXiv 番号）および本文 | **完全に未確認 [V3]。** 検索も実行できず |
| U2 | **Kremnizer & Ranchin, "Integrated Information-Induced Quantum Collapse"** の書誌（誌名・巻・年・ページ・DOI）および本文 | **完全に未確認 [V3]** |
| U3 | Esfeld 1999 の**本文**（Wigner 撤回の具体的記述、引用されている Wigner 後期論文のページ） | 未確認。書誌のみ [V1] |
| U4 | Wigner, "Review of the quantum mechanical measurement problem" (Meystre & Scully eds., 1983) の実在・内容 | 未確認 [V3] |
| U5 | Zeh 1970 (*Found. Phys.* 1, 69–76) / Shimony 1963 (*AJP* 31, 755) の書誌の一次照合 | 未確認 [V3] |
| U6 | Ballentine が報告する「1987年の公開討論での Wigner の発言」の出典（どの著作・ページか） | **未確認 [V3]。撤回の最も具体的な証拠なので要確認** |
| U7 | Schlosshauer et al. 2013 の「観測者が特別な物理的役割を果たす」選択肢の**正確な%** | 未確認 [V3] |
| U8 | Schlosshauer et al. 2013 の DOI | 未確認 [V3]（巻・ページは ADS bibcode で確認済 [V1]） |
| U9 | Bong et al. 2020 *Nature Physics* 16 の**ページ番号** | 未確認 [V3] |
| U10 | Frauchiger–Renner の 3 仮定 (Q)(C)(S) の**逐語的な定義文** | 未確認。名称と趣旨のみ [V2] |
| U11 | Wigner 1961 の収録ページ（pp. 284–302 とされる） | 未確認 [V3] |
| U12 | London & Bauer 1939 の Wheeler–Zurek 英訳版の収録ページ | 未確認 [V3] |
| U13 | Proietti 2019 を扱った一般報道の**具体的媒体名・見出し** | 未確認 [V3]。誤用パターン M9 の具体例として要補強 |
| U14 | Laudisa 2025 の DOI | 未確認 [V3]（誌名・巻・論文番号 102083・arXiv 番号は確認 [V1]） |
| U15 | von Neumann 1932 の引用文の**原独語**および英訳版の正確なページ | 未確認 [V3] |
| U16 | 巨大分子干渉計等によるマクロ重ね合わせ実験の具体的書誌 | 未確認 [V3] |
| U17 | Wiseman の「AI friend」引用の**逐語的原文**と、それが Nature Physics 本文か PIRSA 講演かの確定 | 未確認 [V2 どまり] |

### 8.3 Phase 2 への引き継ぎ事項

1. **U1・U2 は §6（検証可能性）の中核**であり、未確認のまま本文執筆に使ってはならない。
   ネットワークが回復し次第、最優先で確認すること。
2. **U6（Ballentine の報告）** は「Wigner が撤回した」という本レポートの主要主張の
   最も具体的な証拠であり、出典特定が必要。
3. **U7（Schlosshauer の%）** は「支持率」の定量的記述に不可欠。
4. 本レポートの主張はいずれも、確度ラベルを外して断定形で転記してはならない。

---

## 9. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"Mathematische Grundlagen der Quantenmechanik (Ch. VI, Measuring Process)",1932,"von Neumann, J.","Foundations of QM","測定の切断(Schnitt)は主観的知覚の直前まで任意に移動でき、どこに置いても予言は不変（心理物理平行論）",Theoretical monograph,N/A,N/A,N/A,N/A,No,"No (単行本)",N/A,N/A,No,"No — 意識が収縮を『引き起こす』とは主張していない","切断の任意性は理論の整合性の主張であり因果的主張ではない",☆☆☆☆☆,"確認できず","確認できず","英訳: Princeton UP 1955 (trans. R.T. Beyer)。Laudisa 2025 が『von Neumann が意識収縮説を唱えた』という通説的帰属を否定。引用文の原ページは確認できず [V3]"
"La théorie de l'observation en mécanique quantique",1939,"London, F.; Bauer, E.","Foundations of QM","観測者の『内省の能力(faculté d'introspection)』が測定の相関の鎖を切る",Theoretical monograph (51pp),N/A,N/A,N/A,N/A,No,"No (Actualités Scientifiques et Industrielles 775, Hermann)",N/A,N/A,No,"Partial — CCCテーゼの最初の活字化だが物理的因果の主張とは限らない","現象学的・認識論的解釈(French ら)。物理的作用ではない",☆☆☆☆☆,"確認できず","確認できず","英訳は Wheeler & Zurek eds., Quantum Theory and Measurement, Princeton UP 1983 に収録（ページ未確認）。当時から広く誤読されてきたと近年の科学史研究が指摘 [V2]"
"Remarks on the mind-body question",1961,"Wigner, E. P.","Foundations of QM / Philosophy of mind","意識を持つ存在は無生物の測定装置とは異なる役割を量子力学で果たし、意識が波動関数を収縮させる",Thought experiment / essay,N/A,N/A,N/A,N/A,No,"No (I.J. Good ed., The Scientist Speculates, Heinemann — アンソロジー寄稿)",N/A,N/A,No,"Yes (提唱そのもの)","収縮不要の解釈(多世界/decoherence/RQM/QBism)が同じ現象を説明する",☆☆☆☆☆,"確認できず","確認できず","Wigner's friend 思考実験の初出。著者自身が reductio ad absurdum と位置づけ、『Solipsism may be logically consistent with present quantum mechanics』と自認 [V2]。査読論文ではない。Level 1 止まり"
"Essay Review: Wigner's View of Physical Reality",1999,"Esfeld, M.","History & Philosophy of Physics","Wigner の物理的実在観の変遷（意識収縮説の放棄を含む）の分析",Essay review,N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,"No — Wigner の撤回を記録する側","N/A",★★★☆☆,"確認できず","確認できず","Studies in History and Philosophy of Modern Physics 30B (1999) 145-154。書評対象: Mehra ed., Collected Works of E.P. Wigner Part B Vol.6 (Springer 1995)。本文は本セッションで未読 [V3] — Phase 2 で要確認"
"Between myth and history: von Neumann on consciousness in quantum mechanics",2025,"Laudisa, F.","History & Philosophy of Science","von Neumann に意識収縮説を帰属させる通説は誤りであり、彼の態度ははるかに慎重だった",Historical/philosophical analysis,N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,"No — CCC の歴史的典拠を弱める","N/A",★★★★☆,"確認できず","確認できず","Studies in History and Philosophy of Science 114 (2025), article 102083。プレプリント arXiv:2508.15871 / philsci-archive 26289。DOI 未確認 [V3]。本文未読 [V2]"
"A No-Go Theorem for Observer-Independent Facts",2018,"Brukner, Č.","Quantum foundations","量子論の普遍性・局所性・自由選択・観測者独立な事実は同時に成立しない",Theoretical (no-go theorem),N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,"No — 意識について何も述べない","どの仮定を捨てるかは未決定。多世界/RQM/QBism/超決定論など意識不要の選択肢が残る",★★★★☆,"10.3390/e20050350","確認できず","Entropy 20(5), 350 (2018-05-08)。『観測者』は抽象的エージェント。本文未読 [V2]"
"Quantum theory cannot consistently describe the use of itself",2018,"Frauchiger, D.; Renner, R.","Quantum foundations","入れ子型 Wigner's friend で、3仮定 (Q)(C)(S) は同時に成立しない",Theoretical (thought experiment),N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,"No — 『解釈の選択が強制される』のみ。意識は登場しない","エージェントは計算機でよい。論証の健全性自体が強く争われている",★★★☆☆,"10.1038/s41467-018-05739-8","確認できず","Nature Communications 9, 3711 (2018)。批判/再解釈が多数: Found.Phys. 10.1007/s10701-021-00420-5, arXiv:2107.02193, arXiv:2010.01167, arXiv:2008.03572, arXiv:1904.07412。3仮定の逐語定義は未確認 [V2]"
"Experimental test of local observer independence",2019,"Proietti, M.; Pickston, A.; Graffitti, F.; Barrow, P.; Kundys, D.; Branciard, C.; Ringbauer, M.; Fedrizzi, A.","Quantum foundations (experiment)","拡張 Wigner's friend シナリオで Bell 型不等式が破れる",Photonic experiment (6 photons),"6光子（試行数は未確認）","不等式の破れ 5標準偏差","5σ相当（p値は未確認）","確認できず",No,Yes,"Bong et al. 2020 が独立に類似結果","Yes (Bong et al. 2020, 別グループ)",No,"No — 意識とは無関係","『観測者』は単一光子。ボルン則の統計は破れていない。局所性/自由選択/観測者独立性のいずれが偽かは未決定",★★★☆☆,"10.1126/sciadv.aaw9832","確認できず","Science Advances 5(9), eaaw9832 (2019-09-20)。プレプリント arXiv:1902.05080。著者の条件つき言明『accepting the photons' status as observers』[V2]。本文未読"
"A strong no-go theorem on the Wigner's friend paradox",2020,"Bong, K.-W.; Utreras-Alarcón, A.; Ghafari, F.; Liang, Y.-C.; Tischler, N.; Cavalcanti, E. G.; Pryde, G. J.; Wiseman, H. M.","Quantum foundations (theory + experiment)","Local Friendliness (AOE / Locality / No-Superdeterminism) 不等式が破れる。Bell 不等式より厳密に強い制約",Theory + photonic experiment,"フォトニック量子ビット（試行数未確認）","確認できず","確認できず","確認できず",No,Yes,"Proietti et al. 2019 と整合","Yes (Proietti et al. 2019, 別グループ)",No,"No — 意識について何も述べない","friend は光子のパス自由度。著者自身が『真に説得力ある実験には大型量子コンピュータ上の高度なAIが必要』と認める",★★★★☆,"10.1038/s41567-020-0990-x","確認できず","Nature Physics 16 (2020)、ページ番号未確認 [V3]。プレプリント arXiv:1907.05607。関連: PIRSA:21040019 『Can a qubit be your friend?』, Quantum 7:1112 (2023), arXiv:2409.15302"
"A snapshot of foundational attitudes toward quantum mechanics",2013,"Schlosshauer, M.; Kofler, J.; Zeilinger, A.","Survey of physicists","量子基礎論研究者の解釈選好の調査",Survey (16-item questionnaire),33,"N/A（記述統計）","N/A","確認できず",No,Yes,"Sivasundaram & Nielsen 2013 (arXiv:1306.4646) が類似調査","Yes（部分的）",No,"No — 意識収縮説の支持は『ごく少数』","n=33 は極小・単一会議・非代表標本。著者自身が『snapshot』と限定",★★☆☆☆,"確認できず","確認できず","Stud. Hist. Phil. Mod. Phys. 44(3) (2013) 222-230, arXiv:1301.1069, ADS 2013SHPMP..44..222S。コペンハーゲン 42% が最多。『観測者が特別な物理的役割（意識による収縮など）』は very few。正確な%は未確認 [V3]"
"The original Wigner's friend scenarios",2026,"Lawrence, J.","Quantum foundations (review)","Wigner のオリジナル思考実験と現代の拡張版の関係の整理",Review/analysis,N/A,N/A,N/A,N/A,No,Yes,N/A,N/A,No,"未確認","N/A",★★★☆☆,"確認できず","確認できず","American Journal of Physics 94(4), p.298。プレプリント arXiv:2509.13470。本文未読 [V3]"
"Consciousness and the Collapse of the Wave Function",N/A,"Chalmers, D. J.; McQueen, K. J.","Philosophy of mind / QM","意識収縮モデルの定式化可能性と難点（量子ゼノ問題等）の分析","Philosophical analysis","N/A","N/A","N/A","N/A","N/A","確認できず","N/A","N/A","No","確認できず","確認できず","確認できず","確認できず","確認できず","⚠ 本セッションでは書誌・本文とも一切照合できなかった [V3]。Shan Gao ed., Consciousness and Quantum Mechanics, Oxford UP, 2022 所収とされるが未確認。Phase 2 で最優先確認"
"Integrated Information-Induced Quantum Collapse",N/A,"Kremnizer, K.; Ranchin, A.","Quantum foundations","統合情報量 Φ が閾値を超えた系で収縮が起こる客観的収縮モデル","Theoretical proposal","N/A","N/A","N/A","N/A","N/A","確認できず","N/A","N/A","No","確認できず","確認できず","確認できず","確認できず","確認できず","⚠ 本セッションでは書誌・本文とも一切照合できなかった [V3]。Foundations of Physics 掲載とされるが巻・年・ページ・DOI 未確認。Phase 2 で最優先確認"
```

---

## 10. Q1–Q10 への寄与

- **Q3（意識が既知の物理経路を介さず外部物理現象に影響する再現可能な証拠はあるか）**
  → 本ドメインからの回答: **ない。** 現代 Wigner's friend 実験は意識を変数として含まない。
- **Q4（量子力学は「思考が現実を作る」を支持するか）**
  → **支持しない。** 主流解釈の大半は意識を必要とせず、CCC の提唱者本人が撤回、
    von Neumann への帰属自体が誤り、物理学者の支持率は極小。
- **Q10（本気で検証するならどんな実験デザインが必要か）**
  → 本ドメインからの示唆:
    (a) 「意識」に**独立に測定可能な定量指標**（Φ 等）を与えて収縮モデルを定式化する。
    (b) その系を **decoherence から遮蔽**し干渉を観測する（現状では技術的に絶望的）。
    (c) 意識を持たない対照系との**差分**を測る。
    (d) 現実的な最短経路は Wiseman らの「量子コンピュータ上の AI を friend とする
        Local Friendliness テスト」だが、これが検証するのは AOE であって意識収縮ではない。

---

## 11. Red Team セルフチェック

| チェック項目 | 自己評価 |
|---|---|
| 肯定側に偏っていないか | 偏っていない。むしろ肯定側の典拠（von Neumann/Wigner）が崩れることを示した |
| 否定側に偏っていないか | **一部リスクあり。** Wigner 撤回・Laudisa の帰属否定はいずれも [V2] 止まりで原典未読。断定を避け確度ラベルを付した |
| cherry picking | FR 2018 への批判論文を §4.3 に列挙し、両論を提示した |
| absence of evidence / evidence of absence | 「検証実験が行われていない」と「CCC が偽である」を区別して記述した |
| correlation / causation | 該当なし（相関研究ではない） |
| 統計的有意 / effect size | Proietti の 5σ は「不等式が破れた」ことの有意性であって「意識の効果量」ではない、と明記した |
| 量子力学用語の誤用 | §5 で observer/measurement と一般語義の混同（R9）を最重要の誤用として扱った |
| 心理学と物理学の因果の飛躍 | §5.3 で「意識が変数として登場しない実験は証拠になりえない」と明記 |
| replication failure の無視 | 該当なし。ただし Proietti/Bong は独立2グループで整合しており、これは正直に L3 と評価した |
| メタ分析の publication bias | 該当するメタ分析は存在しない（L4 未到達）と明記 |
| **原典未確認の扱い** | **最大の弱点。§8 に全件列挙し、確度ラベル [V1]/[V2]/[V3] を全項目に付した** |
