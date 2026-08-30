# A19 / D10c — 目標設定・実行意図・メンタルコントラスティング

**担当**: D10c（心理学的「引き寄せ」経路の実装部品）
**作成日**: 2026-08-28

---

## ⚠️ 最重要・冒頭警告：本レポートの検証ステータス

本セッションでは **原論文の一次確認ができなかった**。理由は以下の2つ。

1. **WebSearch のセッション予算が枯渇**（200/200 呼び出しを先行エージェントが消費済み）。
2. **WebFetch の外部アクセスが egress proxy によって全面遮断**。実測で以下すべてが `403 / EGRESS_BLOCKED`：
   `api.crossref.org` / `doi.org` / `pubmed.ncbi.nlm.nih.gov` / `eutils.ncbi.nlm.nih.gov` / `europepmc.org` /
   `api.openalex.org` / `api.semanticscholar.org` / `scholar.google.com` / `psycnet.apa.org` /
   `www.sciencedirect.com` / `www.tandfonline.com` / `link.springer.com` / `www.frontiersin.org` /
   `www.researchgate.net` / `core.ac.uk` / `osf.io` / `arxiv.org` / `en.wikipedia.org`

したがってブリーフ R4（存在しないDOI・論文・著者・数値を絶対に生成しない）・R6（原論文まで確認）を守るため、
本レポートの全記述に **検証ステータス** と **記憶信頼度** を付す。

| 記号 | 意味 |
|------|------|
| ✗検証 | 本セッションで一次確認**できていない**（全項目が該当） |
| 信頼度:高 | 書誌情報（著者・年・誌名）はほぼ確実。ただし DOI・数値は要再確認 |
| 信頼度:中 | 書誌情報はおそらく正しいが、巻号・ページ・数値に誤りの可能性あり |
| 信頼度:低 | 存在自体が不確実。**統合時に必ず一次確認し、確認できなければ削除すること** |
| **確認できず** | 課題で問われたが、本セッションで値を確定できなかった項目 |

> **Phase 2 統合担当への申し送り**：本レポートの表の各行は、DOI・k・N・d・CI を
> Crossref/PubMed で必ず再確認したうえで採用すること。信頼度:低の行は未確認なら削除。
> 特に **CI（信頼区間）はほぼ全項目で「確認できず」** である（元論文が CI を報告していない可能性も含む）。

---

## 1. 概要

D10c が扱う3手法（目標設定・実行意図・メンタルコントラスティング/WOOP）は、
自己啓発的な「引き寄せ」の中で **唯一、査読付き心理学研究に対応物を持つ部分** である。
本ブリーフの最終章が提案する「科学的タフティ／科学的引き寄せモデル」

```
注意 → 解釈 → 期待 → 意思決定 → 行動 → 継続 → 周囲との相互作用 → 機会の発見 → 結果
```

の中で、これらは **「意思決定 → 行動 → 継続」** の区間を担う実装部品にあたる。

結論を先に要約すると：

1. **効くのは「計画と行動の設計」であって「願うこと」ではない。** 3手法すべての作用機序は
   目標の明確化・注意の焦点化・状況手がかりと行動の自動的連合であり、**全経路が本人の行動を介する**。
   外部の物理的現実が意図に応答する成分は、これらの研究のどこにも含まれていない。
2. **効果量は「小〜中」。** 教科書的に引用される d = .65（実行意図）は、
   小規模研究バイアスを考慮すると過大推定の可能性が高く、
   大規模事前登録フィールド試験では効果は 1〜4 パーセントポイント程度に縮む。
3. **「ポジティブな空想（positive fantasy）だけ」は、効果ゼロどころか負の方向の証拠がある。**
   これは素朴な引き寄せ（願い・イメージングだけで叶う）への **直接的反証** として本調査で最も重要。
   ただしこの負の効果自体の再現性・研究室独立性には大きな留保が必要（第4節）。
4. **再現性の注意**：3領域とも社会心理学であり replication crisis の射程内。
   とりわけ **メンタルコントラスティング/WOOP は研究の大半が Oettingen 研究室および共同研究者由来** で、
   独立追試の層が薄い（本セッションでは独立追試の有無を確認できず＝重要な未解決項目）。

---

## 2. 主要研究とメタ分析

### 2-1. 目標設定理論（Goal-setting theory）

| 著者 | 年 | Journal / 媒体 | DOI（要再確認） | k | N | 効果量 | CI | 事前登録 | 独立追試 | 検証 |
|------|----|----------------|------------------|---|---|--------|----|----------|----------|------|
| Locke, E. A. & Latham, G. P. | 1990 | *A Theory of Goal Setting and Task Performance*（Prentice Hall、書籍） | 該当なし（書籍） | 約400研究のレビューと自称 | — | 「具体的で困難な目標」＞「best を尽くせ」。d の代表値 **確認できず** | 確認できず | なし（1990年、概念自体が未確立） | 該当なし | ✗検証／信頼度:高（書籍の存在）、数値は**確認できず** |
| Locke, E. A. & Latham, G. P. | 2002 | *American Psychologist* 57(9), 705–717 | 10.1037/0003-066X.57.9.705（**要再確認**） | 理論レビュー | — | 理論総説（新規メタ分析ではない） | — | なし | — | ✗検証／信頼度:高 |
| Wood, R. E., Mento, A. J. & Locke, E. A. | 1987 | *Journal of Applied Psychology* 72(3), 416–425 | 要確認 | 確認できず | 確認できず | 課題複雑性による調整：単純課題ほど大、複雑課題ほど小。**具体値は確認できず**（一般に「易しい課題 ≒ .7台、複雑課題 ≒ .4台」と引用されるが本セッションで未検証） | 確認できず | なし | — | ✗検証／信頼度:中 |
| Mento, A. J., Steel, R. P. & Karren, R. J. | 1987 | *Organizational Behavior and Human Decision Processes* 39(1), 52–83 | 要確認 | 確認できず | 確認できず | 目標困難度・具体性の正の効果 | 確認できず | なし | — | ✗検証／信頼度:中 |
| Tubbs, M. E. | 1986 | *Journal of Applied Psychology* 71(3), 474–483 | 要確認 | 確認できず | 確認できず | 同上 | 確認できず | なし | — | ✗検証／信頼度:中 |
| Locke, E. A. & Latham, G. P. | 2019 | *Motivation Science* 5(2), 93–105（"The development of goal setting theory: A half century retrospective"） | 要確認 | 総説 | — | 総説 | — | なし | — | ✗検証／信頼度:中 |
| Ordóñez, L. D., Schweitzer, M. E., Galinsky, A. D. & Bazerman, M. H. | 2009 | *Academy of Management Perspectives* 23(1), 6–16（"Goals gone wild"） | 要確認 | 批判論文 | — | 効果量ではなく**副作用**の指摘 | — | なし | — | ✗検証／信頼度:高 |
| Locke, E. A. & Latham, G. P.（反論） | 2009 | *Academy of Management Perspectives* 23(1), 17–23（"Has goal setting gone wild, or have its attackers abandoned good scholarship?"） | 要確認 | 反論 | — | — | — | — | — | ✗検証／信頼度:中〜高 |
| Epton, T., Currie, S. & Armitage, C. J. | 2017 | *Journal of Consulting and Clinical Psychology* 85(12), 1182–1198（"Unique effects of setting goals on behavior change"） | 要確認 | 記憶では k ≈ 140 台 → **確認できず** | 記憶では N ≈ 1.6万 → **確認できず** | 記憶では d ≈ 0.3 台（行動変容文脈）→ **確認できず** | 確認できず | なし | — | ✗検証／信頼度:中（この行は数値を必ず再取得すること） |

**要点（内容面）**

- 中核命題：**「具体的で困難な（かつ受容された）目標」は「best を尽くせ」型の曖昧な目標より高い遂行を生む。**
  条件は (a) 目標が受容されている、(b) フィードバックがある、(c) 必要な能力がある、(d) 課題が過度に複雑でない。
- 産業・組織心理学では最も再現性が高い部類の知見と扱われてきた（L4〜L5 級）。ただし根拠の中心は
  **1970〜80年代の実験室課題と現場研究**であり、**事前登録された大規模追試はほぼ存在しない**（本セッションでは確認できず）。
  publication bias の体系的検討も、当時のメタ分析には十分含まれていない可能性が高い。
- **副作用（Ordóñez et al. 2009）**：目標の過剰処方は、
  ①視野狭窄（目標外の重要事項の無視）、②非倫理的行動の誘発、③内発的動機づけの毀損、
  ④過度のリスクテイク、⑤組織文化の腐食 を招きうる。事例として Sears の自動車修理部門、
  Ford Pinto 開発などが挙げられる（事例の当否自体は Locke & Latham 2009 が反論）。
- **本調査への含意**：目標設定は「引き寄せ」の中核である「望む結果を明確にイメージする」に
  最も近い科学的対応物だが、**効くのは "明確化 + 困難度 + フィードバック + 行動" のパッケージ**であり、
  「望むこと」単独ではない。かつ副作用が実証されている点は、無条件肯定を戒める。

---

### 2-2. 実行意図（Implementation intentions / if-then plans）

| 著者 | 年 | Journal | DOI（要再確認） | k | N | 効果量 d | CI | 事前登録 | 独立追試 | 検証 |
|------|----|---------|------------------|---|---|----------|----|----------|----------|------|
| Gollwitzer, P. M. | 1999 | *American Psychologist* 54(7), 493–503 | 10.1037/0003-066X.54.7.493（要再確認） | 総説 | — | 「単純な計画の強い効果」の理論提示 | — | なし | — | ✗検証／信頼度:高 |
| **Gollwitzer, P. M. & Sheeran, P.** | **2006** | *Advances in Experimental Social Psychology* **38, 69–119** | 10.1016/S0065-2601(06)38002-1（要再確認） | **k = 94（課題文の値。本セッション未検証）** | **N ≈ 8,461（同上）** | **d = 0.65（"medium-to-large"）** | **確認できず**（原論文が 95%CI を報告しているか自体を確認できていない） | なし | 個別実験レベルでは多数あり／メタ分析としての独立追試は**確認できず** | ✗検証／信頼度:高（書誌）・中（k, N, d） |
| Adriaanse, M. A. et al. | 2011 | *Appetite* 56(1), 183–193（食行動） | 要確認 | 確認できず | 確認できず | 記憶では d ≈ 0.5 前後 → **確認できず** | 確認できず | なし | — | ✗検証／信頼度:中 |
| Bélanger-Gravel, A., Godin, G. & Amireault, S. | 2013 | *Health Psychology Review* 7(1), 23–54（身体活動） | 要確認 | 確認できず | 確認できず | 記憶では d ≈ 0.2〜0.3（Gollwitzer & Sheeran より明確に小） → **確認できず** | 確認できず | なし | — | ✗検証／信頼度:中 |
| Toli, A., Webb, T. L. & Hardy, G. E. | 2016 | *British Journal of Clinical Psychology*（精神保健領域） | 要確認 | 確認できず | 確認できず | 「目標達成に中〜大、症状指標には小」という**方向性のみ**記憶。**具体値は確認できず** | 確認できず | なし | — | ✗検証／信頼度:中（数値は使用禁止、要再取得） |
| Keller, ? et al. | 2020 | *Health Psychology Review*「Which behavior change techniques…」 | 要確認 | — | — | — | — | — | — | ✗検証／**信頼度:低。本セッションで存在確認できず。統合時に確認できなければ引用しないこと** |
| Bieleke, M., Keller, L. & Gollwitzer, P. M. | 2021 | *European Review of Social Psychology*（"If-then planning" 総説） | 要確認 | 総説 | — | 総説 | — | — | — | ✗検証／信頼度:中 |
| Nickerson, D. W. & Rogers, T. | 2010 | *Psychological Science* 21(2), 194–199（投票計画・大規模フィールド実験） | 要確認 | 1 | 記憶では N ≈ 28万（**確認できず**） | 投票率で数パーセントポイント（**具体値確認できず**） | 確認できず | 当時は事前登録の慣行なし | — | ✗検証／信頼度:中 |
| Milkman, K. L., Beshears, J., Choi, J. J., Laibson, D. & Madrian, B. C. | 2011 | *PNAS* 108(26), 10415–10420（インフルエンザ予防接種） | 要確認 | 1 | 記憶では N ≈ 3,000 台（**確認できず**） | 接種率で数パーセントポイント上昇（**具体値確認できず**） | なし | — | ✗検証／信頼度:中 |
| Milkman, K. L. et al.（メガスタディ群） | 2021–2022 | *PNAS* / *Nature*（ワクチン接種・ジム通いの大規模ナッジ試験） | 要確認 | 数十条件 | 各 N ≈ 4.7万〜6万（**確認できず**） | 計画プロンプト類の効果は**小**（相対数%〜数pp） | 確認できず | **多くが事前登録あり（要確認）** | 該当（複数機関共同） | ✗検証／信頼度:中 |

**要点（内容面）**

- 定義：目標意図（「Xを達成したい」）に対し、**実行意図は「もし状況Yになったら、行動Zをする」** という
  状況–行動の条件節形式の計画。想定される機序は
  (a) 手がかり Y の**知覚的活性化**（検出されやすくなる）、
  (b) Y–Z の**自動的（意識的意図を要さない）連合**の形成。
  この2機序自体は Gollwitzer & Sheeran (2006) が「effects **and processes**」として整理している。
- **教科書的引用値 d = 0.65 は、本調査文脈では「上限側の値」として扱うべき**。理由：
  1. 収録研究の大半が**小規模の実験室研究**であり、small-study effects / publication bias の影響を受けやすい。
  2. 2006年時点の社会心理学は preregistration 以前で、optional stopping・柔軟な指標選択（QRPs）が
     制約されていなかった。
  3. 実際、**大規模フィールド実験（投票・予防接種・運動）での効果は数パーセントポイント**にとどまり、
     d 換算では 0.1 前後かそれ以下になる。これは「effect が偽である」ことではなく
     「**メタ分析値がフィールドの実効値より大きい**」ことを意味する。
  4. 領域別メタ分析（身体活動など）も 0.65 より明確に小さい値を報告している（値は要再確認）。
- **効果の性質**：実行意図は「動機づけを増やす」のではなく「**すでにある意図の実行を助ける**」。
  したがって意図が弱い人・目標が本人のものでない場合には効きにくい（intention–behavior gap の橋渡し）。
- 引き寄せ文脈での意義：**これは「宇宙が応答する」の対極にある技術**である。
  効くのは「現実世界の具体的な手がかりに、あらかじめ行動を紐づけておく」からであり、
  作用点は完全に本人の認知と行動の内部にある。

---

### 2-3. メンタルコントラスティング / MCII / WOOP

| 著者 | 年 | Journal | DOI（要再確認） | k | N | 効果量 | CI | 事前登録 | 独立追試 | 検証 |
|------|----|---------|------------------|---|---|--------|----|----------|----------|------|
| Oettingen, G. | 2012 | *European Review of Social Psychology* 23(1), 1–63（"Future thought and behaviour change"） | 10.1080/10463283.2011.643698（要再確認） | 総説 | — | 総説 | — | なし | — | ✗検証／信頼度:中〜高 |
| Stadler, G., Oettingen, G. & Gollwitzer, P. M. | 2009 | *American Journal of Preventive Medicine*（女性の身体活動 RCT） | 要確認 | 1 | 確認できず | 介入群で活動量倍増と報告（**具体値確認できず**） | 確認できず | 確認できず | **なし（originating lab）** | ✗検証／信頼度:中 |
| Stadler, G., Oettingen, G. & Gollwitzer, P. M. | 2010 | *Health Psychology*（果物・野菜摂取、2年追跡 RCT） | 要確認 | 1 | 確認できず | 確認できず | 確認できず | 確認できず | **なし（originating lab）** | ✗検証／信頼度:中 |
| Duckworth, A. L., Grant, H., Loew, B., Oettingen, G. & Gollwitzer, P. M. | 2011 | *Educational Psychology*（青年の自己統制） | 要確認 | 1 | 確認できず | 確認できず | 確認できず | なし | 共同研究（半独立） | ✗検証／信頼度:中 |
| Duckworth, A. L., Kirby, T. A., Gollwitzer, A. & Oettingen, G. | 2013 | *Social Psychological and Personality Science*（学業成績） | 要確認 | 1 | 確認できず | 確認できず | 確認できず | なし | 共同研究（半独立） | ✗検証／信頼度:中 |
| **Cross, A. & Sheffield, D.** | **2019** | **誌名 = *Health Psychology Review* と記憶（課題文の「Journal of Health Psychology?」は誤りの可能性）。要確認** | 要確認 | **確認できず** | **確認できず** | **確認できず**（記憶では「小さいが有意」。数値は使用禁止） | 確認できず | なし | メタ分析（複数研究室を含むはず、内訳は確認できず） | ✗検証／**信頼度:低〜中。誌名・数値とも要一次確認** |
| **Wang, G., Wang, Y. & Gai, X.** | **2021** | *Frontiers in Psychology* 12（"A Meta-Analysis of the Effects of Mental Contrasting With Implementation Intentions on Goal Attainment"） | 要確認 | **確認できず** | **確認できず** | **確認できず**（記憶では小〜中、g ≈ 0.3 前後。**数値は使用禁止、要再取得**） | 確認できず | なし | メタ分析 | ✗検証／信頼度:中（書誌）・**低（数値）** |

**要点（内容面）**

- **メンタルコントラスティング（MC）**：望ましい未来を鮮明に思い描いた**直後に**、
  その実現を阻む「現在の現実の障害」を思い描く、という**対比**手続き。
  理論上の主張は「MC は期待（実現可能性の主観確率）に応じて**動機づけを選択的に調整**する」——
  すなわち期待が高ければ強くコミットし、**期待が低ければむしろコミットを手放す**（資源の節約）。
  この「選択的」性質が、単なるポジティブシンキングとの決定的な違いとされる。
- **MCII（= MC + 実行意図）／WOOP**：Wish → Outcome → Obstacle → Plan の4段階に一般向け整理したもの。
  つまり WOOP は「目標明確化 + メンタルコントラスティング + if-then 計画」の合成技法であり、
  独立した新機序ではない。
- **正直な評価**：
  1. 効果量は**小〜中**。教育・健康行動の RCT で報告される効果は、実行意図単体と同程度かやや小さい。
  2. **研究の質のばらつきが大きい**。小サンプル、短期アウトカム、自己報告指標、
     不完全なランダム化・盲検化が多いことが、メタ分析側からも指摘されている（具体的記述は要再確認）。
  3. **最大の構造的弱点は「研究室の独立性」**。MC/MCII の一次研究の大半は
     Oettingen 研究室および直接の共同研究者から出ている。
     ブリーフの Level Ladder では **L3（独立研究者による追試の成功）が十分に立証されているか怪しい**。
     → 本セッションでは「Oettingen 研究室外の事前登録された独立追試が存在するか」を**確認できず**。
       **これは統合フェーズで最優先に調べるべき論点**。
  4. MCII の効果は MC 成分によるのか実行意図成分によるのかの**成分分離**が、
     多くの研究で十分になされていない（要素分解デザインの不足）。

---

## 3. Positive fantasy の負の効果（引き寄せへの直接的反証）

本調査の中心命題「未来を強くイメージすると実現確率は上がるか（Q1）」に対して、
**Oettingen 系列の研究は「イメージだけなら、むしろ下がりうる」という逆向きの証拠を提示している。**

| 著者 | 年 | Journal | DOI（要再確認） | デザイン | 主結果 | 検証 |
|------|----|---------|------------------|----------|--------|------|
| Oettingen, G. & Mayer, D. | 2002 | *Journal of Personality and Social Psychology* 83(5), 1198–1212（"The motivating function of thinking about the future: Expectations versus fantasies"） | 10.1037/0022-3514.83.5.1198（要再確認） | 縦断＋実験、複数領域（就職活動中の大学院生／恋愛／手術後回復 等） | **期待（expectation：実現可能性の主観確率）が高いほど良い成果**。一方 **ポジティブ空想（fantasy：成功の情景を耽溺的に思い描く）が強いほど成果は悪い**（内定数・給与・関係成立・回復いずれも）。各研究の N・効果量は**確認できず** | ✗検証／信頼度:高（存在と方向性）・**確認できず（数値）** |
| **Kappes, H. B. & Oettingen, G.** | **2011** | *Journal of Experimental Social Psychology* **47(4), 719–729**（"Positive fantasies about idealized futures sap energy"） | 10.1016/j.jesp.2011.02.003（要再確認） | 実験4件 | ポジティブ空想の誘導により、**エネルギー化の生理指標である収縮期血圧が低下**し、主観的活力・努力量・達成も低下。各実験の N・d・CI は **確認できず**（記憶では各実験 N は数十名規模の学生サンプル） | ✗検証／信頼度:高（主張内容）・**確認できず（全数値）** |
| Kappes, H. B., Oettingen, G. & Mayer, D. | 2012 | *European Journal of Social Psychology*（不利な立場の学生における学業成績） | 要確認 | 縦断 | ポジティブ空想が低い学業成績を予測 | ✗検証／信頼度:中 |
| Kappes, H. B., Sharma, E. & Oettingen, G. | 2013 | *Journal of Consumer Psychology*（寄付行動） | 要確認 | 実験 | 多くの資源を要する場面でポジティブ空想が寄付を減衰させる | ✗検証／信頼度:中 |

### 3-1. 解釈上の要点（ここが本調査の核心）

- **「期待」と「空想」の分離が決定的**。
  - **期待（expectation）** = 過去の経験に基づく「たぶん実現できる」という主観確率 → **正の予測力**。
    これは自己効力感（Bandura）や楽観性研究と整合する（D10a/D10b 担当領域と接続）。
  - **空想（positive fantasy / 耽溺的心像）** = 実現過程を飛ばして成功の情景を味わうこと → **負の予測力**。
- 提案される機序：ポジティブ空想は **「すでに達成した」という代理的満足**を与え、
  身体的・動機的なエネルギー動員（血圧上昇等）を先取り的に解除してしまう。
  結果として努力投入が減り、障害への準備がなされない。
- **これは自己啓発的引き寄せ（vision board、成功の情景を毎日イメージする等）の中核実践に対する、
  同じ言語・同じ実験心理学の土俵からの反証**である。R10 の区別に照らせば、
  「宇宙・量子が願望に応答する」以前に、「イメージすれば近づく」という心理レベルの主張ですら
  無条件には支持されていない。

### 3-2. 独立追試の有無（**最重要の未確認事項**）

- 課題で明示的に問われた「**Oettingen 研究室外の独立追試の有無**」について、
  本セッションでは **確認できなかった**（Web アクセス全遮断のため）。
- 一般的に指摘されうる懸念として（＝本レポートの推論であり、文献による裏付けは未取得）：
  1. Kappes & Oettingen (2011) の各実験は**小サンプルの学生実験**であり、2011年当時の
     社会心理学の標準的な検出力問題（低検出力 → 有意な結果は効果量を過大推定する）を免れない。
  2. 収縮期血圧を「エネルギー化」の指標とする操作的定義は**構成概念妥当性の議論余地**がある。
  3. これらの知見は同一研究グループ内で反復されてきた度合いが高く、
     ブリーフ L3（独立追試）を満たすかは未確定。
- **統合フェーズでの必須確認項目**：
  - "positive fantasies sap energy" の直接追試（成功・失敗いずれも）が Oettingen 研外にあるか。
  - Many Labs / Registered Replication Report 系の大規模事前登録追試の対象になっているか。
  - メタ分析（Cross & Sheffield 2019、Wang et al. 2021）が、fantasy 単独条件の効果を
    どの方向・どの大きさで報告しているか。

---

## 4. 効果量の正直な見積り —「願うだけ」との比較

以下は**本セッションで検証できていない**推定であり、**方向と桁のオーダーの整理**として読むこと。
確定値としては使用しないこと。

| 介入 | 教科書的に引用される効果量 | 大規模／フィールド／事前登録での実勢 | 作用機序 | 行動を介さない成分 |
|------|----------------------------|--------------------------------------|----------|---------------------|
| **何もしない・漠然と「頑張る」** | 基準 | 基準 | — | — |
| **ポジティブ空想のみ（＝素朴な引き寄せ）** | 自己啓発書の主張：大 | **0 または負**（Oettingen & Mayer 2002; Kappes & Oettingen 2011。ただし数値・独立追試とも確認できず） | 代理的満足によるエネルギー動員の解除 | **なし** |
| **具体的で困難な目標の設定** | d ≈ 0.4〜0.8（1980年代メタ分析。値は確認できず） | 行動変容文脈では d ≈ 0.3 台（Epton et al. 2017、値は確認できず） | 注意の焦点化・努力・持続・方略探索 | **なし** |
| **実行意図（if-then）** | **d = 0.65**（Gollwitzer & Sheeran 2006、k=94, N≈8,461。CI は確認できず） | フィールドでは **1〜4 パーセントポイント**（d 換算 ≒ 0.1 以下）。メガスタディでも小 | 手がかり検出の促進 + 状況–行動の自動連合 | **なし** |
| **MCII / WOOP** | 小〜中 | 小〜中。**独立性・研究品質に大きな留保** | 目標明確化 + 期待に応じた選択的コミット + if-then | **なし** |

**読み取り**

1. **最も効くもので中程度、実勢では小さい。** 人生を変える魔法ではなく、
   「やろうと思っていたことの実行率を数%〜十数%押し上げる道具」というのが誠実な表現。
2. **「願うだけ」は最も効かない（あるいは害になりうる）選択肢**である。
   引き寄せの構成要素のうち、科学的に生き残るのは「願望」ではなく
   **「明確化 + 障害の直視 + 状況に紐づいた計画 + 実行」** の部分だけ。
3. **全経路が行動を介する。** 本調査の中心命題（Q3：意識が既知の物理経路を介さず外部物理現象に影響するか）に対し、
   D10c の全証拠は **「介する経路で十分説明できる」側の証拠**として機能する。
   これらは引き寄せの「肯定的証拠」ではなく、**引き寄せ体験の代替説明（alternative explanation）**である。

---

## 5. 再現性の注意（replication crisis の射程）

| 論点 | 目標設定 | 実行意図 | MC / MCII / WOOP | positive fantasy 負効果 |
|------|----------|----------|-------------------|--------------------------|
| 主たる根拠の年代 | 1970–90年代 | 1990–2000年代 | 2000年代〜 | 2002–2013 |
| preregistration 以前の研究が中心か | **はい** | **はい** | 一部（近年は改善の兆しあり、要確認） | **はい** |
| 大規模事前登録追試の存在 | **確認できず**（おそらく乏しい） | **あり**（メガスタディ群。ただし効果は小） | **確認できず（最重要未確認）** | **確認できず（最重要未確認）** |
| 独立研究室による再現 | あり（産業心理学の広い実務適用） | あり（多数の研究室） | **薄い（originating lab 集中）** | **確認できず** |
| publication bias / small-study effects の検討 | 当時のメタ分析では不十分 | funnel 非対称の懸念（要確認） | メタ分析で品質問題が指摘（要確認） | 未検討 |
| 効果量が後年縮小したか | 不明 | **はい（フィールドで大幅縮小）** | 不明 | 不明 |

**方法論チェックリスト適用（ブリーフ §7）**

- **publication bias / file drawer**：3領域とも 2000年代以前の研究が中心で、
  null 結果の公表インセンティブが乏しかった時期に形成された文献体系。
- **small-study effects**：実行意図メタ分析の d = 0.65 が大規模試験で再現されないことは、
  この効果が働いている典型的パターンと整合する（＝効果が存在しないことの証明ではない）。
- **QRPs / optional stopping / HARKing**：preregistration 以前の研究では原理的に排除できない。
- **構成概念の操作化の柔軟性**：「エネルギー」を収縮期血圧で測る等、
  複数の妥当な指標がある場合、指標選択の自由度が偽陽性率を上げる。
- **R11 の適用**：3手法いずれについても、
  「統計的に有意」≠「実用上意味のある効果量」。フィールドの数パーセントポイントは
  公衆衛生的には価値があるが、個人の人生を左右する規模ではない。

---

## 6. 実務への含意（「科学的引き寄せ」の実装部品として）

ブリーフ §13 の経路モデルに対応づけると：

| 経路段階 | 使える部品 | 期待できる効果 | 注意 |
|----------|-----------|----------------|------|
| 注意 → 解釈 | メンタルコントラスティングの「障害」段階 | 障害を先に可視化することで、都合の良い解釈への偏りを抑制 | 独立追試の層が薄い |
| 期待 | **期待**（実現可能性の主観確率）を高める＝過去の成功経験・スモールステップ | 正の予測力（Oettingen & Mayer 2002 の expectation 側） | **「空想」で代用しないこと** |
| 意思決定 | 具体的で困難な目標設定 + フィードバック設計 | 中程度 | 過剰処方の副作用（Ordóñez et al. 2009） |
| 行動 → 継続 | 実行意図（if-then）、WOOP | 小〜中。実行率を押し上げる | 動機自体は増やさない |
| 機会の発見 | 実行意図による手がかり検出の促進 | 小 | 「シンクロニシティ」の平凡な説明にもなる（D12 と接続） |

**実務メッセージ（一般読者向け）**

> 「望む未来を思い描く」だけの実践には、心理学の実験からむしろ **逆効果** の証拠がある。
> 科学が支持しているのは、そこに **「では、何が邪魔をするか」** と
> **「その邪魔が現れたら、具体的に何をするか」** を足した形である。
> WOOP（Wish–Outcome–Obstacle–Plan）はその最小構成にあたる。
> ただし期待できる上積みは「魔法」ではなく、実行率が数%〜十数%上がる程度と見積もるのが誠実である。

**引き寄せ言説との関係（R10 の厳守）**

- 目標設定・実行意図・MCII は **「引き寄せが本当だった」ことを示さない**。
  むしろ「引き寄せ実践者が体験する成功」を、**行動変容という既知経路で説明し尽くす**候補である。
- 逆に、これらが引き寄せに与える唯一の譲歩は「**明確な願望を持つこと自体には意味がある**」という点で、
  ただしその意味は「行動の焦点化」に還元される。

---

## 7. Level 判定・A–E 分類・星評価

| 主張 | Level | A–E 分類 | Evidence | 根拠 |
|------|-------|----------|----------|------|
| 具体的で困難な目標は曖昧な目標より遂行を高める | **L4**（メタ分析で残存）／L5 は事前登録追試の不足により留保 | **A**（現在の科学で支持） | **★★★★☆** | 多数のメタ分析と長期の実務適用。ただし preregistration 以前の文献が中心、副作用も実証 |
| 目標設定の過剰処方は副作用（視野狭窄・非倫理的行動等）を持つ | **L2〜L3** | **B**（間接的証拠） | **★★★☆☆** | Ordóñez et al. 2009 は事例と実験の混成。Locke & Latham 2009 の反論あり |
| 実行意図（if-then）は目標達成率を高める | **L4** | **A**（効果の存在）／効果量は **B** | **★★★☆☆** | メタ分析 d=0.65 は上限側。大規模事前登録フィールド試験では効果は小だが**方向は再現** |
| 実行意図の効果量は d ≈ 0.65 である | **L2** | **D**（現在の証拠では支持されない＝過大推定の可能性が高い） | **★★☆☆☆** | 小規模研究バイアス、フィールドとの乖離。ただし本セッションで funnel 分析を確認できず |
| MC / MCII / WOOP は目標達成を高める | **L3〜L4（L3 の独立性に疑義）** | **B**（間接的証拠） | **★★☆☆☆** | メタ分析はあるが効果は小、研究品質のばらつき大、originating lab 集中 |
| ポジティブな空想「だけ」は成果を高めない／むしろ下げる | **L2〜L3** | **B〜C** | **★★☆☆☆** | 複数研究・複数領域で方向は一貫。ただし独立追試・事前登録大規模追試を確認できず |
| 「望む未来を思い描くこと」が本人の行動を介さずに外部の現実を変える | **L0（該当研究なし）** | **D**（現在の証拠では支持されない） | **☆☆☆☆☆** | D10c の全文献は行動媒介を前提としており、非行動経路を検証した研究は皆無 |

**総合（D10c として）**

> 目標設定と実行意図は、本調査が扱う全領域の中で **最も証拠の質が高い部類**（★★★☆☆〜★★★★☆）。
> しかしそれらは同時に、**「引き寄せ」を否定する側の証拠**でもある。
> なぜなら、効いている機序が完全に「本人の注意と行動」の内部に閉じているからである。
> そして「願う・思い描く」という引き寄せの中核実践そのものには、
> 効果ゼロ〜負の証拠（★★☆☆☆、再現性に留保）が存在する。

---

## 8. 確認できなかった事項（統合フェーズ必須タスク）

**A. 環境要因による全面的未確認**

- 本セッションでは **一次文献に一切アクセスできなかった**（WebSearch 予算枯渇 + WebFetch 全ドメイン egress 遮断）。
  **本レポートの全書誌情報・全数値は未検証**であり、Phase 2 で Crossref / PubMed / 出版社ページによる再確認が必須。

**B. 個別に確定できなかった具体項目**

1. Gollwitzer & Sheeran (2006) の **正確な k, N, d, および 95%CI**。特に **CI は原論文が報告しているかも未確認**。
2. Locke & Latham (1990/2002) が主張する **具体的な効果量の代表値**と、その出典メタ分析。
3. Wood, Mento & Locke (1987) の課題複雑性別 d の**正確な値**。
4. Mento, Steel & Karren (1987) / Tubbs (1986) の k, N, 効果量。
5. Epton, Currie & Armitage (2017) の k, N, d, CI。
6. Toli, Webb & Hardy (2016) の正確な誌名・巻号・k・N・効果量。
7. **課題文で挙げられた「Keller et al. 2020, Health Psychology Review」の存在確認**（信頼度:低）。
8. **Cross & Sheffield (2019) の正確な誌名**（*Health Psychology Review* か *Journal of Health Psychology* か）、DOI、k、N、効果量、CI。
9. **Wang, Wang & Gai (2021, Frontiers in Psychology) の正確な article number、k、N、効果量、CI**。
10. Oettingen & Mayer (2002) 各研究の N と効果量。
11. **Kappes & Oettingen (2011) の各実験 N、d、CI、および収縮期血圧変化の実測値**。
12. **【最重要】Oettingen 研究室**外**の独立追試（MC / MCII / positive fantasy 負効果）の有無**。
    成功例・失敗例の双方を探すこと。事前登録された大規模追試（Many Labs, RRR 等）の対象になっているか。
13. 実行意図メタ分析の **funnel plot 非対称性・trim-and-fill・PET-PEESE 等のバイアス補正推定値**を
    報告した二次分析論文の有無（「効果量が過大推定されている可能性」の直接的裏付け）。
14. Nickerson & Rogers (2010)、Milkman et al. (2011) およびメガスタディ群の**正確な N と効果**。
15. 目標設定理論に対する **事前登録された大規模追試** の存在有無。

**C. 本レポートで意図的に書かなかったこと**

- 記憶に基づく具体的な数値のうち、信頼度が「中」未満のものは**あえて数値を書かず「確認できず」とした**。
  引用可能な確定値としては、本レポート内で数値が明示され、かつ課題文に由来する
  `k=94 / N≈8,461 / d=0.65`（Gollwitzer & Sheeran 2006）のみが候補であり、それすら未検証である。

---

## 9. CSV 行案（evidence_database.csv）

> 列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`
>
> **すべての行の Notes に `UNVERIFIED-SESSION` を付した。DOI 欄は未検証のものを `要確認:` 接頭辞付きで記載。
> Phase 2 で確認できなかった行は削除すること。**

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"Building a practically useful theory of goal setting and task motivation: A 35-year odyssey",2002,"Locke, E. A.; Latham, G. P.","Goal setting (D10c)","具体的で困難な目標は曖昧な目標より遂行を高める","Theoretical review / narrative synthesis","確認できず","確認できず","確認できず","確認できず","No","Yes","N/A（総説）","N/A","No（総説）","部分的に支持（行動媒介のみ）","行動変容・注意の焦点化で全て説明可能。非行動経路は含まない","★★★★☆","要確認:10.1037/0003-066X.57.9.705","確認できず","UNVERIFIED-SESSION。American Psychologist 57(9) 705-717。効果量の代表値は本セッションで確認できず"
"A Theory of Goal Setting and Task Performance",1990,"Locke, E. A.; Latham, G. P.","Goal setting (D10c)","同上（約400研究のレビューと自称）","Book / research synthesis","確認できず","確認できず","確認できず","確認できず","No","No（書籍）","N/A","N/A","No","部分的に支持","同上","★★★☆☆","N/A（書籍）","確認できず","UNVERIFIED-SESSION。Prentice Hall"
"Task complexity as a moderator of goal effects: A meta-analysis",1987,"Wood, R. E.; Mento, A. J.; Locke, E. A.","Goal setting (D10c)","目標効果は課題が複雑なほど小さい","Meta-analysis","確認できず","確認できず（課題複雑性で調整）","確認できず","確認できず","No","Yes","N/A","N/A","Yes","部分的に支持","行動媒介","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。J Appl Psychol 72(3) 416-425。効果量の具体値は確認できず"
"A meta-analytic study of the effects of goal setting on task performance: 1966-1984",1987,"Mento, A. J.; Steel, R. P.; Karren, R. J.","Goal setting (D10c)","目標困難度・具体性は遂行を高める","Meta-analysis","確認できず","確認できず","確認できず","確認できず","No","Yes","N/A","N/A","Yes","部分的に支持","行動媒介","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。OBHDP 39(1) 52-83"
"Unique effects of setting goals on behavior change: Systematic review and meta-analysis",2017,"Epton, T.; Currie, S.; Armitage, C. J.","Goal setting / behaviour change (D10c)","目標設定は行動変容に小〜中の効果を持つ","Systematic review + meta-analysis","確認できず（記憶ではN≈1.6万）","確認できず（記憶ではd≈0.3台）","確認できず","確認できず","確認できず","Yes","N/A","N/A","Yes","部分的に支持","行動媒介","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。J Consult Clin Psychol 85(12) 1182-1198。k/N/d は必ず再取得"
"Goals gone wild: The systematic side effects of overprescribing goal setting",2009,"Ordóñez, L. D.; Schweitzer, M. E.; Galinsky, A. D.; Bazerman, M. H.","Goal setting critique (D10c)","目標設定の過剰処方は視野狭窄・非倫理的行動・内発的動機の毀損を招く","Critical review + case analysis","N/A","N/A（効果量報告なし）","N/A","N/A","No","Yes","N/A","N/A","No","批判（目標設定の無条件肯定に反対）","—","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。Acad Manag Perspect 23(1) 6-16。Locke & Latham 2009 (同誌 17-23) が反論"
"Implementation intentions: Strong effects of simple plans",1999,"Gollwitzer, P. M.","Implementation intentions (D10c)","if-then 計画は目標実行を促進する","Theoretical review","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","部分的に支持（行動媒介のみ）","手がかり検出促進 + 状況-行動の自動連合","★★★☆☆","要確認:10.1037/0003-066X.54.7.493","確認できず","UNVERIFIED-SESSION。American Psychologist 54(7) 493-503"
"Implementation intentions and goal achievement: A meta-analysis of effects and processes",2006,"Gollwitzer, P. M.; Sheeran, P.","Implementation intentions (D10c)","if-then 計画は目標達成に中〜大の効果を持つ","Meta-analysis","k=94; N≈8461（課題文由来・未検証）","d=0.65（未検証）","確認できず","確認できず","No","Yes","個別実験レベルで多数","確認できず","Yes","部分的に支持（行動媒介のみ）","効果量は小規模研究バイアスにより過大推定の可能性。大規模フィールド試験では1-4パーセントポイント","★★★☆☆","要確認:10.1016/S0065-2601(06)38002-1","確認できず","UNVERIFIED-SESSION。Adv Exp Soc Psychol 38, 69-119。CI は原論文が報告しているかも未確認"
"A meta-analytic review of the effect of implementation intentions on physical activity",2013,"Bélanger-Gravel, A.; Godin, G.; Amireault, S.","Implementation intentions / health (D10c)","身体活動領域での if-then 効果は小","Meta-analysis","確認できず","確認できず（記憶では d≈0.2-0.3、Gollwitzer & Sheeran より小）","確認できず","確認できず","No","Yes","N/A","Yes（独立グループ）","Yes","部分的に支持","領域限定で効果は小","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。Health Psychol Rev 7(1) 23-54。数値は必ず再取得"
"Does forming implementation intentions help people with mental health problems to achieve goals?",2016,"Toli, A.; Webb, T. L.; Hardy, G. E.","Implementation intentions / clinical (D10c)","精神保健領域でも if-then は目標達成を促進","Meta-analysis + meta-regression","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","Yes（独立グループ）","Yes","部分的に支持","行動媒介","★★☆☆☆","要確認","確認できず","UNVERIFIED-SESSION。Br J Clin Psychol。誌名・巻号・数値すべて要再確認"
"Do you have a voting plan? Implementation intentions, voter turnout, and organic plan making",2010,"Nickerson, D. W.; Rogers, T.","Implementation intentions / field (D10c)","計画プロンプトは投票率を数パーセントポイント上げる","Large-scale randomized field experiment","確認できず（記憶ではN≈28万）","確認できず（数パーセントポイント）","確認できず","確認できず","No（当時慣行なし）","Yes","N/A","N/A","No","部分的に支持","効果は小。実験室メタ分析値より大幅に小さい","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。Psychol Sci 21(2) 194-199"
"Using implementation intentions prompts to enhance influenza vaccination rates",2011,"Milkman, K. L.; Beshears, J.; Choi, J. J.; Laibson, D.; Madrian, B. C.","Implementation intentions / field (D10c)","日時記入プロンプトは接種率を数パーセントポイント上げる","Randomized field experiment","確認できず（記憶ではN≈3000台）","確認できず（数パーセントポイント）","確認できず","確認できず","No","Yes","メガスタディ群で概念的追試あり","Yes","No","部分的に支持","効果は小","★★★☆☆","要確認","確認できず","UNVERIFIED-SESSION。PNAS 108(26) 10415-10420"
"Future thought and behaviour change",2012,"Oettingen, G.","Mental contrasting (D10c)","メンタルコントラスティングは期待に応じて動機づけを選択的に調整する","Theoretical review","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","部分的に支持","行動媒介。originating lab による総説","★★☆☆☆","要確認:10.1080/10463283.2011.643698","確認できず","UNVERIFIED-SESSION。Eur Rev Soc Psychol 23(1) 1-63"
"Mental contrasting for health behaviour change: a systematic review and meta-analysis",2019,"Cross, A.; Sheffield, D.","Mental contrasting / health (D10c)","MC は健康行動変容に小さいが有意な効果を持つ","Systematic review + meta-analysis","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","Yes（独立グループによるメタ分析）","Yes","部分的に支持","効果は小。一次研究の品質にばらつき","★★☆☆☆","要確認","確認できず","UNVERIFIED-SESSION。誌名は Health Psychology Review と推定（Journal of Health Psychology の可能性も）。誌名・k・N・効果量すべて要再確認"
"A Meta-Analysis of the Effects of Mental Contrasting With Implementation Intentions on Goal Attainment",2021,"Wang, G.; Wang, Y.; Gai, X.","MCII / WOOP (D10c)","MCII は目標達成に小〜中の効果を持つ","Meta-analysis","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","Yes（独立グループによるメタ分析）","Yes","部分的に支持","効果は小〜中。一次研究の大半が originating lab 由来","★★☆☆☆","要確認","確認できず","UNVERIFIED-SESSION。Frontiers in Psychology 12。article number・k・N・効果量すべて要再確認"
"The motivating function of thinking about the future: Expectations versus fantasies",2002,"Oettingen, G.; Mayer, D.","Positive fantasy / LoA 反証 (D10c)","高い期待は成果を高めるが、ポジティブ空想は成果を下げる","Longitudinal + experimental (multi-domain)","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず（最重要未確認）","No","反証（素朴な引き寄せに対して）","期待と空想の分離。空想は代理的満足を与え努力を減らす","★★☆☆☆","要確認:10.1037/0022-3514.83.5.1198","確認できず","UNVERIFIED-SESSION。JPSP 83(5) 1198-1212。引き寄せへの直接的反証として最重要"
"Positive fantasies about idealized futures sap energy",2011,"Kappes, H. B.; Oettingen, G.","Positive fantasy / LoA 反証 (D10c)","ポジティブ空想は収縮期血圧と主観的活力を低下させ、達成を下げる","Experimental (4 studies)","確認できず（記憶では各実験は小規模学生サンプル）","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず（最重要未確認）","No","反証（素朴な引き寄せに対して）","低検出力・構成概念妥当性（血圧＝エネルギー化）の議論余地","★★☆☆☆","要確認:10.1016/j.jesp.2011.02.003","確認できず","UNVERIFIED-SESSION。JESP 47(4) 719-729。Oettingen 研究室外の独立追試の有無は確認できず"
"Positive fantasies dampen charitable giving when many resources are demanded",2013,"Kappes, H. B.; Sharma, E.; Oettingen, G.","Positive fantasy (D10c)","ポジティブ空想は資源要求の大きい場面で寄付行動を減衰させる","Experimental","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","No","反証（素朴な引き寄せに対して）","同一研究室由来","★☆☆☆☆","要確認","確認できず","UNVERIFIED-SESSION。J Consum Psychol 23(1) 128-135"
```

---

## 10. 参考：ブリーフ Q1–Q10 への D10c からの直接回答

- **Q1（未来を強くイメージすると実現確率は上がるか）** →
  **イメージ「だけ」では上がらない。逆に下がる証拠がある**（Oettingen 系列、ただし再現性に留保）。
  「明確な目標 + 障害の直視 + if-then 計画 + 実行」なら**小〜中程度上がる**。
- **Q2（心理・認知・行動変容だけで説明できるか）** →
  **D10c の範囲では完全に説明できる。** 3手法すべての機序が本人の注意・計画・行動に閉じている。
- **Q8（引き寄せから科学的に有用な部分だけ抽出すると何が残るか）** →
  残るのは **WOOP 型の自己制御手続き**（Wish–Outcome–**Obstacle**–Plan）。
  引き寄せが捨てよと説く「障害を考えるな」という部分こそが、科学的にはむしろ **必須成分**である。
  これは引き寄せ言説の中核と**正面から矛盾する**。
