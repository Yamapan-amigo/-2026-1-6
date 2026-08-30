# A10 / D5: RNG・REG micro-PK メタ分析群

担当: D5（Mind–matter実験のうち RNG/REG micro-PK メタ分析ライン）
作成日: 2026-08-28

---

## 0. 【最重要】本レポートの検証限界（先に読むこと）

本セッションでは **原論文・出版社ページへのアクセスが技術的に不可能** だった。

| 手段 | 状態 |
|---|---|
| WebFetch | **全ドメインで egress proxy によりブロック**（403 policy denial）。試行して拒否されたホスト: `link.springer.com`, `pubmed.ncbi.nlm.nih.gov`, `europepmc.org`, `ui.adsabs.harvard.edu`, `www.semanticscholar.org`, `arxiv.org`, `archive.org`, `psycnet.apa.org`, `doi.org`, `journals.plos.org`, `pmc.ncbi.nlm.nih.gov`, `psi-encyclopedia.spr.ac.uk`, `www.frontiersin.org`, `files.eric.ed.gov`, `www.deanradin.com`, `en.wikipedia.org` |
| WebSearch | セッション全体の上限（200件）を他エージェントと共有して使い切り、6クエリ実行後に停止 |

したがって **ブリーフ R6「原論文/出版社ページまで確認」を本レポートは満たしていない**。
以下の数値はすべて **検索エンジンが返した要約およびリンクタイトル由来の二次情報** であり、原文照合はできていない。

### 出典強度タグ（本文中で全数値に付与）

- `[URL確定]` … 検索結果のURL文字列そのものから機械的に確定できる情報（DOI・巻号ページ等）
- `[二次要約]` … 検索エンジンの要約が伝えた内容。原文未照合。**引用・転記の前に必ず原論文で再確認が必要**
- `[確認できず]` … 本セッションで一切確認できなかった

**ブリーフ R4 に従い、確認できなかったDOI・数値・著者名は推測で埋めていない。**

---

## 1. 概要

RNG/REG micro-PK 研究は「人間の意図が乱数生成器の出力を偏らせるか」を問う領域で、
psi 研究の中では**最も試行数が多く、最も定量化しやすく、最も明快にメタ分析可能**なラインである。
それゆえ「意識→物理現実」仮説の検証としては本命に近い位置を占める。

この領域の争点の中核は一貫して **effect size の極小さと publication bias / small-study effect** である。

- **Radin & Nelson (1989)**: 肯定側の代表的メタ分析。巨大な fail-safe N（54,000）を根拠に file-drawer 説を退けた `[二次要約]`
- **Bösch, Steinkamp & Boller (2006)**: 主流誌 *Psychological Bulletin* での k=380 メタ分析。
  効果量は有意だが極小、**サンプルサイズと効果量が強い逆相関**、**極端な異質性**、
  Monte Carlo シミュレーションによりこれらが publication bias で説明可能と結論 `[二次要約]`

本レポートの暫定判定は「**Level 4 で止まり、Level 5 に到達しない**」だが、
上記の検証限界により **確度は低く、再検証を要する**。

---

## 2. メタ分析一覧

> 空欄・「確認できず」は捏造回避のため意図的に埋めていない。

| 著者/年 | Journal | 巻号ページ | DOI | k / N | 効果量 | CI | p | bias診断 | 結論 |
|---|---|---|---|---|---|---|---|---|---|
| Radin & Nelson 1989 | Foundations of Physics | 19(12): 1499–1514 `[二次要約]` | 10.1007/BF00732509 `[URL確定]` | 総計832研究/68研究者/1959–1987、うち実験597・対照235 `[二次要約]` | 確認できず（統合効果量の数値未取得） | 確認できず | 「6.8 sigma, p = 5.23 × 10⁻¹²」 `[二次要約・要再確認]` | Rosenthal fail-safe N = 54,000（既発表研究の約90倍）`[二次要約]`／実験品質との相関はnullと報告 | 「乱数物理系に意識関連アノマリーが存在することを示唆」 |
| **Bösch, Steinkamp & Boller 2006** | **Psychological Bulletin** | **132(4): 497–523** `[二次要約]` | 確認できず（10.1037/0033-2909.132.4.497 と推定されるが未照合。**推定値として扱うこと**） | **k = 380** `[二次要約]` | 「有意だが極めて小さい」。大規模研究のπ範囲 = .495–.504 `[二次要約]`。統合π値の正確な数値は未取得 | 確認できず | 確認できず | **funnel plot / small-study effect: 効果量とサンプルサイズが強い逆相関**。**極端な異質性（I² の具体値は未取得）**。**Monte Carlo シミュレーションで publication bias により全パターンが原理的に再現可能** `[二次要約]` | **効果は極小かつ publication bias で説明可能** |
| Schub 2006（批判） | Journal of Scientific Exploration | 20: 402–419 `[二次要約]` | 確認できず | — | — | — | — | Radin&Nelsonの統合z値が出典によって4.1〜15.76とばらつき、統合手法に対して結論が過敏。ある手法では非有意 `[二次要約]` | Radin&Nelsonメタ分析への方法論批判 |
| Radin, Nelson, Dobyns & Houtkooper 2006 "Assessing the Evidence for Mind-Matter Interaction Effects" | Journal of Scientific Exploration | 確認できず | 確認できず | — | — | — | — | — | Schub等への肯定側応答（内容未確認） |
| Varvoglis & Bancel 2015（章） | *Parapsychology: A Handbook for the 21st Century* | **確認できず** | 確認できず | — | — | — | — | — | **確認できず** |
| Baptista, Derakhshani & Tressoldi 2015 | 確認できず | 確認できず | 確認できず | — | — | — | — | — | **確認できず** |
| Nelson の REG レビュー | 確認できず | — | — | — | — | — | — | — | **確認できず** |
| "Intentional Observer Effects on Quantum Randomness: A Bayesian Analysis Reveals Evidence Against Micro-Psychokinesis" 2018 | Frontiers in Psychology | 9: 379 `[URL確定]` | 10.3389/fpsyg.2018.00379 `[URL確定]` | 確認できず | 確認できず | — | — | ベイズ分析 | **タイトルより「micro-PK に反する証拠」**。著者名・詳細は**確認できず**（Maier 系列の可能性が高いが未確認） |

### 2.1 Rosenthal fail-safe N が現代基準で不適切とされる理由

Radin & Nelson (1989) の「54,000本の未報告研究が必要」という主張は、
**Rosenthal (1979) の fail-safe N** に依拠している `[二次要約]`。この手法は現代のメタ分析基準では
publication bias の検定として**推奨されない**。理由（一般的なメタ分析方法論として確立した論点）:

1. **未報告研究の平均効果量をゼロと仮定する。** 実際の file drawer には「効果ゼロ」ではなく
   「**負の方向・帰無方向の結果**」が入る。負の研究が混ざるだけで必要本数は桁違いに減る。
2. **効果量ではなく p 値（有意性）を基準にする。** 「統合結果が有意でなくなる本数」を数えるだけで、
   **効果量の推定値がバイアスでどれだけ歪んでいるか**を一切評価しない。ブリーフ R11
   「統計的有意 ≠ 実用的effect size」の典型的な混同を構造的に内包する。
3. **サンプルサイズと効果量の関係（small-study effect）を見ない。** funnel plot 非対称性、
   Egger 検定、trim-and-fill、selection model、p-curve/p-uniform といった現代の手法は
   「バイアスの形」を診断するが、fail-safe N は診断しない。
4. **極小効果量×巨大試行数の領域で数字が発散する。** RNG 研究のように 1試行あたりの効果が
   10⁻⁴ オーダーでも試行数が膨大なら z は大きくなり、fail-safe N は自動的に巨大化する。
   **大きな fail-safe N はバイアス不在の証拠にならない。**
5. Rosenberg (2005) 等による重み付き改良版が提案されている事実自体が、
   オリジナル手法の不備を示す `[二次要約]`。

→ **重要**: Bösch et al. (2006) が small-study effect と異質性を直接診断したことは、
fail-safe N しか使わなかった 1989 年の分析に対する**手法上の明確な上位互換**である。
この点は「新旧メタ分析のどちらを重く見るか」の判断で決定的に効く。

---

## 3. 論争（往復）

### 3.1 Bösch, Steinkamp & Boller (2006) 本体

*Psychological Bulletin* — psi 研究にとって珍しい**主流トップ誌**での大規模メタ分析。
k=380。主要所見 `[二次要約]`:

- 統合効果は統計的に有意だが**極小**
- **効果量はサンプルサイズと強い逆相関**（= small-study effect / funnel plot 非対称性）
- **効果量の異質性が極端**（固定効果モデルの前提が崩れる）
- Monte Carlo シミュレーションにより、**「極小効果量 + サイズ-効果量逆相関 + 極端な異質性」という
  観測パターン全体が publication bias 単独で原理的に生成可能**であることを示した

著者結論: **効果は極小であり、publication bias で説明可能。**

> 補足 `[二次要約・要再確認]`: 二次情報源は「約4シグマ（1万分の1）程度まで縮小した統合効果」で、
> かつ選択的報告を考慮するとその有意性も消える、と記述している。**原文で要確認。**

### 3.2 同号の応答（3本）

いずれも *Psychological Bulletin* 132巻4号。**PubMed ID のみ確認、原文未読** `[二次要約]`。

**(a) Radin, Nelson, Dobyns & Houtkooper (2006), "Reexamining psychokinesis: Comment on Bösch,
Steinkamp, and Boller (2006)"** — PMID 16822164 `[二次要約]`
論点: **確認できず**。原文未読のため要旨を記述しない。
（一般に肯定側は「異質性はモデレータ変数で説明でき、bias 仮説は非現実的な数の未報告研究を要求する」
と論じる型を取るが、**本論文が実際にそう論じたかは未確認**。断定しないこと。）

**(b) Wilson & Shadish (2006), "On blowing trumpets to the tulips: To prove or not to prove the
null hypothesis — Comment on Bösch, Steinkamp, and Boller (2006)"** — PMID 16822163 `[二次要約]`
論点: **確認できず**。タイトルから、**帰無仮説の「証明」をめぐる推論上の問題**
（absence of evidence ≠ evidence of absence、頻度論的枠組みで null を立証することの是非）が
主題と推測されるが、**推測であり内容は未確認**。
※ Shadish は実験計画・メタ分析方法論の主流研究者であり、psi 肯定側ではない点は明記に値する。

**(c) Bösch et al. の再反論** — 同号に掲載されたとされるが、**本セッションでは書誌情報・原文とも
確認できず**。タイトル・ページ・DOI いずれも未取得。

### 3.3 Schub (2006) による Radin & Nelson 批判

*Journal of Scientific Exploration* 20: 402–419 `[二次要約]`。
「Radin & Nelson の統合 z 値が引用元によって **4.1 〜 15.76** と大きく食い違い、
統合手法の選択に対して結論が過敏で、**ある手法では非有意になる**」`[二次要約]`。
→ もし原文で裏が取れれば、これは **L4（メタ分析で効果が残る）自体の頑健性**を直撃する重い指摘。
**優先再確認事項。**

### 3.4 公正な整理

- 肯定側の強い点: 研究数・試行数が桁違いに多く、対照条件は一貫して chance level に収まる `[二次要約]`。
- 懐疑側の強い点: **効果量がサンプルサイズに逆相関するという事実は、真の効果では自然に説明しにくく、
  選択的報告では自然に説明できる**。これは psi 領域外の一般メタ分析でも bias の古典的サインである。
- 決定的な非対称性: 肯定側の主要防御（fail-safe N）は**手法として時代遅れ**であり、
  懐疑側の診断（funnel/small-study/異質性/シミュレーション）は**現代基準に適合**している。

---

## 4. 事前登録研究の結果

**本項は本セッションでほぼ何も確認できなかった。**

- Maier & Dechamps (2018)、Maier et al. (2018) "Feeling the future again"、
  Maier, Dechamps & Pflitsch (2018)、Maier & Dechamps (2020)
  "Prospective observation ... decline effect" — **すべて書誌情報・数値とも確認できず**
- 確認できた唯一の関連項目:
  **"Intentional Observer Effects on Quantum Randomness: A Bayesian Analysis Reveals Evidence
  Against Micro-Psychokinesis", Frontiers in Psychology 9: 379 (2018),
  DOI 10.3389/fpsyg.2018.00379** `[URL確定]`
  → タイトルが明示的に「**micro-PK に反する証拠**」を主張。著者・N・ベイズ因子は**確認できず**。

→ **この節は再調査が必須。** 「大規模事前登録追試が失敗した」という命題は本領域の判定の要であり、
現状は**タイトル1本のみが傍証**という状態で、結論を支える強度に達していない。

---

## 5. decline effect と反証可能性

以下は**得られた事実に基づく論理評価**であり、Maier らの具体的データに基づく評価ではない
（データ未確認のため）。

肯定側が大規模事前登録追試の失敗に対して用いる典型的な救済仮説には次がある:

1. **decline effect** — 効果は時間とともに減衰する
2. **experimenter effect** — 実験者の信念・態度が結果を左右する
3. **elusiveness / psi は観測を嫌う** — 厳密に測ろうとすると消える

これらの論理構造上の問題（**これは方法論上の一般原理であり、本セッションで検証可能**）:

- **どんな失敗した追試も事後的に吸収できる。** 成功 → 効果の証拠、失敗 → decline/elusiveness の証拠。
  **理論を偽にする観測が定義上存在しなくなる。**
- **事前の量的予測がない。** 減衰率・減衰の開始条件・下限が事前指定されないため、
  事前登録という装置の利点（自由度の封鎖）が救済仮説によって無効化される。
- **事前登録の目的と真っ向から衝突する。** 事前登録は「失敗を失敗として数える」ための装置であり、
  失敗を理論内に吸収する補助仮説はその装置を機能不全にする。

→ **decline effect / elusiveness を主張として立てる限り、その部分は分類 E（反証可能性を欠き、
科学的仮説として扱いにくい）**と判定してよい。
ただし **decline effect を「publication bias + 初期研究の自由度が大きかったことの帰結」として
記述的に指摘するだけなら、それは E ではなく普通の科学的観察**である。両者を混同しないこと
（ブリーフ R11 の趣旨）。

---

## 6. Level判定・A–E分類・星評価

### Level ladder（暫定）

| Level | 到達 | 根拠 |
|---|---|---|
| L1 主張を報告する論文が存在 | ✅ 到達 | 数百本規模 `[二次要約]` |
| L2 統計的に有意な結果 | ✅ 到達 | Radin&Nelson 1989、Bösch et al. 2006 の統合効果とも有意 `[二次要約]` |
| L3 独立研究者による追試成功 | ⚠️ 部分的 | 68研究者 `[二次要約]` と多数だが、**事前登録された独立追試の成否は本セッションで確認できず** |
| **L4 メタ分析で効果が残る** | **⚠️ 到達するが不安定** | k=380 で有意だが極小。Schub (2006) は統合手法依存性を指摘 `[二次要約]` |
| **L5 バイアス・デザイン・再現性を考慮しても頑健** | **❌ 到達せず** | **Bösch et al. (2006) 自身が「publication bias で説明可能」と結論。small-study effect と極端な異質性が確認されている** `[二次要約]` |
| L6 主流科学で現象が広く認められている | ❌ 到達せず | — |

**判定: Level 4 で止まる（L5 に到達しない）。**
最も重い根拠は「**主流トップ誌に載った当該領域最大のメタ分析の著者自身が、
publication bias 説明を結論として採用している**」ことである。

### A–E 分類

**D（現在の証拠では支持されない）**

- C ではなく D とする理由: 「証拠不足」ではなく、**大規模メタ分析が実施済みで、
  その結果がバイアス説明を支持した**という積極的な所見が存在するため。
- ただし「micro-PK は存在しない」を証明したわけではない（R11: absence of evidence ≠ evidence of absence）。
  **正確な言い方は「現在の証拠体系は micro-PK を支持しない」**。

**付随主張 decline effect / elusiveness: E（反証可能性を欠く）**（第5節の論理評価による）

### Evidence 星評価

**★☆☆☆☆（Very Weak）**

- ☆☆☆☆☆ にしない理由: 主流誌のメタ分析で統合効果自体は有意と報告されており、
  対照条件が chance level に収まるという内的整合性もある `[二次要約]`。ゼロ扱いは公正でない。
- ★★☆☆☆ にしない理由: small-study effect・極端な異質性・シミュレーションによるバイアス再現という
  三点が揃っており、頑健性が明確に否定されている。

> **確度注記**: 上記判定は `[二次要約]` 依拠であり、**原論文照合後に見直す必要がある**。
> ただし判定の中核（Bösch et al. の著者結論）は複数の独立した検索クエリで一貫して再現された。

---

## 7. 確認できなかった事項（要再調査）

**最優先**
1. Bösch et al. (2006) の**正確な統合効果量（π 値）、CI、z、p、I²、Egger/funnel の統計量** — 未取得
2. Bösch et al. (2006) の **DOI**（10.1037/0033-2909.132.4.497 は推定であり未照合）
3. Radin & Nelson (1989) の**統合効果量の数値**と、「6.8 sigma / p = 5.23×10⁻¹²」が
   1989年版のものか後年（2003年）の更新版のものかの区別
4. **Maier / Dechamps の事前登録研究群の全書誌情報と数値**（Consciousness & Cognition, PLOS ONE 掲載分含む）
5. Frontiers in Psychology 9:379 (2018) の**著者名・N・ベイズ因子・事前登録状況**

**次点**
6. 3本のコメント論文（Radin et al. / Wilson & Shadish / Bösch et al. 再反論）の**実際の論点**とページ・DOI
7. Bösch et al. の再反論の**存在自体**（同号掲載とされるが未確認）
8. Varvoglis & Bancel (2015) 章の書誌情報と内容
9. Baptista, Derakhshani & Tressoldi (2015) の書誌情報と内容
10. Nelson の REG レビュー（特定できず）
11. **Helmut Schmidt の初期RNG実験と Hansel / Hyman による方法論批判 — 全面的に未着手**
12. Schub (2006) の原文（z値 4.1–15.76 の食い違いの実際の中身）

**再調査に必要な条件**: WebFetch の egress 許可、または WebSearch 上限
（`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`）の引き上げ。

---

## 8. CSV行案（evidence_database.csv）

> 列: Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value,
> Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication,
> Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes
>
> **未確認欄は "確認できず" と明記（推測で埋めない）。CSV投入前に第7節の再調査を完了させること。**

```csv
"Evidence for consciousness-related anomalies in random physical systems",1989,"Radin, D. I.; Nelson, R. D.","Mind-Matter / RNG micro-PK","意図が乱数物理系の出力に影響する","Meta-analysis","832研究(実験597/対照235), 68研究者, 1959-1987 [二次要約]","確認できず","6.8 sigma, p=5.23e-12 [二次要約・要再確認]","確認できず","No","Yes","多数(領域内)","Yes(領域内)","Yes","Yes","publication bias / file drawer; fail-safe N手法の不備","★☆☆☆☆","10.1007/BF00732509","https://link.springer.com/article/10.1007/BF00732509","fail-safe N=54,000を根拠にfile drawer説を否定[二次要約]。Rosenthal fail-safe Nは未報告研究の効果量ゼロを仮定し効果量歪みを評価しないため現代基準では不適切。Schub(2006, JSE 20:402-419)が統合z値の出典間不一致(4.1-15.76)と統合手法依存性を指摘[二次要約]。原論文未照合"
"Examining psychokinesis: The interaction of human intention with random number generators - A meta-analysis",2006,"Bösch, H.; Steinkamp, F.; Boller, E.","Mind-Matter / RNG micro-PK","意図が乱数生成器の出力に影響する","Meta-analysis","k=380 [二次要約]","有意だが極小(統合π値の正確な数値は確認できず。大規模研究のπ範囲=.495-.504)[二次要約]","確認できず","確認できず","No","Yes","領域内で多数","Yes(領域内)","Yes","No","publication bias / small-study effect / 極端な異質性","★☆☆☆☆","確認できず(10.1037/0033-2909.132.4.497 と推定・未照合)","https://pubmed.ncbi.nlm.nih.gov/16822162/","主流誌Psychological Bulletin 132(4):497-523[二次要約]。効果量とサンプルサイズが強い逆相関、極端な異質性、Monte Carloシミュレーションでpublication biasにより全パターンが原理的に再現可能と示し、著者自身が『効果は極小かつpublication biasで説明可能』と結論[二次要約]。本領域のL5非到達判定の主根拠。原論文未照合"
"Reexamining psychokinesis: Comment on Bösch, Steinkamp, and Boller (2006)",2006,"Radin, D.; Nelson, R.; Dobyns, Y.; Houtkooper, J.","Mind-Matter / RNG micro-PK","Bösch et al.のbias説明への肯定側反論","Commentary","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","確認できず","確認できず","確認できず","確認できず","https://pubmed.ncbi.nlm.nih.gov/16822164/","Psychological Bulletin 132(4)。PMID 16822164のみ確認。論点は原文未読のため記載せず"
"On blowing trumpets to the tulips: To prove or not to prove the null hypothesis - Comment on Bösch, Steinkamp, and Boller (2006)",2006,"Wilson, D. B.; Shadish, W. R.","Mind-Matter / RNG micro-PK / メタ科学","帰無仮説の立証可能性をめぐる方法論的論点","Commentary","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","確認できず","確認できず","確認できず","確認できず","https://pubmed.ncbi.nlm.nih.gov/16822163/","Psychological Bulletin 132(4)。PMID 16822163のみ確認。著者は主流メタ分析方法論研究者。論点は原文未読のため記載せず"
"A critique of the parapsychological random number generator meta-analyses of Radin and Nelson",2006,"Schub, M. H.","Mind-Matter / RNG micro-PK","Radin&Nelsonメタ分析の統計的頑健性への批判","Critique","N/A","N/A","N/A","N/A","No","Yes(JSE)","N/A","N/A","No","No","統合手法依存性 / 出典間の統合z値不一致","確認できず","確認できず","https://www.researchgate.net/publication/289884090","Journal of Scientific Exploration 20:402-419[二次要約]。統合z値が出典により4.1-15.76と食い違い、ある統合手法では非有意になると指摘[二次要約]。原論文未照合"
"Intentional Observer Effects on Quantum Randomness: A Bayesian Analysis Reveals Evidence Against Micro-Psychokinesis",2018,"確認できず","Mind-Matter / RNG micro-PK","意図が量子乱数に影響する(反証側)","Empirical / Bayesian","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","N/A","No","No","N/A","確認できず","10.3389/fpsyg.2018.00379","https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2018.00379/full","Frontiers in Psychology 9:379。タイトルが明示的にmicro-PKに反する証拠を主張。著者名・N・ベイズ因子は本セッションで確認できず。要再調査"
```

---

## 9. 統合章（06_Mind_Matter_Experiments.md / 07_PEAR_and_RNG.md）への申し送り

1. **本レポートの数値は原論文未照合。転記前に必ず再確認すること。**
2. 判定の中核メッセージは以下の一文に集約できる（複数クエリで一貫して再現された）:
   **「この領域最大のメタ分析（k=380, Psychological Bulletin 2006）の著者自身が、
   観測された効果は極小であり publication bias で説明可能と結論した」**
3. Radin & Nelson (1989) の fail-safe N = 54,000 は肯定側の主要防御だが、
   **手法自体が現代基準で publication bias 検定として不適切**であり、
   この点は 13章 Evidence Matrix と 17章 Red Team で明示する価値がある。
4. Red Team チェックリスト「メタ分析の publication bias を確認したか」に対しては、
   **本領域は確認済み・かつバイアス説明が支持された**と回答できる。
5. D6 (PEAR)、D7 (GCP)、D9 (Psi全般) 担当と **研究の重複計上**に注意
   （Bösch et al. の k=380 には PEAR 系列が含まれる可能性が高い。要確認）。
