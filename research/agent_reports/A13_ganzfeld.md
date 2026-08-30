# A13 / D9a: Ganzfeld（テレパシー）メタ分析史の追跡

担当: D9a（Psi/parapsychology のうち Ganzfeld 領域）
作成日: 2026-08-28
ブリーフ: `research/00_RESEARCH_BRIEF.md`（R1–R11 準拠）

---

## ⚠️ 0. 本レポートの調査制約（最重要・必読）

本セッションでは **原論文へのアクセスが技術的に遮断**された。

| 手段 | 状態 |
|------|------|
| WebFetch | **全ドメインで `EGRESS_BLOCKED`**（proxy 403 = 組織 egress ポリシー拒否）。psi-encyclopedia.spr.ac.uk / journals.plos.org / doi.org / pubmed / api.semanticscholar.org / zenodo / osf.io / ics.uci.edu / koestlerunit / cia.gov / en.wikipedia.org を試行し全て遮断。`raw.githubusercontent.com` のみ到達可（学術原典なし） |
| WebSearch | セッション共有予算 200/200 を消化済み。本エージェント着手時点で残り 5 回のみ実行できた |
| ローカル資料 | リポジトリ内に一次資料なし |

したがって **R6（原論文まで確認）を完全には満たせていない**。
本レポートは以下の3段階ラベルを **全数値に付与**する。ラベルの意味を厳守すること。

- **✅確認** … 本セッションの WebSearch が出版社/著者/機関ページ由来の記述として返した内容。出典URLを併記。
- **⚠️未確認** … 調査者の背景知識に基づく**候補値**。**原典未確認。evidence_database.csv に転記してはならない。** 「原典で確認すべき数値のリスト」として扱う。
- **❌確認できず** … 情報を得られなかった。

**Phase 2 統合時の必須作業**: ⚠️ラベルの数値は全て原典 PDF で照合してから採用すること。照合できなければ CSV セルは `確認できず` とすること。

---

## 1. 概要

Ganzfeld（ガンツフェルト）実験は、受信者を半球アイマスク＋赤色光＋ホワイトノイズによる均質感覚場（Ganzfeld＝「全体野」）に置き、別室の送信者が見ている標的画像/映像の心的印象を報告させ、終了後に4択（標的＋デコイ3枚）で判定する自由反応型 ESP パラダイムである。偶然期待値は **25%**。

この領域は、超心理学の中で **最も長く、最も formal に「主張→批判→合意→追試→再論争」のサイクルを回した**データベースであり、心理学のメタサイエンス史においても特異な位置を占める。特筆すべきは以下2点。

1. **1986年の Hyman–Honorton 共同声明（joint communiqué）** は、懐疑派と肯定派が方法論基準に**明示的に合意**した稀有な事例であり、内容的には現代の **preregistration（事前登録）思想の先取り**を含む。
2. その合意基準下で実施された追試群を独立の懐疑派が集計した **Milton & Wiseman (1999)** が **有意でない**結果を出したことで、「合意基準による決着」という理想的シナリオが実行され、そして肯定側がそれに **事後的（post-hoc）な moderator 分類**で応答した。ここが本領域の方法論的分水嶺である。

現時点（2026）の評価: 効果はメタ分析レベル（L4）では繰り返し検出されるが、**publication bias / QRP / 事後 moderator / 独立事前登録追試の欠如**を考慮すると L5 は満たさない。詳細は §7。

---

## 2. 年表（主張 → 批判 → 合意 → 追試 → 再論争）

| 年 | 出来事 | 型 |
|----|--------|----|
| 1974 | Honorton & Harper が Ganzfeld を ESP 研究へ導入（JASPR）⚠️ | 原研究 |
| 1974–1981 | 各研究室で正の結果報告が蓄積（Braud, Parker, Sargent ほか）⚠️ | 蓄積 |
| 1979–1984 | Blackmore による Sargent 研究室（Cambridge）の手続き監査問題 ⚠️ | 個別批判 |
| **1985** | **Hyman**「The ganzfeld psi experiment: A critical appraisal」JP 49:3–49。42研究を再検討、ランダム化・感覚遮蔽・文書化の欠陥＋multiple analysis を指摘 ✅（書誌）| **批判** |
| **1985** | **Honorton**「Meta-analysis of psi ganzfeld research: A response to Hyman」JP 49:51–91。direct-hit を報告した28研究に限定して再集計 ✅（書誌）| **反論** |
| **1986** | **Hyman & Honorton「A joint communiqué: The psi ganzfeld controversy」JP 50:351–364** ✅ | **合意** |
| 1983–1989 | Psychophysical Research Laboratories (PRL, Princeton NJ) で **autoganzfeld**（全自動化）シリーズ実施 ⚠️ | 追試 |
| **1994** | **Bem & Honorton**「Does psi exist? Replicable evidence for an anomalous process of information transfer」Psychological Bulletin 115(1):4–18 ✅（書誌）| **主張（主流誌）** |
| 1994 | **Hyman**「Anomaly or artifact? Comments on Bem and Honorton」Psych Bull 115:19–24 ✅（存在）／ Bem の再応答 ⚠️ | 批判・再反論 |
| **1999** | **Milton & Wiseman**「Does psi exist? Lack of replication…」Psych Bull 125(4):387–391。k=30・7研究室・**Stouffer z=0.70, p=.24（片側）, 平均ES=0.013** ✅ | **独立追試の失敗** |
| 2000–2001 | Storm（JP, research note）／ **Storm & Ertel (2001)** Psych Bull 127:424–433 ✅（存在）／ Milton & Wiseman の再反論 ⚠️。Utts による重み付け批判 ⚠️ | 再論争 |
| **2001** | **Bem, Palmer & Broughton**「Updating the ganzfeld database: A victim of its own success?」Journal of Parapsychology 65 ⚠️。**事後的な "standardness" 分類**を導入 | **事後 moderator** |
| 2010 | **Storm, Tressoldi & Di Risio**「Meta-analysis of free-response studies, 1992–2008」Psych Bull 136(4):471–485 ⚠️ | メタ分析更新 |
| 2010 | **Hyman**「Meta-analysis that conceals more than it reveals: Comment on Storm et al. (2010)」Psych Bull 136:486–490 ✅（存在）／ Storm et al. の reply ⚠️ | 批判・再反論 |
| 2011 | Tressoldi, Frontiers in Psychology（ベイズ併用レビュー）⚠️ | 肯定側再解析 |
| **2013** | **Rouder, Morey & Province**「A Bayes factor meta-analysis of recent extrasensory perception experiments: Comment on Storm, Tressoldi, and Di Risio (2010)」Psych Bull 139(1):241–247 ⚠️ | **ベイズ再解析（証拠は弱い）** |
| 2013 | Storm, Tressoldi & Utts, Reply to Rouder et al., Psych Bull 139 ⚠️ | 再反論 |
| **2016** | **Bierman, Spottiswoode & Bijl**「Testing for questionable research practices in a meta-analysis: An example from experimental parapsychology」PLOS ONE ⚠️ | **psi 領域自身による QRP 検証** |
| 2017–2020 | Storm らによる更新メタ分析（対象年代・領域の同定に注意）❌/⚠️ | 更新 |
| 2023 | Kekecs ほか（Transparent Psi Project）Nature Human Behaviour — **Bem 2011 型 precognition の大規模事前登録追試**（Ganzfeld ではない）⚠️ | 参考 |

---

## 3. メタ分析・主要論文一覧

> **注**: `k` `N` `hit rate` `ES` `p` の各セルで ⚠️ が付いた値は **原典未確認の候補値**。CSV へ転記禁止。

| # | 著者/年 | Journal / 巻・頁 | DOI | k | N（trials） | hit rate | effect size | CI | p | bias診断 | 結論 |
|---|---------|------------------|-----|---|-------------|----------|-------------|----|---|----------|------|
| 1 | Hyman 1985 | J. Parapsychology 49:3–49 ✅ | ❌（同誌に DOI なし） | 42研究を検討 ⚠️ | ❌確認できず | ❌ | flaw–ES 相関を主張 ⚠️ | ❌ | ❌ | selective reporting / multiple analysis を指摘（定量値❌） | データベースは psi を支持しない |
| 2 | Honorton 1985 | J. Parapsychology 49:51–91 ✅ | ❌ | **28**（direct hit 報告分）✅※ | ❌確認できず | **36.87%**（4択26研究）⚠️※ | ❌確認できず | ❌ | **Stouffer Z=6.6, p≈10⁻⁹** ⚠️※ | fail-safe N を算出（値 ⚠️ 未確認） | 効果は頑健、実験者依存でない |
| 3 | **Hyman & Honorton 1986** | J. Parapsychology 50:351–364 ✅ | ❌ | — | — | — | — | — | — | **「selective reporting でも multiple analysis でも説明できない有意な効果が存在する」ことに両者合意** ✅ | §4 参照 |
| 4 | Bem & Honorton 1994 | Psychological Bulletin 115(1):4–18 ✅ | 10.1037/0033-2909.115.1.4 ⚠️ | 11 series ⚠️ | 354 sessions ⚠️ | **32–35%（正確値❌確認できず）** | ❌確認できず | ❌ | ❌確認できず | file-drawer 反論として JP の負結果掲載方針を援用 ⚠️ | autoganzfeld は再現的証拠 |
| 5 | Hyman 1994（コメント） | Psych Bull 115:19–24 ✅ | ⚠️ | — | — | — | — | — | — | — | dynamic target 等の下位分析は post hoc、独立追試なし ⚠️ |
| 6 | **Milton & Wiseman 1999** | Psych Bull 125(4):387–391 ✅ | 10.1037/0033-2909.125.4.387 ⚠️ | **k=30**（7独立研究室）✅ | ⚠️（総試行数❌確認できず） | ❌確認できず | **平均 ES = 0.013** ✅ | ❌ | **Stouffer z=0.70, p=.24（片側）** ✅ | 帰無のため bias 診断は主争点にならず（実施有無❌） | 共同声明基準下では再現しない |
| 7 | Storm & Ertel 2001 | Psych Bull 127(3):424–433 ✅（存在） | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ⚠️ | ❌ | M&W の研究選択・非重み付けを批判 ⚠️ |
| 8 | Milton & Wiseman 2001（reply） | Psych Bull 127(3) ⚠️ | ⚠️ | — | — | — | — | — | — | — | 再反論 ⚠️ |
| 9 | Bem, Palmer & Broughton 2001 | J. Parapsychology 65 ⚠️ | ❌ | 30+10=40 ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ⚠️ | ❌ | "standard" 研究に限れば有意（**事後分類**）⚠️ |
| 10 | Storm, Tressoldi & Di Risio 2010 | Psych Bull 136(4):471–485 ⚠️ | 10.1037/a0019457 ⚠️ | ganzfeld k≈29 ⚠️ | ⚠️ | 32.2% ⚠️ | ⚠️ | ❌ | ⚠️ | fail-safe N / trim-and-fill の実施有無 ❌確認できず | ganzfeld は noise-reduction モデルを支持 |
| 11 | **Hyman 2010（コメント）** | Psych Bull 136(4):486–490 ✅（存在） | 10.1037/a0019676 ⚠️ | — | — | — | — | — | — | — | 異種研究の混合・統制群設定・研究選択を批判 ⚠️ |
| 12 | Storm et al. 2010（reply） | Psych Bull 136(4):491–494 ⚠️ | ⚠️ | — | — | — | — | — | — | — | 再反論 ⚠️ |
| 13 | Tressoldi 2011 | Frontiers in Psychology 2:117 ⚠️ | 10.3389/fpsyg.2011.00117 ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ⚠️ | ❌ | 頻度論＋ベイズで肯定 ⚠️ |
| 14 | **Rouder, Morey & Province 2013** | Psych Bull 139(1):241–247 ⚠️ | 10.1037/a0029008 ⚠️ | Storm et al. 2010 の再解析 | 同左 | — | Bayes factor ベース ⚠️ | ❌ | — | **fail-safe N の不適切さを指摘し BF で再評価** ⚠️ | 証拠は主張されるほど強くない ⚠️ |
| 15 | Storm, Tressoldi & Utts 2013（reply） | Psych Bull 139(1):248–254 ⚠️ | 10.1037/a0029506 ⚠️ | — | — | — | — | — | — | — | ベイズでも支持と主張 ⚠️ |
| 16 | **Bierman, Spottiswoode & Bijl 2016** | PLOS ONE 11(5):e0153049 ⚠️ | 10.1371/journal.pone.0153049 ⚠️ | ⚠️ | ⚠️ | — | — | — | — | **QRP シミュレーション** | ❌確認できず（§6） |
| 17 | Storm ほか 2017 更新 | ❌ 特定できず（§8.3） | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

※ 表 #2 の Honorton 1985 の数値（28研究 / Z=6.6 / p≈10⁻⁹ / 43%が p<.05 / 36.87%）は、本セッションの WebSearch が**二次資料（academia.edu 掲載レビュー、psi-encyclopedia 等）の記述**として返したもので、**JP 49:51–91 原典では未照合**。特に hit rate は一般に「約35%」と引用されることも多く、**36.87% と 35% のどちらが原典値か要確認**。

---

## 4. Hyman & Honorton 1986 共同声明（joint communiqué）の内容

**書誌**: Ray Hyman & Charles Honorton (1986). "A joint communiqué: The psi ganzfeld controversy." *Journal of Parapsychology*, 50, 351–364.

### ✅ 本セッションで確認できた中核内容

出典: PhilPapers 収録記事ページ（philpapers.org/rec/HYMAJC）の記述として WebSearch が返した要約。

1. 両者は互いの反論の応酬を続ける代わりに、**共同声明を書くことに合意した**。
2. **ganzfeld データベースには全体として有意な効果があり、それは selective reporting（選択的報告／file drawer）でも multiple analysis（多重解析）でも合理的に説明できない、という点で両者は合意した。**
3. **ただし、その効果が psi の証拠と言えるかどうかについては、両者の見解は依然として異なる**（Hyman は「未知の通常的説明が残る」立場を維持）。
4. 両者は **今後の ganzfeld 実験にはより厳格な基準が必要**であることに合意し、**その基準を共同で明示した**。

> ここが本領域最大の科学史的意義。「同じデータから逆の結論に至った当事者同士が、データの統計的事実については合意し、決着は将来の追試に委ねる」という手続きを実行した。

### ⚠️ 合意された方法論基準（原典未照合・要確認）

二次資料で繰り返し言及される項目は以下。**JP 50:351–364 の原文で逐条確認が必要。**

- 感覚遮蔽（sensory leakage）に対する厳格な防護（送信者・受信者・実験者の物理的分離、標的ハンドリング手掛かりの排除）
- **標的選択のランダム化**手法の記述・検証・文書化（乱数源の妥当性検証を含む）
- **判定時の提示順序のランダム化**（標的とデコイの提示順・物理的状態の均質化＝handling cue の排除）
- 実験手続きの**完全な文書化**（第三者が追試可能な水準）
- **事前に、試行数・仮説・統計解析を確定して公表すること**（＝実質的な事前登録）
- **パイロット研究か確証研究かの地位を事前に宣言すること**
- **多重解析の統制**（探索的分析と確証的分析の分離）

> ⚠️ **重要な指摘**: 上記のうち「試行数と解析を事前確定」「パイロット/確証の事前宣言」は、心理学一般で preregistration が制度化される **約25–30年前** の提案である。この点は本調査全体（D13 メタサイエンス）と接続する論点。ただし **原文での正確な条文は本セッションで確認できていない**。

---

## 5. 論争の往復（詳細）

### 5.1 第1ラウンド: Hyman 1985 vs Honorton 1985

**Hyman の批判（✅書誌確認 / ⚠️内容は二次資料経由）**
- 対象: 34報告に含まれる **42実験**。
- 欠陥3類型として **(a) 標的選択のランダム化の欠陥、(b) 判定手続きのランダム化の欠陥、(c) 文書化の不足** を挙げた。
- **multiple analysis**: 各研究が複数のアウトカム指標（direct hit / binary hit / rating / ranking）を報告し、有意になったものを強調している ⇒ 実効的な第1種過誤率が公称値を大きく超える。
- **optional stopping**: 試行数が事前確定されていない。
- 「欠陥指標」と効果量の間に有意な相関があると主張（＝質の高い研究ほど効果が小さい）。

**Honorton の反論（✅書誌確認 / 数値は⚠️）**
- direct hit を報告した **28研究**に限定して再集計。多重指標問題を回避。
- 集計結果（⚠️未照合）: unweighted Stouffer **Z = 6.6**, **p ≈ 10⁻⁹**、**43%** の研究が単独で p<.05、4択26研究の hit rate **36.87%**。
- Hyman の flaw–ES 相関そのものが **flaw 行列に対する多重解析の産物**であると反論。ブラインドの独立評定者による欠陥コーディングでは相関が消えると主張。
- file drawer: 未報告の帰無研究が非現実的な数（fail-safe N ⚠️）必要になると算出。加えて **Journal of Parapsychology が1975年から負の結果の掲載を方針化**している点を援用 ⚠️。

**→ 帰結**: §4 の共同声明。**両者が「効果は selective reporting/multiple analysis では説明できない」で合意**したのが決定的。

### 5.2 第2ラウンド: autoganzfeld（Bem & Honorton 1994）

- PRL（Psychophysical Research Laboratories, Princeton NJ, 1983–1989）で、共同声明基準を満たす全自動プロトコル（コンピュータ制御の標的選択・提示・判定、音響遮蔽室、動画標的の導入）を実施 ⚠️。
- **Psychological Bulletin という主流トップ誌に掲載された**こと自体が大きな事件だった。
- ⚠️ 一般に引用される値: 11シリーズ / 8実験者 / 240名 / **354 sessions** / hit rate **32–35%**（期待値25%）。**本セッションでは原典の正確な hit rate・effect size・p を確認できなかった（❌）**。タスク指定の「~32–35%」の幅を狭められていない。
- **Hyman 1994（Psych Bull 115:19–24）の批判** ⚠️: (i) 有意性の大部分が **dynamic（動画）標的**という**事後的**な下位分類に依存、(ii) Juilliard 音楽学生など高得点サブグループの選択も事後的、(iii) 送信者=知人ペアの効果、(iv) **他研究室による独立追試がまだ存在しない**。
- Bem の再応答 ⚠️。

### 5.3 第3ラウンド（分水嶺）: Milton & Wiseman 1999

- **✅確認**: Honorton が従ったのと**同じ厳格な方法論ガイドラインに準拠した 30 の ganzfeld ESP 研究（7つの独立研究室）**を対象とし、被験者がチャンス以上に得点するという主効果は**確認されなかった**。**Stouffer z = 0.70, p = .24（片側）, 平均効果量 = 0.013**。
- 出典: University of Hertfordshire Research Profiles の当該論文ページ、および Koestler Parapsychology Unit 掲載 PDF の記述として WebSearch が返した要約。
- 意義: **共同声明という「事前合意された基準」の下で行われた追試群を、懐疑側が独立に集計して帰無**という、超心理学史上ほぼ理想的な形の反証手続きが成立した。
- ⚠️ 対象年代（Honorton データベース以降〜1997年頃までの投稿）と総試行数は**確認できず**。

### 5.4 第4ラウンド: Milton & Wiseman への反論群

1. **Storm & Ertel (2001)**, Psych Bull 127(3):424–433 ✅（存在確認）: M&W は 1987年以前の研究を恣意的に除外している、Honorton の11研究等を加えれば有意になる、と主張 ⚠️。
2. **Milton & Wiseman (2001) reply** ⚠️: 除外は共同声明基準への準拠という事前規準によるものだと再反論。
3. **Storm (2000, JP research note)**「Replicable evidence of psi: A revision of Milton's (1999) meta-analysis of the ganzfeld databases」✅（存在確認、内容⚠️）。
4. **Utts による統計的批判** ⚠️: M&W は **サンプルサイズで重み付けしない unweighted Stouffer z** を用いたため、極端に大きな1研究（音楽標的を用いた大規模帰無研究）と小規模研究が同等に扱われた、という指摘。※ Utts の解説PDF（ics.uci.edu）は egress 遮断で本文確認できず。

> **Red Team 視点**: この重み付け論点は技術的には正当な批判である。ただし「重み付けを変えると結論が反転する」こと自体が、**効果量が推定手法の選択に対して頑健でない**ことの証拠でもある。両側から読むべき。

### 5.5 第5ラウンド: Bem, Palmer & Broughton 2001 と "standardness" 問題

**論文** ⚠️: Bem, D. J., Palmer, J., & Broughton, R. S. (2001). "Updating the ganzfeld database: A victim of its own success?" *Journal of Parapsychology*, 65.

**主張の構造** ⚠️:
1. M&W の k=30 には、Ganzfeld の標準手続きから逸脱した研究（音楽/半自動標的、送信者なしのクレアボヤンス条件、判定手続きの改変、特殊被験者集団など）が多数含まれる。
2. 3名の評定者が、**各研究の結果を知らされない状態で**「標準性（standardness）」を1–7スケールで評定。
3. standardness と効果量に有意な正の相関。標準的研究に限れば有意、非標準研究は非有意。
4. M&W の締切以降に出た新規10研究を加えると、全体（k≈40）も有意になる。

**⚠️ 本レポートの評価（方法論的問題）**

| 問題 | 内容 |
|------|------|
| **事後 moderator / HARKing** | 「standardness」という moderator は、**帰無結果が判明した後に**、肯定側の当事者（Bem は 1994 論文の著者本人）によって選定された。評定者が結果盲検であっても、**「どの次元で切るか」の選択自体が結果依存**である限り、盲検は問題を解決しない。これは post-hoc subgroup analysis の典型的な誤謬。 |
| **researcher degrees of freedom** | 「標準性」は連続量として定義され、閾値も事後設定可能。 |
| **追加10研究の選択** | 事前規定された系統的検索手順による網羅か否かが不明。追加によって符号が反転する程度の脆弱性。 |
| **反証不能化への傾斜** | 「帰無になった研究は非標準だった」という説明は、**任意の失敗を事後的に無効化できる**構造を持つ（R11・E分類との接点）。 |
| **検証可能な予測への転換は可能** | 公平を期すと、standardness 仮説は「今後、標準手続きを事前登録して行えば有意になる」という**事前登録可能な予測**に変換できる。§8 の通り、その決定的検証は本セッションでは確認できなかった。 |

### 5.6 第6ラウンド: Storm et al. 2010 → Hyman 2010 → Rouder et al. 2013

- **Storm, Tressoldi & Di Risio (2010)**, Psych Bull 136(4):471–485 ⚠️: 1992–2008 の自由反応型研究を **ganzfeld / 非ganzfeld noise-reduction / 標準自由反応（統制群）** の3カテゴリに分けて集計し、ganzfeld のみ有意で noise-reduction モデルを支持と結論 ⚠️。ganzfeld k≈29、hit rate 32.2% ⚠️（**未照合**）。
- **Hyman (2010)**「Meta-analysis that conceals more than it reveals」Psych Bull 136:486–490 ✅（存在）。⚠️批判要旨: 異質な研究の混合、統制カテゴリの妥当性、研究採否規準の不透明性、少数の研究者/研究室への依存、QRP 非統制、独立確認の不在。
- **Storm et al. (2010) reply**, Psych Bull 136:491–494 ⚠️。
- **Rouder, Morey & Province (2013)**「A Bayes factor meta-analysis of recent extrasensory perception experiments: Comment on Storm, Tressoldi, and Di Risio (2010)」Psych Bull 139(1):241–247 ⚠️。
  - 論点 ⚠️: (a) **fail-safe N は publication bias 診断として不適切**である、(b) 頻度論の p 値ではなく **Bayes factor** で証拠の強さを定量すべき、(c) データを再解析すると、証拠は Storm らが主張するほど強くない／少数研究に駆動される／小さな bias で説明され得る。
  - **⚠️ Bayes factor の具体値は本セッションで確認できず（❌）。** ここは Phase 2 で必ず原典から取得すること。
- **Storm, Tressoldi & Utts (2013) reply**, Psych Bull 139(1):248–254 ⚠️: ベイズ的にも支持されると再反論。事前分布の設定が争点 ⚠️。

> **Red Team 視点**: Rouder らの論点は D13（Bayes vs frequentist 論争、Wagenmakers）と直結する。「同じデータでも事前分布の置き方で BF が桁で動く」ことは両陣営が認めており、**この論争は統計手法の選択問題に還元されつつある**＝データ自体の情報量が決定的でないことの傍証。

---

## 6. QRP 検証（psi 領域自身による）

**Bierman, D. J., Spottiswoode, J. P., & Bijl, A. (2016).** "Testing for questionable research practices in a meta-analysis: An example from experimental parapsychology." *PLOS ONE*, 11(5): e0153049 ⚠️（DOI 10.1371/journal.pone.0153049 ⚠️、egress 遮断により本文・要旨とも未確認）。

- **意義**: 超心理学**内部**の研究者（Bierman は presentiment 研究者）が、自領域のメタ分析データベースに対して **QRP（optional stopping, selective reporting, 解析自由度）のシミュレーション検証**を行った、極めて珍しい自己検証論文。
- **❌ 本セッションでは結果を確認できなかった。** 記憶に基づく推測を記載すると R4 違反になるため、数値・結論とも記載しない。
- **Phase 2 で必ず確認すべき項目**:
  1. 対象データベース（ganzfeld か、presentiment/RNG も含むか）と k・N。
  2. QRP モデルの仮定（optional stopping の停止規則、選択的報告率）。
  3. 「観測された効果量分布が QRP で説明可能か」の定量的結論。
  4. QRP 補正後の残余効果量の推定値と CI。
  5. 著者らが「効果は QRP で説明できる／できない」のどちらを結論したか。

**その他 QRP 関連で確認すべき文献** ❌（本セッション未調査）:
- 超心理学における preregistration レジストリ（KPU Study Registry, Koestler Parapsychology Unit, Edinburgh）の運用実態と、登録済み ganzfeld 研究の結果。
- Rabeyron (2020) 等、psi 領域内部からの再現性危機論。

---

## 7. Publication bias 診断の実施状況（ブリーフ §7 必須チェック）

| 手法 | ganzfeld メタ分析での実施 |
|------|---------------------------|
| **fail-safe N（Rosenthal）** | Honorton 1985・Storm et al. 2010 等で実施 ⚠️（値未確認）。**Rouder et al. 2013 が「手法として不適切」と明示的に批判** ⚠️ |
| **funnel plot** | ❌ 実施の有無を確認できず |
| **trim-and-fill（Duval & Tweedie）** | ❌ 実施の有無を確認できず。Storm et al. 2010 での実施可能性 ⚠️ |
| **p-curve（Simonsohn et al.）** | ❌ **ganzfeld データベースに対する p-curve 分析の存在を確認できなかった。** 存在しないなら重大な空白 |
| **selection model（Vevea–Hedges, 3PSM）** | ❌ 同上。確認できず |
| **PET-PEESE / small-study effect 回帰** | ❌ 確認できず |
| **Bayes factor による証拠強度評価** | ✅ 概念として実施（Rouder et al. 2013 / Tressoldi 2011 / Storm et al. 2013）⚠️数値未確認 |
| **QRP シミュレーション** | Bierman et al. 2016 ⚠️（結果未確認） |
| **事前登録による前向き解決** | §8 参照 |

> **本領域固有の重要事実（✅）**: 1986年共同声明で **両当事者が「効果は selective reporting では説明できない」ことに合意している**。これは publication bias 論点における肯定側の最強カードである。ただしこの合意は **1985年時点のデータベース**についてのものであり、**1999年以降の議論（Milton & Wiseman の帰無、事後 moderator、QRP）には及ばない**。肯定側がこの合意を「psi は publication bias で説明できないことが合意済み」と一般化して引用する場合、それは**時点の越境**であり、Phase 2 で明示的に指摘すること。

> **もう一つの本質的問題（decline effect）**: ganzfeld の hit rate は 1985年（約35–37% ⚠️）→ 1999年（実質25%相当）→ 2010年（32.2% ⚠️）と推移が一貫しない。**方法論が厳格化すると効果が縮小し、規準が緩むと復活する**というパターンは、small-study effect / QRP 仮説と整合的である。ただし肯定側は「非標準手続きの混入」で説明する（§5.5）。**この2説を弁別できるのは事前登録された大規模追試のみ。**

---

## 8. 事前登録された大規模 Ganzfeld 追試の有無

### 8.1 結論: ❌ **決定的なものの存在を本セッションでは確認できなかった**

「事前登録された、十分に検出力のある、独立研究室による Ganzfeld 追試」が存在するか否かは、本領域の評価を左右する**最重要の未解決確認事項**である。本セッションの調査制約により確認できなかった。

### 8.2 Phase 2 で確認すべき候補

| 候補 | 状態 |
|------|------|
| **KPU Study Registry**（Koestler Parapsychology Unit, University of Edinburgh）に登録された ganzfeld 研究とその結果 | ❌ 未確認。**最優先で確認すべき** |
| Registered Report 形式の ganzfeld 追試（Journal of Parapsychology / PLOS ONE / Royal Society Open Science 等） | ❌ 未確認 |
| Roe / Hitchman / Sherwood（Northampton）らによる confirmatory ganzfeld | ❌ 未確認 |
| 多施設共同 ganzfeld（Many Labs 型） | ❌ 存在を確認できず |

### 8.3 Storm et al. 2017 の更新メタ分析

❌ **本セッションでは特定できなかった。** 2017年前後の Storm 系メタ分析には ganzfeld 以外（dream-ESP、forced-choice sheep-goat 等）が複数あり、**タスク指示の「Storm et al. 2017」がどれを指すか同定できていない**。Phase 2 で、Storm らの ganzfeld 更新メタ分析（2017 または 2020、対象年代 2009–2018 の可能性）を書誌から特定すること。

### 8.4 Transparent Psi Project（Kekecs ほか, 2023, Nature Human Behaviour）

- **これは Ganzfeld ではなく、Bem (2011) の retroactive facilitation of recall（precognition）の大規模事前登録・多施設追試** である。担当上は D9b（Bem 2011）に属するが、本領域とは以下の点で接続する。
- **接続点**: (i) psi 領域で**最高水準の透明性設計**（事前登録、リアルタイム改ざん検知、多施設、盲検解析、独立監査）が実行された事例であり、**ganzfeld にも同水準の設計が適用可能である**ことを示す。(ii) その結果は、**この水準の統制下では psi 効果が観測されなかった**（⚠️ 正確な N・BF・結論は原典未確認）。
- **⚠️ 書誌・数値とも本セッション未確認。** Phase 2 で著者名・巻号・DOI・N・BF・結論を確定すること。
- **論理的注意（R11）**: Bem 型 precognition の帰無は、**ganzfeld telepathy の帰無を論理的には含意しない**（別パラダイム）。ただし「透明性を上げると効果が消える」という**メタパターン**の証拠にはなる。

---

## 9. Level 判定・A–E 分類・星評価

### 対象主張
> **「Ganzfeld 条件下で、既知の感覚経路を介さずに、送信者が見ている標的の情報が受信者に伝達される（telepathy / anomalous information transfer）」**

### Level Ladder 判定

| Level | 判定 | 根拠 |
|-------|------|------|
| **L1** 論文が存在する | **✅ 満たす** | 40年以上、Psychological Bulletin 等の主流誌を含め多数 |
| **L2** 統計的に有意な結果 | **✅ 満たす** | Honorton 1985、Bem & Honorton 1994、Storm et al. 2010 |
| **L3** 独立追試の成功 | **△ 部分的／争いあり** | 肯定側は複数研究室での成功を主張。しかし **Milton & Wiseman 1999（k=30, 7研究室, z=0.70, p=.24）✅** という、共同声明基準下の独立集計での**明確な失敗**が存在する |
| **L4** メタ分析で効果が残る | **△ 手法依存** | Honorton 1985 / Storm et al. 2010 では残る。Milton & Wiseman 1999 では残らない。重み付け・研究選択・年代切りで結論が反転する |
| **L5** バイアス・デザイン・再現性を考慮しても頑健 | **❌ 満たさない** | (a) 事後 moderator（standardness）依存、(b) Rouder et al. 2013 のベイズ再解析で証拠減衰 ⚠️、(c) p-curve/selection model 未実施 ❌、(d) 事前登録された高検出力の独立追試を確認できず ❌、(e) decline effect |
| **L6** 主流科学で広く認容 | **❌ 満たさない** | 既知物理経路のない情報伝達機構は未提示。主流心理学・物理学は認めていない |

**到達 Level: L2 は確実。L3–L4 は条件付き・争いあり。L5 で明確に脱落。**

### A–E 分類

**判定: D（現在の証拠では支持されない）** — ただし **C 寄りの D**。

理由:
- 単純な「証拠なし」ではない。**1986年共同声明で懐疑派自身が「1985年時点のデータベースの有意な効果は selective reporting でも multiple analysis でも説明できない」と認めた ✅** という、psi 領域で唯一に近い事実がある。よって E（反証不能）ではなく、**検証可能な仮説として真剣に扱われ、実際に検証され、そして厳格化された条件下では再現に失敗した**という位置づけ。
- 一方、失敗した追試（M&W 1999）への応答が**事後的な moderator 導入**であった点、および**事前登録された決定的追試を確認できない**点で、C（検証可能だが証拠不足）に留めることもできない。**「厳格化すると効果が消える」という証拠がある以上、D。**

### Evidence 星評価

**★★☆☆☆（Weak）**

- ★1つ相当を超える理由: 主流誌掲載、複数メタ分析、懐疑派との方法論合意の歴史、事前定義された自動化プロトコル（autoganzfeld）の存在。
- ★3つに届かない理由: 決定的な独立追試の失敗、事後 moderator への依存、現代的 bias 診断（p-curve / selection model / 事前登録大規模追試）の欠如、効果量の手法依存性、機構の不在。

### 本調査全体（Q1–Q10）への含意

- **Q3（意識が既知物理経路を介さず外部に影響する再現可能な証拠はあるか）** に対し、ganzfeld は「**肯定側が提示できる最良のデータベースの一つ**」である。したがって「最良の証拠が★★☆☆☆／L5未達」という事実は、Q3 全体への回答として強い情報量を持つ。
- **Q9（標準科学で説明未確立だが興味深い結果）** には該当する。ganzfeld は「安易に切り捨ててよい領域」ではなく、「厳密な事前登録追試が実際に可能で、かつまだ決着していない数少ない領域」として記述すべき（R1 遵守）。
- **Q10（本気で検証するならどんなデザインか）** への直接的示唆: **1986年共同声明 ＋ Transparent Psi Project 型の透明性設計** を組み合わせた、多施設・事前登録・高検出力・独立監査つき ganzfeld が、そのまま解答テンプレートになる。

---

## 10. 確認できなかった事項（Phase 2 verification worklist）

**優先度 A（結論に直結）**

1. **Bem & Honorton 1994 の正確な hit rate・effect size・p・N**（Psych Bull 115:4–18）。タスク指定の「32–35%」を確定値に絞れなかった。
2. **Rouder, Morey & Province 2013 の Bayes factor の具体値**と、彼らが「弱い」と結論した根拠の定量的中身。
3. **Bierman, Spottiswoode & Bijl 2016 の結果**（QRP で ganzfeld 効果がどこまで説明されるか）。**結論の方向すら未確認。**
4. **事前登録された大規模 ganzfeld 追試の存在有無**（KPU Study Registry / Registered Report）。
5. **Hyman & Honorton 1986 の合意基準の逐条テキスト**（JP 50:351–364）。§4 の箇条書きは二次資料由来。

**優先度 B**

6. Honorton 1985 の hit rate（36.87% か 35% か）と fail-safe N の値。
7. Storm, Tressoldi & Di Risio 2010 の k・N・hit rate・ES・CI・p、および実施した bias 診断の種類。
8. Hyman 2010 コメントの批判の逐条内容。
9. Bem, Palmer & Broughton 2001 の正確な巻号頁、standardness 評定の手続き詳細、k と有意水準。
10. Milton & Wiseman 1999 の総試行数 N と対象年代、CI。
11. 「Storm et al. 2017 更新メタ分析」の同定（そもそも ganzfeld 対象か）。
12. Kekecs et al. 2023 NHB の正確な書誌・N・結論。
13. 全論文の DOI 確定（本レポートの DOI は全て ⚠️ 未検証）。

**優先度 C**

14. ganzfeld データベースに対する p-curve / selection model / trim-and-fill 分析の存在有無。
15. Sargent 研究室（Cambridge）問題の一次資料（Blackmore の監査報告）と、それが各メタ分析で除外されたか否か。
16. Tressoldi 2011 / Storm & Ertel 2001 / Milton & Wiseman 2001 reply の内容。

---

## 11. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

> **⚠️ 重要**: 未確認セルは全て `確認できず` としてある。**Phase 2 で原典照合してから数値を埋めること。憶測値で埋めてはならない。**

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"The ganzfeld psi experiment: A critical appraisal",1985,"Hyman, R.",Psi/Ganzfeld,"既存42 ganzfeld研究は方法論的欠陥と多重解析により psi を支持しない",批判的レビュー/メタ分析,"42実験(要確認)",確認できず,確認できず,確認できず,No,Yes(Journal of Parapsychology),N/A,N/A,Yes,No,"ランダム化欠陥・感覚漏洩・文書化不足・multiple analysis・optional stopping",★★☆☆☆(批判側),確認できず,確認できず,"J. Parapsychology 49:3-49。書誌のみ確認。flaw-ES相関の定量値未確認"
"Meta-analysis of psi ganzfeld research: A response to Hyman",1985,"Honorton, C.",Psi/Ganzfeld,"ganzfeld 効果は実験者・研究品質に依存せず頑健",メタ分析,"28研究(direct hit報告分)",確認できず(hit rate 36.87%は二次資料・要確認),確認できず(Stouffer Z=6.6, p~1e-9は二次資料・要確認),確認できず,No,Yes(Journal of Parapsychology),N/A,N/A,Yes,Yes,"多重解析・file drawer(著者は否定)",★★☆☆☆,確認できず,確認できず,"J. Parapsychology 49:51-91。数値は全て原典未照合"
"A joint communique: The psi ganzfeld controversy",1986,"Hyman, R.; Honorton, C.",Psi/Ganzfeld,"1985年時点DBの有意な効果はselective reporting/multiple analysisでは説明不能。ただしpsiの証拠か否かは不一致。今後の厳格基準を共同策定",合意文書,N/A,N/A,N/A,N/A,N/A(基準として事前登録的要件を提唱),Yes(Journal of Parapsychology),N/A,N/A,No,部分的,"効果の存在は合意、psi解釈は不一致",N/A(方法論文書),確認できず,確認できず,"J. Parapsychology 50:351-364。本領域の分水嶺。基準の逐条内容は原典未照合"
"Does psi exist? Replicable evidence for an anomalous process of information transfer",1994,"Bem, D. J.; Honorton, C.",Psi/Ganzfeld,"autoganzfeld は再現可能な異常情報伝達の証拠",メタ分析(PRL 11シリーズ),"354 sessions(要確認)",確認できず,確認できず,確認できず,部分的(共同声明基準に準拠と主張),Yes(Psychological Bulletin),Yes(自研究室内),No(当時),Yes,Yes,"dynamic target等の事後下位分析、単一研究室",★★☆☆☆,確認できず,確認できず,"Psych Bull 115(1):4-18。hit rate 32-35%の正確値を確認できず"
"Anomaly or artifact? Comments on Bem and Honorton",1994,"Hyman, R.",Psi/Ganzfeld,"autoganzfeld の有意性は事後的下位分析に依存",批判コメント,N/A,N/A,N/A,N/A,No,Yes(Psychological Bulletin),N/A,N/A,No,No,"post-hoc subgroup、独立追試の不在",N/A,確認できず,確認できず,"Psych Bull 115:19-24。存在のみ確認"
"Does psi exist? Lack of replication of an anomalous process of information transfer",1999,"Milton, J.; Wiseman, R.",Psi/Ganzfeld,"共同声明基準に準拠した30研究(7独立研究室)で主効果は再現されない",メタ分析,"k=30, 7研究室(総試行数は確認できず)",0.013(平均効果量),0.24(片側),確認できず,No,Yes(Psychological Bulletin),Yes(追試の集計),Yes,Yes,No,"帰無結果。effect sizeは実質ゼロ",★★★☆☆(否定側の質),確認できず,確認できず,"Psych Bull 125(4):387-391。Stouffer z=0.70。非重み付けStouffer法である点が後に争点化"
"Does psi exist? Comments on Milton and Wiseman's (1999) meta-analysis of ganzfeld research",2001,"Storm, L.; Ertel, S.",Psi/Ganzfeld,"M&W の研究選択・年代切りは恣意的",批判コメント,確認できず,確認できず,確認できず,確認できず,No,Yes(Psychological Bulletin),N/A,N/A,Yes,Yes,"研究選択の自由度",確認できず,確認できず,確認できず,"Psych Bull 127(3):424-433。存在のみ確認"
"Updating the ganzfeld database: A victim of its own success?",2001,"Bem, D. J.; Palmer, J.; Broughton, R. S.",Psi/Ganzfeld,"標準手続き(standardness)の高い研究に限れば効果は有意",メタ分析(事後moderator),"k=40(30+新規10、要確認)",確認できず,確認できず,確認できず,No,Yes(Journal of Parapsychology),N/A,N/A,Yes,Yes,"帰無結果判明後に導入された事後moderator。HARKing/post-hoc subgroupの疑い。追加研究の選択手順が不透明",★☆☆☆☆,確認できず,確認できず,"J. Parapsychology 65。巻号頁・数値とも原典未照合。本領域最大の方法論的争点"
"Meta-analysis of free-response studies, 1992-2008: Assessing the noise reduction model in parapsychology",2010,"Storm, L.; Tressoldi, P. E.; Di Risio, L.",Psi/Ganzfeld,"ganzfeld は非ganzfeld自由反応より高成績でnoise-reductionモデルを支持",メタ分析,"ganzfeld k=29程度(要確認)",確認できず(hit rate 32.2%は要確認),確認できず,確認できず,No,Yes(Psychological Bulletin),N/A,部分的,Yes,Yes,"研究選択、異種研究の混合、QRP非統制、fail-safe Nの不適切さ",★★☆☆☆,確認できず,確認できず,"Psych Bull 136(4):471-485。全数値が原典未照合"
"Meta-analysis that conceals more than it reveals: Comment on Storm et al. (2010)",2010,"Hyman, R.",Psi/Ganzfeld,"Storm et al. のメタ分析は異質研究の混合と選択規準の不透明さで結論を保証しない",批判コメント,N/A,N/A,N/A,N/A,No,Yes(Psychological Bulletin),N/A,N/A,No,No,"研究選択バイアス、統制群の妥当性、少数研究室依存",N/A,確認できず,確認できず,"Psych Bull 136(4):486-490。存在のみ確認"
"A Bayes factor meta-analysis of recent extrasensory perception experiments: Comment on Storm, Tressoldi, and Di Risio (2010)",2013,"Rouder, J. N.; Morey, R. D.; Province, J. M.",Psi/Ganzfeld,"ベイズ再解析では証拠は主張されるほど強くない。fail-safe Nは不適切",ベイズ再解析,"Storm et al.(2010)データ",確認できず(Bayes factor値を確認できず),N/A(ベイズ),確認できず,No,Yes(Psychological Bulletin),N/A,N/A,Yes(再解析),No,"publication bias、少数研究への依存、事前分布の問題",★★★☆☆(否定側の質),確認できず,確認できず,"Psych Bull 139(1):241-247。BF値は最優先で原典確認が必要"
"Testing the Storm et al. (2010) meta-analysis using Bayesian and frequentist approaches: Reply to Rouder et al. (2013)",2013,"Storm, L.; Tressoldi, P. E.; Utts, J.",Psi/Ganzfeld,"ベイズでも効果は支持される",再反論,確認できず,確認できず,確認できず,確認できず,No,Yes(Psychological Bulletin),N/A,N/A,Yes,Yes,"事前分布設定の自由度",確認できず,確認できず,確認できず,"Psych Bull 139(1):248-254。原典未照合"
"Testing for questionable research practices in a meta-analysis: An example from experimental parapsychology",2016,"Bierman, D. J.; Spottiswoode, J. P.; Bijl, A.",Psi/QRP,"超心理学メタ分析データベースにおけるQRPの影響を検証",QRPシミュレーション/メタ研究,確認できず,確認できず,確認できず,確認できず,No,Yes(PLOS ONE),N/A,N/A,Yes(メタ研究),確認できず,"QRP(optional stopping/選択的報告)",確認できず,確認できず,確認できず,"PLOS ONE 11(5):e0153049(要確認)。egress遮断により結論の方向すら確認できず。最優先確認項目"
```

---

## 12. 出典（本セッションで実際に参照した検索結果ページ）

> いずれも WebSearch の結果一覧および要約経由。**原論文本文には egress 遮断によりアクセスできていない。**

- [Ray Hyman & C. Honorton, A joint communique: The psi ganzfeld controversy — PhilPapers](https://philpapers.org/rec/HYMAJC)
- [C. Honorton, Meta-analysis of psi ganzfeld research: A response to Hyman — PhilPapers](https://philpapers.org/rec/HONMOP)
- [Ray Hyman, The ganzfeld psi experiment: A critical appraisal — PhilPapers](https://philpapers.org/rec/HYMTGP)
- [Does psi exist? Lack of replication of an anomalous process of information transfer — University of Hertfordshire Research Profiles](https://researchprofiles.herts.ac.uk/en/publications/does-psi-exist-lack-of-replication-of-an-anomalous-process-of-inf/)
- [Milton & Wiseman 1999 PDF — Koestler Parapsychology Unit (本文は遮断)](https://koestlerunit.wordpress.com/wp-content/uploads/2015/06/milton-wiseman-1999.pdf)
- [Does psi exist? Comments on Milton and Wiseman's (1999) meta-analysis of ganzfeld research — PubMed 11393304](https://pubmed.ncbi.nlm.nih.gov/11393304/)
- [Does psi exist? Replicable evidence... — Semantic Scholar](https://www.semanticscholar.org/paper/Does-psi-exist-Replicable-evidence-for-an-anomalous-Bem-Honorton/1d972d49512147e9b9acbdcf7d5dd23631a77fb6)
- [Bem & Honorton 1994 PDF (本文は遮断)](https://www.alice.id.tue.nl/references/bem-honorton-1994.pdf)
- [Ganzfeld ESP — Psi Encyclopedia, SPR (本文は遮断／R5により手掛かり扱い)](https://psi-encyclopedia.spr.ac.uk/articles/ganzfeld-esp/)
- [Meta-Analysis in Parapsychology — Psi Encyclopedia (同上)](https://psi-encyclopedia.spr.ac.uk/articles/meta-analysis-parapsychology/)
- [Meta-Analysis That Conceals More Than It Reveals: Comment on... — ResearchGate (書誌のみ)](https://www.researchgate.net/publication/44689724_Meta-Analysis_That_Conceals_More_Than_It_Reveals_Comment_on)
- [Anomaly or Artifact? Comments on Bem and Honorton — ResearchGate (書誌のみ)](https://www.researchgate.net/publication/232439669_Anomaly_or_artifact_Comments_on_Bem_and_Honorton)
- [Milton/Wiseman Meta-analysis 解説 — J. Utts (本文は遮断)](https://ics.uci.edu/~jutts/MWAnalysis.pdf)
