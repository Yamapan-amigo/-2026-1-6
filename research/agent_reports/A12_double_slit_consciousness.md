# A12 / D8: 二重スリット干渉に対する意識・意図の影響を主張する実験

担当: Agent D8
作成日: 2026-08-28
対象: Radin et al. (IONS) 二重スリット実験系 → 追試 → 独立追試 → 批判 → 反論 → 現在の評価

---

## ⚠️ 最重要: 本レポートの検証可能性に関する制約（先に読むこと）

本タスクは「原論文確認必須」であったが、**本セッションの調査ツールが途中で使用不能**になった。

| ツール | 状態 | 詳細 |
|---|---|---|
| WebFetch | **全ホストで使用不可** | 組織のegressポリシーにより全外部ホストへのCONNECTが403で拒否。journals.plos.org / ncbi.nlm.nih.gov / pmc.ncbi.nlm.nih.gov / arxiv.org / osf.io / doi.org / noetic.org / semanticscholar.org / web.archive.org / europepmc.org / scientificexploration.org / skepticalinquirer.org すべて拒否を確認 |
| WebSearch | **予算枯渇** | セッション共有の検索予算 200/200 を消費済み（他エージェントと共有）。本エージェントは2回のみ実行できた |
| curl (Bash) | 使用不可 | 同じegressプロキシ経由のため 403（プロキシREADMEは「回避せず報告せよ」と明記） |

したがって **原論文の全文（PDF・出版社ページ）は一切読めていない**。以下の記述には各項目ごとに検証タグを付す。

- 【検証済(抄録レベル)】= 本セッションのWebSearch結果内に、出版社/索引サイト由来の記述として提示された情報。抄録・書誌レベルまで確認。全文は未確認。
- 【書誌のみ確認】= 論文タイトル・掲載誌・URLの存在は検索結果で確認したが、内容は未確認。
- 【確認できず】= 本セッションでは確認手段がなかった。**推測で埋めていない。**

ブリーフ R4（存在しないDOI・論文・著者・数値を絶対に生成しない）・R6（検索結果のタイトルやAI要約だけで結論を出さない）を遵守するため、
**確認できなかった数値・著者名・結論は一切書いていない。** 空欄は「調査未完了」であって「存在しない」ではない（R11: absence of evidence ≠ evidence of absence）。

→ **このレポートは「未完了」扱いとし、ネットワーク制約が解除された環境で再実行することを強く推奨する。** 再実行時の具体的な検索計画は末尾「## 再調査のための作業指示」に記載。

---

## 概要

Dean Radin と Institute of Noetic Sciences (IONS) のグループは、2012年以降 *Physics Essays* 誌を中心に、
**「人間が二重スリット装置に注意を向けると干渉縞の可視度（fringe visibility）がわずかに変化する」**
と主張する一連の実験を発表している。

主張の構造は次の通り:
1. 二重スリットで干渉縞が消えるのは「which-path情報の取得」による。
2. もし意識が波動関数の収縮に関与するなら、人間が「どちらのスリットを通ったか」に注意を向けるだけで干渉縞が減衰するはずである。
3. 実際に、参加者が装置に注意を向ける期間（attention-toward）と逸らす期間（attention-away）で、干渉パターンのスペクトル比が予測方向に差を示した。

これは D3（量子力学と観測者）・D4（意識と量子力学）の主張を**直接の物理実験で検証したと称する、肯定側の最強クラスの主張**であり、
Steel Man 手順（ブリーフ§10）上、真剣に扱うべき対象である。

同時に、本領域には**独立した再解析論文（Tremblay 2019, PLOS ONE）と、独立した批判（Frontiers in Psychology の AMP 系論文群）が実在する**ことが確認できた。
これは Psi 領域としては珍しく、主流査読誌側からの応答が存在する事例である。

---

## 原研究（表）

### 表1. Radin ら（IONS）の主要論文

| # | 論文 | 掲載誌・巻号頁 | DOI | 検証状態 |
|---|---|---|---|---|
| R1 | Radin, D., Michel, L., Galdamez, K., Wendland, P., Rickenbach, R., Delorme, A. (2012) "Consciousness and the double-slit interference pattern: Six experiments" | *Physics Essays* **25**(2), 157–171 | **確認できず**（DOI未検証。Physics Essays は 10.4006/ 系プレフィックスを用いるが、本論文の完全DOI文字列は本セッションで確認できなかったため記載しない） | 【検証済(抄録レベル)】書誌・抄録数値 |
| R2 | Radin, D., Michel, L., Johnston, J., Delorme, A. (2013) "Psychophysical interactions with a double-slit interference pattern" | *Physics Essays* **26**(4), 553–(頁末尾未確認) | **確認できず** | 【書誌のみ確認】 |
| R3 | Radin, D., Michel, L., Delorme, A. (2016) "Psychophysical modulation of fringe visibility in a distant double-slit optical system" | *Physics Essays* **29**(1), 14–(頁末尾未確認) | **確認できず** | 【書誌のみ確認】※本セッションでは検索結果に直接ヒットせず、タスク指示に記載の書誌をそのまま転記。**独自確認が取れていないため要検証** |
| R4 | Radin et al. 2015 / 2019 の追加実験、IONS の関連研究 | — | — | 【確認できず】検索予算枯渇のため未調査 |

### 表2. R1（2012, Six experiments）の記録項目

| 項目 | 値 | 検証状態 |
|---|---|---|
| N（参加者） | **137名** | 【検証済(抄録レベル)】 |
| N（テストセッション） | **250セッション**（6実験合計） | 【検証済(抄録レベル)】 |
| N（コントロールセッション） | **250セッション**（観察者不在。ハードウェア・ソフトウェア・解析手続きのアーティファクト検査用） | 【検証済(抄録レベル)】 |
| 主要従属変数 | 干渉パターンの **double-slit spectral power / single-slit spectral power の比（spectral ratio）** | 【検証済(抄録レベル)】 |
| 事前予測の方向 | ダブルスリットに注意を向けたとき、逸らしたときに比べて spectral ratio が**減少**する | 【検証済(抄録レベル)】 |
| 報告された主結果 | **z = −4.36, p = 6 × 10⁻⁶** | 【検証済(抄録レベル)】 |
| コントロール結果 | **z = 0.43, p = 0.67**（アーティファクトは同定されなかった、と著者は報告） | 【検証済(抄録レベル)】 |
| effect size（Cohen's d 等） | **確認できず**（抄録には z と p のみ。全文未読のため d / r / CI は不明） |【確認できず】 |
| 信頼区間 (CI) | **確認できず** | 【確認できず】 |
| 盲検化 | **確認できず**（実験者盲検・参加者盲検の別、解析者盲検の有無いずれも全文未確認） | 【確認できず】 |
| 事前登録 (preregistration) | **確認できず**。ただし 2012 年時点・*Physics Essays* 掲載であり、公開レジストリ（OSF/ClinicalTrials等）への事前登録が行われた証拠は本セッションでは一切見つかっていない。**「事前登録あり」と主張できる根拠はない** | 【確認できず／おそらく無し】 |
| 環境変数の制御（温度・振動・電源） | **確認できず**。この点はまさに Tremblay 2019 および AMP 系批判の核心であり（後述）、**批判側は「環境要因と解析選択で説明可能」と主張している** | 【確認できず】 |

> ⚠️ 重要な留保: z = −4.36 という値は「6実験250セッションをプールした後の統合統計量」である。
> 個別実験がそれぞれ有意だったのか、プールで初めて有意になったのかは全文未読のため不明【確認できず】。
> ブリーフ§7の観点では、**6実験・複数の解析経路が存在する状況での統合z値は、multiple comparisons / optional stopping / 解析自由度の影響を受けやすい**。

### 掲載誌の位置づけ: *Physics Essays*

タスクで明示的に要求された項目だが、**本セッションでは Physics Essays の editorial policy・impact factor・主流物理学での位置づけを裏付ける一次情報に到達できなかった**（出版社サイト・JCR・Scopus すべてegress拒否）。

確実に言えるのは次の点のみ:

- 【検証済】*Physics Essays* は査読誌を称しており、Radin ら 2012 論文に対する **Comment 論文が同誌に掲載されている**（*Physics Essays* **26**, 15 (2013)、ADS bibcode `2013PhyEs..26...15D`、プレプリント arXiv:1207.0804、タイトル "Quantum measurements are physical processes. Comment on 'Consciousness and the double-slit interference pattern: Six experiments,' By Dean Radin et al."）。コメント／リプライの制度が機能している点は事実として記録できる。
- 【確認できず】インパクトファクター、Web of Science / Scopus 収録状況、編集方針、主流物理学コミュニティでの評価。
- 【確認できず】上記 Comment 論文の**著者名**。ADS bibcode 末尾の `D` は第一著者姓が D で始まることを示すが、**姓を推測して記載することはしない**。

> **判断**: 「Physics Essays は疑似科学誌である」とも「主流誌である」とも、本セッションの証拠では**断定できない**。
> ただし、Radin らの二重スリット主張が *Physical Review* / *Nature* / *Science* 系や主流の量子光学誌に掲載された形跡は確認できていない点は記録しておく価値がある（ブリーフ R7: 「論文がある」≠「科学的に支持されている」）。
> **この項目は再調査必須。**

---

## 追試（Guerrer）の顛末

### ⚠️ 本セッションでは調査**未実施**

Gabriel Guerrer による事前登録追試（OSF, "Consciousness-related interactions in a double-slit optical system", 2018–2021）は、
**本領域における最も重要な独立追試候補**であり、タスクでも「Guerrer の最終的な評価を必ず引用」と指示されていた。

しかし **WebSearch 予算がこの調査に着手する直前に枯渇し、OSF へのWebFetchもegress拒否されたため、一件も確認できなかった。**

**したがって本項目は【確認できず】とする。**

以下は「事実」ではなく **再調査時に確認すべき論点リスト**である（内容の真偽は本レポートでは一切主張しない）:

1. Guerrer の OSF プロジェクト／プレレジストレーションの登録ID・登録日・事前登録された仮説と解析計画。
2. 初期パイロット実験で有意所見が報告されたか、その効果量と方向（Radin の予測方向と一致したか）。
3. その後の**大規模な確認実験（confirmatory study）**の結果 — 事前登録された主要仮説が支持されたか否か。
4. **Guerrer 自身による最終的な結論の原文引用**（肯定・否定・保留のいずれか）。
5. Guerrer が Radin の装置・解析パイプラインとどこまで同一だったか（真の独立追試か、方法の継承か）。
6. Guerrer は IONS の資金提供・協力を受けていたか（**受けていた場合、「完全に独立した追試」とは言えない**）。

> ⚠️ この6番の論点は判定上きわめて重要。仮に Guerrer が IONS の支援下・Radin の助言下で実施していた場合、
> ブリーフ Level Ladder の **L3（独立研究者による追試の成功）は満たさない**。

---

## 批判（Tremblay 再解析を中心に）

### 1. Tremblay, N. (2019) — 独立再解析（PLOS ONE）

| 項目 | 値 | 検証状態 |
|---|---|---|
| 論文 | Tremblay, N. "Independent re-analysis of alleged mind-matter interaction in double-slit experimental data" | 【検証済】 |
| 掲載誌 | *PLoS ONE* **14**(2): e0211511 (2019) | 【検証済】 |
| DOI | **10.1371/journal.pone.0211511** | 【検証済】 |
| 対象データ | Radin らが公開した**2年間の実験データセット**。参加者が二重スリット光学装置に対し注意を周期的に向ける／逸らす課題。干渉縞の可視度（fringe visibility）の変化を、参加者の注意状態と相関しないという帰無仮説に対して検定 | 【検証済(抄録レベル)】 |
| 公開データ | OSF リポジトリ `osf.io/ywktp/` に "Data for 'Independent reanalysis of alleged mind-matter interaction in double-slit experimental data'" として存在（Wikiページも存在） | 【書誌のみ確認】中身未確認 |
| 主要な指摘（抄録記載文） | **"The original statistical test contains an erroneous trimming procedure leading to uncontrolled false positives and underestimated p-values."**（元の統計検定には誤ったトリミング手続きが含まれ、制御されない偽陽性と過小評価されたp値を生じている） | 【検証済(抄録レベル)】 |
| 結論の全文 | **確認できず**（全文がegress拒否のため未読） | 【確認できず】 |
| 環境要因の役割 | **確認できず**。タスクの前提（温度・解析選択で説明可能とした）は本セッションでは裏付けが取れていない | 【確認できず】 |

#### ⚠️ 未解決の重大な曖昧性（判定に直結するため必読）

Tremblay 論文には **Correction が出ている**:

| 項目 | 値 | 検証状態 |
|---|---|---|
| Correction | "Correction: Independent re-analysis of alleged mind-matter interaction in double-slit experimental data" | 【検証済】 |
| DOI | **10.1371/journal.pone.0253686** | 【検証済】 |
| 内容（検索結果の記述） | 「**出版後、著者は使用した統計検定に欠陥があること — 用いたトリミング手続きが制御されない偽陽性を導くこと — を知らされた。改訂版が2021年6月11日に再公開された。**」 | 【検証済(注記レベル)】 |

ここで **決定的に重要な曖昧性**がある:

> 上の "the statistical test used" / "The original statistical test" の **"the author" と "original" が誰・どちらを指すのか**が、
> 抄録・注記の文面だけからは**確定できない**。

想定される2つの解釈は、**結論が正反対になる**:

- **解釈A**: 「欠陥のあるトリミング手続き」は **Radin 側の元の解析**にあり、Tremblay がそれを指摘した。
  → Tremblay 2019 は Radin の主要結果を**無効化する強力な批判**となる。
- **解釈B**: 「欠陥のあるトリミング手続き」は **Tremblay 自身の再解析で用いた検定**にあり、指摘を受けて 2021年に改訂再公開した。
  → Tremblay の**批判自体が一度修正を要した**ことになり、批判の強度は改訂版の内容次第となる。

**本セッションでは全文（初版・改訂版・Correction本文）に到達できず、どちらが正しいか判定できない。**
これは Radin 系実験の評価を左右する中心的論点であるため、**推測で断定することはしない【確認できず】**。

→ 再調査時に **改訂版（2021-06-11）の Abstract と Discussion を原文で読み、結論文を逐語引用すること**が必須。

> なお、いずれの解釈でも確実に言えることが1つある:
> **Radin の二重スリットデータは、PLOS ONE という主流の査読誌において独立の第三者による再解析の対象となり、統計手続きをめぐる論争が公開の場で起きた。**
> これ自体は L1〜L2 の水準を超えた「検証可能性のある主張」であることを示している（＝E分類ではない）。

### 2. Frontiers in Psychology の AMP（Advanced Meta-Experimental Protocol）系論文群

本セッションで**存在が確認できた**タイトル群（内容は未確認）:

| 論文 | 検証状態 |
|---|---|
| "**False-Positive Effect in the Radin Double-Slit Experiment on Observer Consciousness as Determined With the Advanced Meta-Experimental Protocol**"（原論文。著者・掲載年・DOI **確認できず**） | 【タイトルのみ／間接確認】 |
| "**Commentary: False-Positive Effect in the Radin Double-Slit Experiment on Observer Consciousness as Determined With the Advanced Meta-Experimental Protocol**" — PMC ID **PMC7174750**（Frontiers 系と推定されるが誌名は**未確認**） | 【書誌のみ確認】 |
| "**Response: Commentary: False-Positive Effect in the Radin Double-Slit Experiment on Observer Consciousness as Determined With the Advanced Meta-Experimental Protocol**"（academia.edu に PDF あり） | 【書誌のみ確認】 |

- タイトルが示す通り、**「Radin の二重スリット実験に偽陽性（false-positive）効果が存在する」と主張する論文が存在し、それに対する Commentary と Response の応酬が公開されている**。
- **AMP（Advanced Meta-Experimental Protocol）の具体的内容、誰が何を主張したか、どちらが Radin 側かは本セッションでは確認できず【確認できず】。**
- **著者名を推測して書くことはしない**（R4）。

### 3. Physics Essays 誌上の Comment

- "Quantum measurements are physical processes. Comment on 'Consciousness and the double-slit interference pattern: Six experiments,' by Dean Radin et al. [Phys. Essays 25, 157 (2012)]"
- 掲載: *Physics Essays* **26**, 15 (2013)。プレプリント **arXiv:1207.0804**。【書誌のみ確認】
- タイトルから読み取れる論点は「**量子測定は物理過程である**」＝ which-path 情報の取得は物理的相互作用を要し、意識の関与を持ち出す必要はない、という理論的反論と推定されるが、**本文未読のため論証内容は確認できず【確認できず】**。

### 4. Baer, W. の議論

- **本セッションでは一件も確認できなかった【確認できず】**（検索予算枯渇）。存在の有無自体、本レポートでは主張しない。

### 5. 一般的批判（方法論上の論点 — 本領域に適用される既知の枠組み）

以下は本領域の**個別論文への言及ではなく**、ブリーフ§7 の品質チェック項目を本実験系に当てはめた**論点整理**である（＝主張ではなく検証すべき仮説）:

| 論点 | 二重スリット実験系での具体的懸念 |
|---|---|
| **温度ドリフト** | 干渉縞の可視度は光学系の熱膨張に極めて敏感。参加者が室内に入る／装置に近づくだけで体温・呼吸により熱勾配が生じ、attention-toward 条件と系統的に交絡しうる。**「注意を向ける」条件が「人が近くにいる」条件と分離されていなければ致命的** |
| **レーザー安定性** | 出力パワー・波長・モードホップの長期ドリフトが spectral ratio に直接影響。セッション内の時系列トレンドと条件の割付順が交絡しうる |
| **振動・音響** | 参加者の存在・発話・移動による機械振動 |
| **電源変動** | 検出器・レーザードライバの電源ノイズ |
| **multiple analysis paths** | spectral ratio の定義、周波数帯の選択、トリミング／外れ値除去、平滑化、統合の重み付け — いずれも研究者の自由度が高い。**Tremblay が問題視した "trimming procedure" はまさにこのカテゴリ** |
| **experimenter degrees of freedom** | 6実験・250セッションという構成は、実験の追加・停止のタイミング（optional stopping）と、どの実験を最終プールに含めるかの選択（selection）の余地を残す |
| **事前登録の不在** | 上記すべての自由度を制約する手段が働いていない |
| **publication bias / file drawer** | IONS 内部での未公表の失敗セッションの有無は外部から検証不能 |

> ただし R11 に従い記す: **上記はいずれも「効果が偽である証拠」ではなく、「効果が真であると結論するには不十分である理由」である。**
> Radin らはコントロールセッション250回（観察者不在、z=0.43）でアーティファクトを検査したと報告しており、
> 少なくとも「純粋な装置ドリフト」への反論は試みられている。
> **ただし観察者不在のコントロールは、「人体の存在に伴う熱・振動」という最も疑わしい交絡を原理的に検出できない**点が、本系の構造的弱点である。

---

## 著者側反論

- **Radin ら本人による Tremblay 2019 への公式な反論論文は、本セッションでは確認できなかった【確認できず】。**
- AMP 系論文に対する "Response: Commentary: ..." が存在することは確認したが、**その著者が Radin 側か批判側かは不明【確認できず】。**
- Radin 本人のブログ（deanradin.blogspot.com）に関連記事が存在することは検索結果で確認したが、
  ブリーフ **R5（ブログは最終根拠にしない）** に従い、内容は本レポートの根拠として採用しない。

---

## 現在の評価

**⚠️ 本セッションの情報だけでは確定的な評価を下せない。** 以下は「確認できた範囲での暫定評価」であり、Guerrer 追試と Tremblay 改訂版の確認後に必ず更新すること。

確認できた事実に基づく暫定的な状況整理:

1. **主張を報告する査読論文は実在する**（Radin et al. 2012, *Physics Essays* 25:157–171）。統計的に有意な結果（z=−4.36, p=6×10⁻⁶）が報告されている。→ **L1・L2 は満たす。**
2. **掲載誌が主流物理学誌ではない。** *Physics Essays* に量子光学・量子基礎の主流コミュニティが追随した形跡は確認できていない。
3. **同誌上で理論的反論（Comment, 2013）を受けている。**
4. **主流査読誌（PLOS ONE）で独立の第三者による再解析が行われ、統計手続き（trimming）に関する論争が発生した。** ただしその決着は本セッションでは確認できていない。
5. **Frontiers 系で「false-positive effect」を主張する論文と、それをめぐる Commentary / Response の応酬が存在する。**
6. **IONS 外部の完全独立な追試の存在は、本セッションでは確認できていない**（Guerrer の独立性を含め未調査）。

### タスク項目4への直接回答

> 「Delorme らによる後続の事前登録研究、および IONS 外部の完全独立な追試が存在するかを明示的に検索」

**→ 検索を実行できなかったため、「存在しない」とも「存在する」とも言えない。**
**本レポートの結論は「完全独立追試の有無は本セッションでは確認できず（調査未実施）」である。**

これは「完全独立追試は存在しない」という**否定的結論ではない**。ブリーフ R11（absence of evidence ≠ evidence of absence）および R4 に従い、未調査を未調査として記録する。

---

## Level 判定・A–E 分類・星評価

### ⚠️ 暫定判定（情報不足を明示した上での判定）

| 項目 | 判定 | 根拠 |
|---|---|---|
| **Level Ladder** | **L2 は確実に到達。L3 は未確認（判定保留）。L4–L6 は未到達** | L1: 論文実在【検証済】。L2: 有意な結果報告【検証済 z=−4.36, p=6×10⁻⁶】。L3: 独立追試の成功は**本セッションで確認できず**（Guerrer の結果と独立性が未調査のため、成功とも失敗とも判定不能）。L4: メタ分析の存在を確認できず。L5: 独立再解析（Tremblay）と false-positive 主張論文が存在し、頑健性は**争われている**段階であり L5 は満たさない。L6: 主流物理学で認められている形跡なし → **L6 は明確に未到達** |
| **A–E 分類** | **C 寄り（暫定）**。ただし D の可能性を排除できない | **E ではない** — 予測が明示的で（spectral ratio が減少する）、公開データがあり、第三者が再解析でき、実際に再解析された。**反証可能性は明確に存在する**。<br>**A・B ではない** — 主流科学の支持も、独立に確立した間接証拠もない。<br>**C（検証可能だが証拠不足）**が現時点で最も妥当。**ただし Tremblay の再解析と AMP 系 false-positive 論文の結論次第では D（現在の証拠では支持されない）へ移動する。**再調査で確定させること |
| **Evidence 星評価** | **★☆☆☆☆（Very Weak）** — 暫定 | 有意な結果を報告する論文は複数あるが、(a) 掲載誌が主流物理学誌でない、(b) 事前登録の証拠がない、(c) 解析自由度が大きく実際に trimming 手続きが争点化している、(d) 環境交絡（特に人体由来の熱・振動）の統制が確認できない、(e) IONS外部の完全独立追試が確認できない。<br>**★★☆☆☆ に上げる条件**: Guerrer の大規模事前登録追試が Radin の予測方向で有意、かつ Guerrer が IONS から独立していること。<br>**☆☆☆☆☆ に下げる条件**: Tremblay 改訂版および AMP 論文が Radin の主結果をアーティファクトとして説明し、Guerrer の確認実験が帰無を支持していること |

> **判定の性格について**: ★1 という低評価は、本セッションで確認**できなかった**ことをもって下げたのではなく、
> **確認できた範囲**（掲載誌、事前登録の証拠不在、主流誌での再解析論争の存在、L6未到達）だけで既に正当化される水準である。
> 一方、★を上下させる決定的情報（Guerrer, Tremblay改訂版）は未取得のため、**この星評価は暫定である。**

---

## 確認できなかった事項（再調査必須リスト）

1. **Radin et al. 2012 / 2013 / 2016 の DOI**（全て未確認。捏造を避けるため空欄とした）
2. **Radin 2012 の effect size・CI・盲検化手続き・環境統制の詳細**（全文未読）
3. **Radin 2013（Physics Essays 26:553）の内容・N・結果**
4. **Radin, Michel & Delorme 2016（Physics Essays 29:14）の存在の独自確認と内容**（タスク指示の書誌を転記しただけで裏取りできていない）
5. **Radin et al. 2015 / 2019 の追加実験の有無と内容**
6. ***Physics Essays* のインパクトファクター・編集方針・索引収録状況・主流物理学での位置づけ**（タスクで明示要求されたが未達）
7. **Guerrer の事前登録追試の全て** — 登録ID、仮説、初回結果、大規模確認実験の結果、**著者自身の最終評価の逐語引用**、IONS からの独立性
8. **Tremblay 2019 の初版と 2021改訂版の差分、および "erroneous trimming procedure" が Radin 側と Tremblay 側のどちらの手続きを指すのか**（判定に直結する最重要未解決点）
9. **Tremblay の結論文の逐語引用**、環境要因・温度が結論で果たした役割
10. **AMP（Advanced Meta-Experimental Protocol）論文の著者・掲載誌・年・DOI・主張内容**、Commentary と Response それぞれの立場
11. **Physics Essays 26, 15 (2013) の Comment 論文の著者名と論証内容**
12. **Baer, W. の議論の存否と内容**
13. **Radin ら本人による Tremblay への反論の存否**
14. **Delorme らによる後続の事前登録研究の存否**
15. **IONS 外部の完全独立な追試の存否**
16. **メタ分析の存否**

---

## 再調査のための作業指示

ネットワーク制約が解除された環境で、以下を優先順に実行すること:

**優先度1（判定を左右する）**
- `osf.io` で Guerrer, Gabriel の二重スリットプロジェクトを検索 → 事前登録文書・最終レポートの結論を**逐語引用**
- Tremblay 2019 の **2021-06-11 改訂版**を PLOS ONE から取得 → Abstract と Conclusion を逐語引用し、"trimming" の帰属を確定
- Correction (10.1371/journal.pone.0253686) 本文を取得

**優先度2**
- Frontiers in Psychology で "Advanced Meta-Experimental Protocol" を検索 → 原論文・Commentary・Response の三点セットを特定（著者・年・DOI）
- arXiv:1207.0804 を取得 → Comment の著者名と論証を確定
- Physics Essays 各論文の DOI を Crossref で確定

**優先度3**
- Physics Essays の JCR/Scopus 収録状況・IF、編集委員会構成
- Google Scholar で Radin 2012 の被引用文献を精査し、IONS 外部の追試・批判を網羅
- "Baer" + double-slit + consciousness を検索

---

## CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"Consciousness and the double-slit interference pattern: Six experiments",2012,"Radin D, Michel L, Galdamez K, Wendland P, Rickenbach R, Delorme A","Double-slit + consciousness (D8)","人間が二重スリット装置に注意を向けると干渉縞のspectral ratioが減少する（意識が波動関数収縮に関与）","Laboratory optical experiment; 6 experiments pooled","137 participants / 250 test sessions + 250 no-observer control sessions","確認できず（抄録はzとpのみ報告）","6e-06 (z=-4.36); control sessions z=0.43 p=0.67","確認できず","確認できず（証拠なし＝おそらく非事前登録）","Yes (Physics Essays; 主流物理学誌ではない。IF/索引収録は確認できず)","著者ら自身による同系列の後続研究あり (Physics Essays 2013, 2016)","確認できず（Guerrer事前登録追試を本セッションでは調査できず。IONS外部の完全独立追試は未確認）","確認できず","Claimed Yes（著者側）","環境交絡（人体由来の熱ドリフト・振動）、レーザー/検出器の長期ドリフト、解析自由度（trimming・周波数帯選択）、multiple analysis paths、事前登録の不在、optional stopping","★☆☆☆☆ (Very Weak, 暫定)","確認できず","確認できず","掲載誌上でComment (Phys. Essays 26,15 (2013); arXiv:1207.0804) を受けている。PLOS ONEで独立再解析 (Tremblay 2019) の対象。Frontiers系で'false-positive effect'を主張する論文とCommentary/Responseの応酬あり。★評価は暫定"
"Psychophysical interactions with a double-slit interference pattern",2013,"Radin D, Michel L, Johnston J, Delorme A","Double-slit + consciousness (D8)","同上（意識・意図による干渉パターンの変調）","Laboratory optical experiment","確認できず","確認できず","確認できず","確認できず","確認できず","Yes (Physics Essays 26:553)","著者内追試","確認できず","確認できず","Claimed Yes（著者側）","同上","確認できず（内容未読）","確認できず","確認できず","書誌のみ確認。内容は本セッションで未読"
"Psychophysical modulation of fringe visibility in a distant double-slit optical system",2016,"Radin D, Michel L, Delorme A","Double-slit + consciousness (D8)","遠隔地からの意識的注意が干渉縞の可視度を変調する","Laboratory optical experiment (distant/remote observers)","確認できず","確認できず","確認できず","確認できず","確認できず","Yes (Physics Essays 29:14)","著者内追試","確認できず","確認できず","Claimed Yes（著者側）","同上＋遠隔条件に伴う追加の統制課題","確認できず（内容未読）","確認できず","確認できず","タスク指示の書誌を転記。本セッションでは独自の書誌確認が取れておらず要検証"
"Independent re-analysis of alleged mind-matter interaction in double-slit experimental data",2019,"Tremblay N","Double-slit + consciousness (D8) / 再解析","Radinの二重スリットデータの独立再解析。統計手続き（trimming）に起因する制御されない偽陽性と過小評価されたp値を指摘","Independent re-analysis of published dataset","Radinの2年間データセット（セッション数は確認できず）","確認できず","確認できず","確認できず","N/A（再解析）","Yes (PLoS ONE 14(2):e0211511)","N/A","N/A（本論文自体が独立第三者による再解析）","確認できず","No（主張に否定的と推定されるが結論全文は確認できず）","統計解析上のtrimming手続きによる偽陽性","N/A（批判文献）","10.1371/journal.pone.0211511","確認できず（journals.plos.orgはegress拒否）","⚠️Correction (10.1371/journal.pone.0253686) により2021-06-11に改訂版を再公開。'erroneous trimming procedure'がRadin側の手続きを指すのかTremblay自身の検定を指すのか本セッションでは確定できず。データはOSF osf.io/ywktp/ に公開。判定に直結する最重要未解決点"
"Quantum measurements are physical processes (Comment on Radin et al. 2012)",2013,"確認できず（ADS bibcode 2013PhyEs..26...15D — 第一著者姓はDで始まる。推測での記載はしない）","Double-slit + consciousness (D8) / 理論的反論","量子測定は物理過程であり、which-path情報の取得に意識を持ち出す必要はない（タイトルからの推定）","Theoretical comment","N/A","N/A","N/A","N/A","N/A","Yes (Physics Essays 26:15)","N/A","N/A","N/A","No","測定の物理的記述で十分","N/A（批判文献）","確認できず","arXiv:1207.0804","本文未読。著者名は捏造を避けるため空欄"
"False-Positive Effect in the Radin Double-Slit Experiment ... Advanced Meta-Experimental Protocol (AMP)",確認できず,"確認できず（推測での記載はしない）","Double-slit + consciousness (D8) / 批判","Radinの二重スリット実験にはfalse-positive効果が存在する（タイトルからの推定）","Meta-experimental protocol analysis","確認できず","確認できず","確認できず","確認できず","確認できず","Yes（Frontiers系と推定、誌名は確認できず。PMC7174750はCommentary）","N/A","N/A","N/A","No","偽陽性","N/A（批判文献）","確認できず","確認できず","原論文・Commentary (PMC7174750)・Response の三点が存在することのみ確認。著者・年・DOI・内容すべて未確認"
```

> **CSV 統合時の注意**: 上記の "確認できず" は**空欄化せずそのまま残すこと**。空欄にすると「該当なし」と誤読され、
> ブリーフ R11（absence of evidence ≠ evidence of absence）に反する。

---

## Red Team セルフチェック（ブリーフ§11）

- [x] 肯定側に偏っていないか → 偏っていない。ただし**否定側の証拠（Guerrer・Tremblay結論）も取得できていない**ため、両側とも不完全
- [x] 否定側に偏っていないか → ★1という低評価を付けたが、その根拠は「確認できた事実」（L6未到達・事前登録の証拠不在・主流誌での争点化）に限定した。未調査項目を否定の根拠にはしていない
- [x] cherry picking していないか → 検索できた範囲は全て記載。意図的な取捨はしていない
- [x] absence of evidence と evidence of absence の混同 → 「完全独立追試は存在しない」とは**書いていない**。「確認できず（調査未実施）」と明記した
- [x] correlation と causation の混同 → 該当箇所なし
- [x] statistical significance と実用的 effect size の混同 → p=6×10⁻⁶ が有意であることと効果が実在・実用的であることを区別。effect size は未確認と明記
- [x] 量子力学用語の誤用 → 「意識が収縮を起こす」は Radin らの**主張として**記述し、確立事実として記述していない
- [x] 心理学と物理学の因果を飛躍していないか → 飛躍していない
- [x] replication failure を無視していないか → **無視していないが、追試結果自体を取得できていない**のが本レポート最大の欠落
- [x] メタ分析の publication bias を確認したか → メタ分析の存否自体が確認できず
- [ ] **原論文確認** → ❌ **未達成。全文一件も読めていない。本レポートは未完了。**
