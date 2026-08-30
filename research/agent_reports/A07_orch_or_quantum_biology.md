# A07 / D4b: Orch-OR（Penrose–Hameroff）と quantum biology

担当: D4b
作成日: 2026-08-28
準拠: `00_RESEARCH_BRIEF.md`（特に R4 / R5 / R6 / R8 / R9 / R10）

---

## 0. 調査条件と検証レベルの明示（R4/R6 遵守のため冒頭に置く）

本セッションでは **WebFetch（原論文・出版社ページへの直接アクセス）が egress proxy によって全面的にブロック**されていた。
確認したブロック対象: `sciencedirect.com`, `nature.com`, `link.aps.org`, `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `doi.org`, `api.crossref.org`, `semanticscholar.org`, `ui.adsabs.harvard.edu`, `en.wikipedia.org` ほか。`curl` も同一プロキシで 403（CONNECT tunnel failed）。
さらに調査途中で **WebSearch のセッション予算（200件）が枯渇**した。

したがって本レポートの書誌情報は次の 3 段階でタグ付けする。**R4 に従い、確認できなかった DOI・巻号・数値は推測で書かない。**

| タグ | 意味 |
|---|---|
| **[検証済-メタ]** | 複数の独立した検索結果（出版社ページのタイトル、大学リポジトリ、PhilPapers、ADS、PubMed ID など）が巻・号・頁・DOI で一致。本文全文は未読 |
| **[部分確認]** | 論文の存在と主要主張は確認できたが、巻号・頁・DOI のいずれかが未確認 |
| **[未確認]** | 本セッションでは一次確認できなかった。存在すると記憶しているが**根拠として使わない**。Phase 2 で再確認必須 |

**全論文について「本文全文の精読」は行えていない。** 主張内容はアブストラクト／出版社要約／複数二次情報の一致から再構成しており、細部（特に数値）は Phase 2 で再検証すべき。

---

## 1. 概要

Orch-OR（Orchestrated Objective Reduction, 協調的客観収縮）は、Roger Penrose（数理物理学）と Stuart Hameroff（麻酔科学）が 1990 年代半ばに定式化した意識理論である。

**本ドメイン（「意識が外部の物理現実に影響するか」）にとって決定的に重要な点を先に述べる:**

> **Orch-OR は「意識が波動関数を収縮させる」理論では *ない*。因果の矢は逆向きである。**
> Penrose の objective reduction (OR) は**観測者非依存の客観的物理過程**であり、質量分布の重ね合わせが時空の自己エネルギー閾値に達したとき**自発的に**起きる。Orch-OR はその OR 事象**そのもの**を意識の瞬間と同一視する。つまり「物理 → 意識」であって「意識 → 物理」ではない。
> Penrose は von Neumann–Wigner 型の「意識が収縮を引き起こす」解釈を明示的に退けており、その動機のひとつが OR の導入そのものである（R9）。

したがって、たとえ Orch-OR が完全に正しかったとしても、それは「思考・期待・イメージが外部現実を作る」という主張を**支持しない**。むしろ Penrose の OR は「大きな質量の重ね合わせほど速く自発崩壊する」ため、マクロな現実は観測者と無関係に極めて速く確定する、という**反「観測者が現実を作る」的**な帰結を持つ。この点は D1/D2/D3 との統合時に最重要の橋渡し情報である。

科学的地位としては、Orch-OR は **「却下された」わけではないが、主流ではなく、決定的な支持証拠もない」** 状態にある。物理学・神経科学の主流見解は Tegmark 型のデコヒーレンス論証に立ち、Orch-OR を成立困難とみなす。一方、微小管の光学的・振動的性質に関する近年の実験（Kalra 2023, Babcock 2024, Khan/Wiest 2024）は「微小管に非自明な集団的量子光学効果が存在しうる」ことを示唆しており、この層に限れば議論は生きている。ただし後述のとおり、これらの実験と「意識＝量子収縮」の間には**複数の独立した論理的飛躍**が存在する。

---

## 2. Orch-OR の主張（一次文献ベース）

### 2.1 一次文献

| 文献 | 書誌 | 検証 |
|---|---|---|
| Penrose, R. *The Emperor's New Mind: Concerning Computers, Minds and the Laws of Physics*. Oxford University Press, 1989 | 単行本。Gödel 論証＋非計算的物理の必要性を提示。微小管はまだ登場しない | [部分確認] 書名・年・出版社は複数二次情報で一致。ISBN 未確認 |
| Penrose, R. *Shadows of the Mind: A Search for the Missing Science of Consciousness*. Oxford University Press, 1994 | 第1部＝Gödel 論証、第2部＝量子重力 OR ＋ Hameroff との微小管仮説 | [部分確認] 書名・副題・年は一致。ISBN 未確認 |
| Hameroff, S. & Penrose, R. "Orchestrated reduction of quantum coherence in brain microtubules: A model for consciousness." *Mathematics and Computers in Simulation* **40**(3–4): 453–480 (1996) | DOI: 10.1016/0378-4754(96)80476-9 | **[検証済-メタ]** 巻・頁・DOI が複数ソースで一致 |
| Hameroff, S. & Penrose, R. "Conscious events as orchestrated space-time selections." *Journal of Consciousness Studies* **3**(1): 36–53 (1996) | 査読誌（JCS）。IngentaConnect に収録確認 | **[検証済-メタ]** 巻・号・頁が複数ソースで一致。DOI は JCS のため付与なしと思われる（未確認） |
| Hameroff, S. & Penrose, R. "Consciousness in the universe: A review of the 'Orch OR' theory." *Physics of Life Reviews* **11**(1): 39–78 (2014) | DOI: 10.1016/j.plrev.2013.11.013 / PMID: 24070914 | **[検証済-メタ]** 巻・号・頁・DOI・PMID が一致 |
| Hameroff, S. & Penrose, R. "Reply to seven commentaries on 'Consciousness in the universe: Review of the Orch OR theory'." *Physics of Life Reviews* **11**(1): 94–100 (2014) | University of Arizona の業績DBで存在確認 | [部分確認] 頁は 94–100 とされるが**DOI 未確認**（検索エンジンが本論文と同一 DOI を返したが、これは明白な誤りなので採用しない） |

補足: Penrose & Hameroff の 1995–96 期の関連論文（"Orchestrated objective reduction of quantum coherence in brain microtubules: The 'Orch OR' model for consciousness"）が PhilPapers に別レコードで存在する。掲載媒体は *Toward a Science of Consciousness* 論集ないし JCS 系と推定されるが **[未確認]**。

### 2.2 理論の骨格（4 層に分解）

Orch-OR は独立に検証可能な 4 つの層の積み重ねであり、**どの層が落ちても上位層は成立しない**。この分解自体が評価上重要である。

**層 1: 非計算性の必要（Penrose 1989, 1994）**
Gödel の不完全性定理に基づく論証。人間の数学者は形式体系 F の Gödel 文が真であると「見て取れる」が、F 自身はそれを証明できない。ゆえに人間の数学的洞察は任意の健全なアルゴリズムに還元できない。したがって心の物理的基盤には**非計算的（non-computable）**過程が必要である。

**層 2: 客観的収縮 OR（Penrose 1994）**
標準量子力学は測定問題を未解決に残している。Penrose は、重ね合わせ状態が**質量分布の異なる 2 つの時空曲率の重ね合わせ**を意味するため、一般相対性理論との整合上、重ね合わせは不安定であり自発的に収縮すると主張する。

- 収縮時間: **τ ≈ ħ / E_G**
  （E_G = 重ね合わされた 2 つの質量分布の**重力自己エネルギー差**、ħ = ディラック定数）
  [検証済-メタ: この関係式は Hameroff–Penrose の全論文および二次文献で一貫して記述される]
- E_G が大きい（＝重ね合わせが「大きい」）ほど τ は短い。電子 1 個なら宇宙年齢規模、猫なら瞬時。
- この収縮は**観測者を必要としない**。真空中でも、岩の中でも起きる。
- Penrose は収縮の結果選ばれる状態が「ランダムでなく、非計算的な時空幾何の基本レベルで決まる」と主張し、これによって層 1 の非計算性要求を満たすとする。
- 収縮の瞬間に「原初意識（proto-conscious experience）」が伴う、というパンサイキズム的（正確には汎原生心理主義的）前提が置かれる。プランクスケール時空幾何に原初的クオリアと「プラトン的価値」が埋め込まれている、とされる。

> **注意（R9）**: ここでの "objective reduction" の "objective" は「観測者から独立している」という意味である。一般向け言説の「観測が現実を作る」とは**正反対の方向**を向いている。

**層 3: 脳内での実装＝微小管（Hameroff の寄与）**
「Orch」の部分。E_G が意識に必要な時間スケール（〜25 ms、40 Hz ガンマ帯）で閾値に達するには、多数の原子質量が協調的に重ね合わせに参加する必要がある。Hameroff はその場として神経細胞内の**微小管（microtubule）**を提案した。

- 微小管はチューブリン二量体が 13 本のプロトフィラメントとして自己組織化した中空円筒。
- 初期版（1996）: チューブリンが 2 つの立体配座（コンフォメーション）の重ね合わせを取り、これが「量子ビット」として機能する。
- 「Orchestrated（協調的）」とは、MAP（微小管関連タンパク質）やシナプス入力が、どのチューブリンが重ね合わせに参加するかを調整（＝アルゴリズム的な前処理）することを指す。
- 収縮までの重ね合わせ期間 ＝ 前意識的（pre-conscious）量子計算。収縮の瞬間 ＝ 1 つの離散的意識イベント。
- 40 Hz（Δt = 25 ms）のガンマ振動が意識イベントの列に対応するとされる。より長い 500 ms 程度の期間まで言及される版もある（Libet の実験との接続）。
- **[部分確認]** 「25 ms を満たすのに必要なチューブリン数」の具体値（〜10^9–10^10 のオーダーで各論文により異なる値が挙げられる）は、本セッションでは**原論文で確認できなかった**。Phase 2 で 2014 年レビュー本文から取得すべき。**現時点で数値を書かない。**

**層 4: 生物学的付随主張**
- 全身麻酔薬は微小管内の疎水性ポケットに結合し、量子過程を抑制することで意識を消失させる。
- 意識の「結合問題（binding）」は、ギャップ結合を介した神経細胞群にまたがる量子もつれで解決される。
- 2014 年版では、Bandyopadhyay らの微小管共鳴実験を受けて、「メガヘルツ〜ギガヘルツの微小管振動が干渉して 40 Hz の『うなり（beat frequency）』を生む」という改訂が加えられた。

---

## 3. 主要批判（表）

| # | 批判 | 書誌 | 検証 | 核心的主張 | Hameroff/Penrose 側の応答 | 現状評価 |
|---|---|---|---|---|---|---|
| C1 | **デコヒーレンス論証（最重要）** | Tegmark, M. "Importance of quantum decoherence in brain processes." *Phys. Rev. E* **61**(4): 4194–4206 (2000). arXiv:quant-ph/9907009 | **[検証済-メタ]** 巻・頁一致。DOI 10.1103/PhysRevE.61.4194 は APS URL から確認 | 温かく・湿った・ノイズの多い脳内で、微小管の重ね合わせは **10⁻¹³〜10⁻²⁰ 秒**でデコヒーレンスする。一方、神経発火や微小管のキンク型励起の力学的時間スケールは **10⁻³〜10⁻¹ 秒**。10〜17 桁の乖離。「脳の認知に関わる自由度は量子系ではなく古典系として扱うべき」 | C2 を参照 | **主流物理学の標準的立場。Orch-OR に対する最強の反論として広く受容されている** |
| C2 | Tegmark への反論（肯定側） | Hagan, S., Hameroff, S.R. & Tuszyński, J.A. "Quantum computation in brain microtubules: Decoherence and biological feasibility." *Phys. Rev. E* **65**(6): 061901 (2002). DOI 10.1103/PhysRevE.65.061901 | **[検証済-メタ]** 巻・号・論文番号一致 | Tegmark のモデルは Orch-OR とは異なる（分離距離・重ね合わせの定義が Orch-OR の設定と一致しない）。微小管内部の秩序水と対イオンの Debye 層が遮蔽として働き、デコヒーレンス時間は Tegmark の値より **7 桁長い〜10⁻⁴ 秒**程度になりうる | — | **これでもなお 25 ms（10⁻² 秒）に 2 桁足りない**点は反論側も認める構造。Hagan らは「量子誤り訂正」や「トポロジカル保護」で埋まる可能性を示唆するが、これは仮説の追加であり実証ではない |
| C3 | 神経科学からの批判 | Koch, C. & Hepp, K. "Quantum mechanics in the brain." *Nature* **440**(7084): 611 (2006). DOI 10.1038/440611a | **[検証済-メタ]** 巻・頁・DOI 一致 | 脳のスケールでは量子効果はデコヒーレンスにより消え、神経の情報処理は古典的。「量子的な脳」は不要かつ実証されていない。意識の神経相関（NCC）研究は量子力学なしで進展している | Hameroff は反論を発表しているが本セッションでは書誌未確認 [未確認] | **神経科学主流の立場を代表する簡潔な批判。被引用多数** |
| C4 | Fröhlich 凝縮の否定 | Reimers, J.R., McKemmish, L.K., McKenzie, R.H., Mark, A.E. & Hush, N.S. "Weak, strong, and coherent regimes of Fröhlich condensation and their applications to terahertz medicine and quantum consciousness." *PNAS* **106**(11): 4219–4224 (2009). DOI 10.1073/pnas.0806273106 | **[検証済-メタ]** 巻・頁・DOI 一致（ADS: 2009PNAS..106.4219R） | Fröhlich 凝縮を weak / strong / coherent の 3 領域に分類。**coherent 凝縮は極めて大きなエネルギーを要し、Wu-Austin ハミルトニアンからは生成されず、極度に脆弱で生物環境では到達不可能**。ゆえに「coherent Fröhlich 凝縮を本質的要素とする Penrose–Hameroff OR モデルおよび類似理論は untenable（成立しない）」 | Hameroff らは Orch-OR が coherent Fröhlich 凝縮に依存しない版もありうると主張 [未確認] | **量子生物学の主流研究者による、Orch-OR の物理的基盤の一つに対する定量的否定** |
| C5 | 生物学的実現可能性の否定 | McKemmish, L.K., Reimers, J.R., McKenzie, R.H., Mark, A.E. & Hush, N.S. "Penrose–Hameroff orchestrated objective-reduction proposal for human consciousness is not biologically feasible." *Phys. Rev. E* **80**(2): 021912 (2009). DOI 10.1103/PhysRevE.80.021912 / PMID 19792156 | **[検証済-メタ]** 巻・号・論文番号・DOI・PMID 一致 | Orch-OR は「チューブリンが生理的時間スケールでコヒーレントに 2 つの立体配座を行き来できる」ことを要求するが、微小管の組み立てと動態に関する実験的知見からは、チューブリンはそのような性質を**持たない**。GTP 加水分解に伴う構造変化は非可逆的でエネルギー散逸を伴う | Hameroff らはチューブリン内部の π 電子系（芳香族アミノ酸残基）に qubit を移す形で改訂（2014 年版） | **初期版 Orch-OR（チューブリン立体配座 qubit）は事実上放棄されている。理論の「移動する的（moving target）」性の証拠でもある** |
| C6 | 2014 レビューへのコメンタリー | Reimers, J.R., McKemmish, L.K., McKenzie, R.H., Mark, A.E. & Hush, N.S. "The revised Penrose–Hameroff orchestrated objective-reduction proposal for human consciousness is not scientifically justified: Comment on 'Consciousness in the universe: A review of the Orch OR theory'." *Physics of Life Reviews* **11**(1): 101–103 (2014) | **[検証済-メタ]** 巻・号・頁一致。DOI 未確認 | 改訂版（π 電子・メガヘルツ共鳴ベース）も科学的に正当化されていない | Hameroff & Penrose "Reply to seven commentaries" (2014) | *Physics of Life Reviews* 11(1) には**7 件のコメンタリー**が併載された。Reimers ら以外の 6 件（Baars & Edelman、Georgiev、Pockett 等の名前が挙がるが）**本セッションでは書誌未確認 [未確認]**。Phase 2 で当該号の目次を確認すべき |
| C7 | **Diósi–Penrose 型崩壊モデルの実験的反証** | Donadi, S., Piscicchia, K., Curceanu, C., Diósi, L., Laubenstein, M. & Bassi, A. "Underground test of gravity-related wave function collapse." *Nature Physics* **17**(1): 74–78 (2021). DOI 10.1038/s41567-020-1008-4 | **[検証済-メタ]** 巻・頁・DOI 一致（ADS: 2021NatPh..17...74D） | 重力起因の自発的波動関数収縮は微弱な自発放射を伴うはず。Gran Sasso 地下研究所（LNGS）の低バックグラウンド Ge 検出器での測定により、**Diósi–Penrose モデルの「自然な、パラメータフリー版」を棄却** | Penrose のオリジナル版は Diósi 版と異なり自発放射を予測しないため、**厳密には未棄却**。改訂版の余地は残る | **意識論とは独立に、Penrose の OR 機構そのものに対する初の直接的実験制約。「Orch-OR は検証不能」という批判が誤りであることも同時に示している** |
| C8 | C7 の Orch-OR への含意 | Derakhshani, M., Diósi, L., Laubenstein, M., Piscicchia, K. & Curceanu, C. "At the crossroad of the search for spontaneous radiation and the Orch OR consciousness theory." *Physics of Life Reviews* **42**: 8–14 (2022). PMID 35617922 | **[検証済-メタ]** 巻・頁・PMID 一致。DOI 未確認 | 地下実験の制約下で Orch-OR が要求するパラメータ（重ね合わせ質量・分離距離・関与チューブリン数）を再計算。**「最も単純な重力起因動的崩壊に基づく Orch-OR は、検討したすべてのケースで highly implausible」** | — | **Orch-OR に対する最新かつ最も定量的な実験ベースの制約** |
| C9 | C8 へのコメント | "Have underground radiation measurements refuted the Orch OR theory?: Comment on 'At the crossroad…'." *Physics of Life Reviews* (2023) | [部分確認] ScienceDirect 上に該当コメントの存在を確認（記事 ID S1571064523000210）。**著者名は PhilArchive の ID "MCQHUR" および Chapman University のリポジトリ収録から Kelvin J. McQueen と強く示唆されるが、原論文で未確認 [未確認]**。巻・頁・DOI 未確認 | 地下放射測定が Orch-OR を「反証した」と言えるかを慎重に検討する論考 | — | **依頼文では本タイトルが Derakhshani et al. の論文名として挙げられていたが、これは誤り。Derakhshani et al. 2022 の正しいタイトルは "At the crossroad of the search for spontaneous radiation and the Orch OR consciousness theory" であり、"Have underground radiation measurements refuted…" は 2023 年の別著者によるコメント論文である**（要 Phase 2 再確認） |
| C10 | Gödel 論証への批判（層 1） | Feferman, S. "Penrose's Gödelian argument: A review of *Shadows of the Mind*." *Psyche* **2** (1996) ／ Chalmers, D.J. "Minds, machines, and mathematics: A review of *Shadows of the Mind*." *Psyche* **2** (1995) | [部分確認] Feferman 論文の PDF が Stanford の著者ページに存在（math.stanford.edu/~feferman/papers/penrose.pdf）。Chalmers 1995 の *Psyche* 掲載は複数二次情報で一致するが巻号未確認 | Penrose の Gödel 論証は「人間の数学的推論の健全性」を前提として密輸入している。人間が無矛盾な形式体系であることも、自らの無矛盾性を知りうることも示されていない。Putnam, Lindström, Shapiro, Koellner らも同種の批判 | Penrose は *Psyche* 上で改訂版論証を提示 | **論理学者・哲学者の多数派は Lucas–Penrose 論証を「説得的でない」とする（ただし「どこが誤りか」については一致がない）。Chalmers の指摘が本ドメインに直結: 「Gödel 論証に納得しない読者には、物理が非計算的であり量子過程が認知に本質的であるという主張を受け入れる理由はほとんど残らない」** |

### 3.1 批判の構造的まとめ

Orch-OR への批判は独立した 3 系統に分かれ、**それぞれが単独で理論を崩しうる**:

1. **層 1 への批判**（Gödel 論証の不成立）→ 非計算的物理を要請する動機が消える → 層 2〜4 の存在理由が消える
2. **層 2 への批判**（C7, C8）→ 重力起因崩壊モデルへの直接的実験制約
3. **層 3 への批判**（C1, C4, C5）→ 脳という環境での実装不可能性

肯定側は 3 について部分的な反論（C2）と理論改訂（π 電子版）を行ってきたが、**1 と 2 への応答は相対的に弱い**。特に、Chalmers の指摘（層 1 が落ちれば層 2 以降の動機がない）は本ドメインの評価上重要である。

---

## 4. 支持側実験とその射程

### 4.1 実験一覧

| 実験 | 書誌 | 検証 | 実際に示されたこと | 実際には示されていないこと |
|---|---|---|---|---|
| **微小管共鳴**（Bandyopadhyay グループ） | Sahu, S., Ghosh, S., Ghosh, B., Aswani, K., Hirata, K., Fujita, D. & Bandyopadhyay, A. "Atomic water channel controlling remarkable properties of a single brain microtubule: Correlating single protein to its supramolecular assembly." *Biosensors and Bioelectronics* (2013) | [部分確認] 著者・誌名・年は一致。**巻・頁・DOI 未確認**。関連論文 "Multi-level memory-switching properties of a single brain microtubule" (*Appl. Phys. Lett.* 2013 とされる) は **[未確認]** | 単一微小管が kHz / MHz / GHz / THz の複数帯域で共鳴的な電気伝導・メモリスイッチング特性を示す。内部の秩序水チャネルが伝導に関与 | 「量子コヒーレンス」が測定されたわけではない。報告された「〜100 μs のコヒーレンス」相当の主張は**独立追試が確認できていない [未確認]**。共鳴＝古典的な誘電・振動応答でも説明可能。**この結果と 25 ms の意識イベントの間に因果的橋渡しはない** |
| **微小管内の電子エネルギー移動と麻酔薬** | Kalra, A.P. ほか（Tuszyński, Hameroff を含む）"Electronic Energy Migration in Microtubules." *ACS Central Science* (2023). DOI 10.1021/acscentsci.2c01114 | **[検証済-メタ]** DOI・誌名・年一致（オープンアクセス）。**巻・号・頁は未確認** | トリプトファン自家蛍光寿命により、微小管中で電子励起エネルギーが **6.6 nm** にわたって拡散することを実証。麻酔薬 **エトミデートとイソフルランの存在下で拡散係数（＝拡散長）が低下** | 6.6 nm は微小管 1 本の直径（25 nm）にも満たない。**マクロなコヒーレンスでも、もつれでも、量子計算でもない**。励起子ホッピングは古典的 Förster 型でも記述可能な現象。麻酔薬による低下は「麻酔薬が微小管に結合し光物性を変える」ことを示すが、**それが意識消失の原因であることは示さない**（麻酔薬は膜、GABA_A 受容体等にも作用する） |
| **トリプトファン超放射（superradiance）** | Babcock, N.S., Montes-Cabrera, G., Oberhofer, K.E., Chergui, M., Celardo, G.L. & Kurian, P. "Ultraviolet Superradiance from Mega-Networks of Tryptophan in Biological Architectures." *J. Phys. Chem. B* **128**(17): 4035–4046 (2024). DOI 10.1021/acs.jpcb.3c07936. プレプリント arXiv:2302.01469 | **[検証済-メタ]** 巻・号・頁・DOI 一致 | 10⁵ 個超のトリプトファン UV 励起遷移双極子の秩序配置における集団的相互作用から**強い超放射状態の形成を理論的に予測**し、**蛍光量子収率の増強を実験で確認**。微小管以外（膜貫通タンパク質、ウイルスカプシド等）でも同種構造 | **理論予測＋量子収率という間接指標の一致**であり、超放射そのものの時間分解直接観測ではない（要 Phase 2 精査）。超放射は**室温で成立しうる既知の量子光学現象**だが、**それ自体は「量子計算」でも「意識」でもない**。UV 領域の現象であり、生体内で生理的に励起される経路も別問題。**この論文は Orch-OR の検証実験ではない**（著者らは生体内シグナリング一般の機構として提示） |
| **麻酔と微小管（動物実験）** | Khan, S., Huang, Y., Wiest, M.C. ほか "Microtubule-Stabilizer Epothilone B Delays Anesthetic-Induced Unconsciousness in Rats." *eNeuro* **11**(8) (2024). PMID 39147581 / PMC11363512 | **[検証済-メタ]** 誌名・巻・号・年・PMID 一致。**論文番号・DOI・サンプルサイズ・効果量・p 値は未確認** | 微小管安定化薬エポチロン B を投与したラットは、イソフルラン麻酔での意識消失（正向反射消失）までの時間が**有意に延長**した | **これは Orch-OR に特異的な予測ではない**。「麻酔薬が微小管に作用する」ことは古典的機構でも意識に影響しうる（軸索輸送、シナプス機能、細胞骨格依存の受容体トラフィッキング）。**「量子的」であることを識別する対照が存在しない**。効果量・サンプルサイズ未確認のため統計的頑健性は評価不能。独立追試 **[未確認]** |
| **Craddock らの麻酔薬研究** | Craddock, T.J.A. ほか（複数論文） | **[未確認]** 本セッションでは書誌を一次確認できなかった | （麻酔薬のチューブリン疎水性ポケットへの結合と量子効果への影響を計算化学的に扱った一連の研究とされる） | Phase 2 で書誌確認必須。**現時点では根拠として計上しない** |

### 4.2 支持側実験の射程の厳密評価

上記のうち **最も強い結果は Kalra 2023 と Babcock 2024** である。両者が確立しつつあるのは次の命題である:

> **P1: 微小管を含む生体高分子集合体には、室温で観測可能な集団的電子励起・光学的（量子光学的）効果が存在する。**

P1 は **Level 2〜3 相当**であり、分類 **B（間接的証拠がある）** としてよい。これは 20 年前に比べれば肯定側の実質的前進である。

しかし P1 から Orch-OR までは遠い。以下の各命題は**それぞれ独立に未証明**である:

- **P2**: これらの集団的効果が**意識に必要な時間スケール（10〜100 ms）**で持続する — **未証明**。Kalra の 6.6 nm 拡散も、超放射も、ナノ秒〜ピコ秒スケールの現象である。Tegmark–Hagan 論争が扱った 10⁻¹³ 〜 10⁻⁴ 秒のギャップは埋まっていない。
- **P3**: これらが**計算**（qubit 状態の制御された干渉）として機能する — **未証明**。励起子拡散も超放射も、それ自体は計算ではない。
- **P4**: この量子過程が **Penrose 型 OR（重力起因の客観的収縮）**を起こす — **未証明かつ C7/C8 により制約されている**。
- **P5**: その OR 事象が**意識の瞬間そのもの**である — **原理的に検証手続きが不明確**（意識の一人称性の問題。E 分類の候補）。
- **P6**: 意識が**外部の物理現実に作用する** — **Orch-OR 自体が主張していない**。

---

## 5. quantum biology の確立事例と、その非含意

R8 に従い、以下はすべて **quantum brain（脳内の物理的量子意識現象）とは無関係**である点を明示する。これらは「生体分子スケールで量子効果が機能的役割を果たす」ことの証拠であって、「意識が量子的である」「意識が現実を作る」ことの証拠では一切ない。

### 5.1 鳥類磁気受容 — ラジカルペア機構（最も確立度が高い）

| 文献 | 書誌 | 検証 |
|---|---|---|
| Hore, P.J. & Mouritsen, H. "The Radical-Pair Mechanism of Magnetoreception." *Annual Review of Biophysics* **45**: 299–344 (2016). DOI 10.1146/annurev-biophys-032116-094545 | 総説 | **[検証済-メタ]** 巻・頁・DOI 一致 |
| Xu, J., Jarocha, L.E., Zollitsch, T., Konowalczyk, M., Henbest, K.B., Richert, S. ほか（Hore, Mouritsen を含む）"Magnetic sensitivity of cryptochrome 4 from a migratory songbird." *Nature* **594**(7864): 535–540 (2021). DOI 10.1038/s41586-021-03618-9 | 実験 | **[検証済-メタ]** 巻・号・頁・DOI 一致 |

**内容**: 渡り鳥は地磁気の**方向（傾斜角）**を検出できる。有力仮説は網膜のクリプトクロム（CRY）タンパク質の光励起で生じる**ラジカルペア**の一重項–三重項スピンダイナミクスが地磁気（〜50 μT）で変調される、というもの。Xu et al. 2021 は、夜行性渡り鳥ヨーロッパコマドリの **CRY4 が in vitro で磁気感受性を示し、非渡り鳥（ニワトリ、ハト）の CRY4 より感受性が高い**ことを示した。

**確立度の厳密評価**:
- スピン化学におけるラジカルペア機構は**確立した物理化学**（分類 A）
- 「鳥がラジカルペア機構で磁気を検出している」は **強い間接証拠**（Level 3〜4、分類 B）。in vitro の磁気感受性、行動実験（無線周波磁場による攪乱）、種間比較が整合。
- ただし **「CRY4 が生体内で実際の磁気受容体である」ことの in vivo 直接証明はまだ完結していない**（分類 B、C 寄り）。

**非含意（決定的）**:
- これは**ラジカルペアという特殊な系のスピン状態**が、環境から十分に隔離され（ナノ秒〜マイクロ秒）、かつ外部磁場の影響を受ける、という現象である。
- **意識・意図・期待は一切関与しない。** 鳥が「北を思う」ことで磁場が変わるのではない。**物理 → 生体反応**の一方向。
- 関与する時間スケールはマイクロ秒以下であり、**Orch-OR が要求する 25 ms とは 4〜5 桁乖離**している。
- むしろこの事例は「生体で量子効果が働くには、極めて特殊な構造的隔離とナノ秒〜マイクロ秒の短い時間窓が必要」という**Tegmark 的直観を裏付ける**側面がある。

### 5.2 光合成の励起子コヒーレンス — 再解釈の歴史（重要な教訓事例）

| 段階 | 文献 | 検証 |
|---|---|---|
| 原報告 (2007) | Engel, G.S. ほか "Evidence for wavelike energy transfer through quantum coherence in photosynthetic systems." *Nature* (2007) — FMO 複合体で 77 K、約 660 fs 持続するビートを観測 | **[未確認]**（検索予算枯渇のため本セッションで書誌確認できず。巻・頁・DOI を書かない。Phase 2 で必須確認） |
| 再解釈 | Duan, H.-G. ほか（Prokhorenko, Miller ら）"Nature does not rely on long-lived electronic quantum coherence for photosynthetic energy transfer." *PNAS* (2017) | **[未確認]** 同上 |
| 総括 | Cao, J., Cogdell, R.J., Scholes, G.D. ほか "Quantum biology revisited." *Science Advances* (2020) | **[未確認]** 同上 |

**内容（分野のコンセンサスとして）**: 2007 年の 2D 電子分光による「波動的エネルギー移動」報告は、当初「光合成が長寿命の電子コヒーレンスを使って効率を上げている」と広く解釈され、量子意識論者にもしばしば援用された。しかしその後の再測定・再解析により、**観測されたビートの大半は電子コヒーレンスではなく「振動（vibrational / vibronic）コヒーレンス」**であり、生理的温度では**極めて短命（数十〜数百フェムト秒）で、エネルギー移動効率への機能的寄与は限定的または不要**である、という方向に評価が移った。

> **R4 遵守のため明示**: 上記 3 文献の巻・頁・DOI は本セッションで確認できなかった。**Phase 2 で必ず一次確認すること。** ただし「2007 年報告 → 2010 年代後半の振動コヒーレンス再解釈」という分野内の評価転換自体は、複数の総説で繰り返し記述される確立した経緯である。

**本調査にとっての教訓（極めて重要）**:
1. **「センセーショナルな量子生物学の初期報告 → 一般向け言説での過剰一般化 → 専門分野内での縮小的再解釈」というパターンが実際に起きた**。量子意識論・スピリチュアル言説は 2007 年版の解釈を今も引用し続けていることが多い。
2. **一次論文が存在し、Nature に載り、統計的に有意でも、10 年後に解釈が覆ることがある**（Level 1〜2 と Level 5〜6 の差）。
3. 光合成の事例は**意識とも観測者とも無関係**であり、そもそも「意識が現実を作る」の証拠として引用可能な内容を一切含まない。

### 5.3 酵素における量子トンネル効果

**内容**: 一部の酵素反応（特に水素原子・プロトン・ヒドリドの移動を伴う反応）では、古典的な障壁越えでは説明できない速度と**異常な速度論的同位体効果（KIE）**が観測され、**量子トンネリング**が反応機構に寄与していると広く認められている。

**確立度**: 現象としての水素トンネリングは**分類 A（確立）**。ただし「酵素が進化的にトンネリングを最適化しているか（タンパク質動力学がトンネリングを能動的に促進しているか）」については分野内で継続的議論がある（分類 B/C）。

> **[未確認]** 本セッションでは代表文献（Klinman & Kohen の総説等）の書誌を確認できなかった。Phase 2 で補完すること。

**非含意**: トンネリングは Å スケール・フェムト秒スケールの単粒子現象であり、意識・観測・巨視的コヒーレンスとは無関係。

### 5.4 quantum biology 全体の非含意まとめ

| quantum biology が示すこと | quantum biology が示さないこと |
|---|---|
| 生体分子スケールで量子効果が機能的役割を果たす場合がある | 脳や意識のスケールで量子コヒーレンスが維持される |
| 特殊な構造的隔離があればナノ秒〜マイクロ秒のコヒーレンスが室温で成立しうる | 10〜100 ms のコヒーレンスが成立する |
| 量子効果が生物学的機能（磁気検出、電子移動）に寄与する | 量子効果が**意識**を生む |
| 物理法則が生体機能を決める（物理 → 生物） | 意識・意図が物理を決める（意識 → 物理） |
| 「観測」＝相互作用によるデコヒーレンスが実際に効いている | 人間の意識的観測が現実を選択する |

**特に強調すべき皮肉**: quantum biology が確立してきた最大の教訓は、**「生体はほぼ常にデコヒーレンスに支配されており、量子効果が生き残るのは例外的な構造・時間スケールに限られる」**という点である。これは量子意識論を支持するのではなく、**制約する**方向に働く。

---

## 6. 論理的飛躍の地図

「引き寄せ／現実創造」言説から Orch-OR が引用される際、以下の飛躍が連鎖して用いられる。各ステップの成立状況を明示する。

```
[S0] 量子力学には測定問題という未解決問題がある
      ↓  ✅ 事実（分類 A）
[S1] 波動関数の収縮機構は解釈により異なり、客観的収縮理論（GRW, CSL, Diósi–Penrose）が提案されている
      ↓  ✅ 事実（分類 A、ただし各モデルは検証中）
--------------------------------------------------------------------
[S2] Penrose の重力起因 OR が正しい
      ↓  ⚠️ 飛躍 1: 未証明。Diósi–Penrose 単純版は Donadi et al. 2021 で棄却済み。
         Penrose 版は自発放射を予測しないため未棄却だが、その分だけ検証が困難
--------------------------------------------------------------------
[S3] 脳の微小管で量子コヒーレンスが 25 ms 維持される
      ↓  ❌ 飛躍 2（最大）: Tegmark 2000 で 10⁻¹³ 秒、Hagan 2002 の反論でも 10⁻⁴ 秒。
         2 桁以上のギャップが未解決。Kalra 2023 / Babcock 2024 もこのギャップを埋めていない
--------------------------------------------------------------------
[S4] その量子過程が制御された「計算」として機能する
      ↓  ❌ 飛躍 3: 励起子拡散・超放射・共鳴応答はいずれも「計算」ではない。
         初期版の qubit（チューブリン立体配座）は McKemmish 2009 により否定され、
         現行版の π 電子 qubit も実証されていない
--------------------------------------------------------------------
[S5] その計算の終端（OR 事象）が意識の瞬間である
      ↓  ❌ 飛躍 4: 意識との同一視は理論的公準であり、経験的テストの手続きが不明確。
         「なぜ OR がクオリアを伴うのか」は説明されず、原初意識の遍在を仮定して回避している
         （＝ハード・プロブレムを解いていない。分類 E に近い）
--------------------------------------------------------------------
[S6] ゆえに「意識は量子的」である
      ↓  ⚠️ 仮に S5 まで通っても、この命題の内容は
         「意識は量子収縮に *よって生じる*」であって、その逆ではない
--------------------------------------------------------------------
[S7] ゆえに「意識が波動関数を収縮させる」
      ↓  ❌❌ 飛躍 5: **Orch-OR の主張の完全な反転**。
         Penrose の OR は観測者非依存の自発過程であり、意識が原因ではない。
         この段階は Orch-OR の**誤読**であり、Orch-OR に賛成でも反対でも支持されない
--------------------------------------------------------------------
[S8] ゆえに「意図・期待・イメージが外部の物理現実を選択・変更できる」
      ↓  ❌❌❌ 飛躍 6: S7 が仮に成立しても、
         「収縮が起きる」ことと「収縮の *結果* を意図で選べる」ことは全く別。
         Penrose 版 OR は結果が非計算的（＝アルゴリズムで決まらない）とするが、
         **非計算的 ≠ 意志で制御可能**。むしろ Penrose は「ランダムでも制御可能でもない」とする
--------------------------------------------------------------------
[S9] ゆえに「引き寄せの法則は量子力学で裏付けられている」
      ❌❌❌❌ 飛躍 7: Orch-OR は脳内のミリ秒スケールの現象に関する理論であり、
         脳外部のマクロな出来事（就職、恋愛、金銭、事故）に対する主張を一切含まない。
         スケールで 10 桁以上、対象領域で完全に別物
```

### 6.1 3 つの独立した混同（R8/R9/R10 への対応）

1. **「微小管に量子効果がある」≠「意識が量子崩壊である」**
   前者は物性物理・生物物理の問題で、部分的に支持されつつある（分類 B）。後者は意識の本性に関する形而上学的同一視を含み、経験的判定手続きが確立していない（分類 C〜E）。

2. **「意識が量子崩壊である」≠「意識が外部物理現実に作用する」**
   Orch-OR における因果方向は「収縮 → 意識」。逆向きの主張は Orch-OR ではなく von Neumann–Wigner 型解釈であり、Penrose 自身が退けているもの。**この混同が引き寄せ言説で最も頻繁に起きる。**

3. **quantum cognition ≠ quantum brain（R8）**
   本レポートは quantum brain（物理的量子現象の主張）のみを扱う。量子確率論の数学的形式を意思決定モデルに応用する quantum cognition（Busemeyer, Pothos ら）は**脳内の物理的量子効果を一切主張していない**別分野であり、Orch-OR とは無関係。混同されやすいため統合時に明記が必要（D4a 担当分と要調整）。

---

## 7. Level 判定・A–E 分類

| # | 主張 | Level | A–E | Evidence | 根拠 |
|---|---|---|---|---|---|
| 7.1 | 微小管を含む生体構造に室温で観測可能な集団的電子励起・光学効果が存在する | **L2〜L3** | **B** | ★★★☆☆ | Kalra 2023（査読・OA）、Babcock 2024（理論＋実験の一致）。ただし独立追試の広がりは限定的 |
| 7.2 | 麻酔薬が微小管に結合し、その光物性および行動レベルの麻酔応答に影響する | **L2〜L3** | **B** | ★★☆☆☆ | Kalra 2023（in vitro）、Khan/Wiest 2024（in vivo, ラット）。効果量・サンプルサイズ未確認。**古典的機構でも説明可能なため Orch-OR に特異的でない** |
| 7.3 | 微小管が生理的時間スケール（〜25 ms）で量子コヒーレンスを維持する | **L1** | **D** | ★☆☆☆☆ | Tegmark 2000 / Hagan 2002 の 2 桁以上のギャップが未解決。肯定側の反論も 10⁻⁴ 秒止まり |
| 7.4 | チューブリンが立体配座 qubit として機能する（初期版 Orch-OR） | — | **D（否定側優位）** | ☆☆☆☆☆ | McKemmish et al. 2009（PRE 80:021912）により生物学的に否定。**肯定側も事実上放棄** |
| 7.5 | coherent Fröhlich 凝縮が脳内で生じる | — | **D** | ☆☆☆☆☆ | Reimers et al. 2009（PNAS 106:4219）が定量的に「生物環境では到達不可能」と結論 |
| 7.6 | Diósi–Penrose 型の重力起因波動関数収縮（自然なパラメータフリー版） | — | **D（実験的に棄却）** | ☆☆☆☆☆ | Donadi et al. 2021（Nature Physics 17:74）。ただし **Penrose 独自版は自発放射を予測せず未棄却** |
| 7.7 | Penrose 型 OR 一般（改訂版を含む） | **L1** | **C** | ★☆☆☆☆ | 検証可能な仮説だが、現行制約下では支持証拠なし。C8 が「highly implausible」と評価 |
| 7.8 | Orch-OR 全体（意識＝微小管内の協調的 OR 事象） | **L1** | **C**（S5 の意識同一視部分は **E** 寄り） | ★☆☆☆☆ | 一次論文は存在し査読誌に掲載（L1）。だが独立追試により支持された固有予測がなく、L2 以上に到達していない |
| 7.9 | Penrose の Gödel 論証（人間の数学的洞察は非計算的） | — | **D／E**（論理学的論証であり経験的テスト外） | ☆☆☆☆☆ | 論理学者・哲学者の多数派が不成立とみなす（Feferman, Chalmers, Putnam, Lindström, Shapiro, Koellner） |
| 7.10 | 「Orch-OR は意識が波動関数を収縮させることを示す」 | — | **反事実（Orch-OR の誤読）** | ☆☆☆☆☆ | Orch-OR の因果方向は逆。理論の内容として端的に誤り |
| 7.11 | 「Orch-OR は意識が外部物理現実に影響することを支持する」 | — | **E**（Orch-OR はこの主張を含まない） | ☆☆☆☆☆ | 理論の適用範囲外。Q4/Q5 への回答に直結 |
| 7.12 | 鳥類磁気受容のラジカルペア機構 | **L3〜L4** | **B**（機構としての A ＋ 生体内実装の B） | ★★★★☆ | Hore & Mouritsen 2016（総説）、Xu et al. 2021（Nature）。in vivo での受容体同定は未完了 |
| 7.13 | 光合成における「長寿命の電子コヒーレンスが効率に寄与する」 | 当初 L2 → **現在は否定的再解釈** | **D** | ★☆☆☆☆ | 2010 年代後半に振動コヒーレンス説へ移行。**引き寄せ言説での援用は 15 年前の解釈に基づく** |
| 7.14 | 酵素反応における水素／プロトンの量子トンネリング | **L5〜L6** | **A** | ★★★★☆ | 現象自体は確立。ただし「進化的最適化」の部分は議論継続。**意識とは無関係** |

### 7.5 Orch-OR の現在の科学的地位（公正な記述）

**「却下されている」と言うのは正確でない:**
- 査読付き主要誌（*Physics of Life Reviews*, *Phys. Rev. E*, *PNAS*, *Nature Physics*, *ACS Central Science*, *J. Phys. Chem. B*, *eNeuro*）で、支持側・批判側の双方が継続的に発表している。
- 批判者自身が Nature Physics で OR の実験的検証を行っている（Donadi 2021）ことは、**Orch-OR が反証可能な部分を持つ**ことの証拠であり、「疑似科学」というラベルは（少なくとも層 2 に関しては）不当である。
- 微小管の量子光学的性質という下位問題は、Orch-OR とは独立に正当な研究テーマとして成立している。

**同時に「主流ではない」と言うのは正確である:**
- 意識研究の主要な競合理論（IIT、Global Neuronal Workspace、Higher-Order theories、Predictive Processing）はいずれも古典的神経過程に立脚し、量子効果を必要としない。
- 神経科学・物理学の主流見解は Tegmark 型のデコヒーレンス論証を受け入れている。
- 教科書・大規模レビュー・意識の敵対的協働実験（adversarial collaboration）の対象にも Orch-OR は含まれていない。

**最大の弱点は「検証可能な固有予測の乏しさ」:**
- Orch-OR に固有で、かつ競合理論では説明できない予測がほとんど提示されていない。
- 例: 麻酔薬–微小管相互作用は Orch-OR も予測するが、古典的機構でも予測できる（＝識別力がない）。
- 「意識のイベントは離散的で 40 Hz に対応する」も、古典的な神経振動理論と区別できない。
- 理論が批判に応じて繰り返し改訂されており（立体配座 qubit → π 電子 qubit → MHz うなり）、**反証を受けても核心命題（意識＝OR）は保持される構造**になっている。これは Popper 的観点からの弱点。
- ただし Donadi 2021 / Derakhshani 2022 の系列は、Orch-OR を**実際に定量的に制約する**方向へ議論を進めており、この点は前進である。

---

## 8. 確認できなかった事項（R4 遵守・Phase 2 での必須確認リスト）

### 8.1 環境的制約
- **WebFetch / curl による外部 HTTPS アクセスが全面ブロック**（egress proxy policy 403）。原論文・出版社ページ・PubMed・arXiv・Crossref のいずれにも直接アクセスできなかった。
- **WebSearch のセッション予算（200 件）が調査途中で枯渇**。第 5 章（光合成・酵素トンネリング）の書誌確認に到達できなかった。
- **すべての論文について本文全文は未読。** 主張内容はアブストラクト・出版社要約・複数二次情報の一致に基づく再構成である。

### 8.2 書誌が未確認の項目

| 項目 | 状態 |
|---|---|
| Engel et al. 2007 *Nature*（光合成コヒーレンス原報告） | 巻・頁・DOI **未確認** |
| Duan et al. 2017 *PNAS*（"Nature does not rely on long-lived electronic quantum coherence…"） | 巻・頁・DOI **未確認** |
| Cao et al. 2020 *Science Advances*（"Quantum biology revisited"） | 巻・論文番号・DOI **未確認** |
| 酵素トンネリングの代表文献（Klinman & Kohen 等） | **全面未確認** |
| Craddock, T.J.A. らの麻酔薬研究 | **全面未確認**（依頼にあったが書誌到達できず） |
| Hameroff & Penrose 2014 "Reply to seven commentaries" の DOI | **未確認**（検索エンジンが本論文と同一 DOI を返したが明白な誤りのため不採用） |
| *Physics of Life Reviews* 11(1) 2014 の 7 件のコメンタリーのうち、Reimers ら以外の 6 件 | **未確認**（Baars & Edelman、Georgiev、Pockett 等の名が二次情報で挙がるが未検証） |
| "Have underground radiation measurements refuted the Orch OR theory?" の著者・巻・頁・DOI | **未確認**（PhilArchive ID "MCQHUR" と Chapman University リポジトリから **Kelvin J. McQueen** が示唆されるのみ）。**依頼文はこのタイトルを Derakhshani et al. の論文名としていたが、Derakhshani et al. 2022 の正しいタイトルは "At the crossroad of the search for spontaneous radiation and the Orch OR consciousness theory"（Phys. Life Rev. 42:8–14）である** |
| Derakhshani et al. 2022 の DOI | **未確認**（PMID 35617922 のみ確認） |
| Reimers et al. 2014 commentary の DOI | **未確認** |
| Sahu et al. 2013 *Biosensors and Bioelectronics* の巻・頁・DOI | **未確認** |
| Bandyopadhyay グループの「〜100 μs コヒーレンス」主張の原論文と**独立追試の有無** | **未確認**。二次情報でのみ言及。**独立追試は確認できていない。この主張は現時点で根拠として計上しない** |
| Kalra et al. 2023 の巻・号・頁 | **未確認**（DOI 10.1021/acscentsci.2c01114 のみ確認） |
| Khan/Wiest et al. 2024 *eNeuro* の論文番号・DOI・**サンプルサイズ・効果量・p 値・信頼区間** | **未確認**。統計的頑健性は評価不能 |
| Penrose 1989 / 1994 の ISBN・版 | **未確認** |
| Chalmers 1995 *Psyche* / Feferman 1996 *Psyche* の巻・号・頁 | **未確認** |
| Hameroff 側による Koch & Hepp 2006 への反論の書誌 | **未確認** |
| Orch-OR が 25 ms を満たすのに要求する具体的チューブリン数 | **未確認**（複数の値が二次情報に流通しているため、原論文確認まで数値を記載しない） |

### 8.3 内容面で未解決／未調査の論点
- Orch-OR に対する **preregistration / replication の概念はほぼ適用外**（理論物理＋物性実験のため）。ただし Khan/Wiest 2024 のような動物実験については適用可能であり、**事前登録の有無・独立追試の有無を Phase 2 で確認すべき**。
- 微小管量子光学系の研究における **publication bias / 小規模研究効果**の評価は本セッションでは行えていない。
- Hameroff の「意識が死後も存続しうる」「プラトン的価値へのアクセス」といった発言は、**査読論文における物理的主張の範囲を超えた思弁**であり、科学的評価の対象から分離して扱うべき（本レポートでは評価に算入していない）。書誌は未確認。

---

## 9. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"Orchestrated reduction of quantum coherence in brain microtubules: A model for consciousness",1996,"Hameroff S. & Penrose R.","Quantum brain / Orch-OR","意識は脳内微小管における量子重ね合わせの重力起因客観的収縮(OR)である","理論論文",NA,NA,NA,NA,No,Yes,NA,NA,No,"意識=量子収縮 (ただし因果方向は物理→意識)","古典的神経過程で意識現象は記述可能 (IIT/GNW等)","★☆☆☆☆","10.1016/0378-4754(96)80476-9","https://doi.org/10.1016/0378-4754(96)80476-9","Math.Comput.Simul.40(3-4):453-480。Orch-OR初期版の一次文献。[検証済-メタ]。本文全文未読"
"Conscious events as orchestrated space-time selections",1996,"Hameroff S. & Penrose R.","Quantum brain / Orch-OR","各OR事象が1つの離散的意識イベントに対応する","理論論文",NA,NA,NA,NA,No,Yes,NA,NA,No,"同上","同上","★☆☆☆☆","確認できず","https://www.ingentaconnect.com/content/imp/jcs/1996/00000003/00000001/679/","J.Conscious.Stud.3(1):36-53。DOIなし(JCS)。[検証済-メタ]。本文全文未読"
"Shadows of the Mind",1994,"Penrose R.","Quantum brain / 非計算性","Gödelの定理より人間の数学的洞察は非計算的であり、非計算的物理(OR)が必要","単行本",NA,NA,NA,NA,No,No,NA,NA,No,"非計算的物理の必要性","Gödel論証は人間の推論の健全性を前提として密輸入しており不成立 (Feferman/Chalmers/Putnam)","☆☆☆☆☆","NA","NA","Oxford University Press。査読を経ていない書籍。ISBN未確認。論理学者の多数派が論証を不成立とする"
"Consciousness in the universe: A review of the 'Orch OR' theory",2014,"Hameroff S. & Penrose R.","Quantum brain / Orch-OR","改訂版Orch-OR: 微小管のMHz-GHz振動のうなりが40Hzを生み、OR事象が意識を構成する","総説/理論",NA,NA,NA,NA,No,Yes,NA,NA,No,"Orch-OR","古典的神経振動理論で40Hzガンマ帯は説明可能","★☆☆☆☆","10.1016/j.plrev.2013.11.013","https://doi.org/10.1016/j.plrev.2013.11.013","Phys.Life Rev.11(1):39-78。PMID 24070914。同号に7件の批判的コメンタリー併載。[検証済-メタ]。本文全文未読"
"Importance of quantum decoherence in brain processes",2000,"Tegmark M.","Quantum brain / 批判","微小管のデコヒーレンス時間は10^-13〜10^-20秒で、認知の時間スケール10^-3〜10^-1秒より10-17桁短い。脳は古典系として扱うべき","理論計算",NA,"10-17桁のスケール乖離",NA,NA,No,Yes,NA,NA,No,"No (Orch-ORを否定)","NA","★★★★☆","10.1103/PhysRevE.61.4194","https://link.aps.org/doi/10.1103/PhysRevE.61.4194","Phys.Rev.E 61(4):4194-4206。arXiv:quant-ph/9907009。Orch-ORへの最強の反論として広く受容。[検証済-メタ]。本文全文未読"
"Quantum computation in brain microtubules: Decoherence and biological feasibility",2002,"Hagan S., Hameroff S.R. & Tuszynski J.A.","Quantum brain / 反論","Tegmarkのモデル設定はOrch-ORと異なる。秩序水とDebye層の遮蔽によりデコヒーレンス時間は約10^-4秒まで延びうる","理論計算",NA,"Tegmark値より約7桁長い",NA,NA,No,Yes,NA,NA,No,"部分的にYes","10^-4秒でも意識に必要な25msに2桁足りない","★★☆☆☆","10.1103/PhysRevE.65.061901","https://link.aps.org/doi/10.1103/PhysRevE.65.061901","Phys.Rev.E 65(6):061901。著者に理論提唱者本人を含む(独立性なし)。[検証済-メタ]。本文全文未読"
"Quantum mechanics in the brain",2006,"Koch C. & Hepp K.","Quantum brain / 批判","脳スケールでは量子効果はデコヒーレンスで消失し、神経情報処理は古典的である","論説",NA,NA,NA,NA,No,Yes,NA,NA,No,"No (Orch-ORを否定)","NA","★★★☆☆","10.1038/440611a","https://www.nature.com/articles/440611a","Nature 440(7084):611。神経科学主流の立場を代表。[検証済-メタ]。本文全文未読"
"Weak, strong, and coherent regimes of Frohlich condensation and their applications to terahertz medicine and quantum consciousness",2009,"Reimers J.R., McKemmish L.K., McKenzie R.H., Mark A.E. & Hush N.S.","Quantum biology / 批判","coherent Frohlich凝縮は極大エネルギーを要し極度に脆弱で生物環境では到達不可能。これを要素とするPenrose-Hameroffモデルはuntenable","理論計算",NA,NA,NA,NA,No,Yes,NA,NA,No,"No (Orch-ORを否定)","NA","★★★★☆","10.1073/pnas.0806273106","https://www.pnas.org/doi/10.1073/pnas.0806273106","PNAS 106(11):4219-4224。ADS 2009PNAS..106.4219R。[検証済-メタ]。本文全文未読"
"Penrose-Hameroff orchestrated objective-reduction proposal for human consciousness is not biologically feasible",2009,"McKemmish L.K., Reimers J.R., McKenzie R.H., Mark A.E. & Hush N.S.","Quantum brain / 批判","微小管の組立と動態の実験的知見から、チューブリンはOrch-ORが要求するコヒーレントな立体配座切替の性質を持たない","理論/文献解析",NA,NA,NA,NA,No,Yes,NA,NA,No,"No (Orch-OR初期版を否定)","NA","★★★★☆","10.1103/PhysRevE.80.021912","https://link.aps.org/doi/10.1103/PhysRevE.80.021912","Phys.Rev.E 80(2):021912。PMID 19792156。肯定側は以後qubitをπ電子系へ移す改訂を行った(moving target)。[検証済-メタ]。本文全文未読"
"The revised Penrose-Hameroff orchestrated objective-reduction proposal for human consciousness is not scientifically justified (Comment)",2014,"Reimers J.R., McKemmish L.K., McKenzie R.H., Mark A.E. & Hush N.S.","Quantum brain / 批判","2014年改訂版Orch-ORも科学的に正当化されていない","コメンタリー",NA,NA,NA,NA,No,Yes,NA,NA,No,"No","NA","★★★☆☆","確認できず","https://researchportalplus.anu.edu.au/en/publications/the-revised-penrose-hameroff-orchestrated-objective-reduction-pro/","Phys.Life Rev.11(1):101-103。DOI未確認。同号7コメンタリーの1件。[検証済-メタ:巻号頁]。本文全文未読"
"Underground test of gravity-related wave function collapse",2021,"Donadi S., Piscicchia K., Curceanu C., Diosi L., Laubenstein M. & Bassi A.","Objective collapse / 実験","Gran Sasso地下実験の自発放射測定により、Diosi-Penroseモデルの自然なパラメータフリー版を棄却","地下低バックグラウンド実験",NA,NA,NA,NA,"確認できず",Yes,NA,NA,No,"No (Diosi-Penrose単純版を棄却)","NA","★★★★☆","10.1038/s41567-020-1008-4","https://www.nature.com/articles/s41567-020-1008-4","Nature Physics 17(1):74-78。ADS 2021NatPh..17...74D。Penrose独自版は自発放射を予測しないため厳密には未棄却。ORが反証可能であることの証拠でもある。[検証済-メタ]。本文全文未読"
"At the crossroad of the search for spontaneous radiation and the Orch OR consciousness theory",2022,"Derakhshani M., Diosi L., Laubenstein M., Piscicchia K. & Curceanu C.","Quantum brain / 批判","地下実験の制約下でOrch-ORの要求パラメータを再計算した結果、最も単純な重力起因動的崩壊に基づくOrch-ORは検討した全ケースでhighly implausible","理論解析+実験制約",NA,NA,NA,NA,No,Yes,NA,NA,No,"No (Orch-ORを強く制約)","NA","★★★★☆","確認できず","https://www.sciencedirect.com/science/article/abs/pii/S1571064522000197","Phys.Life Rev.42:8-14。PMID 35617922。DOI未確認。Orch-ORへの最新かつ最も定量的な実験ベース制約。[検証済-メタ:巻頁PMID]。本文全文未読"
"Have underground radiation measurements refuted the Orch OR theory? (Comment)",2023,"確認できず (PhilArchive ID MCQHUR / Chapman Univ. より Kelvin J. McQueen が示唆されるが未確認)","Quantum brain / 議論","地下放射測定がOrch-ORを反証したと言えるかを検討","コメンタリー",NA,NA,NA,NA,No,Yes,NA,NA,No,"確認できず","NA","確認できず","確認できず","https://www.sciencedirect.com/science/article/abs/pii/S1571064523000210","Phys.Life Rev.(2023)。著者・巻・頁・DOIすべて未確認。注意: 依頼文はこのタイトルをDerakhshani et al.の論文名としていたが別論文である"
"Atomic water channel controlling remarkable properties of a single brain microtubule",2013,"Sahu S., Ghosh S., Ghosh B., Aswani K., Hirata K., Fujita D. & Bandyopadhyay A.","Quantum brain / 支持側実験","単一微小管がkHz-THzの複数帯域で共鳴的伝導とメモリスイッチングを示し、内部秩序水が伝導に関与する","in vitro 単一分子電気計測","確認できず","確認できず","確認できず",NA,No,Yes,"確認できず","確認できず",No,"弱く支持(量子コヒーレンスの直接測定ではない)","古典的な誘電応答・振動応答で説明可能","★★☆☆☆","確認できず","https://www.semanticscholar.org/paper/0fbdccc9c5aa8757cff21115b958e4b363c1f967","Biosens.Bioelectron.(2013)。巻・頁・DOI未確認。二次情報にある「〜100μsコヒーレンス」主張は独立追試を確認できず、根拠に計上しない"
"Electronic Energy Migration in Microtubules",2023,"Kalra A.P. et al. (incl. Tuszynski J.A., Hameroff S.)","Quantum biology / 支持側実験","トリプトファン自家蛍光寿命測定により微小管中で電子励起エネルギーが6.6nm拡散する。麻酔薬エトミデート/イソフルランが拡散係数を低下させる","in vitro 分光実験","確認できず","拡散長6.6nm","確認できず","確認できず",No,Yes,"確認できず","確認できず",No,"P1(微小管の集団的電子効果)を支持。Orch-OR全体は支持しない","励起子ホッピングは古典的Forster機構でも記述可能。6.6nmは微小管直径25nmにも満たない","★★★☆☆","10.1021/acscentsci.2c01114","https://pubs.acs.org/doi/10.1021/acscentsci.2c01114","ACS Cent.Sci.(2023)オープンアクセス。巻・号・頁未確認。マクロコヒーレンスでももつれでも量子計算でもない。[検証済-メタ:DOI]。本文全文未読"
"Ultraviolet Superradiance from Mega-Networks of Tryptophan in Biological Architectures",2024,"Babcock N.S., Montes-Cabrera G., Oberhofer K.E., Chergui M., Celardo G.L. & Kurian P.","Quantum biology / 支持側実験","10^5個超のトリプトファンUV遷移双極子の集団的相互作用により強い超放射状態が形成され、蛍光量子収率の増強が実験で確認された","理論予測+分光実験","確認できず","量子収率の増強(値は確認できず)","確認できず","確認できず",No,Yes,"確認できず","確認できず",No,"P1を支持。Orch-ORの検証実験ではない","超放射は室温で成立しうる既知の量子光学現象であり、それ自体は計算でも意識でもない","★★★☆☆","10.1021/acs.jpcb.3c07936","https://pubs.acs.org/doi/10.1021/acs.jpcb.3c07936","J.Phys.Chem.B 128(17):4035-4046。arXiv:2302.01469。著者らは生体シグナリング一般の機構として提示しており意識は主張していない。[検証済-メタ]。本文全文未読"
"Microtubule-Stabilizer Epothilone B Delays Anesthetic-Induced Unconsciousness in Rats",2024,"Khan S., Huang Y., Wiest M.C. et al.","Quantum brain / 支持側実験","微小管安定化薬エポチロンB投与によりラットのイソフルラン麻酔での意識消失までの時間が有意に延長した","動物実験(ラット)","確認できず","確認できず","有意と報告(値は確認できず)","確認できず","確認できず",Yes,"確認できず","確認できず",No,"弱く支持(Orch-ORに特異的な予測ではない)","麻酔薬の微小管作用は古典的機構(軸索輸送・シナプス機能・受容体トラフィッキング)でも意識に影響しうる。量子性を識別する対照が存在しない","★★☆☆☆","確認できず","https://www.eneuro.org/content/11/8/eneuro.0291-24.2024","eNeuro 11(8) 2024。PMID 39147581 / PMC11363512。論文番号・DOI・サンプルサイズ・効果量・p値・CI すべて未確認。統計的頑健性は評価不能"
"The Radical-Pair Mechanism of Magnetoreception",2016,"Hore P.J. & Mouritsen H.","Quantum biology / 確立事例","渡り鳥の磁気方位検出は網膜クリプトクロムの光励起ラジカルペアのスピンダイナミクスに基づく","総説",NA,NA,NA,NA,No,Yes,NA,NA,No,"量子生物学の確立を支持。意識・観測者仮説は一切支持しない","NA","★★★★☆","10.1146/annurev-biophys-032116-094545","https://www.annualreviews.org/content/journals/10.1146/annurev-biophys-032116-094545","Annu.Rev.Biophys.45:299-344。関与時間スケールはns-μsでOrch-ORの25msと4-5桁乖離。因果方向は物理→生体。[検証済-メタ]。本文全文未読"
"Magnetic sensitivity of cryptochrome 4 from a migratory songbird",2021,"Xu J., Jarocha L.E., Zollitsch T., Konowalczyk M., Henbest K.B., Richert S. et al. (incl. Hore P.J., Mouritsen H.)","Quantum biology / 確立事例","夜行性渡り鳥ヨーロッパコマドリのCRY4はin vitroで磁気感受性を示し、非渡り鳥(ニワトリ・ハト)のCRY4より感受性が高い","in vitro 分光実験+種間比較","確認できず","確認できず","確認できず","確認できず","確認できず",Yes,"確認できず","確認できず",No,"ラジカルペア機構を強く支持。意識・観測者仮説は一切支持しない","CRY4がin vivoで実際の磁気受容体である直接証明は未完了","★★★★☆","10.1038/s41586-021-03618-9","https://www.nature.com/articles/s41586-021-03618-9","Nature 594(7864):535-540。[検証済-メタ]。本文全文未読"
"Evidence for wavelike energy transfer through quantum coherence in photosynthetic systems",2007,"Engel G.S. et al.","Quantum biology / 再解釈事例","光合成FMO複合体で77K下、約660fs持続する波動的エネルギー移動(電子コヒーレンス)を2D電子分光で観測","2D電子分光実験","確認できず","確認できず","確認できず","確認できず",No,Yes,"あり(ただし解釈が後に転換)","あり",No,"当初は量子コヒーレンスの機能的役割を支持と解釈されたが、後に否定的に再解釈","観測されたビートは電子コヒーレンスではなく振動(vibronic)コヒーレンスである可能性が高い","★☆☆☆☆(現在の評価)","確認できず","確認できず","Nature(2007)。巻・頁・DOI 未確認。R4によりDOIを推測しない。Phase 2で必須確認。「Nature掲載・有意でも10年後に解釈が覆る」典型事例"
"Nature does not rely on long-lived electronic quantum coherence for photosynthetic energy transfer",2017,"Duan H.-G. et al. (incl. Prokhorenko V.I., Miller R.J.D.)","Quantum biology / 再解釈","光合成のエネルギー移動は長寿命の電子量子コヒーレンスに依存していない","2D電子分光実験",NA,NA,NA,NA,No,Yes,NA,NA,No,"No (2007年解釈を否定)","NA","確認できず","確認できず","確認できず","PNAS(2017)。巻・頁・DOI 未確認。Phase 2で必須確認"
"Quantum biology revisited",2020,"Cao J., Cogdell R.J., Scholes G.D. et al.","Quantum biology / 総括","光合成における長寿命電子コヒーレンスの機能的役割に関する当初の主張を批判的に総括し、振動コヒーレンス説へ評価が移行したことを整理","総説",NA,NA,NA,NA,No,Yes,NA,NA,No,"分野内の評価転換を記録","NA","確認できず","確認できず","確認できず","Science Advances(2020)。巻・論文番号・DOI 未確認。Phase 2で必須確認"
```

> **CSV 取り込み時の注意**: 上記のうち `確認できず` と記載したフィールドは、**R4 に従い推測値を入れていない**。Phase 2 で一次確認して埋めること。特に Engel 2007 / Duan 2017 / Cao 2020 / Khan 2024 の 4 行は書誌不完全のまま最終 CSV に載せてはならない。

---

## 10. Phase 2 統合への申し送り（本ドメインの結論）

1. **Q4「量子力学は『思考が現実を作る』を支持するか」への直接回答素材**:
   Orch-OR は量子意識論の中で最も精緻な理論だが、**因果方向が「物理 → 意識」であり、「意識 → 物理」を主張していない**。したがって Orch-OR は引き寄せ言説を支持しない。この点は肯定側にとって不利であるだけでなく、**Orch-OR 支持者自身にとっても誤読からの防衛になる**ため、公正な記述として重要。

2. **Penrose の OR は「観測者が現実を作る」の反対物である**。OR は質量が大きいほど速く自発収縮するため、マクロな現実は観測とは無関係に極めて速く確定する。D3（二重スリット・観測者問題）との統合時にこの点を明示すべき。

3. **quantum biology の確立事例は、量子意識論を支持するどころか制約する**。ラジカルペア機構が示すのは「生体で量子効果が生き残るには極めて特殊な構造と ns–μs の短い時間窓が必要」ということであり、Tegmark 的直観と整合的。

4. **光合成コヒーレンスの再解釈史は、本調査全体の方法論的教訓として 13 章／17 章で使える**。Nature 掲載・統計的有意・多数の追試があっても、10 年で解釈が反転しうる（Level 2 と Level 5–6 の距離）。

5. **Orch-OR を「疑似科学」と切り捨てるのは R1 違反であり事実にも反する**。Donadi 2021 / Derakhshani 2022 は Orch-OR の一部を定量的に検証・制約しており、反証可能性を持つ部分がある。同時に、意識同一視の中核部分は現時点で検証手続きが不明確（分類 C〜E）。この二層構造を保ったまま記述すること。
