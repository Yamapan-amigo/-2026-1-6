# A02 / D2: Law of Attraction・Manifestation の実証文献

担当ドメイン: D2（Law of Attraction / manifestation）
作成日: 2026-08-28
準拠: `research/00_RESEARCH_BRIEF.md`（R1–R11, Level L1–L6, A–E分類, 星評価, 研究別必須記録項目）

---

## 0. 調査条件と検証レベルの制約（最初に読むこと）

本セッションでは **WebFetch が組織のegressポリシーによって全面ブロック**されていた。実際にブロックを確認したドメイン:

`journals.sagepub.com` / `api.crossref.org` / `pubmed.ncbi.nlm.nih.gov` / `pmc.ncbi.nlm.nih.gov` / `www.ncbi.nlm.nih.gov` / `doi.org` / `api.semanticscholar.org` / `www.ebi.ac.uk`（Europe PMC）/ `osf.io` / `www.bps.org.uk`

curl も同様（`CONNECT tunnel failed, response 403`）。したがって **R6（原論文・出版社ページまで確認）を完全には満たせていない**。本レポートでは各項目に以下の検証タグを付す:

| タグ | 意味 |
|------|------|
| **[V-A]** | 複数の独立した検索結果でDOI/PMID/巻号頁が一致。書誌情報の信頼度 高 |
| **[V-B]** | 検索結果で確認できたが、単一情報源または一部フィールド未確認 |
| **[V-C]** | 二次情報（大学プレスリリース、学会Digest、報道）由来。原論文本文で未確認 |
| **[未確認]** | 確認できず。R4に従い数値・DOI・著者を推測で補わない |

**Phase 2 への申し送り**: 本ドメインの中核研究（Dixon et al.）は原論文PDFの直接確認が必須。egress許可後に再検証すること。

---

## 1. 概要

### 1.1 このドメインの結論（先出し）

1. **LoA/manifestation は「実証文献が極端に少ない」領域ではなくなった。** ただし存在する査読研究のほぼ全ては「**LoA を信じている人はどういう人か / どういう結果と相関するか**」を調べた**信念研究**であり、「**LoA が効くか**」を検証した介入研究ではない。
2. 最も質の高い実証研究（Dixon, Hornsey & Hartley, PSPB）の結論は肯定的ではなく、**「manifestation 信念保持者は自分が成功していると"感じている"が、客観的成功指標（収入・学歴）では優れておらず、破産・詐欺被害・高リスク投資のリスクが高い」**という方向である。
3. **LoA の物理的主張（願望が宇宙・量子場に作用して外的事象を変える）を直接検証した査読研究は、本調査の範囲では確認できなかった。** ただしこれは R11 に従い「反証された」ではなく「**直接検証の試み自体がほぼ存在しない**」と記述すべき状態である（関連する間接的検証は D5–D9 が担当する micro-PK/RNG 系）。
4. LoA 商業言説の量子力学援用は、**物理学の用語を比喩でなく因果主張として使っている点**で誤りであり、これは物理学側で個別に反証する以前に「**検証可能な形になっていない**」（分類 E に該当する部分が大きい）。

### 1.2 R10 に基づく必須の切り分け

本レポートは以下を**構造的に分離**する。混同は本調査全体の致命的欠陥になる。

| | 主張の型 | 検証されているか |
|---|---|---|
| **経路P（心理学的経路）** | 「LoA/manifestation を信じることが、注意・期待・動機・意思決定・行動を変え、結果として観測される成果が変わる」 | **検証されている。**（第3章）ただし効果の方向は一様に正ではなく、**負の効果も相当量ある** |
| **経路Q（物理的主張）** | 「思考・願望そのものが、本人の行動を介さずに宇宙／量子場／振動を通じて外的物理現実を変える」 | **直接検証した査読研究は確認できず**（第4章） |

**重要**: 第3章で報告される「相関がある」は、経路Qの証拠には一切ならない。Dixon et al. の知見は「LoA信念が破産と相関する」という**経路Pの負の証拠**であり、経路Qとは無関係である。

### 1.3 用語の混線に関する注意（発見された落とし穴）

- 心理学には**まったく別の**「law of attraction」がある。Byrne & Nelson (1965) 以来の **similarity–attraction paradigm（対人魅力の類似性法則）** である。検索で頻出した "A developmental investigation of the law of attraction" はこちら側の文献であり、**New Thought の LoA とは無関係**。[V-B] 文献統合時に混入させないこと。
- "manifestation" も精神医学用語（症状の発現）として大量にヒットする。検索ノイズ源。

---

## 2. 実証研究一覧（表）

### 2.1 中核研究（LoA/manifestation を直接扱った査読研究）

| # | 著者 | 年 | Journal | DOI / ID | 査読 | N | デザイン | effect size | p | CI | prereg | replication | independent rep. | meta-analysis | 主な批判 | 現在の評価 | 検証 |
|---|------|----|---------|----------|------|---|----------|-------------|---|----|--------|-------------|------------------|---------------|----------|------------|------|
| **S1** | Dixon, L. J.; Hornsey, M. J.; Hartley, N. | online 2023 / 誌上 2025 | *Personality and Social Psychology Bulletin* 51(1): 49–65 | 10.1177/01461672231181162 / PMID 37421301 / PMC11616226 | 有 | 全3研究 合計 **1,023**（Study1 = 310, Study2 = 382 [V-C]、Study3 = **未確認**） | 横断相関 + 尺度開発(EFA/CFA) + シナリオ課題（**RCT ではない**） | 破産 **OR ≈ 1.42**, 点双列 **r ≈ .13** [V-C]／詐欺被害 **OR ≈ 1.28** [V-C]／α: Personal Power .93, Cosmic Collaboration .94, 全体 .95 [V-C] | **未確認**（有意との記述のみ） | **未確認** | **未確認** | 著者らによる Study2→Study3 の内部追試あり [V-C] | **独立追試は確認できず** | **なし** | 全て自己報告・横断のため因果不明／サンプルはオンラインパネル中心／破産→信念の逆因果や第三変数（低所得・衝動性）を除外できない／効果量は小（r≈.13） | LoA/manifestation 研究で**現時点の標準的参照点**。ただし「LoAは効かない」の証明ではなく「信念保持者は主観的成功感が高いが客観的成功は高くなく金融リスクが高い」という相関的知見 | [V-A]（書誌）/ [V-C]（統計値） |
| **S2** | Dixon, L. J. ほか（著者順**未確認**、Hornsey, Hartley, Chapman, Brienza を含む可能性） | 2023 | *Journal of Consumer Affairs* | 10.1111/joca.12526 | 有 | 2波調査 **1,503** [V-C] | 縦断（2波）相関 | **未確認** | **未確認** | **未確認** | **未確認** | **未確認** | **未確認** | なし | 相関的、自己報告 | MLM への魅力が **thought–action fusion（思考だけで現実が作られるという信念）** と有意に関連。LoA的信念の**行動的帰結**を示す間接証拠 | [V-B] |
| **S3** | 著者**未確認**（Dixon/Hornsey系と推定） "Manifesting Success: The Role of Magical Thinking in Attraction to Multi-Level Marketing Business Opportunities" | 2025? | **掲載誌 未確認** | **DOI 未確認** | **未確認** | **未確認** | **未確認** | — | — | — | — | — | — | — | — | ResearchGate 上のレコード(ID 389255399)としてのみ確認。**査読誌掲載を確認できていないため、証拠として採用しない** | [未確認] |
| **S4** | Mehra, A.; Chakravarty, R. | 2024 | *Asian Journal of Psychiatry* 100: 104155 | 10.1016/j.ajp.2024.104155 / PMID 39083953 | 有（**Letter形式**） | **データなし** | 論説・臨床的コメンタリー | — | — | — | — | — | — | — | 一次データを一切含まない。臨床的懸念の提示に留まる | 「LoA が精神疾患の病因であるという科学的データは現時点で存在しない」と**著者自身が明記**。LoA を病理化する主張にも証拠がないことを示す点で重要 | [V-A]（書誌）/ [V-B]（内容） |
| **S5** | Leser, S. M.; Thoma, M. V. | 2026 | *Current Psychology* 45: 789 | 10.1007/s12144-026-09315-y | 有 | ヒト被験者なし | 探索的スコーピング／ナラティブレビュー | — | — | — | 該当なし | — | — | **メタ分析ではない** | ナラティブレビューであり系統的統合・publication bias 評価を伴わない | manifestation の「知覚された有効性」を説明する心理学的機構と、信念が不適応化する経路を整理。**この領域に定量的メタ分析が存在しないことを裏書きする** | [V-B] |

### 2.2 周辺研究（LoA そのものではないが、経路Pの評価に不可欠）

> 注: Oettingen 系（positive fantasy）の詳細分析は **D11/D10 担当**。ここでは D2 の判定に必要な範囲のみ記載する。

| # | 著者 | 年 | Journal | DOI | 査読 | N | デザイン | 主要知見 | 検証 |
|---|------|----|---------|-----|------|---|----------|----------|------|
| **S6** | Wood, J. V.; Perunovic, W. Q. E.; Lee, J. W. | 2009 | *Psychological Science* 20(7): 860–866 | 10.1111/j.1467-9280.2009.02370.x / PMID 19493324 | 有 | **未確認**（複数実験） | 実験（ランダム割付あり） | ポジティブ自己宣言（"I'm a lovable person"）の反復は、**自尊心が低い者では気分・自己評価をむしろ悪化させた**。高自尊心者ではわずかに改善。LoA/アファメーション実践の**条件依存的な逆効果**の直接的実験証拠 | [V-A]（書誌）/ [V-B]（数値未確認） |
| **S7** | Kappes, H. B.; Oettingen, G.; Mayer, D. | 2012 | *European Journal of Social Psychology* | 10.1002/ejsp.838 | 有 | **未確認** | 縦断・相関 | 恵まれない環境の学生において、**ポジティブな未来空想は欠席増加・成績低下を予測**した | [V-B] |
| **S8** | Kappes, H. B.; Oettingen, G. | 2011 | *Journal of Experimental Social Psychology*（誌名 [V-C]） | **DOI 未確認** | 有 | 4実験 | 実験 | ポジティブ空想の直後に**収縮期血圧が低下**（エネルギー動員の代理指標）し、主観的活力も低下。**「強くイメージすると努力が減る」**方向の機構的証拠 | [V-C] |
| **S9** | Oettingen, G. | 2016 | *Social and Personality Psychology Compass* | 10.1111/spc3.12271 | 有 | レビュー | 理論レビュー | mental contrasting は、空想を「拘束力のある目標」へ変換しうる。**空想単独は効果を減じ、障害の対比が必要** | [V-B] |
| **S10** | Coyne, J. C.; Tennen, H. | 2010 | *Annals of Behavioral Medicine* 39(1): 16–26 | 10.1007/s12160-009-9154-z / PMID 20146038 | 有 | レビュー／批判 | 方法論批判 | 「ポジティブ思考ががんの経過を変える」系の主張を **bad science / exaggerated claims / unproven medicine** と結論。LoA の健康主張に対する主流学術側の最強の批判 | [V-A] |
| **S11** | Coyne, J. C.; Tennen, H.（第三著者 **未確認**） | 2010 | *Annals of Behavioral Medicine* 39(1): 35–42 | 10.1007/s12160-010-9157-9 / PMID 20186581 | 有 | レビュー | 方法論批判 | "A story line resistant to evidence"。証拠に抵抗する物語構造としてのポジティブ思考言説 | [V-B] |
| **S12** | Aspinwall, L. G.; Tedeschi, R. G. | 2010 | *Annals of Behavioral Medicine* 39(1)（頁 未確認） | **DOI 未確認** | 有 | 反論論文 | 反論 | S10 への反論。「ポジティブ思考が病気を治すと主張した研究者はいない」「がん死亡率のみに焦点を絞るのは不当」「楽観性は他疾患の健康アウトカムと関連する累積的証拠がある」 | [V-B] |

### 2.3 採用しなかった／採用に注意を要する文献

| 文献 | 除外・注意理由 |
|------|----------------|
| "A developmental investigation of the law of attraction" | **別概念**（対人魅力の類似性法則）。New Thought の LoA と無関係。R5/混同回避のため除外 |
| "The Law of Attraction: Positive Thinking and Level of Gratitude towards Happiness"（ResearchGate 経由） | 掲載誌・査読状況・DOI **未確認**。低インパクト誌の可能性。**採用せず** |
| ijsate.com, academicinspired.com, psychopediajournals.com, jmsrr.com, jurnal.uns.ac.id 等でヒットした LoA 論文群 | いずれも掲載誌の査読水準を確認できず。**predatory/低品質誌のリスクが高い**。R5に従い最終根拠にしない。ただし「LoAを肯定的に扱う論文は主に低審査誌に集中している」という**分布そのものが所見**である |
| Rhonda Byrne 本人の著作（*The Secret*, *The Power*） | R3 に準じ、**科学的証拠として扱わない**。第5章では「主張の一次資料」としてのみ引用 |
| Psychology Today, phys.org, psypost, BPS Research Digest, UQ プレスリリース | R5 により**発見の手掛かりのみ**。数値の一部はこれら由来のため [V-C] とした |

---

## 3. 心理学的経路（経路P）の証拠

**問い**: 「LoA/manifestation を信じること」は、本人の注意・期待・意思決定・行動を介して、観測される結果を変えるか。

### 3.1 確立していること

**(a) 信念は測定可能な構成概念として成立する。** Dixon et al. (S1) は 11項目・2因子の Manifestation Scale を開発。因子は **Personal Power**（ポジティブ思考・視覚化・象徴的行動によって自力で成功を引き寄せられるという信念）と **Cosmic Collaboration**（超自然的・宇宙的な力と協働して成功を引き寄せるという信念）。信頼性係数はいずれも高い（α = .93 / .94 / 全体 .95）[V-C]。米国サンプルの**3分の1以上が manifestation 信念を支持**した [V-C]。
→ **この2因子構造自体が R10 の切り分けと対応している点は重要である。** Personal Power は経路P（心理学的に検証可能）、Cosmic Collaboration は経路Q（物理的・超自然的主張）に対応する。両者が同一尺度内で高相関する（高次因子が成立する）という事実は、**実践者の中で経路Pと経路Qが分離されていない**ことを意味する。

**(b) 信念は主観的成功感と相関する。** 高得点者は自分をより成功していると認識し、成功への願望が強く、将来の成功可能性を高く見積もる [V-C]。

**(c) しかし客観的成功指標とは相関しない。** Study 1 において manifestation 信念は**収入・学歴と有意な関連を示さなかった** [V-C]。これらを客観的成功の代理指標とする限り、**「manifester は実際には成功していないが、成功していると感じている」**。

**(d) 信念は測定可能な負の帰結と相関する。** [V-C]
- 破産経験: **OR ≈ 1.42**（点双列 r ≈ .13）
- 詐欺被害経験: **OR ≈ 1.28**
- 暗号資産保有（伝統的株式に対して）が多い
- 「早く金持ちになれる」という信念が強い
- 実現困難な水準の成功を「より短期間で達成できる」と見積もる

**(e) 関連信念は高リスク商機への魅力を予測する。** MLM への魅力は **thought–action fusion**（思考のみが現実を作るという信念）、スピリチュアリティ、直観優位の意思決定スタイルと関連した（N = 1,503, 2波）[V-C] (S2)。

**(f) 「ポジティブ思考」の単純適用には実証済みの逆効果がある。**
- 低自尊心者へのアファメーション反復は**気分を悪化させる**（S6, ランダム割付実験）。
- ポジティブな未来空想は努力とエネルギー動員を**減らし**（S8）、学業成績を**低下**させる方向に予測する（S7）。
- LoA/manifestation の中核実践（アファメーション、望む未来の鮮明な視覚化）は、**このOettingen系の知見が「効果を減じる」と特定した操作そのものである**。これは D2 における最も重要な理論的接続点であり、D11 と統合すべき。

### 3.2 確立していないこと（経路Pの中でも）

- **因果方向が不明。** S1 は全て横断・自己報告。「manifestation 信念 → 破産」も「破産 → 救済的信念の採用」も、また「衝動性・低金融リテラシー・経済的困窮という第三変数が両方を生む」も同等に整合する。**correlation ≠ causation（R11）**。
- **manifestation 実践の効果を検証したランダム化比較試験は確認できなかった。** LoA を独立変数として操作した介入RCTは本調査の範囲で見つからなかった。
- **効果量は小さい。** r ≈ .13 は分散説明率 1.7% 程度。**統計的有意 ≠ 実用的効果量（R11）**。
- **preregistration の有無、CI、正確なp値は原論文未確認のため不明。**
- **独立追試（independent replication）が確認できない。** Manifestation Scale の他国語版検証・独立サンプルでのCFA・予測妥当性の追試は確認できなかった。S1 は**単一研究チームの単一論文**である。
- **定量的メタ分析は存在しない。** S5 がナラティブレビューに留まることが、この不在を裏書きする。

### 3.3 経路Pの Level 判定

| 主張 | Level | 根拠 |
|------|-------|------|
| manifestation 信念は測定可能で、主観的成功感と正に相関する | **L2**（有意な結果が報告されている） | 独立追試もメタ分析も未確認のため L3 に届かない |
| manifestation 信念は破産・高リスク投資と正に相関する | **L2** | 同上。効果量小、単一チーム |
| manifestation 信念は客観的成功（収入・学歴）を高めない | **L2**（帰無結果の報告） | R11: 帰無結果は「効果がない証明」ではない。検出力未確認 |
| ポジティブ空想／アファメーションの単純適用は条件により逆効果 | **L3〜L4**（Oettingen系・Wood系で複数研究、実験デザイン、機構仮説あり） | 詳細判定は D10/D11 に委ねる |
| 「LoAを実践すると成果が上がる」 | **L1未満**（該当する介入RCTが確認できない） | 主張を検証した研究自体が確認できない |

---

## 4. 物理的主張（経路Q）の証拠

**問い**: 「願望・思考が、本人の行動を介さずに、宇宙／量子場／振動を通じて外的物理現実に作用する」という LoA の中核的形而上学的主張を、実証的に検証した査読研究は存在するか。

### 4.1 結論

> **LoA/manifestation の物理的主張を、その枠組みのまま直接検証した査読研究は、本調査の範囲では確認できなかった。**

具体的に、以下のいずれのタイプの査読研究も確認できなかった:

1. 「manifestation を実践する群」と対照群の間で、**参加者の行動から独立した外的事象**（宝くじ当選、無作為な物理事象、第三者の独立した意思決定など）の分布が異なるかを検定した研究
2. 「望む対象への集中」が**物理的測定器の出力**を変えるかを、LoA の理論枠組みで検定した研究
3. LoA が主張する「思考の周波数／振動」を**物理量として測定**しようとした研究
4. *The Secret* に記述された手順を**プロトコル化して事前登録し**、客観的アウトカムで検定した研究

### 4.2 この空白の解釈（R11 の厳格な適用）

**「直接検証した査読研究が存在しない」は、以下のいずれをも意味しない:**
- ❌ 主張が反証された
- ❌ 主張が偽であることが証明された

**正しくは以下を意味する:**
- ✅ **absence of evidence** の状態である（evidence of absence ではない）
- ✅ ただし、経路Qは**35年以上（New Thought まで遡れば1世紀以上）、数千万部規模の商業的流布があった**にもかかわらず、その提唱者側からも懐疑側からも**直接的な検証が試みられていない**。これは通常の「未検証の新規仮説」とは質的に異なる。
- ✅ 検証が試みられない主因は、**主張が検証可能な形式で述べられていない**ことにある（第5章・第6章参照）。

### 4.3 経路Qに「最も近い」実証領域（ただし D2 の管轄外）

LoA の物理的主張と表面的に重なる仮説を、**LoA の枠組みではなく実験心理物理学の枠組みで**検証した文献群は存在する:

| 領域 | 担当 | D2 からの注記 |
|------|------|---------------|
| micro-PK / RNG・REG 実験 | **D5, D6, D7** | 「意図が乱数発生器の出力に影響する」は経路Qの最も検証可能な操作化。**ただし LoA 文献はこれらを自らの証拠として体系的に引用していない**。PEAR の効果量（報告値で 10⁻⁴ オーダー）が真であったとしても、「思えば車が手に入る」を支持しない点は最終章で明示すべき |
| 二重スリット＋意識 | **D8** | 同上 |
| Ganzfeld / presentiment / precognition | **D9** | 同上 |

**D2 としての判定**: LoA の商業言説は、これら実験文献の**効果量スケールを一切参照せずに**「宇宙が願いを叶える」という日常スケールの主張を行っている。仮に D5–D9 で微小効果が確認されたとしても、それは LoA の主張を支持しない。**この「スケールの断絶」は最終報告の中心論点にすべきである。**

### 4.4 経路Qの Level / A–E 判定

| 主張 | Level | A–E | 星 |
|------|-------|-----|-----|
| 思考・願望が本人の行動を介さず外的物理現実を変える（LoA 版） | **L1 未満**（LoA枠組みでの査読研究を確認できず） | **E**（現状の定式化では反証可能性を欠く）／操作化すれば **C**、既存の関連実験証拠を加味すると **D** 寄り | **☆☆☆☆☆ Unsupported** |
| 思考が「振動／周波数」として物理的に放射される | **L1 未満** | **E**（物理量として定義されていない） | **☆☆☆☆☆** |
| 量子力学が LoA を裏付ける | **L1 未満** | **D**（既知の物理と矛盾する） | **☆☆☆☆☆** |

---

## 5. 量子力学用語の誤用の実例

> R5 に従い、以下の引用は「主張の一次資料」としてのみ扱い、科学的証拠として扱わない。詳細な物理学的分析は **D3・D4 担当**。

### 5.1 具体的な誤用例（書名・主張つき）

| # | 出典 | 主張の内容 | 誤用されている物理概念 | 検証 |
|---|------|-----------|----------------------|------|
| **M1** | **Rhonda Byrne, *The Secret* (2006)**（同趣旨が *The Power* にも所収） | 「引き寄せの法則は創造の法則である。**量子物理学者は、宇宙全体が思考から生まれたと語っている**」（"The law of attraction is the law of creation. Quantum physicists tell us that the entire Universe emerged from thought!"） | 宇宙論・場の量子論を、実在しない「量子物理学者のコンセンサス」として引用。**そのような主張をする主流量子物理学は存在しない** | [V-B]（引用文言は複数の引用集で一致。ただし**頁番号は 194 / 54 と情報源間で食い違っており、確定できず**） |
| **M2** | ***The Secret* 全体の中核メタファー** | 「思考は磁気を帯びており、周波数を持つ」「人間は送信塔である」（"Thoughts are magnetic, and thoughts have a frequency" / "You are a human transmission tower"） | 電磁波・共鳴。思考を電磁放射として扱うが、**放射強度・周波数帯・受信機構のいずれも定義されない**。脳の電磁活動は測定可能だが、その強度は数cm離れれば環境ノイズに埋没する | [V-C]（広く流通する引用。**原典頁未確認**） |
| **M3** | **Esther & Jerry Hicks（Abraham 系）, *The Law of Attraction: The Basics of the Teachings of Abraham*** | 参加者は思考を集中させて「振動（vibration）」を生成し、それに宇宙が応答して自らの現実を創造する | 「振動」を物理量として使うが、周波数・振幅・媒質のいずれも未定義。**Abraham-Hicks は string theory について問われた際、それが何かを説明できなかったと報告されている** | [V-C]（Skeptical Inquirer 2023 等の批判記事経由。**原典未確認**） |
| **M4** | **Joe Dispenza, *Breaking the Habit of Being Yourself* 等** | 瞑想により「量子場（quantum field）」に接続し、望む現実を物質化・治癒できる | 場の量子論の「場」を、意図が働きかけられる媒質として扱う。批判側は「Dispenza の概念はいずれも量子場・量子論と最も遠い関係すら持たない」と評価。**Dispenza は神経科学者ではなくカイロプラクター** | [V-C]（Edzard Ernst のブログ等。**査読された批判論文は確認できず**） |
| **M5** | **Deepak Chopra, *Quantum Healing* (1989)** | 意識が量子レベルで身体を治癒しうる | 「エネルギー場」「量子スープ」等の語を物理的実体として使用。物理学者 Chad Orzel は "utter gibberish" と評価。1998年に**Ig Nobel 物理学賞**を受賞（「量子物理学を人生・自由・経済的幸福の追求に適用する独自の解釈」に対して） | [V-B] |

### 5.2 物理学的にどこが誤りか（1段落・概要のみ／詳細は D3・D4）

これらの主張に共通する誤りは、**量子力学の「観測（measurement）」を「意識ある人間が見ること」と読み替え、その上で「観測者が結果を選べる」へ飛躍する**点にある。標準的な量子力学において measurement とは、系が巨視的自由度（測定装置・環境）と相互作用して重ね合わせのコヒーレンスが失われる物理過程（デコヒーレンス）であり、その過程に観測者の意識・願望・感情が入る余地はなく、**装置がそれを見る人間なしに動作しても結果は同じである**（R9）。さらに決定的なのは、量子力学は**個々の測定結果を選べないことを積極的に主張する**理論だという点である。Born 則が与えるのは確率分布のみで、非局所的相関を利用しても情報を送れない（no-communication theorem）ため、「意図によって望む結果の確率を上げる」は理論の構造そのものと矛盾する。加えて、脳のような温かく湿った巨視的環境ではデコヒーレンス時間が極めて短く、思考と外部事象を結ぶ巨視的な量子コヒーレンスは維持されない。「思考の周波数」に至っては、周波数・振幅・媒質・結合定数のいずれも定義されておらず、**誤りである以前に検証可能な物理的主張の体裁を成していない**（分類 E）。したがって LoA の量子的裏付けは、量子力学と「矛盾する」と言うより、**量子力学の語彙を借りた比喩を因果主張として提示している**と記述するのが正確である。

---

## 6. Level 判定と A–E 分類（D2 総括）

| # | 主張 | Level | A–E | Evidence | 代表研究 | 判定根拠 |
|---|------|-------|-----|----------|----------|----------|
| **D2-1** | manifestation 信念は測定可能な個人差変数として成立する（11項目2因子） | **L2** | **B** | ★★☆☆☆ | S1 | 単一チーム、独立追試なし |
| **D2-2** | manifestation 信念保持者は**主観的**成功感が高い | **L2** | **B** | ★★☆☆☆ | S1 | 横断相関のみ、因果不明 |
| **D2-3** | manifestation 信念は**客観的**成功（収入・学歴）を高めない | **L2** | **B** | ★★☆☆☆ | S1 | 帰無結果。検出力未確認（R11） |
| **D2-4** | manifestation 信念は破産・詐欺被害・高リスク投資と正に相関する | **L2** | **B** | ★★☆☆☆ | S1, S2 | 効果量小（r≈.13）、逆因果排除不能 |
| **D2-5** | 「LoA を実践すると客観的成果が向上する」 | **L1 未満** | **C** | **☆☆☆☆☆** | 該当研究を確認できず | 検証可能だが介入RCTが存在しない |
| **D2-6** | ポジティブ思考／アファメーションの単純適用は条件により**逆効果** | **L3〜L4** | **A〜B** | ★★★☆☆ | S6, S7, S8, S9 | 実験デザインあり。詳細判定は D10/D11 |
| **D2-7** | 「ポジティブ思考ががんなど疾患の経過を改善する」 | **L2 で停滞・批判あり** | **D** | ★☆☆☆☆ | S10, S11 vs S12 | 主流批判が強い。ただし S12 の反論（楽観性と他疾患アウトカム）は別途評価要 |
| **D2-8** | 「LoA 信念が精神疾患の病因である」（LoA 批判側の主張） | **L1 未満** | **C** | ☆☆☆☆☆ | S4 | S4 著者自身が「科学的データは存在しない」と明記。**懐疑側の過剰主張にも証拠がない**（R2 の逆方向適用） |
| **D2-9** | **願望・思考が本人の行動を介さず外的物理現実を変える（LoA の物理的主張）** | **L1 未満** | **E**（現定式では反証不能）／操作化すれば **C**、関連実験証拠を加味すれば **D** | **☆☆☆☆☆** | **直接検証した査読研究を確認できず** | 第4章参照 |
| **D2-10** | 量子力学が LoA を科学的に裏付ける | **L1 未満** | **D** | **☆☆☆☆☆** | S5 および物理側の一般的評価 | 第5章参照。no-communication theorem・デコヒーレンスと矛盾 |

### 6.1 Steel Man（肯定側の最強の言い分）

D2 の肯定側で**最も擁護可能な立論**は以下である（R2/第10章 Steel Man 手順に従い誠実に構成する）:

> 「manifestation とは、要するに (i) 野心的な目標を設定し、(ii) その目標と整合する行動を取り、(iii) 関連する機会に注意を向けやすくなる、という**自己成就予言の民間的定式化**である。自己成就予言・Pygmalion 効果・目標設定理論・実行意図の効果は主流心理学で十分に確立している。したがって manifestation の実践部分には、科学的に支持された中核が含まれている。」

**この Steel Man に対する評価**: 前半は妥当である。しかし Dixon et al. (S1) 自身がこの反論を先取りしており、**manifestation を通常の positive expectancy から区別するのは「疑似科学的・スピリチュアルな力が過程を助ける」という信念成分（Cosmic Collaboration 因子）である**と論じている。すなわち、Steel Man が擁護しているのは manifestation のうち**経路Pに還元できる部分だけ**であり、その部分は「manifestation」という語を必要としない（目標設定・実行意図・mental contrasting で記述できる）。そして S6–S9 は、**LoA が実際に推奨する具体的手法（アファメーション反復、望む結果の鮮明な視覚化）が、まさに逆効果を生む操作である**ことを示している。したがって Steel Man は「LoA の有用な残余」を救うが、「LoA の固有の主張」は救わない。

### 6.2 Red Team 自己チェック（第11章）

| 項目 | 自己評価 |
|------|---------|
| 肯定側に偏っていないか | 肯定的知見（主観的成功感との正相関、Steel Man 節）を明示的に記載。ただし**肯定側の一次研究がそもそも乏しい**ため、記述が否定寄りに見えるのは**文献の分布を反映した結果**であり、選別によるものではない |
| 否定側に偏っていないか | D2-8 で懐疑側の過剰主張（LoA＝精神疾患病因）にも証拠がないことを明記。S12（Aspinwall & Tedeschi の反論）を S10 と併記 |
| cherry picking | 低品質誌の LoA 肯定論文群を「除外した」ことを 2.3 に明示。**除外の事実自体を所見として報告**した |
| absence ≠ absence of evidence | 第4.2節で明示的に扱った |
| correlation ≠ causation | 3.2 および表内で全ての S1 知見に付記 |
| 有意性 ≠ 効果量 | r ≈ .13（分散1.7%）を明記 |
| 量子用語の誤用 | 第5章で分離して扱い、物理判定は D3/D4 に委譲 |
| 心理→物理の飛躍 | 第3章と第4章を構造的に分離（R10） |
| replication failure の無視 | S1 に独立追試が**存在しない**ことを明記（失敗の無視ではなく、不在の明記） |
| メタ分析の publication bias | **本領域に定量的メタ分析は存在しない**ことを明記 |

---

## 7. 確認できなかった事項（R4 準拠）

### 7.1 書誌・数値レベル

1. **S1（Dixon et al.）の原論文本文を確認できなかった。** 以下は全て未確認: 各Studyの正確なN（Study3）、正確なp値、信頼区間、事前登録の有無、OSF等でのデータ公開の有無、検出力分析、Study3 の実験操作の詳細、除外基準、サンプルの出自（Prolific/MTurk 等）。
2. **S1 の効果量の報告値に情報源間の不一致がある。** ある二次情報は「N=375、破産40%増、暗号資産30%増」と報じ、別の情報源は「OR 1.42（破産）、OR 1.28（詐欺被害）」と報じている。**両者は同一の分析を指すか不明**であり、本レポートでは後者を [V-C] として採用し、前者を注記に留めた。原論文での確認が必須。
3. **S1 の著者順・掲載年の表記ゆれ。** オンライン公開 2023年（PMID 37421301 取得年）と誌上掲載 2025年（51巻1号）が混在。引用時は「2023 online / 2025 print」と併記すべき。**当初のタスク指示にあった *Personality and Individual Differences* は誤りで、正しくは *Personality and Social Psychology Bulletin* である。**
4. **S2 の著者リストを確定できなかった。** 検索結果は "Dixon" 第一著者説と "Hornsey, Hartley, Chapman, Brienza" の並びの両方を示した。DOI 10.1111/joca.12526 は一貫。
5. **S3（MLM×magical thinking）は査読誌掲載を確認できず**、証拠として不採用とした。
6. **S8（Kappes & Oettingen 2011）の DOI・巻号頁を確認できなかった。**
7. **S12（Aspinwall & Tedeschi 2010）の DOI・頁を確認できなかった。**
8. **S6（Wood et al. 2009）の各実験のN・効果量・p値を確認できなかった。**
9. **M1 の引用頁が確定できない**（*The Secret* p.54 説と *The Power* p.194 説が併存）。M2・M3・M4 は原典頁未確認。

### 7.2 領域レベル（存在しないことを確認しようとした事項）

10. **LoA/manifestation を独立変数として操作したランダム化比較試験を確認できなかった。**
11. **Manifestation Scale の独立チームによる追試・翻訳版検証を確認できなかった。**
12. **LoA/manifestation に関する定量的メタ分析を確認できなかった。**
13. **LoA の物理的主張を直接検証した査読研究を確認できなかった**（第4章）。
14. **"The Secret" の読者を対象とした査読済み実証研究（読者の心理的影響の前後比較・追跡調査など）を確認できなかった。** 検索で得られたのは書評・論説・二次的批評のみであった。
15. **臨床・教育文脈における LoA の査読済み系統的批判レビューを確認できなかった。** 得られたのは S4（Letter）、S5（ナラティブレビュー）、および S10–S12（LoA そのものではなくポジティブ心理学のがんケア応用に対する批判）であった。看護・カウンセリング教育領域の査読文献は CINAHL 等の専門DBでの再検索が必要。

### 7.3 方法上の制約

16. **WebFetch/curl による一次情報アクセスが egress ポリシーで全面ブロックされていた**（第0章）。本レポートの [V-C] 項目は全て、原論文または出版社ページでの再検証を要する。

---

## 8. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"'The Secret' to Success? The Psychology of Belief in Manifestation",2023,"Dixon, L. J.; Hornsey, M. J.; Hartley, N.","Law of Attraction / Manifestation","manifestation信念は主観的成功感と正に相関するが客観的成功(収入・学歴)とは無関連で、破産・詐欺被害・高リスク投資と正に相関する","Cross-sectional correlational + scale development (EFA/CFA) + scenario task (3 studies)","1023 total (S1=310, S2=382 [unverified], S3=unverified)","OR≈1.42 bankruptcy (r_pb≈.13); OR≈1.28 fraud victim [secondary source]","確認できず","確認できず","確認できず","Yes","著者による内部再現(S2->S3)あり [未確認]","確認できず","None","Partially - 心理学的経路(経路P)についてのみ。物理的主張は検証していない","逆因果(破産->救済的信念採用); 第三変数(衝動性・低金融リテラシー・経済的困窮); 自己報告バイアス; 社会的望ましさ","★★☆☆☆","10.1177/01461672231181162","https://journals.sagepub.com/doi/10.1177/01461672231181162","PSPB 51(1):49-65 (print 2025 / online 2023). PMID 37421301, PMC11616226. Manifestation Scale 11項目2因子(Personal Power a=.93 / Cosmic Collaboration a=.94 / total a=.95)。米国サンプルの1/3超が信念を支持。原論文本文は未確認(egress blocked)。当初指示のPersonality and Individual Differencesは誤り。R10: 本研究は経路Pの知見であり経路Qの証拠ではない"
"The psychology of attraction to multi-level marketing",2023,"Dixon, L. J. ほか(著者順未確認; Hornsey, Hartley, Chapman, Brienza を含む可能性)","Law of Attraction / Consumer psychology","MLMへの魅力はthought-action fusion(思考のみが現実を作る信念)・スピリチュアリティ・直観的意思決定と関連する","Two-wave longitudinal survey","1503 [secondary source]","確認できず","確認できず","確認できず","確認できず","Yes","確認できず","確認できず","None","Partially - LoA的信念の行動的帰結に関する間接証拠","自己選択バイアス; 相関的デザイン; 共通方法バイアス","★★☆☆☆","10.1111/joca.12526","https://onlinelibrary.wiley.com/doi/full/10.1111/joca.12526","Journal of Consumer Affairs。著者リスト未確定。原論文未確認"
"'Law of Attraction': A manifestation of psychological disorder or not?",2024,"Mehra, A.; Chakravarty, R.","Law of Attraction / Psychiatry","LoAは精神的健康を害しうるが、LoAを精神疾患の病因とする科学的データは現時点で存在しない","Letter / clinical commentary (一次データなし)","N/A","N/A","N/A","N/A","No","Yes (Letter)","N/A","N/A","None","No - 一次データを含まない","N/A","☆☆☆☆☆ (証拠としてではなく臨床的論点の提示)","10.1016/j.ajp.2024.104155","https://pubmed.ncbi.nlm.nih.gov/39083953/","Asian J Psychiatry 100:104155. PMID 39083953. 'lucky girl syndrome'のTikTok流行に言及。R2の逆方向適用: 懐疑側の過剰主張(LoA=病因)にも証拠がないことを著者自身が明記"
"Manifestation: research status and theoretical underpinnings",2026,"Leser, S. M.; Thoma, M. V.","Law of Attraction / Manifestation","manifestationの知覚された有効性を説明する心理学的機構と、信念が不適応化する経路を整理","Exploratory scoping / narrative review (ヒト被験者なし)","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","No (メタ分析ではない)","Partially - 機構的説明の整理","N/A","★☆☆☆☆","10.1007/s12144-026-09315-y","https://link.springer.com/article/10.1007/s12144-026-09315-y","Current Psychology 45:789 (2026-04-07)。系統的統合・publication bias評価を伴わない。本領域に定量的メタ分析が存在しないことを裏書きする"
"Positive Self-Statements: Power for Some, Peril for Others",2009,"Wood, J. V.; Perunovic, W. Q. E.; Lee, J. W.","Positive thinking / Self-affirmation","ポジティブ自己宣言の反復は低自尊心者では気分・自己評価を悪化させ、高自尊心者ではわずかに改善する","Experiment (random assignment, 複数実験)","確認できず","確認できず","確認できず","確認できず","No (2009年、事前登録慣行以前)","Yes","確認できず","確認できず","確認できず","Contradicts - LoAの中核実践(アファメーション)の条件依存的逆効果を示す","調整変数(自尊心)によるモデレーション。効果は普遍的でなく条件依存","★★★☆☆","10.1111/j.1467-9280.2009.02370.x","https://pubmed.ncbi.nlm.nih.gov/19493324/","Psychological Science 20(7):860-866. PMID 19493324. 数値未確認。D10/D11と統合要"
"Positive fantasies predict low academic achievement in disadvantaged students",2012,"Kappes, H. B.; Oettingen, G.; Mayer, D.","Positive fantasy / Goal pursuit","ポジティブな未来空想は欠席増加と成績低下を予測する","Longitudinal / correlational","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","確認できず","Contradicts - 「強くイメージすれば実現する」と逆方向","相関的デザイン; サンプル特異性(disadvantaged students)","★★★☆☆","10.1002/ejsp.838","https://onlinelibrary.wiley.com/doi/10.1002/ejsp.838","European Journal of Social Psychology。詳細判定はD11担当"
"Positive fantasies about idealized futures sap energy",2011,"Kappes, H. B.; Oettingen, G.","Positive fantasy / Motivation","ポジティブ空想は収縮期血圧(エネルギー動員の代理指標)と主観的活力を低下させる","Experiment (4 studies)","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","確認できず","Contradicts - 視覚化単独が努力を減らす機構的証拠","生理指標の解釈の妥当性; 短期効果のみ","★★★☆☆","確認できず","確認できず","掲載誌はJournal of Experimental Social Psychologyと報告されたが[V-C]。DOI・巻号頁確認できず。詳細判定はD11担当"
"The power of prospection: mental contrasting and behavior change",2016,"Oettingen, G.","Positive fantasy / Goal pursuit","mental contrasting(望む未来と現実の障害の対比)は空想を拘束力ある目標へ変換しうる","Theoretical review","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","No","Partially - 「イメージ」は障害の対比とセットでのみ機能する","レビューであり一次データではない","★★★☆☆","10.1111/spc3.12271","https://compass.onlinelibrary.wiley.com/doi/abs/10.1111/spc3.12271","Social and Personality Psychology Compass。詳細判定はD11担当"
"Positive Psychology in Cancer Care: Bad Science, Exaggerated Claims, and Unproven Medicine",2010,"Coyne, J. C.; Tennen, H.","Positive thinking / Health psychology","ポジティブ思考ががんの経過を変えるとする主張群は、方法論的に不十分で誇張されている","Methodological critique / review","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","No","Contradicts - LoAの健康主張に対する主流学術側の最強の批判","批判論文であり一次データではない。Aspinwall & Tedeschi (2010) による反論あり","★★★☆☆","10.1007/s12160-009-9154-z","https://academic.oup.com/abm/article/39/1/16/4569219","Annals of Behavioral Medicine 39(1):16-26. PMID 20146038"
"Positive Psychology in Cancer Care: A Story Line Resistant to Evidence",2010,"Coyne, J. C.; Tennen, H. (第三著者未確認)","Positive thinking / Health psychology","ポジティブ思考言説は反証証拠に抵抗する物語構造を持つ","Methodological critique","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","No","Contradicts","批判論文。反論(Aspinwall & Tedeschi)あり","★★☆☆☆","10.1007/s12160-010-9157-9","https://pubmed.ncbi.nlm.nih.gov/20186581/","Annals of Behavioral Medicine 39(1):35-42. PMID 20186581. 著者リスト未確定"
"Of Babies and Bathwater: A Reply to Coyne and Tennen's Views on Positive Psychology and Health",2010,"Aspinwall, L. G.; Tedeschi, R. G.","Positive thinking / Health psychology","ポジティブ思考が病気を治すと主張した研究者はおらず、がん死亡率のみへの焦点化は不当。楽観性は他疾患の健康アウトカムと関連する累積的証拠がある","Reply / commentary","N/A","N/A","N/A","N/A","N/A","Yes","N/A","N/A","No","Partially - 楽観性と健康の関連を擁護(ただしLoAの擁護ではない)","反論論文であり一次データではない","★★☆☆☆","確認できず","https://www.researchgate.net/publication/41405987","Annals of Behavioral Medicine 39(1)。DOI・頁確認できず。R2に従い懐疑側単独に偏らないため併記"
"LoAの物理的主張(思考が行動を介さず外的物理現実を変える)を直接検証した査読研究",N/A,"該当なし","Law of Attraction / 物理的主張","願望・思考が本人の行動を介さず、宇宙・量子場・振動を通じて外的物理現実に作用する","該当研究なし","N/A","N/A","N/A","N/A","N/A","N/A","N/A","N/A","N/A","確認できず - 直接検証した査読研究を確認できず","N/A","☆☆☆☆☆ Unsupported","N/A","N/A","R4/R11準拠: これは『反証された』ではなく absence of evidence である。ただしLoAは1世紀以上・数千万部規模の流布がありながら提唱者側からも懐疑側からも直接検証が試みられていない。主因は主張が検証可能な形式で述べられていないこと(分類E)。関連する間接的検証(micro-PK/RNG)はD5-D9担当だが、LoA文献はこれらを自らの証拠として体系的に引用していない。仮にD5-D9で微小効果(報告値10^-4オーダー)が確認されても日常スケールのLoA主張は支持しない"
```

---

## 9. Phase 2 への申し送り

1. **章 03_Law_of_Attraction.md の骨格は本レポートの第3章／第4章の分離構造をそのまま採用すべき**（R10 の実装）。
2. **最重要の統合ポイント**: LoA が推奨する具体的技法（アファメーション反復・望む結果の鮮明な視覚化）は、Oettingen 系・Wood 系が**逆効果を特定した操作そのもの**である。D2 × D10 × D11 の交差点であり、最終章「科学的引き寄せモデル」の中核論拠になる。
3. **最終章「科学的引き寄せモデル」への D2 からの寄与**: 経路Pに還元できる部分は「manifestation」という語を必要とせず、目標設定理論・実行意図・mental contrasting・注意配分で完全に記述できる。LoA 固有の残余（Cosmic Collaboration 因子）は、S1 において**破産・詐欺被害と結びつく側の成分**である。
4. **egress 制限の解除後に必ず再検証すべき項目**: 第7章の 1–9。特に S1 の事前登録の有無と正確な統計値。
5. **「スケールの断絶」論点**: D5–D9 の微小効果と LoA の日常スケール主張の間には10桁規模の隔たりがある。最終判定で明示すること。
