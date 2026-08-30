# A05 / D3c: Bell の定理・Bell テスト・contextuality・no-signalling

担当: D3c（量子力学と観測者 — Bell 系）
作成日: 2026-08-28

---

## 0. 検証条件の開示（重要 / R4・R6 遵守のため）

本セッションでは **外部 URL への直接フェッチ（WebFetch / curl）が組織のエグレスポリシーにより全面的にブロック**されていた（`arxiv.org`, `journals.aps.org`, `link.aps.org`, `www.nature.com`, `www.nobelprize.org`, `pmc.ncbi.nlm.nih.gov`, `ui.adsabs.harvard.edu`, `liu.diva-portal.org` などすべて 403 / EGRESS_BLOCKED）。加えて WebSearch の呼び出し予算（200 回）がセッション共有で枯渇した。

したがって本レポートの検証水準は次の 3 段階で明示する:

- **[V1] 検索インデックス経由で原論文の抄録本文・書誌が確認できたもの**（出版社・arXiv・PubMed の抄録テキストが検索結果に現れたもの）
- **[V2] 書誌情報（誌名・巻・ページ・DOI 相当 URL）は確認できたが、本文数値は未確認**
- **[V3] 確認できず**（記載しないか、明示的に「確認できず」と書く）

**フルテキスト PDF を自分で開いて逐語確認した項目はゼロである。** Phase 2 以降でフルテキストにアクセスできる環境が得られた場合、下記の [V2]/[V3] 項目を再検証すること。

---

## 1. 概要

Bell の定理と loophole-free Bell テストは、本調査の中心命題（「意識・意図が物理現実に直接影響する」）に対して **二重の役割**を持つ。

1. **肯定側が援用しがちな根拠**: 「量子もつれは非局所的だから、意識も遠隔作用できる／量子は観測者に反応する」
2. **実際に確立している内容**: Bell の定理が排除するのは **局所実在論（局所性 + 測定独立性を満たす隠れ変数理論）**であり、「実在が存在しない」でも「意識が結果を作る」でもない。むしろ **no-signalling 定理**により、もつれを使って情報（＝意図・命令・メッセージ）を送ることは量子力学の枠内で**不可能であることが定理として証明されている**。

つまり Bell 系の物理は、意識–物理因果仮説を**支持しない**どころか、その最も具体的な形（「もつれで意図が伝わる」）に対して**理論的な禁止条項**を与える。ただし後述のとおり、これは「意識が物理に影響しない」ことの一般的証明ではない（R11: absence of evidence ≠ evidence of absence／定理の適用範囲を超えて拡大解釈しない）。

**エビデンス水準（物理学として）**: Level 6（主流科学で広く認められている）／分類 A／★★★★★
**エビデンス水準（「意識が結果を作る」主張への支持として）**: Level 0（そもそも支持しない）／該当主張は分類 D

---

## 2. Bell の定理が排除するもの / 排除しないもの

### 2.1 原論文（書誌）

| 論文 | 書誌 | DOI | 検証 |
|---|---|---|---|
| J. S. Bell, "On the Einstein Podolsky Rosen Paradox" | *Physics Physique Fizika* **1**(3), 195–200 (1964) | 10.1103/PhysicsPhysiqueFizika.1.195 | [V2] APS の DOI リンクと書誌を確認。本文逐語は未取得 |
| J. F. Clauser, M. A. Horne, A. Shimony, R. A. Holt, "Proposed Experiment to Test Local Hidden-Variable Theories" | *Phys. Rev. Lett.* **23**, 880 (1969) | 10.1103/PhysRevLett.23.880 | [V1] 抄録内容を確認 |

CHSH 1969 の抄録（検索インデックス経由で確認した内容の要約）: Bell の定理を**実行可能な実験に適用できる形に一般化**し、量子力学の予言が局所隠れ変数理論の族全体と両立しないことを示す。Kocher–Commins の光子偏光相関実験の拡張が量子力学と局所隠れ変数理論の決定的判別を与える、とする。[V1]

### 2.2 Bell の定理の前提（何を仮定しているか）

Bell 不等式の導出には、少なくとも次が必要である:

1. **隠れ変数（実在性）の存在** — 測定前に系の状態を記述する変数 λ があり、測定結果の確率が λ・設定に依存して定まる。
2. **局所性（local causality）** — λ を与えたとき、A 側の結果確率は B 側の**設定**にも**結果**にも依存しない（parameter independence + outcome independence）。
3. **測定独立性（measurement independence / freedom of choice / statistical independence）** — 測定設定 a, b の選択は λ と統計的に独立: ρ(λ|a,b) = ρ(λ)。
4. （暗黙）**単一の実測結果が生じること** — 各測定が一つの確定した結果を持つ。

**定理**: 1+2+3（+4）を満たすいかなる理論も、量子力学が予言する（そして実験で観測される）相関を再現できない。

### 2.3 したがって「排除されるのは何か」

排除されるのは **「局所性と測定独立性を同時に満たす隠れ変数理論の全体」** である。実験結果を受け入れるなら、次の**少なくとも一つ**を放棄しなければならない:

- **局所性を放棄** → ボーム力学（de Broglie–Bohm）。これは**明示的に実在論的**であり、粒子は常に確定した位置を持つ。非局所的な導波（quantum potential）で Bell 相関を再現する。
- **単一結果を放棄** → エヴェレット（多世界）解釈。実在論的かつ局所的だが「結果は一つ」を捨てる。
- **測定独立性を放棄** → superdeterminism / retrocausality。設定選択と λ が相関しているとする立場。
- **「隠れ変数がある」を放棄** → 標準的なコペンハーゲン系解釈、QBism、情報理論的解釈など。

### 2.4 俗説との違い（R9 の核心）

| 俗説 | 実際 |
|---|---|
| 「Bell の定理は実在が存在しないことを証明した」 | **誤り。** ボーム力学も多世界も完全に実在論的で、実験と両立する。排除されたのは *局所* 実在論であって「実在」一般ではない。実在を保持したまま局所性を捨てる選択肢が現に存在する。 |
| 「Bell テストは観測者＝意識が結果を決めることを示した」 | **誤り。** Bell 導出にも実験にも「意識」は一切現れない。λ・設定・結果はすべて物理変数であり、loophole-free テストの設定選択は物理乱数発生器（後述の BIG Bell Test のみ人間を*乱数源として*使用）が担う。 |
| 「もつれは瞬時に情報を送る」 | **誤り。** no-signalling 定理（§5）。相関は古典通信で記録を突き合わせて初めて見えるため、光速を超える情報伝達は生じない。 |
| 「非局所性は必ず超光速の因果を意味する」 | **不正確。** Bell が示すのは「局所因果性 + 測定独立性 + 隠れ変数」の同時成立不可能性であり、どの前提を捨てるかは解釈依存。多世界のように非局所性を導入しない読み方も存在する。 |

**Zeland / 引き寄せ文脈への含意**: 「量子力学は観測が現実を作ることを示した → だから意図が現実を作る」という推論は、Bell の定理からは**一切導かれない**。Bell が扱うのは「測定設定という物理的自由度」と「相関」の関係であって、実験者の心的状態と結果の関係ではない。

---

## 3. loophole-free Bell テスト一覧

### 3.1 主要 3 本（2015 年）+ cosmic Bell + BIG Bell Test

| 実験 | 書誌 / DOI | 系 | 距離 | 試行数・統計量 | p 値 / 有意性 | 閉じた loophole | 検証 |
|---|---|---|---|---|---|---|---|
| **Hensen et al. 2015** "Loophole-free Bell inequality violation using electron spins separated by 1.3 kilometres" | *Nature* **526**, 682–686 (2015); 10.1038/nature15759 | ダイヤモンド NV 中心の電子スピン（event-ready entanglement swapping） | **1.3 km**（Delft 学内 2 拠点） | **245 試行**、CHSH **S = 2.42 ± 0.20** | **P ≤ 0.039**（デバイスにメモリを許した null hypothesis test を含む） | **detection（検出）+ locality（局所性）を同時に閉じた初の実験**。スピン読み出しが高効率のため fair-sampling 仮定不要 | [V1] 抄録数値を確認 |
| **Giustina et al. 2015** "Significant-Loophole-Free Test of Bell's Theorem with Entangled Photons" | *Phys. Rev. Lett.* **115**, 250401 (2015); 10.1103/PhysRevLett.115.250401 | 偏光もつれ光子対 + 超伝導 TES 検出器 | 確認できず（ウィーンの実験室内、数十 m 規模と報告されているが本セッションでは数値未確認） | CH–Eberhard パラメータ **J = 7.27 × 10⁻⁶**、測定時間 **3510 秒**。heralding efficiency **78.6% / 76.2%** | **p ≤ 3.74 × 10⁻³¹**（**11.5 σ** 相当） | detection + locality + 高速設定生成 | [V1] 抄録数値を確認。距離のみ [V3] |
| **Shalm et al. 2015** "Strong Loophole-Free Test of Local Realism" | *Phys. Rev. Lett.* **115**, 250402 (2015); 10.1103/PhysRevLett.115.250402 | 偏光もつれ光子対 + 高効率低雑音単一光子検出器（NIST） | 確認できず（すべての Bell テスト事象が **空間的（spacelike）分離**であることは抄録で確認） | 試行数の具体値は確認できず | **p = 5.9 × 10⁻⁹**。局所実在系が測定選択を予測しうる度合いを補正した **調整後の最小 p 値 = 2.3 × 10⁻⁷** | detection（fair-sampling 仮定不要）+ locality。高速乱数発生器で設定選択 | [V1] 抄録数値を確認。距離・試行数は [V3] |
| **Handsteiner et al. 2017** "Cosmic Bell Test: Measurement Settings from Milky Way Stars" | *Phys. Rev. Lett.* **118**, 060401 (2017); 10.1103/PhysRevLett.118.060401 | 偏光もつれ光子 + **天の川の恒星の実時間観測**で設定選択 | 確認できず | 2 系列 | **p ≲ 1.8 × 10⁻¹³** および **p ≲ 4.0 × 10⁻³³** | **freedom-of-choice（測定独立性）** loophole を約 **600 年**過去まで押し戻す（局所実在的影響が設定を仕組めた最も新しい時刻） | [V1] 抄録数値を確認 |
| **Rauch et al. 2018** "Cosmic Bell Test Using Random Measurement Settings from High-Redshift Quasars" | *Phys. Rev. Lett.* **121**, 080403 (2018); 10.1103/PhysRevLett.121.080403; PMID 30192604 | 偏光もつれ光子 + **高赤方偏移クェーサー光子の波長**の実時間測定で設定選択 | 確認できず | — | **9.3 σ** の有意な違反 | freedom-of-choice を **約 78 億年前**まで押し戻す。実験の過去光円錐の**時空体積の 96%** からこの種の機構を排除 | [V1] 抄録数値を確認 |
| **BIG Bell Test Collaboration 2018** "Challenging local realism with human choices" | *Nature* **557**, 212–216 (2018); 10.1038/s41586-018-0085-3; PMID 29743691 | 光子・単一原子・原子アンサンブル・超伝導デバイス（**5 大陸 12 研究室 13 実験**） | 各実験に依存 | 参加者 **約 100,000 人**が **97,347,490 ビット**の二値選択を生成。2016/11/30 の 12 時間で **> 1,000 bit/s** を持続供給 | 「観測された相関は局所実在論および他の実在論的立場と強く矛盾する」（抄録） | **freedom-of-choice** を人間の選択で担保（後述 §4） | [V1] 抄録数値を確認 |

補足実験:
- **Hensen et al. 2016**, "Loophole-free Bell test using electron spins in diamond: second experiment and additional analysis", *Scientific Reports* **6**, 30289 (2016); 10.1038/srep30289 — 第 2 実験と追加解析。[V2]
- **超伝導回路による loophole-free Bell test**（PMC10172133 として索引されている論文が存在することを確認）— 書誌詳細 [V3]。

### 3.2 批判・コメント論文（R2 遵守: 肯定側だけ集めない）

Bell テストにも査読外／査読付きの批判が存在する。**タイトル・arXiv 番号は確認済み [V2]、内容の逐語検証は未実施**:

- arXiv:1602.06870 — "Comment on 'Loophole-free Bell inequality violation using electron spins separated by 1.3 kilometers'"
- arXiv:1602.01859 — "Comment on 'Significant-Loophole-Free Test of Bell's Theorem with Entangled Photons'"
- arXiv:1705.04140 — "Comment on 'Cosmic Bell Test: Measurement Settings from Milky Way Stars'"
- Bednorz, "Test of the no-signaling principle in the Hensen loophole-free CHSH experiment"（データ中の no-signalling 破れの検定）
- D. A. Graft, "Anomalous Postselection in the Hensen et al. Bell Test"
- レビュー: arXiv:1805.09289 "Loophole-free Bell tests and the falsification of local realism"

**評価**: これらは主に統計処理・後選択・有限標本補正に関する技術的指摘であり、**「局所実在論は排除された」という主流の結論を覆した独立検証は確認できなかった**。逆に、複数の独立グループ（Delft / Vienna / NIST / さらに超伝導回路系）が**異なる物理系・異なる装置**で同じ結論に到達している点は、Level 3–6 を満たす典型例である。

---

## 4. BIG Bell Test と「人間の選択」— 誤読の防止

BIG Bell Test は肯定側にとって最も誤用されやすい実験なので、機能を正確に切り分ける。

### 4.1 何をした実験か

Bell 不等式の導出には**測定独立性**（設定選択が隠れ変数 λ と相関しないこと）が必要である。物理乱数発生器を使う限り、原理的には「その乱数発生器自体が λ と相関していた」という超決定論的抜け穴を完全には閉じられない。Bell 自身が「人間の自由意志による選択を使えばこの抜け穴に対する我々の直観的抵抗を最大化できる」という趣旨の議論をしていた。

BIG Bell Test はこれを実装した: **約 10 万人**がオンラインゲームで予測困難なビット列を高速入力し、**97,347,490 ビット**が 5 大陸 12 研究室の 13 実験に配信され、**各測定設定を人間由来のビットで選択**した。[V1]

### 4.2 これが示すこと / 示さないこと

| 誤読 | 実際 |
|---|---|
| 「人間の意識が実験結果を作った」 | **誤り。** 人間は **測定設定を選ぶ乱数源**として使われただけ。観測された相関は量子力学の予言どおりであり、人間が「もっと強い相関を願った」ことで相関が変化した、という結果は報告されていない。 |
| 「人間の意図が量子系に届いた証拠」 | **誤り。** 実験の従属変数は「相関が局所実在論の上限を超えるか」であり、参加者の意図・期待は独立変数として操作されていない。参加者の心的状態と結果の関係は**そもそも測定されていない**。 |
| 「自由意志が証明された」 | **誤り。** 実験は自由意志を仮定して測定独立性を担保したのであって、自由意志を検証したのではない（循環を避ける設計上の前提）。 |
| 正しい読み方 | **測定独立性という前提の、より人間直観に訴える形での担保。** これにより「Bell の結論は隠れた設定選択のバイアスの産物ではないか」という反論の説得力がさらに下がった。 |

**要点**: BIG Bell Test は「意識が現実を作る」の**証拠ではなく**、むしろ「局所実在論はもう擁護できない」という結論を**強化した実験**である。そしてその結論は §2.4 のとおり「意識が結果を決める」を意味しない。

### 4.3 cosmic Bell tests の位置づけ

Handsteiner 2017（銀河系の恒星光）と Rauch 2018（クェーサー光）は同じ freedom-of-choice loophole を**人間ではなく宇宙論的スケールの過去事象**で閉じにいったもの。人間乱数と宇宙乱数の両方向から同じ抜け穴を攻めた点で相補的である。Rauch 2018 は「実験の過去光円錐の時空体積の 96% から局所実在的機構を排除」と述べている [V1]。

---

## 5. no-signalling の帰結

### 5.1 定理の内容と証明の要点

**主張**: もつれ状態にある二者 A, B について、B 側でどんな局所操作（測定・ユニタリ・POVM・測定基底の変更・測定するかしないかの選択）を行っても、**A 側の局所統計は一切変化しない**。

**証明の骨子**（量子力学の形式から導かれる定理であって経験則ではない）:

1. A の任意の局所測定の統計は、還元密度行列 ρ_A = Tr_B(ρ_AB) のみで決まる。
2. B 側の局所操作は、B のヒルベルト空間にのみ作用する CPTP 写像（Kraus 演算子 {K_i}、Σ_i K_i†K_i = I）として書ける。
3. 操作後の全体状態は ρ' = Σ_i (I ⊗ K_i) ρ (I ⊗ K_i†)。
4. その B 上のトレースを取ると、トレースの巡回性と完全性関係 Σ_i K_i†K_i = I から **ρ'_A = Tr_B(ρ') = Tr_B(ρ) = ρ_A**。
5. よって A の周辺確率 p(a|x, y) は B の設定 y に依存しない: **p(a|x, y) = p(a|x)**。

**帰結**: Bell 相関は **A と B の記録を古典通信で突き合わせて初めて可視化される**。古典通信は光速に縛られるため、もつれ単独では超光速通信も、いかなる意味の情報伝達も生じない。

### 5.2 原典

- G. C. Ghirardi, A. Rimini, T. Weber, "A general argument against superluminal transmission through the quantum mechanical measurement process", *Lettere al Nuovo Cimento* **27**(10), 293–298 (1980). [V2] — 一般的証明として最初期のもの。
- P. H. Eberhard 系の議論、Eberhard & Ross（相対論的量子場理論における微視的因果律との関係）も同系統。**本セッションでは書誌未確認 [V3]**。
- 場の理論版: arXiv:2309.07715 "A proof that no-signalling implies microcausality in quantum field theory"（タイトルのみ確認 [V2]）。

### 5.3 「意識による遠隔作用」主張への制約

no-signalling が課す制約は具体的かつ強い:

1. **「量子もつれで人間の意図・思念・情報が伝わる」という主張は、量子力学の形式内では定理により否定される。** これは「まだ証拠がない」ではなく「もし成立するなら量子力学そのものが破れている」という水準の主張である。
2. 主張者が「量子力学を超えた新物理」を持ち出す場合、その新物理は **相対論的因果律との整合**という追加の重い負担を負う（no-signalling は QM と特殊相対論の両立を担保する条件でもある）。
3. **経験的にも検証されている**: Bell テストのデータは通常 no-signalling 条件そのものを検定しており（例: Hensen データに対する Bednorz の no-signalling 検定 [V2]）、破れは報告されていない。
4. **重要な留保（R11）**: no-signalling が禁じるのは「もつれを通信路として使うこと」であって、「意識が何らかの未知の物理経路で外界に影響する」という**より一般的な仮説一般を論理的に排除するものではない**。ただし、その仮説を量子もつれで基礎づけようとする試みは、no-signalling により**具体的な機構を失う**。

---

## 6. contextuality（Kochen–Specker）

### 6.1 原論文

- S. Kochen, E. P. Specker, "The Problem of Hidden Variables in Quantum Mechanics", *Journal of Mathematics and Mechanics* **17**(1), 59–87 (1967)。A. M. Gleason により journal へ communicate された。[V2]
  - 再録版 DOI: 10.1007/978-94-010-1795-4_17（Springer, *The Logico-Algebraic Approach to Quantum Mechanics*）[V2]
  - **原掲載誌の DOI は確認できず**（*J. Math. Mech.* は現 *Indiana Univ. Math. J.* に継承されている）。

### 6.2 定理の内容

Hilbert 空間の次元 d ≥ 3 において、次を同時に満たす値割り当ては存在しない:

1. **非文脈的（non-contextual）**: すべての観測可能量 A に確定値 v(A) を割り当て、その値は「A と**どの可換な観測可能量の組（context）と一緒に測るか**」に依存しない。
2. **関数関係の保存**: 可換な観測可能量の組について f(A, B, ...) の値が f(v(A), v(B), ...) に一致する。

つまり量子力学は **non-contextual hidden variable theory と両立しない**。Bell の定理が「局所性」を落とすのに対し、KS は「非文脈性」を落とす。Bell 非局所性は contextuality の特殊ケース（空間的に分離した context）とみなせる。

### 6.3 現代の実験

| 実験 | 書誌 | 系 | 検証 |
|---|---|---|---|
| Kirchmair et al. 2009, "State-independent experimental test of quantum contextuality" | *Nature* **460**, 494–497 (2009) | 単一トラップイオン（qutrit）。**状態非依存**の KS 型不等式の破れ | [V2]（DOI 未確認） |
| Bartosik et al. 2009, "Experimental Test of Quantum Contextuality in Neutron Interferometry" | *Phys. Rev. Lett.* **103**, 040403 (2009) | 中性子干渉計 | [V2]（DOI は PRL 規則から 10.1103/PhysRevLett.103.040403 と推定、要確認） |
| Amselem, Rådmark, Bourennane, **Cabello** 2009, "State-Independent Quantum Contextuality with Single Photons" | *Phys. Rev. Lett.* **103**, 160405 (2009) | 単一光子 | [V2]（DOI 同上の推定、要確認） |
| "Significant loophole-free test of Kochen–Specker contextuality using two species of atomic ions" | *Science Advances* (2022), 10.1126/sciadv.abk1660; PMC8827658 | 2 種のイオン。**loophole-free 版 KS テスト** | [V2] |
| "State-independent test of quantum contextuality with either single photons or coherent light" | *npj Quantum Information* (2021), 10.1038/s41534-021-00492-1 | 単一光子／コヒーレント光 | [V2] |

### 6.4 「観測者の心が結果を選ぶ」ではない理由

contextuality の「文脈」とは **どの物理的測定手続きを実行したか（どの可換観測量の組を一緒に測ったか）** であって、実験者の心的状態ではない。誤読を潰す:

1. **文脈＝装置構成である。** 「測定 A を、B と一緒に測るか C と一緒に測るか」で結果統計が変わりうる、というのは**装置の物理的配置**の話。同じ装置構成なら、実験者が何を願おうと結果分布は変わらない。
2. **結果は依然としてランダムで、確率は量子力学が決める。** 心が特定の結果を「選ぶ」余地は現れない。
3. **no-disturbance / no-signalling 条件が保たれる。** contextuality 実験では、ある観測量の周辺分布が「どの文脈で測ったか」に依存しないこと（no-disturbance）が実験的にチェックされる。したがって文脈の選択を通じて情報を送ることもできない。
4. **実験には人間が介在しない。** トラップイオン・中性子・単一光子で、自動化された装置により実行されている。
5. **「実在の否定」でもない。** KS が排除するのは *非文脈的* 隠れ変数であり、**文脈的**隠れ変数理論（例: ボーム力学）は生き残る。ボーム力学は明白に実在論的である。

---

## 7. 脳–脳相関（「もつれで意図が伝わる」型）主張の検証

「entangled EEG / brain correlation」系の主張について、確認できた範囲を列挙する。**この節は §5 の no-signalling とセットで読む必要がある**: これらの研究が仮に真の効果を報告していたとしても、量子もつれによる説明は no-signalling 定理と衝突する。

| 研究 | 書誌 | デザイン / N | 報告結果 | 追跡 | 検証 |
|---|---|---|---|---|---|
| **Grinberg-Zylberbaum et al. 1994**, "The Einstein–Podolsky–Rosen Paradox in the Brain: The Transferred Potential" | *Physics Essays* 7 とされる | ペア EEG、"transferred potential" | 相関を報告 | **本セッションでは書誌・数値・追試状況ともに確認できず** | **[V3] 確認できず** |
| **Wackermann, Seiter, Keibel, Walach 2003**, "Correlations between brain electrical activities of two spatially separated human subjects" | *Neuroscience Letters* **336**, 60–64 (2003) | 遮蔽室に分離したペアから 6ch EEG 同時記録。一方に視覚パターン反転刺激、他方は無刺激で安静 | 「非刺激側の被験者の多くで、信号比が参照分布から有意に逸脱」 | 同誌に **"Comments on ..." という批判レター**が掲載されている（著者名は確認できず）。**Ambach による改良セットアップでの追試では、帰無仮説からの逸脱は出たものの「先行結果と整合させにくい混乱したパターン」** | [V1] 抄録／[V2] 批判レターの存在 |
| **Ambach**（2008 頃）, "Correlations between the EEGs of two spatially separated subjects — a replication study" | *European Journal of Parapsychology* **23** | 改良版追試 | **先行の陽性結果を再現せず。**「先行の陽性結果は不適切な統計解析に由来する可能性が高い」との評価 | — | [V2]（EJP v23 の PDF の存在と要旨を確認、ページ数未確認） |
| **Standish, Kozak, Johnson, Richards 2004**, "Electroencephalographic evidence of correlated event-related signals between the brains of spatially and sensory isolated human subjects" | *J. Altern. Complement. Med.* **10**(2), 307–314 (2004); PMID 15165411 | 遮音室で 10 m 分離したペア、後頭部 EEG 同時記録。**N = 60** | **60 名中 5 名（女 4 / 男 1）**で、送り手の刺激 ON 時に有意に高い脳活性化（p < 0.01） | 独立追試は確認できず | [V1] |
| **Radin 2004**, "Event-related electroencephalographic correlations between isolated human subjects" | *J. Altern. Complement. Med.* **10**(2) (2004); PMID 15165412 | 同上系統 | **本セッションでは結果数値を確認できず** | 独立追試は確認できず | [V2]（書誌・PMID のみ） |
| **Moulton & Kosslyn 2008**, "Using Neuroimaging to Resolve the Psi Debate" | *J. Cogn. Neurosci.* **20**(1), 182–192 (2008); DOI 10.1162/jocn.2008.20009; PMID 18095790 | **fMRI**。テレパシー／透視／予知のいずれかが存在すれば陽性が出る設計。生物学的・情動的に関係の深いペア（双子を含む）、情動刺激を使用し psi に有利な条件を最大化 | **完全な帰無結果**: psi 刺激と非 psi 刺激は区別できない神経応答を惹起。一方、同一刺激の覚醒度の差は期待どおりの賦活パターン差を生じた（＝手法の感度は担保されている） | 肯定側からの再解釈はあるが、本セッションでは追跡できず | [V1] |
| **2024 年 Frontiers の一卵性双生児研究**, "Brain functional connectivity correlates of anomalous interaction between sensorily isolated monozygotic twins" | *Front. Hum. Neurosci.* 10.3389/fnhum.2024.1388049 (2024) | 双生児ペアの機能的結合 | **本セッションでは結果・N・p 値を確認できず** | — | [V2]（書誌のみ） |

### 7.1 この文献群に対する評価

1. **N が小さく、post hoc の被験者選抜が疑われる**: Standish 2004 は 60 名中 5 名のみ陽性。これは multiple comparisons を補正しないと p < 0.01 という数値がほぼ無意味になる典型パターン（60 名 × 複数指標なら偶然の陽性が期待値として出る）。**publication bias / selective reporting / optional stopping の余地が大きい。**
2. **独立追試が成功していない**: 最も体系的な追試（Ambach）は陽性を再現せず、統計手法の不適切さを指摘している。
3. **最も感度と設計品質の高い研究が帰無**: Moulton & Kosslyn 2008 は psi に有利な条件を意図的に整えた上で明確な帰無結果を出し、しかも positive control（覚醒度差）で手法の感度を示している。これは「absence of evidence」ではなく **設計上意味のある null** に近い。
4. **掲載誌の分布**: 陽性側は *J. Altern. Complement. Med.*、*European Journal of Parapsychology*、*Physics Essays* など、主流神経科学誌ではない媒体に偏る（*Neuroscience Letters* は例外だが、同誌に批判レターが掲載されている）。
5. **メカニズムの不在**: 仮に相関が実在しても、「量子もつれ」による説明は §5 の no-signalling と衝突する。マクロで温かく湿った脳が数十分〜数時間スケールでコヒーレンスを保つという追加の困難（デコヒーレンス、D4 担当領域）も加わる。
6. **事前登録**: いずれの陽性研究についても preregistration は確認できなかった。

**判定**: Level 1–2 は満たす（論文は存在し、統計的有意と報告されたものがある）。**Level 3（独立追試の成功）を満たさない。** メタ分析（Level 4）は本セッションでは確認できず。分類 **D**（現在の証拠では支持されない）／**★☆☆☆☆**。

---

## 8. 2022 年ノーベル物理学賞の位置づけ

- 受賞: **Alain Aspect, John F. Clauser, Anton Zeilinger**（2022 年物理学賞）
- 公式な授賞理由（複数の公式ページで一致を確認 [V1]）:
  > "for experiments with entangled photons, establishing the violation of Bell inequalities and pioneering quantum information science"
- 公式 scientific background 文書: *Scientific Background on the Nobel Prize in Physics 2022*, The Nobel Committee for Physics — `https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2022-4.pdf`
- **本セッションでは nobelprize.org へのアクセスがエグレスポリシーで遮断され、当該 PDF の逐語引用は取得できなかった [V3]。** R4 に従い、**内容の逐語引用は行わない。** Phase 2 で要再取得。

確認できた範囲での重要な観察:

1. 授賞理由の文言は **"the violation of Bell inequalities"（Bell 不等式の破れ）** であり、「観測者が現実を作ることの証明」でも「意識の役割の実証」でもない。授賞対象は **entangled photons を用いた実験**と **quantum information science の開拓**である。
2. 公式解説の枠組みは終始 **local realism / hidden variables**（局所実在論／隠れ変数）という**物理理論クラスの棄却**として記述されており、consciousness / mind / intention は授賞理由にも公式解説の枠組みにも現れない。[V1 の範囲での確認]
3. 受賞成果の応用として公式に強調されているのは **quantum information science**（量子暗号・量子テレポーテーション・デバイス非依存乱数生成）であり、これらはいずれも no-signalling を前提に設計された技術である。つまりノーベル賞級に確立した成果そのものが「もつれで情報は送れない」ことを工学的前提としている。
4. Scientific American の "The Universe Is Not Locally Real..." のような**一般報道の見出しですら "locally real"（局所実在的）と限定を付けている**。にもかかわらず一般流通の言説では「locally」が脱落して「現実は実在しない」になる — これが本調査で潰すべき典型的な変形である。

**注意（R5）**: 上記 4 の Scientific American は一次資料ではなく、言説変形の例示として挙げたのみ。

---

## 9. Level 判定

| 主張 | Level | 分類 | Evidence | 根拠 |
|---|---|---|---|---|
| Bell 不等式は実験で破られている | **L6** | **A** | ★★★★★ | 3 系統以上の独立グループ・独立物理系での loophole-free 実験、p 値 10⁻⁹〜10⁻³¹、2022 年ノーベル賞 |
| 局所実在論（局所性 + 測定独立性 + 隠れ変数）は棄却される | **L6** | **A** | ★★★★★ | 同上。ただし「どの前提を捨てるか」は未決着（解釈問題） |
| 「Bell の定理は実在の非存在を示す」 | — | **D** | ☆☆☆☆☆ | ボーム力学・多世界という実在論的な生存解が現存 |
| 「Bell テストは意識が結果を決めることを示す」 | — | **D** | ☆☆☆☆☆ | 定理にも実験にも意識変数が存在しない |
| no-signalling（もつれで情報伝達不可） | **L6** | **A** | ★★★★★ | 量子力学の形式から導かれる定理。Bell 実験データでも常時検定されている |
| 「量子もつれで人間の意図が伝わる」 | — | **D**（no-signalling に照らせば E に近い扱いも可能） | ☆☆☆☆☆ | 定理による禁止 + 実験的裏付けの欠如 |
| KS contextuality は実験的に確認されている | **L6** | **A** | ★★★★★ | イオン・中性子・光子での状態非依存テスト、loophole-free 版も |
| 「contextuality は観測者の心が結果を選ぶことを意味する」 | — | **D** | ☆☆☆☆☆ | 文脈＝装置構成。no-disturbance が保たれる |
| 「BIG Bell Test は人間の意識の物理的効果を示した」 | — | **D** | ☆☆☆☆☆ | 人間は乱数源。意図は独立変数として操作されていない |
| 分離した被験者間の EEG 相関（脳–脳相関） | **L2 止まり** | **D** | ★☆☆☆☆ | 独立追試（Ambach）で再現せず。最高品質研究（Moulton & Kosslyn 2008 fMRI）は帰無。小 N・post hoc 選抜・非主流誌 |

---

## 10. 確認できなかった事項（要再検証）

**方法上の制約**: 本セッションでは arXiv・APS・Nature・NobelPrize.org・PubMed Central 等への直接アクセスが組織のエグレスポリシーで遮断され（403）、さらに WebSearch 予算が枯渇した。以下は Phase 2 でフルテキスト確認すること。

1. **Bell 1964 の本文逐語**（特に局所性条件の定式化 §2 の式）。
2. **Giustina 2015 / Shalm 2015 の測定局間距離と総試行数**。
3. **Shalm 2015 の設定選択に使われた乱数源の詳細**（複数の独立乱数源＋文化的データ由来の擬似乱数列を併用したと記憶しているが、本セッションでは未確認）。
4. **2022 年ノーベル賞 scientific background PDF の逐語引用** — §8 で最も重要。URL: `https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2022-4.pdf`
5. **Kochen–Specker 1967 の原掲載誌 DOI**（Springer 再録版 DOI のみ確認）。
6. **Kirchmair 2009 (Nature 460:494) の DOI**、Bartosik 2009 / Amselem 2009 の DOI 実値（PRL 規則からの推定は行ったが未確認）。
7. **Grinberg-Zylberbaum et al. 1994** の書誌・数値・追試（Sabell/Clarke/Fenwick らによる追試の有無を含め）— **全面的に確認できず**。
8. **Radin 2004 (JACM 10) の N・効果量・p 値**。
9. **Wackermann 2003 に対する批判レターの著者名と論旨**。
10. **Ambach 2008 の正確な巻号ページと N**。
11. **2024 Frontiers 双生児研究の N・結果・事前登録の有無**。
12. **脳–脳相関領域のメタ分析の有無**（L4 判定のため）。
13. **Eberhard の no-signalling 原論文の書誌**。
14. **超伝導回路による loophole-free Bell test の書誌**（PMC10172133）。

---

## 11. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"On the Einstein Podolsky Rosen Paradox",1964,"Bell J.S.","Quantum foundations","局所隠れ変数理論は量子力学の相関を再現できない","Theoretical",NA,NA,NA,NA,"No","Yes","N/A","N/A","N/A","No (意識仮説を支持しない)","該当なし（数学的定理）","★★★★★","10.1103/PhysicsPhysiqueFizika.1.195","https://link.aps.org/doi/10.1103/PhysicsPhysiqueFizika.1.195","排除対象は局所性+測定独立性+隠れ変数の同時成立。実在一般でも意識でもない。本文逐語は未確認"
"Proposed Experiment to Test Local Hidden-Variable Theories",1969,"Clauser J.F.; Horne M.A.; Shimony A.; Holt R.A.","Quantum foundations","Bellの定理を実行可能な実験形式へ一般化(CHSH不等式)","Theoretical",NA,NA,NA,NA,"No","Yes","N/A","N/A","N/A","No","該当なし","★★★★★","10.1103/PhysRevLett.23.880","https://link.aps.org/doi/10.1103/PhysRevLett.23.880","Kocher-Commins実験の拡張を提案。抄録内容を検索経由で確認"
"Loophole-free Bell inequality violation using electron spins separated by 1.3 kilometres",2015,"Hensen B. et al.","Quantum foundations","検出と局所性のloopholeを同時に閉じたBell不等式の破れ","Experimental (NV centre spins)","245 trials","S = 2.42 ± 0.20 (CHSH)","P <= 0.039",NA,"No","Yes","Yes (同グループ第2実験 Sci Rep 6:30289, 2016)","Yes (Giustina 2015 / Shalm 2015 が独立系で同結論)","N/A","No (意識仮説を支持しない)","該当なし","★★★★★","10.1038/nature15759","https://www.nature.com/articles/nature15759","距離1.3km(Delft)。event-ready entanglement。批判コメント arXiv:1602.06870 等あり"
"Significant-Loophole-Free Test of Bell's Theorem with Entangled Photons",2015,"Giustina M. et al.","Quantum foundations","主要loopholeを同時に閉じたBell不等式の破れ","Experimental (entangled photons, TES)","3510 s 測定","CH-Eberhard J = 7.27e-6; 11.5 sigma","p <= 3.74e-31",NA,"No","Yes","N/A","Yes (Hensen 2015 / Shalm 2015)","N/A","No","該当なし","★★★★★","10.1103/PhysRevLett.115.250401","https://link.aps.org/doi/10.1103/PhysRevLett.115.250401","heralding efficiency 78.6%/76.2%。測定局間距離は本調査で未確認。Comment arXiv:1602.01859 あり"
"Strong Loophole-Free Test of Local Realism",2015,"Shalm L.K. et al.","Quantum foundations","局所実在論の棄却","Experimental (entangled photons, NIST)","確認できず","p値で報告","p = 5.9e-9 (調整後最小 p = 2.3e-7)",NA,"No","Yes","N/A","Yes (Hensen 2015 / Giustina 2015)","N/A","No","該当なし","★★★★★","10.1103/PhysRevLett.115.250402","https://link.aps.org/doi/10.1103/PhysRevLett.115.250402","全Bellテスト事象が空間的分離。fair-sampling仮定不要。試行数・距離は未確認"
"Cosmic Bell Test: Measurement Settings from Milky Way Stars",2017,"Handsteiner J. et al.","Quantum foundations","天の川の恒星光で測定設定を選び freedom-of-choice loophole を約600年押し戻す","Experimental (entangled photons)","2系列","確認できず","p <= 1.8e-13 および p <= 4.0e-33",NA,"No","Yes","N/A","Yes (Rauch 2018 が同枠組を延伸)","N/A","No","該当なし","★★★★★","10.1103/PhysRevLett.118.060401","https://link.aps.org/pdf/10.1103/PhysRevLett.118.060401","Comment arXiv:1705.04140 あり"
"Cosmic Bell Test Using Random Measurement Settings from High-Redshift Quasars",2018,"Rauch D. et al.","Quantum foundations","クェーサー光で測定設定を選び freedom-of-choice loophole を約78億年押し戻す","Experimental (entangled photons)","確認できず","9.3 sigma","確認できず(9.3 sigma と報告)",NA,"No","Yes","N/A","Yes","N/A","No","該当なし","★★★★★","10.1103/PhysRevLett.121.080403","https://link.aps.org/doi/10.1103/PhysRevLett.121.080403","過去光円錐の時空体積の96%から局所実在的機構を排除。PMID 30192604"
"Challenging local realism with human choices (BIG Bell Test)",2018,"The BIG Bell Test Collaboration","Quantum foundations","人間由来の乱数で測定設定を選んでも局所実在論は破れる","Experimental (12 labs, 13 experiments)","約100000人 / 97347490 bits","確認できず","確認できず(『強く矛盾』と報告)",NA,"No","Yes","N/A","N/A","N/A","No (人間の意識が結果を作る証拠ではない)","人間は乱数源として機能しただけ。意図は独立変数として操作されていない","★★★★★","10.1038/s41586-018-0085-3","https://www.nature.com/articles/s41586-018-0085-3","2016/11/30の12時間、>1000 bit/s。5大陸。PMID 29743691"
"A general argument against superluminal transmission through the quantum mechanical measurement process",1980,"Ghirardi G.C.; Rimini A.; Weber T.","Quantum foundations","もつれで超光速の情報伝達はできない(no-signalling定理)","Theoretical",NA,NA,NA,NA,"No","Yes","N/A","N/A","N/A","No (『もつれで意図が伝わる』を否定)","該当なし（数学的定理）","★★★★★","確認できず","確認できず","Lettere al Nuovo Cimento 27(10):293-298。書誌は検索経由で確認、本文未確認"
"The Problem of Hidden Variables in Quantum Mechanics",1967,"Kochen S.; Specker E.P.","Quantum foundations","非文脈的隠れ変数理論は次元3以上で不可能","Theoretical",NA,NA,NA,NA,"No","Yes","N/A","N/A","N/A","No","文脈=装置構成であり実験者の心的状態ではない","★★★★★","10.1007/978-94-010-1795-4_17 (再録版)","https://link.springer.com/chapter/10.1007/978-94-010-1795-4_17","J. Math. Mech. 17(1):59-87 (1967)。原誌DOIは確認できず"
"State-independent experimental test of quantum contextuality",2009,"Kirchmair G. et al.","Quantum foundations","単一トラップイオンで状態非依存のKS型不等式の破れ","Experimental (trapped ion qutrit)","確認できず","確認できず","確認できず",NA,"No","Yes","N/A","Yes (Bartosik 2009 中性子, Amselem/Cabello 2009 光子)","N/A","No","該当なし","★★★★★","確認できず","https://www.nature.com/articles/nature08172","Nature 460:494-497。DOI・数値は本調査で未確認"
"Significant loophole-free test of Kochen-Specker contextuality using two species of atomic ions",2022,"(著者確認できず)","Quantum foundations","loophole-freeなKS contextualityテスト","Experimental (two ion species)","確認できず","確認できず","確認できず",NA,"確認できず","Yes","N/A","N/A","N/A","No","該当なし","★★★★☆","10.1126/sciadv.abk1660","https://www.science.org/doi/10.1126/sciadv.abk1660","PMC8827658。著者・数値は未確認"
"Correlations between brain electrical activities of two spatially separated human subjects",2003,"Wackermann J.; Seiter C.; Keibel H.; Walach H.","Mind-matter / anomalous cognition","分離した被験者間のEEG相関","Experimental (paired EEG, shielded rooms)","確認できず","確認できず","『有意な逸脱』と報告(値は未確認)",NA,"No","Yes","N/A","No (Ambach の追試は再現せず)","確認できず","Yes (弱く肯定)","統計解析の不備、multiple comparisons、参照分布の設定","★☆☆☆☆","確認できず","https://www.sciencedirect.com/","Neurosci Lett 336:60-64。同誌に批判レター 'Comments on...' が掲載"
"Correlations between the EEGs of two spatially separated subjects - a replication study",2008,"Ambach W.","Mind-matter / anomalous cognition","Wackermann 2003 の追試","Experimental (replication)","確認できず","確認できず","確認できず",NA,"No","Yes (European Journal of Parapsychology)","This is the replication","Yes (独立追試)","N/A","No (再現せず)","先行の陽性は不適切な統計解析に由来する可能性","★☆☆☆☆","確認できず","https://ejp.wyrdwise.com/EJP%20v23-2.pdf","帰無仮説からの逸脱は出たが先行結果と整合しない混乱したパターン。EJP vol.23"
"Electroencephalographic evidence of correlated event-related signals between the brains of spatially and sensory isolated human subjects",2004,"Standish L.J.; Kozak L.; Johnson L.C.; Richards T.","Mind-matter / anomalous cognition","10m分離したペア間のERP相関","Experimental (paired EEG)","N = 60","60名中5名のみ陽性","p < 0.01 (陽性5名について)",NA,"No","Yes","N/A","確認できず","確認できず","Yes (弱く肯定)","multiple comparisons未補正、post hoc被験者選抜、小標本","★☆☆☆☆","確認できず","https://pubmed.ncbi.nlm.nih.gov/15165411/","J Altern Complement Med 10(2):307-314。PMID 15165411"
"Event-related electroencephalographic correlations between isolated human subjects",2004,"Radin D.","Mind-matter / anomalous cognition","分離した被験者間のEEG相関","Experimental (paired EEG)","確認できず","確認できず","確認できず",NA,"No","Yes","N/A","確認できず","確認できず","Yes (著者の主張)","同上","★☆☆☆☆","確認できず","https://pubmed.ncbi.nlm.nih.gov/15165412/","J Altern Complement Med 10(2)。PMID 15165412。数値は本調査で確認できず"
"Using Neuroimaging to Resolve the Psi Debate",2008,"Moulton S.T.; Kosslyn S.M.","Mind-matter / anomalous cognition","psi(テレパシー/透視/予知)が存在すれば検出できる設計のfMRI検証","Experimental (fMRI)","確認できず(双子等の近縁ペアを含む)","帰無(psi刺激と非psi刺激で神経応答が区別不能)","有意差なし",NA,"No","Yes","N/A","N/A","N/A","No (明確な帰無結果)","psi効果が存在しない。positive control(覚醒度差)で手法の感度は担保","★★★★☆ (帰無の証拠として)","10.1162/jocn.2008.20009","https://pubmed.ncbi.nlm.nih.gov/18095790/","J Cogn Neurosci 20(1):182-192。psiに有利な条件を最大化した上での帰無"
"Brain functional connectivity correlates of anomalous interaction between sensorily isolated monozygotic twins",2024,"(著者確認できず)","Mind-matter / anomalous cognition","一卵性双生児間の異常相互作用","Experimental","確認できず","確認できず","確認できず",NA,"確認できず","Yes","N/A","確認できず","N/A","確認できず","未評価","確認できず","10.3389/fnhum.2024.1388049","https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2024.1388049/full","書誌のみ確認。Phase 2 で内容確認が必要"
```

---

## 12. Phase 2 への申し送り（要点 3 行）

1. **Bell / contextuality / no-signalling は物理として Level 6 だが、意識仮説を支持しない。** 第 4 章（量子力学と観測者）では「局所実在論の棄却 ≠ 実在の否定 ≠ 意識の関与」を三段階で分離して書くこと。
2. **no-signalling は「もつれで意図が伝わる」に対する定理レベルの禁止条項**であり、本調査全体で最も強い制約の一つ。第 5・6 章で必ず参照すること。
3. **BIG Bell Test は肯定側に最も誤用されやすい実験**。「人間＝乱数源」であることを明示的に書かないと、第 15 章の結論が誤読される。
