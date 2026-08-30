# A09 / D6: Princeton Engineering Anomalies Research (PEAR)

> 担当エージェント: D6
> 作成日: 2026-08-28
> 準拠: `research/00_RESEARCH_BRIEF.md`（追跡型: 原研究→追試→失敗した追試→独立追試→メタ分析→批判→反論→再解析→現在の評価）

---

## 0. 重要: 本レポートの検証レベルに関する事前注記（必読）

本セッションでは **原論文の全文取得ができなかった**。理由は環境側の制約であり、調査者の手抜きではない。

| 制約 | 詳細 |
|---|---|
| WebFetch | **組織の egress ポリシーにより全ドメインがブロック**（`EGRESS_BLOCKED`）。icrl.org, pear-lab.com, journalofscientificexploration.org, link.springer.com, pubmed.ncbi.nlm.nih.gov, arxiv.org, cia.gov, en.wikipedia.org, eric.ed.gov, semanticscholar.org, skepdic.com, cdn.centerforinquiry.org, grokipedia.com 等すべてで拒否を確認 |
| Bash の curl | サンドボックス化されており外部到達不可（全リクエスト `000`）。`icrl.org` への直接取得も 403 |
| WebSearch | セッション共有予算 200/200 を消尽（他エージェントと共有）。追加検索不可 |

したがって以下の表記規約を用いる。**この規約を無視して読むと捏造と区別できなくなるため、必ず参照すること。**

- **[原文確認]** … 原論文本文を読んで確認（本レポートには **該当なし**）
- **[検索確認]** … 検索エンジンが返した当該ページ由来の内容から確認。書誌情報（誌名・巻・頁・年）は複数ソースで一致。数値は**抄録レベル**であり本文照合はしていない
- **[書誌のみ確認]** … 文献の存在・書誌情報のみ確認。中身の数値は未確認
- **[未確認]** … 本セッションで一切確認できず。**数値・結論を書かない**

R4（存在しない数値を生成しない）を厳守し、**確認できなかった effect size・p 値は空欄のまま**とした。既知の記憶に基づく数値の補完は行っていない。

---

## 1. 概要

PEAR（Princeton Engineering Anomalies Research）は 1979 年、プリンストン大学工学部長であった **Robert G. Jahn** が設立し、**Brenda J. Dunne** を実験室長として 2007 年の閉鎖まで約 28 年間運営された研究プログラムである。中核主張は次の通り。

> 人間のオペレーターが事前に宣言した意図（HI = 高く / LO = 低く / BL = 手を触れない baseline）に応じて、電子式乱数発生器（REG: Random Event Generator）の出力平均が、統計的期待値からごくわずかに、しかし累積すれば有意にずれる。

PEAR が「意識→物理現実」仮説の議論で特権的地位を占める理由は3つ:

1. **規模** — 12年で1000超の実験シリーズ、約100名のオペレーター、処理ビット数は 10^8–10^9 オーダー。単一プログラムとしては micro-PK 史上最大級
2. **出自の権威** — アイビーリーグ工学部・現役学部長主導。「周縁の研究者ではない」という論点
3. **報告された統計量の大きさ** — 複合効果 >7σ、p ≈ 3.5×10^-13（[検索確認]）

しかし本レポートの結論を先に述べると、**PEAR の主張は Level 3（独立追試の成功）で明確に停止する**。しかもその停止は懐疑派の追試ではなく、**PEAR 自身が主導し、自身の装置・ソフトウェア・プロトコルを用いた3研究室コンソーシアム追試（Jahn et al. 2000）が主要仮説の再現に失敗した**ことによる。これは本ドメインで最も重要な単一事実であり、以下 §3 で独立章として扱う。

---

## 2. 一次文献と一次データ

### 2.1 書誌一覧（確認状況つき）

| # | 文献 | 誌名・巻・頁 | 確認レベル | 備考 |
|---|---|---|---|---|
| P1 | Jahn, R. G. (1982) "The persistent paradox of psychic phenomena: An engineering perspective" | *Proceedings of the IEEE* **70**(2), 136–170 | [検索確認]（書誌は IEEE Xplore・Semantic Scholar・SciRP 引用・CIA FOIA の4系統で一致） | PEAR のマニフェスト的総説。「再現性は厳密には得られていないが、異常な収量が偶然期待値を超える」旨を自認 |
| P2 | Jahn, R. G., Dunne, B. J., Nelson, R. D. (1987) "Engineering anomalies research" | *Journal of Scientific Exploration* **1**(1) | [未確認] | 本セッションで書誌・内容とも確認できず |
| P3 | Jahn, R. G. & Dunne, B. J. (1988) *Margins of Reality: The Role of Consciousness in the Physical World*（Harcourt Brace Jovanovich） | 書籍 | [未確認] | 査読文献ではない。一般書 |
| P4 | Dunne, B. J. & Jahn, R. G. (1995) "Consciousness, randomness, and information" | *JSE* **9**(3), 393– | [未確認] | 指示書記載の書誌のみ。本文・数値とも未確認 |
| P5 | **Jahn, R. G., Dunne, B. J., Nelson, R. D., Dobyns, Y. H., Bradish, G. J. (1997) "Correlations of random binary sequences with pre-stated operator intention: A review of a 12-year program"** | *JSE* **11**(3), 345–367 | [検索確認]（PubMed PMID 17560346 の存在、Semantic Scholar、noosphere.princeton.edu 抄録ページの3系統） | **PEAR の中核データ論文**。数値は §2.2 |
| P6 | Jahn, R. G. & Dunne, B. J. (2005) "The PEAR Proposition" | *JSE* **19**(2) | [書誌のみ確認]（icrl.org / pear-lab.com に PDF 実在、頁は未確認） | 28年の総括 |
| P7 | Nelson, Dunne, Jahn ほか PEAR Technical Notes（例: Dunne & Jahn, "An REG Experiment with Large Data-Base Capability", PEAR Technical Note 81001） | 技術報告 | [書誌のみ確認]（Amazon 書誌に Technical Note 81001 の実在） | **査読なし**。PEAR の主要データの相当部分が査読を経ない技術報告に存在することは、それ自体が方法論上の論点（§4.6） |

### 2.2 一次データ表（Jahn et al. 1997 を中心に）

**重要: 空欄は「確認できなかった」を意味する。推定値で埋めていない。**

| 研究 | デザイン | N（試行/シリーズ/オペレーター） | effect size | z / σ | p |
|---|---|---|---|---|---|
| **Jahn et al. 1997**（12年プログラム全体） | tripolar（HI/LO/BL）、事前宣言意図、4カテゴリの乱数装置、複数プロトコル | **1000 超の実験シリーズ**、**約100名のオペレーター**（いずれも[検索確認]）。処理ビット総数は「10^-4 bits/bit × 数十億ビット」という記述と整合するが、**総ビット数の正確な値は未確認** | **約 1×10^-4 bits deviation per bit processed**（10^-4 オーダー）[検索確認] | **複合効果 > 7σ**[検索確認] | **≈ 3.5 × 10^-13**[検索確認] |
| 同上・benchmark REG サブセット | tripolar、1試行 = **200 binary digits**[検索確認] | **522 シリーズ / 91 オペレーター**（Jahn et al. 2000 論文の Table 1 表題 "Prior PEAR Laboratory Data (522 Series, 91 Operators)" として[検索確認]） | [未確認] | [未確認] | [未確認] |
| 同上・HI 方向 / LO 方向の内訳 | — | — | [未確認] | [未確認] | [未確認] |
| 同上・baseline (BL) | 意図なし条件 | — | [未確認] | [未確認] | [未確認]（baseline の「良すぎる」問題は §4.1） |

### 2.3 デザイン（tripolar protocol）の要点 [検索確認 + 一般に一致する記述]

- オペレーターは1セッションで **HI（平均を上げる）/ LO（下げる）/ BL（介入しない基準）** の3条件を、**事前に**（pre-recorded / pre-stated）指定して実施
- 1試行 = 200 ビットの和（期待値 100、二項分布）
- オペレーターは無報酬のボランティアで匿名、特殊能力を主張しない一般人
- 主要検定量は **HI − LO の差**（意図の方向性を捉える差分指標）。この「HI−LO 差」がコンソーシアム追試における **主要事前指定仮説** となる（§3）

### 2.4 effect size の実務的意味（R11: 統計的有意 ≠ 実用的 effect size）

報告された 10^-4 bits/bit は、**200ビット試行あたり平均 100.02 前後のずれ**に相当するオーダーである。すなわち:

- 個々の試行では**完全に検出不能**
- 数億〜数十億ビットを累積して初めて σ が積み上がる
- 累積型のデザインでは、**きわめて微小な系統的バイアス（装置・環境・解析上のもの）でも同じ大きさの「効果」を生成しうる**

この点は肯定側・懐疑側の双方が認める。Jahn 自身が P1（1982）の段階で「厳密な再現性は得られていない」と書いていることは、Steel Man 構築の際にも公平に扱うべき自己申告である。

---

## 3. コンソーシアム追試の失敗（本ドメイン最重要）

### 3.1 書誌

**Jahn, R., Mischo, J., Vaitl, D., Dunne, B., Bradish, G., Dobyns, Y., Lettieri, A., Nelson, R., Boller, E., Bösch, H., Houtkooper, J., Walter, B. (2000). "Mind/Machine Interaction Consortium: PortREG Replication Experiments." *Journal of Scientific Exploration* 14(4), 499–555.** [検索確認]

- 参加3研究室: **プリンストン（PEAR）/ フライブルク（Freiburg）/ ギーセン（Giessen）**。1996年にコンソーシアム結成 [検索確認]
- 注記: 本タスク指示書では共著者に "Ettl" とあるが、検索で得られた著者リストは **"A. Lettieri"**。指示書側の誤記の可能性が高いが、**原文未確認のため確定できない**

### 3.2 これが「最強の追試」である理由

このコンソーシアム追試は、通常の追試より **はるかに強い条件**を満たしている。したがって失敗の意味は重い。

1. **PEAR 自身が主導**した（懐疑派による敵対的追試ではない）
2. **PEAR の REG 装置とソフトウェアをそのまま使用**（PortREG = ポータブル REG）[検索確認]
3. **3研究室が同一プロトコルに従った**[検索確認]
4. 肯定的結果を期待する研究者を含む陣容（Jahn, Dunne, Nelson は当事者）
5. **十分な検出力**を持つ大規模実験として設計された [検索確認]

つまり「懐疑派が冷淡だから出なかった」「実験者効果で潰れた」という通常の逃げ道が、構造的に使いにくい追試である。

### 3.3 結果: 主要仮説は再現しなかった

[検索確認] された記述:

- **3研究室すべてで「正の、しかし有意でない」傾向**（positive but non-significant trends at all three labs）
- **「適切な条件と十分な統計的検出力があったにもかかわらず」**（despite what seemed to be suitable conditions and sufficient statistical power）
- **「主要な追試指標において、この大規模実験は再現に失敗した」**（in the primary replication measure, this large experiment failed to replicate）
- 一方で **「さまざまなパラメータにおいて有意な逸脱が見られた」**（significant deviations in various parameters）と著者らは報告している

### 3.4 数値（確認できた範囲）

| 項目 | 値 |
|---|---|
| 参加研究室 | 3（Princeton / Freiburg / Giessen）[検索確認] |
| 総オペレーター数 | [未確認] |
| 総シリーズ数 | [未確認] |
| 主要指標（HI−LO）の全体 z | [未確認]（**有意でなかった**ことのみ[検索確認]） |
| 主要指標の effect size | [未確認] |
| 主要指標の p | [未確認]（**> 0.05**であることのみ[検索確認]） |
| 事前 PEAR データとの効果量比 | [未確認]（先行 PEAR データは 522 series / 91 operators として比較表に掲載[検索確認]） |

**この空欄群は、本レポートの最大の弱点である。**原文（JSE 14(4):499–555, または icrl.org の PDF）が取得できれば直ちに埋めるべき。**推定値で埋めてはならない。**

### 3.5 「二次的・構造的異常」への転換という論点（極めて重要）

コンソーシアム論文の最も批判されるべき構造は次の点にある。

> **事前指定された主要仮説（意図に対応する平均シフト）が再現しなかったにもかかわらず、著者らは「さまざまなパラメータにおける有意な逸脱」という事後的・二次的な所見を提示し、そこに意味を見出そうとした。**

これは方法論上、典型的な問題パターンである:

- **HARKing**（Hypothesizing After the Results are Known）: 事前仮説の失敗後に、別の指標へ「異常」の所在を移す
- **多重比較**: 多数のパラメータを検討すれば、いくつかは名目上有意になる
- **反証不可能化への滑落（E 分類への接近）**: 「意図どおりの効果が出なかったこと自体が、この現象の非再現的な性質の現れである」という論法は、**いかなる結果とも整合してしまう**ため、仮説を反証可能性のない領域へ押しやる

Jahn / Dunne はのちに、micro-PK 効果は古典的な因果的・再現的枠組みに従わず「意識と物理の相補的・主観依存的な相互作用」であるとする方向へ理論を移していく（P6, 2005 の "PEAR Proposition" 系の議論）。**この理論的移行は、追試失敗への応答として生じている**という時系列は、評価上見落としてはならない。

---

## 4. 方法論批判

以下は本領域で標準的に指摘される批判群である。**§4 の各項目について、本セッションで批判文献の原典を確認できたものは無い**（WebFetch 全ブロック・検索予算枯渇のため）。したがって **[未確認]** を付し、「こういう批判が存在すると一般に言われている」以上の重みを与えない。Phase 2 での統合時に必ず原典確認を行うこと。

### 4.1 baseline bias（baseline が「良すぎる」問題）[未確認・要原典確認]

指摘の骨子: PEAR の BL（意図なし）条件のデータが、二項分布から期待されるより **分散が小さい／期待値に近すぎる**という統計的異常が報告されてきた。真に無作為な過程なら、baseline も期待どおりの揺らぎを示すはずである。baseline が「良すぎる」なら:

- 装置または解析パイプラインに**未知の系統的作用**が存在する
- あるいは baseline データの選別・扱いに非対称性がある

いずれにせよ、**HI/LO の逸脱を「意識の効果」と解釈する根拠を掘り崩す**。HI−LO 差は BL の性質に依存しないという反論はありうるが、装置に未知の系統挙動があること自体が、10^-4 オーダーの効果の解釈を不安定にする。

### 4.2 optional stopping [未確認・要原典確認]

PEAR のシリーズ長・終了条件が完全に事前固定であったか、オペレーターや実験者の裁量が入りうるかという論点。累積 z が有意方向に振れた時点で停止できる自由度がわずかでもあれば、10^-4 オーダーの効果は容易に生成される。**preregistration は存在しない**（1979–2007 の時代性を考慮しても、事前登録制度の外にある）。

### 4.3 実験者盲検の欠如 [未確認・要原典確認]

- オペレーターは自分の意図条件を当然知っている（盲検不能）
- **実験者側・解析者側の盲検**が確立されていたかは未確認
- PEAR ではオペレーターに **研究室スタッフ自身**が含まれていたとされる（"operator 1" 問題の前提、§4.5）。被験者と実験者・解析者が同一人物である構造は、独立性の観点で重大

### 4.4 selective reporting / データベースの構成 [未確認・要原典確認]

- どのシリーズが「公式データベース」に入り、どれが探索的・パイロットとして除外されたかの規則が事前固定されていたか
- 装置カテゴリが4種類あり、プロトコルも複数あるため、**組み合わせの自由度（researcher degrees of freedom）が大きい**
- 査読を経ない Technical Note に多くのデータが存在する（§2.1 P7）ことは、外部からの検証可能性を下げる

### 4.5 "operator 1" 問題 [未確認・要原典確認]

指摘の骨子: PEAR の累積効果の**不均衡に大きな割合が、少数の（極端な場合は単一の）オペレーターに由来する**可能性。しかもその高寄与オペレーターが**研究室関係者である**と指摘されてきた。

もし正しければ帰結は深刻である:

- 「約100名の一般人にわたる集団的効果」という描像が崩れ、**1人の特異な系列**の問題に還元される
- 当該人物が装置・プロトコル・解析に接近可能な内部者なら、**通常のアーティファクトや手続き上の非対称性の説明力が跳ね上がる**
- 母集団への一般化（Q3 に直結）が不可能になる

**本セッションではこの主張の原典（誰が、どの論文で、どの数値で示したか）を確認できなかった。**Phase 2 で確認できない場合、「そういう批判が流通している」以上には書けない。

### 4.6 効果が「集団平均」であることの意味 [論理的帰結として確実]

PEAR の効果は個人レベルで検出可能なものではなく、**大量データの集団平均としてのみ現れる**。これは次を意味する:

- 個々のオペレーターについて「この人は効果がある」と判定できない（＝**個体レベルの反証が不可能**）
- 効果の局在（誰が/いつ/どの装置で）が特定できず、**メカニズム探索が原理的に進まない**
- したがって「意識が物理に作用する」という因果主張の**同定が困難**であり、同じデータが「未知の装置バイアス」でも同程度に説明される

### 4.7 preregistration・独立監査の不在 [構造的事実]

- 事前登録なし
- 生データの独立第三者監査の実施は[未確認]
- PEAR は 2007 年に閉鎖され、データの長期的な外部検証可能性は限定的

---

## 5. 批判文献（追跡: 批判 → 反論）

**警告: 以下 5.1–5.4 は指示書に列挙された文献であり、本セッションでは書誌・内容とも確認できなかった。数値・具体的主張を記載しない。**

| 批判 | 確認レベル | 記載可能な内容 |
|---|---|---|
| **Jefferys, W. H. (1990) ベイズ的批判（JSE）** | [未確認] | 書誌未確認。**内容を記述しない。** 一般論として、10^-4 オーダーの効果に対するベイズ的評価では、事前確率の低さと「微小系統誤差」という対立仮説の存在により、巨大な z 値でも決定的な証拠にならないという論法がありうるが、**これは Jefferys の主張として帰属できない** |
| **Alcock, J.** | [未確認] | 書誌・内容とも未確認 |
| **Stanford, R.** | [未確認] | 書誌・内容とも未確認 |
| **Hansel, C. E. M.** | [未確認] | 書誌・内容とも未確認 |
| **"The PEAR Proposition: Fact or Fallacy?"** *Skeptical Inquirer* **30**(3), p.54 (2006) | [書誌のみ確認]（Center for Inquiry に PDF 実在。**著者名は未確認**） | P6（Jahn & Dunne 2005）への直接の批判応答として存在することのみ確認。内容未確認 |

### 5.5 メタ分析における PEAR の扱い

**Bösch, H., Steinkamp, F., & Boller, E. (2006). "Examining psychokinesis: The interaction of human intention with random number generators—A meta-analysis." *Psychological Bulletin*, 132(4).** [検索確認]（PMID 16822162）

確認できた内容:

- **380 研究**を統合 [検索確認]
- **有意だが極めて小さい全体効果**（significant but very small overall effect size）[検索確認]
- **Monte Carlo シミュレーションにより、この「小さな効果 + サンプルサイズと効果量の関係 + 極端な効果量の異質性」は、原理的に publication bias で説明されうる**と結論 [検索確認]
- 著者らの結論は **「psychokinesis is not proven（PK は証明されていない）」**[検索確認]
- 効果量の正確な値・CI・fail-safe N: [未確認]

**注目すべき点**: 第一著者 **Holger Bösch と Emil Boller は、2000年 PortREG コンソーシアム追試のフライブルク側参加者である**（§3.1 の著者リストに H. Bösch, E. Boller）。すなわち **PEAR 追試に自ら参加した研究者が、6年後のメタ分析で「PK は証明されていない」と結論した**。これは内部からの評価転換として重い。

**Radin, D., Nelson, R., Dobyns, Y., & Houtkooper, J. (2006). "Reexamining psychokinesis: Comment on Bösch, Steinkamp, and Boller (2006)." *Psychological Bulletin*.** [検索確認]（PMID 16822164 / ERIC EJ742352）

- 肯定側（**Nelson・Dobyns は PEAR 中核メンバー、Houtkooper は PortREG のギーセン側参加者**）による反論
- 論点: Bösch らは「効果量がサンプルサイズと完全に独立」と仮定しているが、これらの実験ではその仮定が成り立たず、**異質性が自動的に生じる**ため、異質性を選択的報告の証拠とする推論は不当 [検索確認]
- 具体的な再解析数値: [未確認]

---

## 6. 反論（PEAR / Dobyns 側）と、その評価

### 6.1 主張されている反論の型（確認レベル別）

| 反論 | 確認 | 評価 |
|---|---|---|
| Bösch らの異質性推論はサンプルサイズ独立の仮定に依存し不当 | [検索確認]（Radin et al. 2006） | **技術的に真剣な論点**。メタ分析における小規模研究効果の解釈は D13 領域の一般的争点でもある。ただしこれは「publication bias で説明できない」を積極的に示すものではなく、**Bösch の推論を弱めるにとどまる** |
| 主要仮説は再現しなかったが、二次パラメータに有意な逸脱がある（PortREG） | [検索確認] | **§3.5 の通り、HARKing / 多重比較として扱うのが妥当**。事前仮説の失敗を二次所見で補填する論法は追試の証拠価値を回復しない |
| micro-PK は古典的再現性に従わない性質の現象である | [書誌のみ確認]（P6 系の議論） | **反証可能性を損なう方向の主張（E 分類への接近）**。「再現しないこと」が仮説の予測に組み込まれると、いかなるデータも反証にならない |
| Dobyns による個別の統計的反論（Jefferys らへの応答を含む） | [未確認] | 本セッションで確認できず。**内容を記述しない** |

### 6.2 公平な扱い（Steel Man 側の留保）

肯定側に不当に不利にしないために、以下は明記しておく:

- PEAR の報告した統計量（>7σ）は、**単純な計算ミスや明白な不正の産物であるという証拠は本セッションでは確認していない**
- Jahn 自身が 1982 年時点で「厳密な再現性は得られていない」と自認しており、**誇大な再現性主張をしていたわけではない**
- コンソーシアム追試を**自ら企画し、失敗結果を含めて 57 頁の論文として公表した**ことは、研究倫理上は評価に値する行為である（結果を隠さなかった）
- Bösch et al. 2006 の全体効果は名目上は有意であり、**「効果がゼロであると証明された」わけではない**（R11: absence of evidence ≠ evidence of absence）

しかしこれらの留保は、**「独立追試で再現した」という主張を一切支えない**。

---

## 7. 再解析

| 再解析 | 確認 | 内容 |
|---|---|---|
| Bösch et al. 2006 による PEAR を含む 380 研究の統合再評価 | [検索確認] | publication bias で説明可能、PK は not proven |
| Radin et al. 2006 による Bösch への反論的再解析 | [検索確認] | 異質性の解釈をめぐる方法論的反論 |
| Wilson & Shadish ら第三者による Bösch へのコメント | [未確認] | *Psychological Bulletin* 同号に複数コメントが存在するとされるが未確認 |
| "A Reassessment of Some Micro-PK Results"（著者・年未確認） | [書誌のみ確認]（ResearchGate に存在） | 内容未確認 |
| operator 1 を除外した再解析 | [未確認] | **誰がどこで行ったか確認できず** |
| PEAR 生データの独立第三者による再解析 | [未確認] | 実施の有無を確認できず |

---

## 8. 独立研究者による PEAR プロトコル追試

**本セッションでは独立追試の網羅的な検索を完了できなかった（検索予算枯渇）。**確認できた範囲:

### 8.1 失敗例（確認済み）

| 追試 | 結果 | 確認 |
|---|---|---|
| **PortREG コンソーシアム（Freiburg / Giessen / Princeton, 2000）** — PEAR 主導だが、フライブルクとギーセンは**プリンストン外の独立研究室** | **主要指標で再現失敗**。3研究室すべてで有意でない | [検索確認] |
| Bösch et al. 2006 メタ分析の総合判断 | 全体としての PK 効果は publication bias で説明可能、not proven | [検索確認] |

### 8.2 成功例

**本セッションでは、PEAR プロトコルの厳密な独立追試で主要仮説が再現された事例を、原典レベルで一件も確認できなかった。**

これは「存在しない」という主張ではない（R11）。**確認できなかった**という事実の記載である。Phase 2 で以下を必ず追跡すること:

- Helmut Schmidt の RNG 実験系（PEAR より先行するが別プロトコル）
- Dean Radin らの RNG 実験
- Freiburg / Giessen 各研究室のその後の独立実験
- Global Consciousness Project（D7 担当。ただし**プロトコルが根本的に異なる**ため PEAR の追試ではない）

### 8.3 重要な区別

D5・D7・D9 との切り分けを混同しないこと:

- **PEAR の追試** = tripolar HI/LO/BL、事前宣言意図、REG 平均シフト
- GCP は「意図」を用いず、世界的事象と RNG ネットワークの相関を見るもので、**PEAR の追試ではない**
- Ganzfeld / presentiment / precognition は別現象であり、PEAR の証拠にならない

---

## 9. PEAR の閉鎖（2007）と Jahn の立場の変遷

| 項目 | 内容 | 確認 |
|---|---|---|
| 閉鎖 | PEAR は **2007年2月**に閉鎖 | [検索確認]（*Nature* ニュース 2007-02-13, doi:10.1038/news070212-6 の存在、および pearlab.icrl.org の press statement ページの存在） |
| 閉鎖の理由（PEAR 側の説明） | 「やるべきことはやり終えた」という趣旨の声明が press statement に出されたとされる | [書誌のみ確認]（**声明本文は未確認。文言を引用しない**） |
| 移行先 | **ICRL（International Consciousness Research Laboratories）** に活動・アーカイブが移行。PEAR 出版物は icrl.org / pear-lab.com にホストされている | [検索確認] |
| Jahn の理論的立場の変遷 | 初期（1982, P1）: 工学的・実証的枠組みで「異常な収量」を報告し再現性の欠如を自認 → 中期（1997, P5）: 大規模データベースによる統計的立証 → 後期（2005, P6 "The PEAR Proposition" ほか）: **古典的再現性を前提としない、意識と物理の相補的・主観依存的相互作用**という枠組みへ | [書誌のみ確認]（各論文の存在は確認、**内部の主張の詳細は未確認**。この変遷の描像は書誌の時系列と §3 の追試結果からの推論を含む） |
| Robert G. Jahn 死去 | 2017年 | [未確認]（本セッションで確認せず） |

**評価上の要点**: 理論的立場の後期的移行は、**追試失敗（2000年）の後に生じている**。実証的主張が再現しなかった局面で、再現性を要求しない枠組みへ移行することは、科学的仮説の強化ではなく**反証可能性の後退**として扱われるべきである（分類 D → E 方向への滑落）。

---

## 10. 判定

### 10.1 Level Ladder 判定

対象主張: **「人間の事前宣言された意図が、既知の物理的経路を介さずに乱数発生器の出力平均を偏らせる」**

| Level | 判定 | 根拠 |
|---|---|---|
| **L1** その主張を報告する論文が存在する | ✅ **達成** | Jahn 1982 (*Proc. IEEE* 70:136–170)、Jahn et al. 1997 (*JSE* 11:345–367) ほか多数。査読誌を含む |
| **L2** 統計的に有意な結果が報告されている | ✅ **達成** | 複合効果 >7σ、p ≈ 3.5×10^-13（Jahn et al. 1997, [検索確認]） |
| **L3** 独立研究者による追試が成功している | ❌ **不達成（決定的）** | **PEAR 自身が主導し、自身の装置・ソフトを用いた3研究室コンソーシアム追試（Jahn et al. 2000, JSE 14:499–555）が、十分な検出力の下で主要仮説の再現に失敗**。3研究室すべてで有意でない。成功した厳密な独立追試を本調査では確認できず |
| **L4** メタ分析でも効果が残る | ❌ **不達成（争点あり）** | Bösch et al. 2006（380研究, *Psychological Bulletin*）は全体効果は名目上有意だが、**publication bias で説明可能**とし「PK は not proven」と結論。肯定側（Radin et al. 2006）の反論は Bösch の推論を弱めるが、bias 非存在を積極的に示してはいない |
| **L5** バイアス・デザイン・再現性を考慮しても頑健 | ❌ **不達成** | 事前登録なし、盲検・optional stopping・selective reporting の統制が不明、baseline 異常と operator 集中の疑義が未解決、効果量が微小系統誤差と同オーダー |
| **L6** 主流科学で現象そのものが広く認められている | ❌ **不達成** | 物理学・心理学の主流で受容されていない |

> ### **判定: PEAR は L2 で停止する。L3 で明確に失敗する。**

停止の性質が重要である。PEAR は「懐疑派に無視されて追試されなかった」のではなく、**最も有利な条件で行われた追試（自陣営主導・同一装置・同一プロトコル・十分な検出力）で再現しなかった**。これは L3 不達成の中でも最も強い形態である。

### 10.2 A–E 分類

> ### **D: 現在の証拠では支持されない**

理由:
- L1・L2 は満たすため、**E（反証可能性なし）ではない** — PEAR の中核主張は明確に検証可能な形で述べられ、実際に検証され、そして再現しなかった。これは科学的仮説として扱われた上で否定的結果を得たということであり、C や E ではなく **D** が正確
- ただし、追試失敗後に PEAR 側が採った「micro-PK は古典的再現性に従わない」という後期的枠組みは **E 方向への滑落**であり、その部分については **E** として扱うべき

**分類の内訳:**

| 主張の層 | 分類 |
|---|---|
| 「意図が REG 出力を偏らせる（検証可能な形での主張）」 | **D** — 検証され、再現しなかった |
| 「micro-PK は再現性を要求しない相補的現象である」（後期 Jahn/Dunne） | **E** — 反証可能性がなく科学的仮説として扱いにくい |

### 10.3 Evidence 星評価

> ### **★☆☆☆☆ Very Weak**

- ☆☆☆☆☆（Unsupported）ではない理由: 査読誌に掲載された大規模データが実在し、名目上の統計的有意性は報告されており、メタ分析の全体効果もゼロと断定されてはいない
- ★★☆☆☆（Weak）に達しない理由: **最も有利な条件での追試が失敗しており、独立追試の成功例を確認できず、効果量が既知のアーティファクトと区別できないオーダーであり、事前登録・盲検・停止規則の統制が不明**

### 10.4 ブリーフ Q1–Q10 への寄与

- **Q3（意識が既知の物理経路を介さず外部物理現象に影響する再現可能な証拠はあるか）**: PEAR は、この問いに対する**史上最大規模かつ最も好条件の試行**であった。その答えは **「否」** である。再現性が確立しなかった
- **Q9（標準科学で説明未確立だが興味深い結果が報告されている領域）**: PEAR は「興味深い報告」ではあり続けるが、**追試失敗を伴う事例**として扱うべきであり、未解決の謎としてではなく**解決済みの否定的結果**に近い
- **Q10（本気で検証するならどんなデザインが必要か）**: PEAR の失敗は設計要件を教える — ①事前登録された主要仮説と停止規則、②実験者・解析者の盲検、③複数の完全独立研究室、④生データの公開と第三者再解析、⑤baseline の事前特性評価、⑥オペレーター単位の事前登録された寄与分析（operator 集中の検出）

---

## 11. 確認できなかった事項（要 Phase 2 追跡）

### 11.1 環境制約により確認不能だったもの

**最優先（数値が空欄のまま）:**

1. **Jahn et al. 2000（PortREG）の正確な統計量** — 総オペレーター数、総シリーズ数、主要指標の z / effect size / p、先行 PEAR データとの効果量の符号・大きさの比較。**§3.4 の表の空欄。最重要**
2. **Jahn et al. 1997 の総試行数・総ビット数の正確な値**、HI / LO / BL 各条件の内訳 z・p、benchmark REG（522 series / 91 operators）の effect size・z・p
3. **Bösch et al. 2006 の正確な効果量・CI・研究数の内訳・PEAR 研究の重み**
4. **Radin et al. 2006 の再解析数値**

**批判文献（存在・内容とも未確認）:**

5. **Jefferys, W. H. (1990)** — 書誌（JSE の巻号頁）も内容も未確認。**ベイズ的批判の内容を一切記述していない**
6. **Alcock / Stanford / Hansel** の PEAR 批判 — 書誌・内容とも未確認
7. *Skeptical Inquirer* 30(3):54 (2006) "The PEAR Proposition: Fact or Fallacy?" の**著者名**と内容
8. **"operator 1" 問題の原典** — 誰が、どの論文・章で、どの数値をもって主張したか。**本レポートで最も検証が必要な批判**
9. **baseline bias の原典と具体的な統計量**（BL の分散が期待値より小さいことを示した解析）
10. **Dobyns の個別反論**の原典

**一次文献本文:**

11. Jahn 1982 *Proc. IEEE* 70:136–170 の本文
12. Jahn, Dunne & Nelson 1987 *JSE* 1(1) — 書誌自体が未確認
13. Dunne & Jahn 1995 *JSE* 9(3):393 — 書誌自体が未確認
14. Jahn & Dunne 1988 *Margins of Reality* — 未確認（査読外のため優先度低）
15. PEAR Technical Notes の一覧と内容
16. PEAR 閉鎖 press statement の**文言**
17. Robert G. Jahn の没年

**追試:**

18. **PEAR プロトコルの独立追試の網羅的リスト**（成功例・失敗例とも）。§8.2 は「確認できなかった」であって「存在しない」ではない

### 11.2 事実関係の不一致（要確認）

- 指示書の共著者 **"Ettl"** vs 検索結果の **"A. Lettieri"**（Jahn et al. 2000）
- Jahn et al. 1997 のオペレーター数: 「approximately 100」と「90 other volunteer operators」「91 operators」という記述が混在。**benchmark サブセット（91）と全プログラム（約100）の区別と思われるが未確定**

### 11.3 環境制約の報告

管理者への報告事項: 本調査では **WebFetch が全ドメインで egress ポリシーによりブロック**されており、学術一次文献（PubMed, Springer, IEEE Xplore, JSE, arXiv, 出版社サイト, 研究機関サイト）に一切到達できない。文献調査タスクの遂行には、少なくとも学術ドメインの許可が必要である。また WebSearch のセッション予算（200）が本エージェント着手時点でほぼ消尽していた。

---

## 12. CSV 行案（`evidence_database.csv`）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

**注: 未確認の数値は `NOT_VERIFIED` と記載。空欄や推定値で埋めていない。**

```csv
"The persistent paradox of psychic phenomena: An engineering perspective",1982,"Jahn, R.G.","PEAR / micro-PK","ESPおよびPKの異常収量が偶然期待値を超えると報告（工学的総説）","Review / narrative",NOT_VERIFIED,NOT_VERIFIED,NOT_VERIFIED,NOT_VERIFIED,No,Yes,"N/A (review)","N/A","N/A","Weakly (author self-reports lack of strict replicability)","装置・環境の系統誤差、選択的報告、当時の統計的統制の不在","★☆☆☆☆",NOT_VERIFIED,"https://ieeexplore.ieee.org/document/1456528","Proc. IEEE 70(2):136-170. 書誌は複数ソースで一致[検索確認]。本文未確認。著者自身が厳密な再現性の欠如を自認"
"Correlations of random binary sequences with pre-stated operator intention: A review of a 12-year program",1997,"Jahn, R.G.; Dunne, B.J.; Nelson, R.D.; Dobyns, Y.H.; Bradish, G.J.","PEAR / micro-PK","事前宣言された意図に対応してREG出力平均が偏る","Multi-year laboratory series (tripolar HI/LO/BL)","1000超の実験シリーズ / 約100オペレーター / 1試行=200ビット / 総ビット数NOT_VERIFIED","約1e-4 bits deviation per bit processed (>7 sigma composite)","≈3.5e-13",NOT_VERIFIED,No,Yes,"内部追試あり（同一研究室）","No — 2000年コンソーシアム追試で主要仮説が再現せず","Bösch et al. 2006に包含","Yes (肯定側の中核証拠)","publication/selective reporting bias、baseline異常、optional stopping、盲検欠如、operator集中（operator 1問題）、微小系統誤差","★☆☆☆☆",NOT_VERIFIED,"https://pubmed.ncbi.nlm.nih.gov/17560346/","JSE 11(3):345-367. PMID 17560346. 数値は抄録レベル[検索確認]、本文未確認。HI/LO/BL別のz・pは未確認"
"Mind/Machine Interaction Consortium: PortREG Replication Experiments",2000,"Jahn, R.; Mischo, J.; Vaitl, D.; Dunne, B.; Bradish, G.; Dobyns, Y.; Lettieri, A.; Nelson, R.; Boller, E.; Bösch, H.; Houtkooper, J.; Walter, B.","PEAR / micro-PK","PEAR の意図-REG 効果の3研究室による厳密追試","Preplanned multi-laboratory replication (Princeton / Freiburg / Giessen)",NOT_VERIFIED,"NOT_VERIFIED（主要指標は有意に達せず）","NOT_VERIFIED（主要指標 p>0.05）",NOT_VERIFIED,No,Yes,"Yes — これが追試そのもの","**No — 主要追試指標で再現失敗**。3研究室すべてで positive but non-significant","N/A","**No — 主要仮説を支持しない**","主要仮説失敗後に二次パラメータの逸脱を提示＝HARKing/多重比較。元効果は publication bias/系統誤差で説明可能","☆☆☆☆☆",NOT_VERIFIED,"https://icrl.org/wp-content/uploads/2020/02/2000-mmi-consortium-portreg-replication.pdf","JSE 14(4):499-555. **本ドメイン最重要文献**。PEAR自身が主導し自身の装置・ソフト・プロトコルを使用、十分な検出力とされたにもかかわらず主要仮説が再現せず。正確な z/effect size は原文未取得のため NOT_VERIFIED"
"Examining psychokinesis: The interaction of human intention with random number generators—A meta-analysis",2006,"Bösch, H.; Steinkamp, F.; Boller, E.","micro-PK メタ分析","RNG-PK 研究全体の統合効果","Meta-analysis","380 studies","有意だが極めて小さい（正確な値 NOT_VERIFIED）",NOT_VERIFIED,NOT_VERIFIED,No,Yes,"N/A","N/A","Yes","**No — 著者結論は「PK は not proven」**","publication bias（Monte Carloで小効果・サンプルサイズ-効果量関係・極端な異質性が原理的に説明可能）","★☆☆☆☆",NOT_VERIFIED,"https://pubmed.ncbi.nlm.nih.gov/16822162/","Psychological Bulletin 132(4). PMID 16822162. 第一著者Bösch・第三著者BollerはPortREG追試のフライブルク側参加者＝内部からの否定的評価"
"Reexamining psychokinesis: Comment on Bösch, Steinkamp, and Boller (2006)",2006,"Radin, D.; Nelson, R.; Dobyns, Y.; Houtkooper, J.","micro-PK メタ分析への反論","Bösch らの異質性→選択的報告という推論は不当","Commentary / reanalysis","N/A",NOT_VERIFIED,NOT_VERIFIED,NOT_VERIFIED,No,Yes,"N/A","N/A","Yes (comment)","Partially (Böschの推論を弱めるが bias 非存在は示さず)","効果量とサンプルサイズの独立性仮定に関する技術的争点。bias非存在の積極的証拠ではない","★☆☆☆☆",NOT_VERIFIED,"https://pubmed.ncbi.nlm.nih.gov/16822164/","PMID 16822164 / ERIC EJ742352. Nelson・DobynsはPEAR中核メンバー、HoutkooperはPortREGギーセン側＝独立性は限定的。再解析数値は未確認"
"The PEAR Proposition",2005,"Jahn, R.G.; Dunne, B.J.","PEAR 総括","28年のPEARプログラムの総括と理論的枠組み","Review / position paper",NOT_VERIFIED,NOT_VERIFIED,NOT_VERIFIED,NOT_VERIFIED,No,Yes,"N/A","N/A","N/A","Yes (著者側の総括)","追試失敗後に「古典的再現性を要求しない」枠組みへ移行＝反証可能性の後退（分類E方向）","☆☆☆☆☆",NOT_VERIFIED,"https://icrl.org/wp-content/uploads/2012/04/PEAR-Proposition.pdf","JSE 19(2). PDF実在を確認[書誌のみ]。本文未確認。Skeptical Inquirer 30(3):54 (2006) に直接の批判応答が存在（著者名未確認）"
```

---

## 13. Phase 2 統合時の申し送り

1. **§3.4 の空欄を最優先で埋めること。**PortREG コンソーシアムの正確な z・effect size・p が、本研究全体の Q3 への回答の強度を決める
2. **「PEAR は追試されなかった」と絶対に書かないこと。**追試された。そして失敗した。これが事実である
3. **「PEAR は懐疑派に潰された」とも書かないこと。**失敗した追試は PEAR 自身が主導したものである
4. **Steel Man（14章）では**、>7σ という統計量の実在、Jahn の自己批判的姿勢、失敗結果を公表した誠実さ、Bösch の全体効果が名目上有意である点を公平に提示すること
5. **Red Team（17章）では**、本レポートの §11 の未確認項目リストが、そのまま「証拠が薄い箇所」の指摘対象になる。特に operator 1 問題と baseline bias は、**懐疑側に有利な主張だが原典未確認**であり、これを確認せずに断定すれば R2 の裏返し（懐疑側への cherry picking）になる
6. **D5（Mind-matter実験全般）・D7（GCP）との重複整理**: PEAR は D5 の部分集合だが、GCP は PEAR の追試ではない（プロトコルが異なる）ことを明確に分離すること
