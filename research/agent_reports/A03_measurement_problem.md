# A03: 量子力学の測定問題と「観測者」(担当 D3)

作成日: 2026-08-28 / 担当エージェント: D3
準拠: `research/00_RESEARCH_BRIEF.md`（特に **R4**（捏造禁止）, **R6**（原典確認）, **R8**, **R9**（物理の observer と一般向け「観測者が現実を作る」の峻別）, **R11**）

---

## ⚠ 本レポートの検証条件（先に明示）

本セッションの実行環境では **WebFetch が全ドメインで egress proxy によりブロック**されており（link.springer.com, arxiv.org, plato.stanford.edu, link.aps.org, doi.org, nature.com, ui.adsabs.harvard.edu, semanticscholar.org, philpapers.org, faculty.up.edu, unil.ch を試行、すべて `EGRESS_BLOCKED`）、`curl` も CONNECT tunnel 403 で拒否された。さらに **WebSearch のセッション上限（200件）に到達**した。

したがって本レポートの出典は次の3階層に分類し、**混同しない**：

| 記号 | 意味 |
|------|------|
| **[V]** | 本セッションの検索で、出版社ページ/ADS/arXiv の書誌レコードとして返り、**書誌情報（誌名・巻・頁・年・DOI）を確認できた** |
| **[V-abs]** | 上記に加え、**抄録本文の一部を確認できた** |
| **[U]** | 書誌情報を本セッションで直接確認できず、**エージェントの背景知識に基づく。要再検証** |

**R4 遵守のため、[U] の DOI は原則として記載しない。** 記載する場合は「未確認」と明記する。Phase 2 の統合時に必ず再確認すること。

---

## 1. 概要

### 1.1 結論の骨子（4点）

1. **測定問題は実在する未解決問題である。**「量子力学は完成しているから問題はない」も「意識が答えだ」も、どちらも専門家の主流見解ではない。問題は、①線形ユニタリ発展（Schrödinger 方程式）と、②測定時の非ユニタリ射影（Born 則）という、**2つの互いに整合しない動力学が公理系に並存している**ことにある。

2. **decoherence（デコヒーレンス）は測定問題を解決しない。** decoherence は「なぜ巨視的干渉が見えないか」「なぜ特定の基底（pointer basis）が選ばれるか」を極めてよく説明するが、**なぜ結果が1つに定まるか（the problem of definite outcomes / problem of outcomes）は説明しない**。これは Schlosshauer (2005) の Rev. Mod. Phys. レビュー、Adler (2003)、Stanford Encyclopedia of Philosophy のデコヒーレンス項目が一致して述べる、専門家の主流見解である。

3. **「意識」を必要とする解釈は、von Neumann–Wigner 系（consciousness causes collapse）のみ**であり、それ以外の主要解釈（Copenhagen, 統計/アンサンブル, Bohmian, Everett/多世界, GRW/CSL, Diósi–Penrose, QBism, 関係論的QM, 整合的歴史）は**いずれも人間の意識を必要としない**。そして von Neumann–Wigner 系は、提唱者 Wigner 自身が後年放棄し、物理学者調査でも支持率は**数%（n=33 の調査で 6%＝2名）**にとどまる。

4. **物理学で "measurement" / "observer" が意味するのは、系と多数の自由度（装置・環境）とのエンタングルメント＋増幅＋事実上不可逆な記録の生成**であって、人間の知覚・理解・意識ではない。これは実験（Dürr–Nonn–Rempe 1998、Hackermüller et al. 2004 など）と、objective collapse 模型の実験的制約（LISA Pathfinder、地下実験、Donadi et al. 2021）の両方から裏づけられる。

### 1.2 D3 が担当する範囲と、担当しない範囲

- **担当する**: 測定問題の定式化、decoherence、解釈と「意識」要求の有無、物理学者調査、observer の物理的定義、objective collapse の実験制約。
- **担当しない（D4 に委ねる）**: Orch-OR、quantum cognition、Wigner's friend 実験（Frauchiger–Renner, Proietti et al. 2019）、Chalmers–McQueen 型の意識崩壊模型の詳細。
- **担当しない（D8 に委ねる）**: Radin らの「意識が二重スリット干渉を変える」実験の評価。

---

## 2. 測定問題の定式化

### 2.1 von Neumann の2つの過程

von Neumann (1932) *Mathematische Grundlagen der Quantenmechanik*（Springer, Berlin）で、量子力学の状態変化を2種類に分けた。**[U]**（原著の書誌は本セッションで未確認）

- **Process 2（過程2）**: 孤立系のユニタリ・決定論的・線形な時間発展。
  $$ i\hbar \frac{\partial}{\partial t}|\psi\rangle = H|\psi\rangle \quad\Longrightarrow\quad |\psi(t)\rangle = U(t)|\psi(0)\rangle $$
- **Process 1（過程1）**: 測定時の非ユニタリ・確率的・非線形な射影（射影公準 / collapse）。
  $$ |\psi\rangle \;\longrightarrow\; \frac{P_i|\psi\rangle}{\|P_i|\psi\rangle\|} \quad \text{確率 } \|P_i|\psi\rangle\|^2 \ (\text{Born 則}) $$

### 2.2 なぜ問題なのか — 線形性からの直接の帰結

測定装置 M を含めて量子力学を適用する。装置が「準備完了」状態 $|M_0\rangle$ にあり、対象が固有状態 $|a_i\rangle$ なら装置が $|M_i\rangle$ を指すとする：

$$ |a_i\rangle|M_0\rangle \;\xrightarrow{\ U\ }\; |a_i\rangle|M_i\rangle $$

$U$ は**線形**なので、対象が重ね合わせ $\sum_i c_i|a_i\rangle$ のときは必然的に

$$ \Big(\sum_i c_i|a_i\rangle\Big)|M_0\rangle \;\xrightarrow{\ U\ }\; \sum_i c_i\,|a_i\rangle|M_i\rangle $$

となる。これは**装置（＝巨視的物体）の重ね合わせ**であり、Schrödinger の猫そのものである。ところが実際の観測では、装置は常に**ただ1つ**の値を指している。

つまり：

> **Process 2 だけでは1つの結果が出てこない。Process 1 を足すと、いつ・どの条件でどちらを適用するのかを決める規則が理論の中に存在しない。**

この「いつ Process 1 に切り替わるか」の境界が **Heisenberg cut（ハイゼンベルク切断）** であり、標準的な量子力学はその位置を決める物理法則を持たない。cut は原理的にどこに置いても実用上の予測が変わらない（＝理論が cut の位置に関して "ambiguous"）。**これが測定問題の核心である。**

### 2.3 Maudlin (1995) の定式化 — 3つの命題の非整合三つ組

**出典 [V-abs]**: Maudlin, T. "Three measurement problems." *Topoi* **14**, 7–15 (1995). DOI: `10.1007/BF00763473`（Springer の書誌ページで確認。ただし本文は egress ブロックにより未取得）

抄録（本セッションで確認した文言の要旨）:
> "The essay distinguishes and analyzes several difficulties confronting attempts to reconcile the fundamental quantum mechanical dynamics with Born's rule. It is shown that many of the proposed accounts of measurement fail at least one of the problems. In particular, only collapse theories and hidden variables theories have a chance of succeeding, and, of the latter, the modal interpretations fail. **Any real solution demands new physics.**"

この論文以降、測定問題は次の**互いに両立しない3命題**として定式化されるのが標準になった（この三つ組の定式化は Maudlin 1995 に帰されるが、**逐語的な原文は本セッションでは未確認**）：

| | 命題 | 否定する立場 |
|---|---|---|
| **(A) 完全性** | 波動関数は系の物理的性質を**完全に**記述する | **隠れた変数**（Bohmian mechanics, modal） |
| **(B) 線形性** | 波動関数は**常に**線形（ユニタリ）方程式に従って発展する | **客観的崩壊**（GRW / CSL / Diósi–Penrose） |
| **(C) 一意的結果** | 測定は**常に（少なくとも通常）1つの確定した結果**を持つ | **Everett / 多世界** |

**3つすべては同時に成り立たない。** どの解釈も、必ずどれか1つを否定している。「解釈の選択」とは、実質的に「どれを捨てるかの選択」である。

Maudlin の "three problems" は上記の三つ組（＝**problem of outcomes**）に加え、
2. **problem of statistics**（結果の頻度が Born 則の $|c_i|^2$ に一致しなければならない）
3. **problem of effect**（測定結果は記録として残り、その後の発展に正しく影響しなければならない）
を区別する、と広く紹介される。**[U]**（2. と 3. の正確な名称・内容は本セッションで原文未確認。Phase 2 で要確認）

### 2.4 「問題などない」派との対立

「shut up and calculate」的立場（＝量子力学は予測装置であり、それ以上の説明を求めるのが間違い）も存在する。しかしこれは**測定問題を解決したのではなく、問題設定そのものを拒否している**。Maudlin の "Any real solution demands new physics" は、この拒否とは反対の立場を明示している。

**重要（R7 遵守）**: 「測定問題が未解決である」ことは、「したがって意識が関与している可能性がある」ことを**一切含意しない**。未解決な問題に対して、任意の未検証仮説が等しく有望になるわけではない。実際、上記の三つ組の分岐（A/B/C のどれを否定するか）に「意識」は**そもそも現れない**。

---

## 3. decoherence の射程と限界

### 3.1 decoherence とは何か（一次文献）

| 文献 | 書誌 | 検証 |
|------|------|------|
| Joos, E. & Zeh, H.D. (1985) "The emergence of classical properties through interaction with the environment", *Zeitschrift für Physik B — Condensed Matter* **59**, 223–243 | DOI `10.1007/BF01725541` | **[V]** |
| Zurek, W.H. (2003) "Decoherence, einselection, and the quantum origins of the classical", *Rev. Mod. Phys.* **75**, 715–765 | DOI `10.1103/RevModPhys.75.715` / arXiv:quant-ph/0105127 | **[V]** |
| Schlosshauer, M. (2005) "Decoherence, the measurement problem, and interpretations of quantum mechanics", *Rev. Mod. Phys.* **76**, 1267–1305 | DOI `10.1103/RevModPhys.76.1267` / arXiv:quant-ph/0312059 | **[V]** |
| Schlosshauer, M. *Decoherence and the Quantum-to-Classical Transition*（Springer, 2007）／ Schlosshauer (2019) "Quantum decoherence", *Physics Reports* | 書誌未確認 | **[U]** |

**機構**: 系 S は環境 E（空気分子、光子、フォノン、宇宙背景放射…）と不可避に相互作用し、エンタングルする。

$$ \Big(\sum_i c_i|s_i\rangle\Big)|E_0\rangle \;\longrightarrow\; \sum_i c_i |s_i\rangle |E_i\rangle $$

環境をトレースアウトした**縮約密度行列**は、$\langle E_i|E_j\rangle \to 0$（$i\neq j$）となるにつれて非対角項が消える：

$$ \rho_S = \mathrm{Tr}_E\big(|\Psi\rangle\langle\Psi|\big) = \sum_{i,j} c_i c_j^* \langle E_j|E_i\rangle\, |s_i\rangle\langle s_j| \;\longrightarrow\; \sum_i |c_i|^2 |s_i\rangle\langle s_i| $$

**einselection（環境誘起超選択）**: 相互作用ハミルトニアンの形が、どの基底が環境の「監視」に対して頑健か（＝pointer basis）を決める。巨視的物体では位置基底がほぼ常に選ばれる。**これは物理的相互作用のみで決まり、観測者の選択ではない。**

**Joos & Zeh (1985) の要点 [V]**: 検索で確認した記述として、「光子や分子の散乱は**銀河間空間においてすら**、位相関係を破壊することで観測可能な性質を制限するうえで本質的である」。すなわちデコヒーレンスは**人間も実験室も存在しない場所でも**起きている。

**タイムスケール**: 巨視的物体のデコヒーレンス時間は極端に短く、しばしば $10^{-20}\text{–}10^{-40}$ 秒のオーダーになる（Joos–Zeh 表、Zurek 2003 の見積り）。**[U]**（具体的数値は原表未確認のため本レポートでは数値を断定しない）

**実験的確認**: デコヒーレンスは単なる理論ではなく、**制御下で定量的に測定されている**。
- Hackermüller, L., Hornberger, K., Brezger, B., Zeilinger, A. & Arndt, M. (2004) "Decoherence of matter waves by thermal emission of radiation", *Nature* **427**(6976), 711–714. DOI `10.1038/nature02276`, PMID 14973478, arXiv:quant-ph/0402146. **[V]** — C70 フラーレンの内部温度を上げると、熱放射光子が which-path 情報を環境へ運び、**干渉の可視度が温度の関数として予測どおり減衰する**。制御パラメータは**内部温度**という純粋な物理量であり、観測者の有無・注意・意図ではない。
- Brune et al. (1996) の空洞QEDによる「メゾスコピック猫状態」のデコヒーレンス直接観測。**[U]**（書誌未確認）

### 3.2 decoherence が説明すること（射程）

1. **なぜ巨視的重ね合わせの干渉が観測されないのか**（干渉項の実効的消失、極めて速い時間スケール）
2. **なぜ古典的に見える特定の基底が選ばれるのか**（pointer basis の einselection）
3. **なぜ古典的性質が「客観的」に見えるのか**（quantum Darwinism: 情報が環境に**冗長に**複製され、多数の観測者が互いに干渉せず同じ情報を取得できる）
4. **量子/古典境界がどこにあるか**（Heisenberg cut を「どこに置いても実質同じ」にする物理的理由を与える）
5. **どの解釈が可能かの制約**（例: Everett の「分岐」の基底問題、Bohm の「実効的崩壊」を decoherence が担う）

### 3.3 decoherence が説明しないこと（限界）— the problem of outcomes

**核心的な論点は「improper mixture（非真正混合）」である。**

- $\rho_S \to \sum_i |c_i|^2 |s_i\rangle\langle s_i|$ は**形の上では**古典的確率混合と区別できない。
- しかし**全系の状態 $|\Psi\rangle = \sum_i c_i|s_i\rangle|E_i\rangle$ は依然として純粋な重ね合わせ**である。$\rho_S$ は「実は1つに決まっているがどれかを知らない」という**無知の表現ではない**（d'Espagnat の proper / improper mixture の区別）。**[U]**（d'Espagnat の原典書誌は未確認）
- decoherence は**ユニタリ発展だけを使って導かれる**。線形なユニタリ発展から「1つの結果」が出てくることは、**論理的に不可能**である。したがって decoherence は定義上 problem of outcomes を解けない。
- 加えて**循環性の問題**: 縮約密度行列の解釈には Born 則（トレース規則）が既に前提されており、また「系」と「環境」の分割自体が理論から与えられない。

**主流見解の一次的裏づけ [V] / [V-abs]:**

| 出典 | 主張 | 検証 |
|------|------|------|
| Schlosshauer (2005) *Rev. Mod. Phys.* **76**, 1267 | decoherence は測定問題の解決には**それ自体では不十分**であり、依然として解釈的追加を要すると論じる（本文未取得、書誌は確認） | **[V]** |
| Adler, S.L. (2003) "Why decoherence has not solved the measurement problem: a response to P.W. Anderson", *Studies in History and Philosophy of Modern Physics* **34**(1), 135–142; arXiv:quant-ph/0112095 | 抄録: "We discuss why, contrary to claims recently made by P.W. Anderson, **decoherence has not solved the quantum measurement problem**." | **[V-abs]**（DOI 未確認） |
| Bacciagaluppi, G. "The Role of Decoherence in Quantum Mechanics", *Stanford Encyclopedia of Philosophy*（`plato.stanford.edu/entries/qm-decoherence/`） | デコヒーレンス計画は測定問題を、特に **definite outcomes の問題（＝波束の収縮の問題）を解いていない**。干渉の消失と pointer states の出現は説明するが、**それ自体では状態ベクトルの見かけの収縮を説明しない** | **[V-abs]**（本文は egress ブロックにより未取得。検索が返した記述） |

**注記（R2 遵守 — 反対側も書く）**: P.W. Anderson のように「decoherence で実質的に解決済み」と述べた著名物理学者も存在する。また Everett 派の多くは「decoherence があれば分岐の定義が済むので、残るのは確率の由来（Born 則の導出）だけ」と考える。すなわち「decoherence は解決しない」は**圧倒的多数説だが全会一致ではない**。ただし、**どちらの側も「意識が必要だ」とは言っていない**。この論争は完全に「物理的機構だけで済むか、物理的に新しい何か（崩壊項・隠れた変数・分岐の存在論）が要るか」の論争であり、心的なものは登場しない。

### 3.4 まとめ表

| 問い | decoherence は答えるか |
|------|----------------------|
| なぜ猫の重ね合わせが見えないのか | **YES**（実効的に、極めて速く干渉が消える） |
| なぜ位置基底が特別なのか | **YES**（einselection） |
| なぜ複数の観測者が一致するのか | **概ね YES**（quantum Darwinism） |
| なぜ結果が**1つ**なのか | **NO** |
| なぜ確率が $\|c_i\|^2$ なのか | **NO**（Born 則は前提される） |
| 「意識」を必要とするか | **NO**（純粋に物理的機構） |

---

## 4. 解釈一覧表（「観測者/意識」に何を要求するか）

### 4.1 一覧表

| 解釈 | 三つ組のどれを否定 | collapse は | "observer" の意味 | **人間の意識を必要とするか** | 主要文献 |
|------|------------------|------------|-----------------|------------------------|---------|
| **Copenhagen（正統/Bohr–Heisenberg）** | 事実上 (A) または cut の導入 | 実在するが理論外の原始概念 | **古典的に記述される測定装置**と、不可逆な増幅過程。人でなくてよい | **不要**。Bohr は「装置は古典言語で記述されねばならない」と述べたのであって、意識に言及していない | Bohr, Heisenberg **[U]** |
| **統計/アンサンブル解釈** | (A)（ψは個別系を記述しない） | 起きない（そもそも実在的状態でない） | 統計的な準備・測定手続き | **不要** | Ballentine (1970) *Rev. Mod. Phys.* **42**, 358 **[U]** |
| **Bohmian mechanics（de Broglie–Bohm）** | **(A)**（粒子位置という隠れた変数を追加） | 起きない（実効的収縮のみ） | 通常の物理的相互作用。特別な地位なし | **不要**。むしろ "quantum theory without observers" を明示的に目指す | Bohm (1952) *Phys. Rev.* **85**, 166 & 180 **[U]** |
| **Everett / 多世界（MWI）** | **(C)**（結果は1つでない） | 起きない（ユニタリのみ） | 分岐した観測者は物理系の一部 | **不要**（分岐の定義は decoherence が担う） | Everett (1957) *Rev. Mod. Phys.* **29**, 454 **[U]** |
| **Many-minds 変種** | (C) | 起きない | 心が分岐する | 「心」の概念を使うが、**意識が崩壊を引き起こすのではない**（因果は逆向き） | Albert & Loewer 等 **[U]** |
| **GRW / CSL（objective collapse）** | **(B)**（Schrödinger 方程式を修正） | **実在する物理過程**。確率的・自発的 | 不要。崩壊は装置がなくても起きる | **不要**。パラメータは $\lambda$（崩壊率）と $r_C$（相関長）という物理量のみ | Ghirardi–Rimini–Weber (1986) **[U]** / Bassi et al. (2013) *Rev. Mod. Phys.* **85**, 471, DOI `10.1103/RevModPhys.85.471` **[V]** |
| **Diósi–Penrose（重力誘起崩壊）** | (B) | 実在。時空曲率の重ね合わせが不安定 | 不要 | **不要**。パラメータは質量密度分布と長さ $R_0$ | Donadi et al. (2021) *Nat. Phys.* **17**, 74, DOI `10.1038/s41567-020-1008-4` **[V]** |
| **QBism（Quantum Bayesianism）** | (A)（ψは agent の信念度） | agent の信念の更新（ベイズ更新）であり物理過程でない | **agent**＝理論を使い、行為し、結果を経験する主体 | **微妙だが「意識が物理を作る」ではない**。QBism は**意識の理論を提供しないと明言**し、agent/action/experience を物理的に精密化しない原始概念として扱う。「量子状態が外的実在を作る」とは主張せず、外的実在の存在は肯定する（Fuchs: "We believe in a world external to ourselves precisely because we find ourselves getting unpredictable kicks (from the world) all the time."） | Fuchs, Mermin & Schack (2014) *Am. J. Phys.* **82**(8), 749–754, DOI `10.1119/1.4874855` **[V]** / SEP "Quantum-Bayesian and Pragmatist Views of Quantum Theory" **[V]**(URL確認) |
| **Relational QM（関係論的QM）** | (A)（観測者非依存の状態を否定） | 系間の相対的な事実の確定 | **任意の物理系**（原子1個でも observer になれる） | **不要**。Rovelli は observer–observed の区別を撤廃し「すべての系を同等とみなす」と明示 | Rovelli (1996) *Int. J. Theor. Phys.* **35**, 1637–1678, DOI `10.1007/BF02302261`, arXiv:quant-ph/9609002 **[V]** |
| **Consistent / Decoherent histories** | (A) または「唯一の枠組み」の否定 | 起きない（history の確率のみ） | 不要。framework は解析者の選択だが物理過程ではない | **不要**。宇宙論に適用するため**明示的に観測者を排除**する設計 | Griffiths (1984), Omnès, Gell-Mann & Hartle **[U]** |
| **von Neumann–Wigner（consciousness causes collapse）** | (B)（意識が非ユニタリ過程を起こす） | **意識が引き起こす**とする | **意識を持つ観測者** | **★ 必要（この系統のみ）★** | London & Bauer (1939), Wigner (1961) "Remarks on the mind-body question" **[U]** |

### 4.2 「意識を必要とする解釈はどれか」への回答

> **von Neumann–Wigner 系（consciousness causes collapse）のみ。**

そしてこの立場は、現在の物理学において次の状態にある：

1. **提唱者本人が放棄した。** Esfeld, M. (1999) "Essay Review: Wigner's View of Physical Reality", *Studies in History and Philosophy of Modern Physics*（PDF: unil.ch にホスト。**巻・頁は本セッションで未確認 [U]**、論文の存在と論旨は検索で確認 **[V-abs]**）によれば、Wigner は 1970年代後半に意識崩壊解釈を放棄し、**独我論（solipsism）を避けるため**に、観測者の意識に依存しない客観的な状態収縮を認める立場へ移行した。1982年の講演では**自身の初期の見解を独我論として批判した**とされる。

2. **定量的模型が存在しない。** 「どの程度の意識が、どの時間スケールで、どの基底へ、どの確率で崩壊させるのか」を与える方程式がない。対照的に GRW/CSL は $\lambda, r_C$ を持ち、**だからこそ実験で棄却できる**（§7）。反証可能性の観点では、意識崩壊説は**分類 E に近い**（ブリーフ §3）。

3. **積極的な実験的支持がない。**

4. **重大な理論的難点**: (a) 意識の定義が循環的（何が「観測者」として数えられるのか — 猫は？ ゴキブリは？ AIは？）、(b) 宇宙初期・生物発生以前の物理過程が記述不能になる、(c) Wigner's friend パラドックスが解けない（friend も意識を持つならどちらが崩壊させるのか）、(d) no-signalling との整合（§8.3）。

**注意（R2 / R9）**: 現代にも意識と崩壊を結ぶ真面目な理論的提案は存在する（Stapp、Chalmers & McQueen 等）。**存在すること自体は事実として記録する**が、それらは (i) 少数派であり、(ii) 実験的支持を持たず、(iii) **いずれも「人間が願えば物理的結果が変わる」とは主張していない**。詳細は D4 の担当。

### 4.3 極めて重要な観察 — 「観測者が現実を作る」はどの解釈からも出てこない（R9 / R10）

上表を横断して見ると、**どの解釈も「人間の期待・信念・意図が測定結果の確率分布を変える」とは述べていない**。

- 意識を使う唯一の系統（von Neumann–Wigner）ですら、意識は「どれかの結果へ崩壊させる**引き金**」であって、**どの結果になるかは Born 則が決める**。意識は結果を**選べない**。
- QBism は agent 中心だが、agent が確率を「信じる」ことと、agent が世界に「望む結果を起こす」ことは別である。QBism の agent は不確実性に対して**賭ける**のであって、**サイコロの目を変えない**。
- RQM の "observer" は原子1個でよい。したがって「観測者」に心的含意はゼロ。

→ **「量子力学は『思考が現実を作る』を支持するか」（ブリーフ Q4）への D3 からの回答は明確に NO。**

---

## 5. 物理学者調査の実データ

### 5.1 Schlosshauer, Kofler & Zeilinger (2013)

**書誌 [V]**: Schlosshauer, M., Kofler, J. & Zeilinger, A. "A snapshot of foundational attitudes toward quantum mechanics." *Studies in History and Philosophy of Science Part B: Studies in History and Philosophy of Modern Physics* **44**(3), 222–230 (2013). arXiv:1301.1069. ScienceDirect PII: `S1355219813000397`。
**DOI は本セッションで直接確認できず（未確認）** — Phase 2 で要確認。

**設計**: 2011年7月、オーストリア（Traunkirchen）で開かれた会議 "Quantum Physics and the Nature of Reality" の参加者に 16 問の多肢選択式アンケートを配布。**有効回答 n = 33**（物理学者・哲学者・数学者を含む）。

**結果（本セッションの検索で確認できた数値のみ [V-abs]）**:

| 設問 | 選択肢 | 結果 |
|------|--------|------|
| **観測者の役割** | 観測者は形式論の適用には根本的だが、**特別な物理的役割は持たない** | **55%** |
| | 観測者は**特別な物理的役割を持つ**（例: 意識による波動関数の収縮） | **6%（33名中2名）** |
| | 観測者は理論から取り除かれるべき厄介物 | **未確認**（残余は 39% 程度と推定されるが、本セッションで数値未確認） |
| **お気に入りの解釈** | Copenhagen | **42%** |
| | 情報理論的（information-based / information-theoretical） | **24%** |
| | Everett（多世界・多心） | **18%** |
| | その他 | **12%** |
| | 特定の好みなし | **12%** |

> **「consciousness causes collapse」的な立場を明示的に選んだのは、33名中わずか 2名（6%）。**

著者らの総括（検索で確認 **[V-abs]**）: "the Copenhagen interpretation still reigns supreme here, especially if we lump it together with intellectual offsprings such as information-based interpretations and the QBism interpretation."

**重大な限界（R11 / R2 遵守）**:
- **n = 33 は極めて小さい**。6% ＝ 2名であり、1名の増減で 3ポイント動く。95%信頼区間は概ね 1%–20% 程度（Wilson 法での概算、**本セッションで計算値の外部検証はしていない**）。
- **代表性がない**。量子基礎論の国際会議参加者という高度に選択された集団であり、物理学者一般ではない。著者ら自身がこの点を強調している。
- したがって **「6%」を「物理学者の 6% が意識崩壊説を支持」と一般化してはならない。** 正しくは「量子基礎論の専門家が集まった会議の回答者 33名中 2名」。

### 5.2 Norsen & Nelson (2013) — 別コミュニティでの同一質問

**書誌 [V]**: Norsen, T. & Nelson, S. "Yet Another Snapshot of Foundational Attitudes Toward Quantum Mechanics." arXiv:1306.4646（2013）。

**設計**: SKZ とほぼ同一の質問票を、"Quantum Theory Without Observers III"（ドイツ・Bielefeld）の参加者に配布。**n = 76**。

**結果（検索で確認、要再検証 [V-abs]）**:

| 解釈 | 支持 |
|------|------|
| de Broglie–Bohm | **63%** |
| objective collapse | **16%** |
| 特定の好みなし | **11%** |
| 情報理論的 | **5%** |
| Copenhagen | **4%** |

**観測者役割の設問の内訳は本セッションで確認できず（未確認）。**

**この調査の意義（R2 に照らして重要）**: SKZ と Norsen–Nelson の結果が劇的に異なることは、**この種の会議ベース調査が母集団の選択に強く依存する**ことを示す。両著者も「かなり異なる見解を持つサブコミュニティが存在する」と結論している。したがって**どちらの数値も「物理学界の総意」として引用してはならない**。ただし注目すべきは、**どちらの母集団でも意識崩壊説は最下位層**である点である。

### 5.3 Sivasundaram & Nielsen (2016) — より広い母集団

**書誌 [V]**: Sivasundaram, S. & Nielsen, K.H. "Surveying the Attitudes of Physicists Concerning Foundational Issues of Quantum Mechanics." arXiv:1612.00676（2016）。Aarhus University の研究データベースにも登録あり。

**設計**: **8大学の物理学者 1,234名**にアンケートを送付、**149名が回答**（回答率 約12%）。基礎論の会議参加者ではなく、**一般の物理学者**を対象にした点が SKZ との最大の違い。

**結果（検索で確認 [V-abs]）**:

| 解釈 | 支持 |
|------|------|
| Copenhagen | **39%** |
| **特定の好みなし** | **36%** |
| その他（合計） | **17%** |
| Everett（多世界／多心） | **6%** |
| 情報理論的 | **6%** |
| de Broglie–Bohm | **2%** |

**著者らの所見**: 量子力学の基礎論的概念に馴染みがあるのは**物理学者の少数派**にとどまる一方、明確な多数が「物理理論の解釈は重要だ」と考えている、という緊張が見られる。

**「観測者は複雑な（量子）系である」が最多の見解であった**（検索で確認 **[V-abs]**、正確な%は未確認）。

**意識崩壊説の項目については、本セッションでは数値を確認できず（未確認）。** ただし選択肢一覧に単独項目として現れないこと自体が、この立場が主流の選択肢集合に入っていないことを示唆する。

### 5.4 Nature 調査（2025）— 最大規模

**書誌 [V]**: "Physicists disagree wildly on what quantum mechanics says about reality, Nature survey shows." *Nature*, news feature, 2025. 記事ID `d41586-025-02342-y`（`nature.com/articles/d41586-025-02342-y`）。量子力学 100周年に合わせた調査。

**設計**: **約 1,100名の物理学者**が回答。**本セッションで確認できた最大規模の調査。**

**結果（検索で確認 [V-abs]）**:

| 項目 | 結果 |
|------|------|
| Copenhagen 解釈 | **36%**（最大だが過半数ではない） |
| 多世界（many worlds） | **15%** |
| その他（残り 64% が複数の代替案に分散） | — |
| **自分の支持する解釈が「正しい」と考える回答者** | **わずか 24%**（他は「妥当」「便利な道具」程度と回答） |
| 量子/古典の境界は存在するか | **Yes 45% / No 45% / 分からない 10%** |
| Copenhagen 支持者のうち、自信がないと認めた割合 | **過半数** |

**評価**: この最大規模の調査においても、**「意識」を要する立場は選択肢の上位に一切現れない**。むしろ「圧倒的多数が自分の解釈にすら確信を持っていない」ことが最大の発見であり、これは「物理学が意識崩壊説を確立した」という一般向け言説とは正反対である。

### 5.5 縦断的比較

**[V]**: "Has Anything Changed? Tracking Long-Term Interpretational Preferences in Quantum Mechanics", arXiv:2507.09988（2025）。*Foundations of Science* に掲載、DOI `10.1007/s10699-025-09993-0`（Springer ページの存在を検索で確認）。過去の複数調査を追跡比較し、より代表的な母集団への拡張を試みている。Copenhagen 選好の持続を指摘。**詳細な比較表は本セッションで取得できず（未確認）。**

### 5.6 調査データからの結論（R7 遵守）

| 主張 | 調査データによる評価 |
|------|-------------------|
| 「多くの物理学者は意識が波動関数を収縮させると考えている」 | **明確に偽**。確認できた全調査で数%以下、または選択肢にすら現れない |
| 「物理学者は量子力学の意味について合意している」 | **偽**。Nature 2025 で Copenhagen ですら 36%、自分の解釈が正しいと考える者は 24% |
| 「意識崩壊説は物理学の主流である」 | **明確に偽** |
| 「意識崩壊説を支持する物理学者はゼロである」 | **偽**（SKZ で 2名）。**R11: 少数だが非ゼロであることは正確に記録する** |

---

## 6. "observer" / "measurement" の物理的定義

### 6.1 定義

物理学における測定（measurement）とは、大略、次の3条件を満たす**物理的相互作用**である：

1. **相関の生成（エンタングルメント）** — 対象系のある可観測量の固有状態と、装置（または環境）の状態とが1対1に対応づけられる。
   $$ \sum_i c_i |s_i\rangle |A_0\rangle \longrightarrow \sum_i c_i |s_i\rangle |A_i\rangle $$
2. **増幅（amplification）** — ミクロな差が、多数の自由度を巻き込んで巨視的に区別可能な差へ拡大される（光電子増倍管の電子雪崩、写真乳剤の銀粒子、CCD の電荷）。
3. **事実上の不可逆性・記録（irreversible record）** — 環境に情報が拡散し、実際上復元できない（熱力学的不可逆性）。Bohr の「不可逆な増幅過程」、Zurek の「環境による監視」、quantum Darwinism の「情報の冗長な複製」がこれに当たる。

**この定義のどこにも、知覚・意識・理解・注意・意図は現れない。**

### 6.2 各解釈における "observer" の位置づけ

| 解釈 | observer とは |
|------|--------------|
| Copenhagen | 古典言語で記述される**測定装置**（＋不可逆な増幅） |
| Zurek のデコヒーレンス計画 | **環境**そのものが「監視」を行う。人間は環境から情報の複製を受け取る受動的な読者にすぎない |
| Relational QM | **任意の物理系**（Rovelli: すべての系は同等で observer/observed の区別はない） |
| Bohmian / GRW / Consistent histories | **observer は理論の基本概念ではない**（"quantum theory without observers" が明示的目標） |
| QBism | **agent**（理論の使用者）。ただし物理過程の原因としてではなく、確率の帰属先として |

**注目すべき事実**: 主要な解釈の少なくとも半数は、**"observer" という語を理論の基礎概念から追放することを明示的な目的としている**。Norsen–Nelson の調査が行われた会議の名称そのものが *"Quantum Theory Without Observers III"* である。

### 6.3 「意識は不要」を支える具体的実験証拠

#### (a) which-path 情報は「誰も読まなくても」干渉を壊す — 最も直接的な証拠

**Dürr, S., Nonn, T. & Rempe, G. (1998)** "Origin of quantum-mechanical complementarity probed by a 'which-way' experiment in an atom interferometer", *Nature* **395**, 33–37. DOI `10.1038/25653`. **[V-abs]**

- Rb-85 原子の**2つの内部電子状態**に which-path 情報を格納した。マイクロ波光子のエネルギーは原子の運動エネルギーよりはるかに小さく、**重心運動への擾乱は無視できる**。
- 結果: **干渉縞は消えた。しかも運動量の「反跳（back action）」は干渉消失を説明するには小さすぎた。**
- 著者らの結論: 干渉の喪失は**位置–運動量の不確定性関係でも力学的擾乱でもなく、which-way 検出器と原子運動との「相関（エンタングルメント）」による**。Scully–Englert–Walther の先行結論を実験的に確認。

**この実験の決定的な含意（R9 の中核）**:
1. **「観測が乱すから干渉が消える」という一般向け説明は誤り**である。乱していないのに消える。
2. **情報が原子の内部状態に「格納されただけ」で干渉は消える。誰もその情報を読み出していない。** 実験者が内部状態を測定するかどうかは無関係。
3. したがって物理的に効いているのは**エンタングルメントの生成**であり、**意識による読み取りではない**。

> **一般向け言説「粒子は見られていることを知っている」は、この実験によって直接反証されている。**「見る」主体はどこにも存在せず、原子の内部自由度との相関だけが存在する。

#### (b) デコヒーレンスは物理パラメータで連続的に制御できる

**Hackermüller et al. (2004)** *Nature* **427**, 711. DOI `10.1038/nature02276`. **[V]**
C70 の**内部温度**を上げるほど熱放射が増え、干渉可視度が理論予測どおり減衰する。**「観測者の有無」ではなく「温度」というダイヤルで、量子性と古典性の間を連続的に動かせる**ことを示した。意識は連続変数ではない。

#### (c) 遅延選択は自動化された量子乱数発生器で行える

**Ma, X.-S., Kofler, J. & Zeilinger, A. (2016)** "Delayed-choice gedanken experiments and their realizations", *Rev. Mod. Phys.* **88**, 015005. DOI `10.1103/RevModPhys.88.015005`, arXiv:1407.2930. **[V]**

- 干渉計の設定を、**量子乱数発生器**（人間ではない）で、光子が既に系に入った後に切り替える実験が多数実現されている（Jacques et al. 2007 Science など **[U]**、書誌未確認）。
- このレビューは、遅延選択実験が「**未来が過去を書き換える**」ことを意味しないと明示的に論じている（本文未取得 **[U]**、当該論旨は当該レビューの主要な目的の一つとして広く引用される）。
- **含意**: 「選択」を行う主体は QRNG でよい。人間の意思決定は不要。

#### (d) 記録は「誰も見ていない間」に作られる

- 干渉縞は写真乾板・CCD・データファイルに、**人間が見る前に**蓄積される。単一光子干渉は1個ずつ蓄積され、後で誰が見ようが（あるいは誰も見なかろうが）同じパターンが記録されている。
- 自動記録・自動解析の実験装置は物理学の標準であり、生データを人間が目視することは今日ほとんどない。**もし人間の観測が必要なら、LHC も LIGO も動作しない。**

#### (e) 観測者が存在しなかった時代の物理過程

- **宇宙論的デコヒーレンス**: インフレーション起源の原始密度ゆらぎが古典的な確率分布として振る舞う（＝CMBの非等方性、銀河形成）ことは、デコヒーレンスによって説明される。これは**生命も観測者も存在しない宇宙初期**の出来事である（Kiefer & Polarski らの仕事 **[U]**、書誌未確認）。
- **Joos & Zeh (1985) [V]**: 光子・分子の散乱は**銀河間空間においてすら**位相関係を破壊する。
- **Oklo 天然原子炉**（約20億年前、ガボン）: 核分裂連鎖反応が自然に進行し、同位体組成という「記録」を残した。**[U]**（書誌未確認）
- **古代雲母中の α 線飛跡**、および **Mott (1929)** の解析（球対称に広がる波動関数から、なぜ霧箱に**直線状の**飛跡が現れるかを、観測者を導入せず純粋に量子力学的相関だけで説明した古典的論文）。**[U]**（書誌未確認 — Proc. R. Soc. Lond. A とされるが巻・頁は本セッションで未検証）

> これらは総じて、**「測定的な過程」が人類の登場よりはるかに以前から、恒常的に、自動的に起きていた**ことを示す。もし意識が収縮の必要条件なら、宇宙の 138億年のうち大半は「未収縮の重ね合わせ」だったことになり、CMB の観測結果や地質学的記録と整合させることが極めて困難になる（これは von Neumann–Wigner 系への標準的な反論である）。

**公正な留保（R11 遵守）**: 厳密に言えば、Everett 解釈や Bohm 解釈の枠内では「宇宙初期に収縮が起きたか」という問い自体が別の形をとる（Everett では収縮は一切起きず、Bohm では粒子位置が常に確定している）。上記 (e) は「意識崩壊説には深刻な整合性問題がある」ことの論証であって、「特定の解釈が実験的に証明された」ことの論証ではない。**ただし、いずれの解釈をとっても人間の意識は不要である**という結論は変わらない。

---

## 7. objective collapse の実験的制約

### 7.1 なぜこの節が重要か

objective collapse 理論（GRW / CSL / Diósi–Penrose）は、**測定問題を「意識」ではなく「新しい物理法則」で解こうとする試み**である。この節が示すのは：

1. 崩壊は **完全に物理的なパラメータ**（崩壊率 $\lambda$、相関長 $r_C$、質量密度分布、長さ $R_0$）で記述され、**意識・観測者・意図は方程式に一切現れない**。
2. だからこそ **実験で検証・棄却できる**。実際、パラメータ空間は年々狭められている。
3. すなわち「測定問題は物理学の実験的問題として扱われている」——これは「測定問題は意識の問題だ」という一般向け言説の**正反対**である。

### 7.2 模型の構造

**CSL（Continuous Spontaneous Localization）**: Schrödinger 方程式に、質量密度に結合した確率的非線形項を加える。パラメータは2つ：
- $\lambda$ : 崩壊率（1粒子あたり毎秒）
- $r_C$ : 空間的相関長

**スケーリング**: 崩壊効果は**粒子数（質量）とともに増幅**される。だから電子は重ね合わせを保ち、猫は保たない。**「見られたから」ではなく「重いから」崩壊する。**

- GRW 原案: $\lambda \sim 10^{-16}\,\mathrm{s}^{-1}$, $r_C \sim 10^{-7}\,\mathrm{m}$ **[U]**（原論文未確認）
- Adler の提案値: 上記より数桁大きい $\lambda$ **[U]**

**Diósi–Penrose**: 重力（時空曲率の重ね合わせ）が崩壊を引き起こす。パラメータは質量密度の実効的な広がり $R_0$。

**主要レビュー [V]**: Bassi, A., Lochan, K., Satin, S., Singh, T.P. & Ulbricht, H. (2013) "Models of wave-function collapse, underlying theories, and experimental tests", *Rev. Mod. Phys.* **85**(2), 471–527. DOI `10.1103/RevModPhys.85.471`, arXiv:1204.4325.

### 7.3 実験的制約の一覧

| 実験 / 手法 | 書誌 | 内容 | 検証 |
|------------|------|------|------|
| **重力波検出器（LIGO / LISA Pathfinder / AURIGA）** | Carlesso, M., Bassi, A., Falferi, P. & Vinante, A. (2016) "Experimental bounds on collapse models from gravitational wave detectors", *Phys. Rev. D* **94**, 124036. arXiv:1606.04581 | 崩壊は自由質量に微小な確率的「ノイズ」を加える。超高感度の位置測定でこのノイズの不在から上限を課す。**LISA Pathfinder が最強の上限**を与えた | **[V]** |
| **LISA Pathfinder（続報）** | Helou, Slagmolen, McClelland, Chen (2017) *Phys. Rev. D* **95**, 084054（"LISA pathfinder appreciably constrains collapse models"） | LISA Pathfinder が崩壊模型を大幅に制約 | **[V]**（著者名の一部は検索結果からの推定、要確認） |
| **LISA Pathfinder 回転ノイズ（改良）** | arXiv:2501.08971 "Improved bounds on collapse models from rotational noise of LISA Pathfinder"（2025） | 回転自由度のノイズからさらに上限を改善 | **[V]**（arXiv ID のみ確認） |
| **地下実験（自発 X線放射）— Diósi–Penrose の棄却** | **Donadi, S., Piscicchia, K., Curceanu, C., Diósi, L., Laubenstein, M. & Bassi, A. (2021)** "Underground test of gravity-related wave function collapse", *Nature Physics* **17**, 74–78. DOI `10.1038/s41567-020-1008-4`, arXiv:2111.13490 | イタリア・**Gran Sasso 地下研究所（LNGS）**で、ゲルマニウム結晶からの自発的 X線放射を測定。崩壊模型は荷電粒子に微小な加速を与え、必然的に放射を生む。放射が観測されないことから、原子核の実効的質量密度サイズ $R_0$ の下限を**従来の約3桁上**へ引き上げ、**Penrose の「自然でパラメータフリー」な Diósi–Penrose 模型を棄却した** | **[V-abs]**（$R_0$ の具体的数値は本セッションで未確認） |
| **超低温カンチレバー / 力センサー** | Vinante et al.（2016, 2017, 2020, PRL 等） | 機械振動子の余剰熱ノイズの不在から CSL パラメータを制約 | **[U]**（書誌未確認） |
| **総合レビュー（非干渉計型テスト）** | Carlesso, M., Donadi, S., Ferialdi, L., Paternostro, M., Ulbricht, H. & Bassi, A. (2022) "Present status and future challenges of non-interferometric tests of collapse models", *Nature Physics* **18**, 243. DOI `10.1038/s41567-021-01489-5` | 非干渉計型テストによる CSL パラメータ空間の現状をまとめる | **[V]** |
| **物質波干渉（正面からのテスト）** | Arndt 他（C60 1999、大質量分子 2019 等） | 重ね合わせを保てる質量の上限を押し上げる | **[U]**（書誌未確認） |

### 7.4 この節から導かれる決定的な論点

1. **崩壊模型のパラメータ表に「観測者」の列は存在しない。** $\lambda$, $r_C$, $R_0$ はすべて、秒・メートル・キログラムで測れる物理量である。
2. **崩壊は自発的・普遍的に起きる。** 誰も見ていない地下の Ge 結晶でも、真空中の LISA Pathfinder の試験質量でも起きている（起きていれば検出できる）。
3. **物理学界は測定問題を実験的問題として扱っている。** 「意識の関与」は実験計画書にも解析にも一度も現れない。
4. **反証は実際に起きている。** Donadi et al. (2021) は Penrose のパラメータフリー版を**棄却した**。これは反証可能な科学の正常な作動であり、意識崩壊説には対応するものが**何もない**（棄却すべき定量的予測が存在しないため）。

---

## 8. 一般向け言説との乖離（R9 の中核）

### 8.1 主要な誤解の対照表

| 一般向け言説 | 物理学における実際 | 乖離の性質 |
|-------------|------------------|-----------|
| 「観測者が波動関数を崩壊させる」 | "observer" ＝ **検出器・装置・環境**。人でなくてよく、原子1個でもよい（RQM）。意識は不要 | **語の意味のすり替え** |
| 「粒子は見られていることを知っている」 | which-path 情報が**物理的に相関として存在するか否か**が全て。誰も読まなくても干渉は消える（Dürr et al. 1998） | **直接反証済み** |
| 「観測が乱すから干渉が消える」 | 乱していなくても消える。効いているのは擾乱ではなく**エンタングルメント**（Dürr et al. 1998） | **直接反証済み** |
| 「意識が現実を作る」 | どの主要解釈もそう述べていない。唯一の意識依存解釈（von Neumann–Wigner）でも、意識は**どの結果になるかを選べない**（Born 則が支配） | **どの解釈からも導けない** |
| 「思考が量子確率を変える」 | Born 則の確率は状態と可観測量のみで決まる。願望や期待は式に現れない | **物理法則の記述に存在しない量** |
| 「遅延選択は未来が過去を変える証拠」 | Ma–Kofler–Zeilinger (2016) が明示的に否定。選択は QRNG で自動化できる | **誤解釈** |
| 「量子力学は物理学者の間で意識の役割を認めている」 | 確認できた全調査で数%以下。Nature 2025（n≈1,100）では選択肢の上位にすら現れない | **調査データに反する** |
| 「測定問題が未解決だから意識説にも見込みがある」 | 未解決の分岐は「完全性/線形性/一意的結果」のどれを捨てるかであり、**意識は分岐点に登場しない** | **論理の飛躍（R11）** |
| 「decoherence が測定問題を解決したから議論は終わった」 | 主流見解では解決していない（Schlosshauer 2005, Adler 2003, SEP） | **反対方向の誤解** |

### 8.2 用語のすり替えの構造

一般向け言説の中核的な操作は、次の3段の意味のドリフトである：

```
物理: measurement = 系と装置/環境のエンタングルメント＋増幅＋記録
   ↓ （"observer" という語が使われる）
中間: observer = 「観測する者」
   ↓ （日常語の含意を輸入）
一般向け: observer = 「意識を持つ人間」→ 「意識が現実を決める」→ 「願えば叶う」
```

各段は語感の連想でつながっているだけで、**物理的な推論は一段も含まれていない**。R9 が要求する区別とは、まさにこの連鎖を切断することである。

### 8.3 決定的な理論的障壁 — no-signalling

「人間の意図が測定結果の統計を偏らせられる」と仮定すると、**エンタングルした2系の一方で意図的に統計を偏らせ、他方でそれを読むことで超光速通信が可能になる**。これは量子力学の no-signalling 定理（縮約密度行列は遠隔操作で変化しない）および特殊相対論と真正面から矛盾する。**[U]**（no-signalling 定理は標準的結果だが、本レポートでは具体的文献を本セッションで確認していない）

これは「意識→物理現実」仮説に対する、実験以前の**構造的制約**である。仮に効果が存在するなら、量子力学のどこかを壊さなければならない——そしてそれは §7 の崩壊模型が探索している方向（＝Schrödinger 方程式の修正）であって、意識を追加する方向ではない。

### 8.4 タフティ/引き寄せ言説への直接的含意（ブリーフ Q4, Q5）

- **Q4「量子力学は『思考が現実を作る』を支持するか」→ NO。** 支持しない。どの解釈からも導けず、Born 則にも崩壊模型の方程式にも意図は現れない。
- **Q5「二重スリット実験は『人間の意識が現実を決定する』証拠か」→ NO。** Dürr–Nonn–Rempe (1998) により、which-path 情報の物理的存在だけで干渉は消える（誰も読まない場合も含めて）ことが実証済み。二重スリット実験は**意識が不要であることの証拠**として機能する。

**ただし公正のために（R2）**: 「二重スリット＋意識」を主張する実験（Radin ら）は存在する。それは D8 の担当であり、本レポートは**標準物理学の側の記述**に限定する。本レポートの内容は「そうした実験が主張する効果は、標準的な量子力学の枠組みからは全く予測されない」ことを示すが、「そうした実験が誤りである」ことを直接示すものではない（後者はデータの評価の問題）。

---

## 9. Level 判定

ブリーフ §2（Level Ladder）、§3（分類A–E）、§4（星評価）に基づく。

**注記**: Level Ladder は「ある現象の報告に対する証拠の強度」を測る尺度である。本レポートの対象の一部（解釈の選択など）は現象の報告ではなく理論的枠組みであるため、そこは分類 A–E と星評価を主に用いる。

| # | 主張 | Level | 分類 | 星評価 | 根拠 |
|---|------|-------|------|--------|------|
| 1 | 測定問題は実在する未解決の概念的問題である | — | **A** | ★★★★★ | Maudlin 1995 の三つ組定式化、専門家の広範な合意、Nature 2025（解釈で 36% しか一致しない） |
| 2 | decoherence は実在する物理現象であり、実験的に定量測定されている | **L6** | **A** | ★★★★★ | Joos–Zeh 1985、Zurek 2003、Hackermüller et al. 2004（温度依存性の定量的一致）、多数の独立実験 |
| 3 | decoherence は問題 of outcomes を解決しない | — | **A** | ★★★★☆ | Schlosshauer 2005 RMP、Adler 2003、SEP。**全会一致ではない**（Anderson らの反対、Everett 派の部分的異論）ため★4 |
| 4 | 物理学の "measurement/observer" は物理的相互作用であり、人間の意識を必要としない | **L6** | **A** | ★★★★★ | Dürr–Nonn–Rempe 1998（直接実験）、Hackermüller 2004、Joos–Zeh 1985、RQM の定式化、宇宙論的デコヒーレンス、自動記録実験 |
| 5 | 「which-path 情報の格納だけで（誰も読まなくても）干渉が消える」 | **L6** | **A** | ★★★★★ | Dürr et al. 1998（Nature）。反復・追試多数。教科書的事実 |
| 6 | objective collapse（GRW/CSL/DP）は意識を含まない物理パラメータで記述される | — | **A**（定義上） | ★★★★★ | Bassi et al. 2013 RMP、Carlesso et al. 2022 Nat. Phys. の方程式・パラメータ表 |
| 7 | Diósi–Penrose のパラメータフリー版は実験的に棄却された | **L2–L3** | **A** | ★★★★☆ | Donadi et al. 2021 Nat. Phys.（単一の高品質実験。独立追試は本セッションで未確認のため★4） |
| 8 | 「consciousness causes collapse」は物理学者の主流見解である | — | **D**（支持されない） | ☆☆☆☆☆ | SKZ 2013: 33名中2名（6%）。Nature 2025（n≈1,100）: 選択肢上位に不在。提唱者 Wigner 自身が放棄 |
| 9 | 「consciousness causes collapse」は検証可能な科学的仮説として定式化されている | — | **E**（反証可能性が弱い） | ☆☆☆☆☆ | 定量的方程式・パラメータ・予測が存在しない。GRW/CSL と対照的に、棄却すべき数値予測がない |
| 10 | 量子力学は「思考／意図／期待が外部の物理的結果を変える」を支持する | — | **D** | ☆☆☆☆☆ | どの解釈からも導けない。Born 則に意図は現れない。no-signalling と衝突。物理学者調査でも不在 |
| 11 | 二重スリット実験は「人間の意識が現実を決定する」証拠である | — | **D** | ☆☆☆☆☆ | Dürr et al. 1998 により直接反証。「観測＝擾乱」も「観測＝意識」も誤り |
| 12 | 「量子力学の解釈は未確定である」 | — | **A** | ★★★★★ | Nature 2025: Copenhagen 36%、自分の解釈が正しいと考える者 24%、量子/古典境界の有無 45/45/10 |

### 9.1 総合判定（D3 領域）

> **測定問題は本物の未解決問題である（★★★★★）。しかしその未解決性は、いかなる意味でも「意識が現実を作る」への入口ではない（分類 D／☆☆☆☆☆）。**
>
> 物理学における "observer" は検出器であり環境であり、原子1個でもよい。この点は実験的に確立している（L6）。「意識が波動関数を収縮させる」立場は、(i) 提唱者本人が放棄し、(ii) 定量的模型を持たず反証可能性が弱く（分類 E）、(iii) 専門家調査で数%以下、(iv) 積極的実験証拠を持たない。
>
> 対照的に、測定問題を**新しい物理法則**で解こうとする objective collapse 理論は、パラメータを持ち、地下実験・宇宙機・機械振動子で実際に検証され、実際に一部が棄却されている。**これが「測定問題を科学的に扱う」ということの実例である。**

---

## 10. 確認できなかった事項（R4 遵守 — 明示）

### 10.1 環境要因による制約

- **WebFetch が全ドメインで egress proxy によりブロックされた**（試行: link.springer.com / arxiv.org / plato.stanford.edu / link.aps.org / doi.org / www.nature.com / ui.adsabs.harvard.edu / www.semanticscholar.org / philpapers.org / faculty.up.edu / www.unil.ch）。`curl` も CONNECT tunnel 403。
- **WebSearch のセッション上限（200件）に到達**したため、予定していた追加検証（Mott 1929、Kiefer–Polarski の宇宙論的デコヒーレンス、Jacques et al. 2007、GRW 1986 原論文、Ballentine 1970、Everett 1957、Bohm 1952、Griffiths 1984、von Neumann 1932、London–Bauer 1939、Wigner 1961、Vinante et al. の一連の PRL、Yu & Nikolić の意識崩壊テスト）が**実行できなかった**。
- したがって **[U] 印の項目はすべて Phase 2 で再検証が必要**である。

### 10.2 具体的に確認できなかった項目

| 項目 | 状態 |
|------|------|
| Maudlin (1995) の三つ組の**逐語的原文**、および "problem of statistics" / "problem of effect" の正確な定義 | **未確認**（抄録のみ確認） |
| Schlosshauer (2005) RMP の**抄録・本文の逐語引用** | **未確認**（書誌のみ確認） |
| Zurek (2003) RMP の**抄録の逐語引用** | **未確認**（書誌のみ確認） |
| SKZ (2013) の **DOI** | **未確認**（arXiv:1301.1069 と ScienceDirect PII `S1355219813000397` は確認） |
| SKZ (2013)「観測者の役割」設問の**第3選択肢（理論から除去すべき厄介物）の%** | **未確認** |
| SKZ (2013) で**複数回答が許されていたか**（%の合計が100を超えるか） | **未確認** |
| Norsen & Nelson (2013) の**観測者役割設問の内訳** | **未確認** |
| Sivasundaram & Nielsen (2016) の**意識関連設問の数値** | **未確認**、DOI も未確認 |
| Nature 2025 調査の**記事著者名・正確な公開日・回答者数の厳密値**（「約1,100名」「36%」「15%」「24%」「45/45/10」は検索経由で確認、原記事は未取得） | **部分的に未確認** |
| Donadi et al. (2021) の $R_0$ 下限の**具体的数値** | **未確認**（「従来の約3桁上」「パラメータフリー版を棄却」は確認） |
| Adler (2003) の **DOI** | **未確認**（誌名・巻・号・頁・arXiv ID は確認） |
| Esfeld (1999) の**巻・頁・DOI** | **未確認**（存在と論旨は確認） |
| Carlesso et al. (2016) PRD 94, 124036 の **DOI** | **未確認**（journals.aps.org の該当ページ URL と arXiv:1606.04581 は確認） |
| Helou et al. (2017) PRD 95, 084054 の**著者名の完全な確認** | **未確認** |
| von Neumann (1932) / Wigner (1961) / London & Bauer (1939) / Everett (1957) / Bohm (1952) / GRW (1986) / Ballentine (1970) / Griffiths (1984) / Mott (1929) / Jacques et al. (2007) の**全書誌情報** | **すべて未確認**（背景知識に基づく記載。DOI は意図的に記載していない） |
| デコヒーレンス時間の**具体的数値**（Joos–Zeh 表、Zurek の見積り） | **未確認**（本文で数値を断定していない） |
| GRW / Adler の $\lambda$, $r_C$ の**具体的数値** | **未確認**（オーダーのみ [U] として記載） |
| no-signalling 定理の**具体的文献** | **未確認** |
| 宇宙論的デコヒーレンス（Kiefer & Polarski 等）の**書誌** | **未確認** |
| Vinante et al. のカンチレバー実験の**書誌** | **未確認** |
| Brune et al. (1996) 空洞QED デコヒーレンス観測の**書誌** | **未確認** |
| Yu & Nikolić 型の「意識崩壊説の直接テスト」の**存在と結果** | **未確認**（本レポートでは主張していない） |

### 10.3 Phase 2 への申し送り

1. 上記 [U] 項目を、egress 制限のない環境で再検証すること。
2. **数値（特に調査の%）は原論文の図表で確認すること。** 本レポートの調査数値は検索エンジン経由であり、R6 の要求水準を完全には満たしていない。
3. SKZ 2013 の n=33 の小ささを、統合章でも必ず明記すること。「6%」を単独で引用しない。
4. D4（意識と量子力学）と重複する部分（von Neumann–Wigner、Wigner's friend）は D4 側の記述と突き合わせ、矛盾がないか確認すること。
5. D8（Radin の二重スリット実験）に対しては、本レポート §6.3(a) と §8.4 が「標準物理学からの予測はゼロである」という背景を提供する。

---

## 11. CSV 行案（`evidence_database.csv`）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"Three measurement problems",1995,"Maudlin T.","QM foundations / philosophy","測定問題は「波動関数の完全性・線形発展・一意的結果」の非整合三つ組として定式化され、解決には新しい物理が必要","Theoretical / conceptual analysis",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を支持しない（三つ組の分岐に意識は登場しない）","該当なし（概念分析）","★★★★★ (概念的定式化として標準)","10.1007/BF00763473","https://link.springer.com/article/10.1007/BF00763473","抄録確認済[V-abs]。本文はegressブロックで未取得。Topoi 14:7-15。抄録に'Any real solution demands new physics'"
"Decoherence, the measurement problem, and interpretations of quantum mechanics",2005,"Schlosshauer M.","QM foundations / decoherence","decoherenceは古典性の出現を説明するが、それ自体では測定問題を解決しない","Review",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を支持しない","該当なし","★★★★★ (RMPレビュー)","10.1103/RevModPhys.76.1267","https://link.aps.org/doi/10.1103/RevModPhys.76.1267","書誌のみ確認[V]。RMP 76:1267-1305。arXiv:quant-ph/0312059。本文未取得"
"Decoherence, einselection, and the quantum origins of the classical",2003,"Zurek W.H.","QM foundations / decoherence","環境との相互作用がpointer basisをeinselectionし、古典性を生む","Review",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を支持しない（環境が'監視'する）","該当なし","★★★★★ (RMPレビュー)","10.1103/RevModPhys.75.715","https://link.aps.org/doi/10.1103/RevModPhys.75.715","書誌のみ確認[V]。RMP 75:715-765。arXiv:quant-ph/0105127"
"The emergence of classical properties through interaction with the environment",1985,"Joos E., Zeh H.D.","QM foundations / decoherence","光子・分子の散乱は銀河間空間においてすら位相関係を破壊し観測可能な性質を制限する","Theoretical",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を明確に否定する方向（観測者不在でもデコヒーレンスが起きる）","該当なし","★★★★★ (デコヒーレンス理論の基礎論文)","10.1007/BF01725541","https://link.springer.com/article/10.1007/BF01725541","書誌確認[V]。Z. Phys. B 59:223-243"
"Why decoherence has not solved the measurement problem: a response to P.W. Anderson",2003,"Adler S.L.","QM foundations","decoherenceは量子測定問題を解決していない","Theoretical / commentary",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を支持しない","該当なし","★★★★☆ (専門家間で全会一致ではない論点)","確認できず","https://arxiv.org/abs/quant-ph/0112095","抄録確認[V-abs]。SHPMP 34(1):135-142。DOI未確認"
"Origin of quantum-mechanical complementarity probed by a 'which-way' experiment in an atom interferometer",1998,"Dürr S., Nonn T., Rempe G.","Experimental QM","which-path情報が原子内部状態に格納されるだけで干渉が消える。運動量反跳（擾乱）では説明できず、エンタングルメントが原因","Experiment (atom interferometer, Rb-85)",NA,"干渉可視度の消失（定量値は原論文未取得）",NA,NA,No,Yes,"多数の関連実験で確認","Yes（Scully-Englert-Waltherの予測を確認）",No,"意識説を直接反証（誰も情報を読まなくても干渉は消える）","擾乱説（不確定性関係）は本研究により棄却された","★★★★★ (Nature、教科書的事実)","10.1038/25653","https://www.nature.com/articles/25653","抄録確認[V-abs]。Nature 395:33-37。D3の最重要証拠"
"Decoherence of matter waves by thermal emission of radiation",2004,"Hackermüller L., Hornberger K., Brezger B., Zeilinger A., Arndt M.","Experimental QM / decoherence","C70の内部温度を上げると熱放射がwhich-path情報を環境へ運び、干渉可視度が予測どおり減衰する","Experiment (matter-wave interferometry)",NA,"可視度の温度依存減衰（定量値は原論文未取得）",NA,NA,No,Yes,"Arndtグループで反復","Yes",No,"意識説を支持しない（制御変数は温度という物理量）","該当なし","★★★★★ (Nature、定量的理論一致)","10.1038/nature02276","https://www.nature.com/articles/nature02276","書誌確認[V]。Nature 427(6976):711-714。PMID 14973478"
"Delayed-choice gedanken experiments and their realizations",2016,"Ma X.-S., Kofler J., Zeilinger A.","QM foundations / experiment review","遅延選択実験は『未来が過去を書き換える』ことを意味しない。選択は量子乱数発生器で自動化できる","Review",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説・逆因果説を支持しない","該当なし","★★★★★ (RMPレビュー)","10.1103/RevModPhys.88.015005","https://link.aps.org/doi/10.1103/RevModPhys.88.015005","書誌確認[V]。RMP 88:015005。arXiv:1407.2930。本文未取得のため論旨は要再確認"
"A snapshot of foundational attitudes toward quantum mechanics",2013,"Schlosshauer M., Kofler J., Zeilinger A.","Survey / QM foundations","量子基礎論会議参加者の解釈選好調査。観測者が『特別な物理的役割』を持つとした回答は6%（33名中2名）","Survey (questionnaire, 16 items)",33,"該当なし（記述統計）",NA,"95%CI概算 約1-20%（本セッション未検証）",No,Yes,"Norsen-Nelson 2013 が別母集団で反復",Yes,No,"意識崩壊説の支持率が極めて低いことを示す","会議参加者という強い選択バイアス。n=33で代表性なし","★★★☆☆ (実データだが小標本・非代表)","確認できず（arXiv:1301.1069 / PII S1355219813000397）","https://arxiv.org/abs/1301.1069","SHPMP 44(3):222-230。Copenhagen 42%/情報理論的24%/Everett 18%/その他12%/好みなし12%。観測者に特別な物理的役割なし=55%"
"Yet Another Snapshot of Foundational Attitudes Toward Quantum Mechanics",2013,"Norsen T., Nelson S.","Survey / QM foundations","同一質問票を別会議（Quantum Theory Without Observers III）で実施。dBB 63%, objective collapse 16%, 好みなし11%, 情報理論的5%, Copenhagen 4%","Survey (questionnaire)",76,"該当なし",NA,NA,No,"要確認（arXivプレプリント）","SKZ 2013 の反復（別母集団）",Yes,No,"意識崩壊説はここでも最下位層","会議母集団による強い選択効果を実証（SKZと結果が正反対）","★★★☆☆ (実データだが非代表)","確認できず","https://arxiv.org/abs/1306.4646","観測者役割設問の内訳は未確認"
"Surveying the Attitudes of Physicists Concerning Foundational Issues of Quantum Mechanics",2016,"Sivasundaram S., Nielsen K.H.","Survey / QM foundations","8大学の物理学者1234名へ送付、149名回答。Copenhagen 39%、好みなし36%、その他17%、Everett 6%、情報理論的6%、dBB 2%","Survey (questionnaire)",149,"該当なし",NA,NA,No,"要確認","会議調査より広い母集団での実施",Yes,No,"意識崩壊説は主要選択肢に現れない","回答率約12%による自己選択バイアスの可能性","★★★☆☆ (会議調査より代表性は高い)","確認できず","https://arxiv.org/abs/1612.00676","『観測者は複雑な（量子）系である』が最多見解。意識関連設問の数値は未確認"
"Physicists disagree wildly on what quantum mechanics says about reality (Nature survey)",2025,"Nature (news feature)","Survey / QM foundations","約1100名の物理学者調査。Copenhagen 36%、多世界15%、自分の解釈が正しいと考える者は24%、量子/古典境界の有無は45/45/10","Survey (magazine-conducted)",1100,"該当なし",NA,NA,No,"No（ニュース記事。査読論文ではない）",NA,NA,No,"意識説は選択肢上位に不在。解釈の不一致自体が最大の発見","雑誌読者ベースの自己選択バイアス。査読を経ていない","★★★☆☆ (最大規模だが非査読・自己選択)","確認できず（記事ID d41586-025-02342-y）","https://www.nature.com/articles/d41586-025-02342-y","本セッションで確認できた最大規模の調査。原記事は未取得"
"Models of wave-function collapse, underlying theories, and experimental tests",2013,"Bassi A., Lochan K., Satin S., Singh T.P., Ulbricht H.","Objective collapse theory","客観的崩壊模型（CSL等）はSchrödinger方程式の確率的非線形修正であり、パラメータλとr_Cで記述される。意識は含まない","Review",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識説を明確に排除（崩壊は自発的・普遍的）","該当なし","★★★★★ (RMPレビュー)","10.1103/RevModPhys.85.471","https://link.aps.org/doi/10.1103/RevModPhys.85.471","書誌確認[V]。RMP 85:471-527。arXiv:1204.4325"
"Underground test of gravity-related wave function collapse",2021,"Donadi S., Piscicchia K., Curceanu C., Diósi L., Laubenstein M., Bassi A.","Objective collapse / experiment","Gran Sasso地下でGe結晶からの自発X線放射を測定。R_0の下限を従来の約3桁上へ引き上げ、パラメータフリーなDiósi-Penrose模型を棄却","Experiment (underground low-background)",NA,"R_0下限を約3桁改善（具体値は未確認）",NA,NA,"要確認",Yes,"要確認","独立追試は未確認",No,"崩壊は物理パラメータで記述され意識を含まない。反証可能な科学の実例","該当なし","10.1038/s41567-020-1008-4","https://www.nature.com/articles/s41567-020-1008-4","抄録確認[V-abs]。Nature Physics 17:74-78。arXiv:2111.13490"
"Experimental bounds on collapse models from gravitational wave detectors",2016,"Carlesso M., Bassi A., Falferi P., Vinante A.","Objective collapse / experiment","LIGO・LISA Pathfinder・AURIGAのノイズからCSLパラメータの上限を導出。LISA Pathfinderが最強の上限を与える","Analysis of experimental data",NA,"パラメータ空間の上限（具体値は未確認）",NA,NA,No,Yes,"Helou et al. 2017 (PRD 95:084054) 等で発展",Yes,No,"崩壊模型のパラメータはすべて物理量。意識は現れない","該当なし","確認できず","https://journals.aps.org/prd/abstract/10.1103/PhysRevD.94.124036","書誌確認[V]。PRD 94:124036。arXiv:1606.04581"
"Present status and future challenges of non-interferometric tests of collapse models",2022,"Carlesso M., Donadi S., Ferialdi L., Paternostro M., Ulbricht H., Bassi A.","Objective collapse / review","非干渉計型テストによるCSLパラメータ空間の現状と今後の課題","Review",NA,NA,NA,NA,No,Yes,NA,NA,No,"崩壊は物理パラメータのみ。意識を含まない","該当なし","★★★★★ (Nature Physics レビュー)","10.1038/s41567-021-01489-5","https://www.nature.com/articles/s41567-021-01489-5","書誌確認[V]。Nature Physics 18:243"
"Relational quantum mechanics",1996,"Rovelli C.","QM interpretation","『観測者非依存の状態』という概念が誤り。すべての系は同等で、observer/observedの区別は存在しない","Theoretical",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識を全く必要としない（原子1個でもobserverになれる）","該当なし","★★★★☆ (主要解釈の一つ。解釈選択は実験で決着しない)","10.1007/BF02302261","https://link.springer.com/article/10.1007/BF02302261","書誌確認[V]。IJTP 35:1637-1678。arXiv:quant-ph/9609002"
"An introduction to QBism with an application to the locality of quantum mechanics",2014,"Fuchs C.A., Mermin N.D., Schack R.","QM interpretation","量子状態はagentの個人的信念度。QBismは意識の理論を提供せず、外的実在の存在は肯定する","Theoretical / pedagogical",NA,NA,NA,NA,No,Yes,NA,NA,No,"『意識が現実を作る』を支持しない。agentは確率に賭けるが結果を選べない","独我論との混同が一般向けで頻発するが、著者らは明示的に否定","★★★★☆ (主要解釈の一つ)","10.1119/1.4874855","https://pubs.aip.org/aapt/ajp/article/82/8/749/1043286","書誌確認[V]。Am. J. Phys. 82(8):749-754"
"Essay Review: Wigner's View of Physical Reality",1999,"Esfeld M.","History / philosophy of QM","Wignerは1970年代後半に意識崩壊解釈を放棄し、独我論を避けるため観測者非依存の客観的収縮を認める立場へ移行した","Essay review",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識崩壊説の提唱者本人による放棄を記録","該当なし","★★★★☆ (歴史的事実の記録)","確認できず","https://www.unil.ch/files/live/sites/philo/files/shared/DocsPerso/EsfeldMichael/1999/SHPMP99.pdf","論旨は検索で確認[V-abs]。SHPMP掲載。巻・頁・DOIは未確認"
"Has Anything Changed? Tracking Long-Term Interpretational Preferences in Quantum Mechanics",2025,"（著者名未確認）","Survey / QM foundations","過去の複数調査を追跡比較。Copenhagen選好の持続を指摘","Survey / meta-analysis of surveys",NA,NA,NA,NA,"要確認",Yes,NA,NA,"Yes（調査のメタ比較）","意識説を支持しない","該当なし","10.1007/s10699-025-09993-0","https://arxiv.org/abs/2507.09988","Foundations of Science掲載。著者名・詳細数値は未確認。Phase 2で要検証"
```

---

## 12. 参考文献（本レポートで [V] / [V-abs] として確認できたもののみ）

1. Maudlin, T. (1995). Three measurement problems. *Topoi* **14**, 7–15. DOI: 10.1007/BF00763473
2. Joos, E. & Zeh, H.D. (1985). The emergence of classical properties through interaction with the environment. *Z. Phys. B* **59**, 223–243. DOI: 10.1007/BF01725541
3. Zurek, W.H. (2003). Decoherence, einselection, and the quantum origins of the classical. *Rev. Mod. Phys.* **75**, 715–765. DOI: 10.1103/RevModPhys.75.715 (arXiv:quant-ph/0105127)
4. Schlosshauer, M. (2005). Decoherence, the measurement problem, and interpretations of quantum mechanics. *Rev. Mod. Phys.* **76**, 1267–1305. DOI: 10.1103/RevModPhys.76.1267 (arXiv:quant-ph/0312059)
5. Adler, S.L. (2003). Why decoherence has not solved the measurement problem: a response to P.W. Anderson. *Stud. Hist. Phil. Mod. Phys.* **34**(1), 135–142. (arXiv:quant-ph/0112095)
6. Bacciagaluppi, G. The Role of Decoherence in Quantum Mechanics. *Stanford Encyclopedia of Philosophy*. https://plato.stanford.edu/entries/qm-decoherence/
7. Dürr, S., Nonn, T. & Rempe, G. (1998). Origin of quantum-mechanical complementarity probed by a 'which-way' experiment in an atom interferometer. *Nature* **395**, 33–37. DOI: 10.1038/25653
8. Hackermüller, L., Hornberger, K., Brezger, B., Zeilinger, A. & Arndt, M. (2004). Decoherence of matter waves by thermal emission of radiation. *Nature* **427**, 711–714. DOI: 10.1038/nature02276
9. Ma, X.-S., Kofler, J. & Zeilinger, A. (2016). Delayed-choice gedanken experiments and their realizations. *Rev. Mod. Phys.* **88**, 015005. DOI: 10.1103/RevModPhys.88.015005 (arXiv:1407.2930)
10. Schlosshauer, M., Kofler, J. & Zeilinger, A. (2013). A snapshot of foundational attitudes toward quantum mechanics. *Stud. Hist. Phil. Mod. Phys.* **44**(3), 222–230. (arXiv:1301.1069)
11. Norsen, T. & Nelson, S. (2013). Yet Another Snapshot of Foundational Attitudes Toward Quantum Mechanics. arXiv:1306.4646
12. Sivasundaram, S. & Nielsen, K.H. (2016). Surveying the Attitudes of Physicists Concerning Foundational Issues of Quantum Mechanics. arXiv:1612.00676
13. *Nature* news (2025). Physicists disagree wildly on what quantum mechanics says about reality, Nature survey shows. nature.com/articles/d41586-025-02342-y
14. Bassi, A., Lochan, K., Satin, S., Singh, T.P. & Ulbricht, H. (2013). Models of wave-function collapse, underlying theories, and experimental tests. *Rev. Mod. Phys.* **85**, 471–527. DOI: 10.1103/RevModPhys.85.471 (arXiv:1204.4325)
15. Donadi, S., Piscicchia, K., Curceanu, C., Diósi, L., Laubenstein, M. & Bassi, A. (2021). Underground test of gravity-related wave function collapse. *Nature Physics* **17**, 74–78. DOI: 10.1038/s41567-020-1008-4 (arXiv:2111.13490)
16. Carlesso, M., Bassi, A., Falferi, P. & Vinante, A. (2016). Experimental bounds on collapse models from gravitational wave detectors. *Phys. Rev. D* **94**, 124036. (arXiv:1606.04581)
17. Carlesso, M., Donadi, S., Ferialdi, L., Paternostro, M., Ulbricht, H. & Bassi, A. (2022). Present status and future challenges of non-interferometric tests of collapse models. *Nature Physics* **18**, 243. DOI: 10.1038/s41567-021-01489-5
18. Rovelli, C. (1996). Relational quantum mechanics. *Int. J. Theor. Phys.* **35**, 1637–1678. DOI: 10.1007/BF02302261 (arXiv:quant-ph/9609002)
19. Fuchs, C.A., Mermin, N.D. & Schack, R. (2014). An introduction to QBism with an application to the locality of quantum mechanics. *Am. J. Phys.* **82**(8), 749–754. DOI: 10.1119/1.4874855
20. Esfeld, M. (1999). Essay Review: Wigner's View of Physical Reality. *Stud. Hist. Phil. Mod. Phys.* （巻・頁未確認）
21. Stanford Encyclopedia of Philosophy: "Philosophical Issues in Quantum Theory"; "Quantum-Bayesian and Pragmatist Views of Quantum Theory"
22. "Has Anything Changed? Tracking Long-Term Interpretational Preferences in Quantum Mechanics" (2025). *Foundations of Science*. DOI: 10.1007/s10699-025-09993-0 (arXiv:2507.09988)
