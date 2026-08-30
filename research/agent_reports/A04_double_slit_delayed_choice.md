# A04 / D3b: 二重スリット・delayed-choice・quantum eraser の原論文精査

担当: D3b（量子力学と観測者／干渉実験サブドメイン）
作成日: 2026-08-28
準拠: `00_RESEARCH_BRIEF.md`（特に **R4 捏造禁止 / R5 原著優先 / R6 原論文確認 / R9 physics の observer と一般向け「観測者が現実を作る」の峻別**）

---

## 0. 方法上の重大な制約（先に明記）

本セッションの実行環境では、**WebFetch（直接のページ取得）が組織の egress ポリシーにより全面的にブロック**された。実際にブロックされたホスト（試行して 403 / EGRESS_BLOCKED を確認）:

`pubs.aip.org` / `www.nature.com` / `arxiv.org` / `api.crossref.org` / `pubmed.ncbi.nlm.nih.gov` / `ui.adsabs.harvard.edu` / `www.semanticscholar.org` / `gwern.net` / `www.famaf.unc.edu.ar`
（`curl` 直叩きも `CONNECT tunnel failed, response 403`）

したがって **R6「原論文/出版社ページまで確認」は部分的にしか満たせていない**。本レポートの書誌情報は、
- 出版社の当該論文ページ（AIP / APS / Nature / Science / Springer / ScienceDirect）が検索結果に**実在するURLとして返ってきたこと**、
- 複数の独立ソース（出版社ページ・ADS・PubMed・大学リポジトリ）で**巻・号・頁・DOI が一致したこと**、

の2点で照合した。**本文の逐語引用が取れなかった箇所、実験パラメータの数値、著者自身の注意喚起文の逐語は、すべて「§8 確認できなかった事項」に列挙し、本文中では【未確認】と明示する。推測値を確定値として書かない（R4）。**

さらに、セッション共有の WebSearch 予算（200回）が本エージェントの調査途中で枯渇したため、Kastner (2019) / Qureshi (2020) 等「誤解反証系の査読論文」の書誌確定ができなかった。これも §8 に記載する。

---

## 1. 概要（この章の結論を先に）

二重スリット系の実験史を原論文まで遡ると、**「何が干渉を壊すのか」についての答えは一貫している**:

> **干渉を壊すのは「which-path（どちらの経路か）情報が、原理的にどこかに利用可能な形で存在すること」＝経路自由度と他系（マーカー・環境）との量子的相関（エンタングルメント）であって、人間がその情報を読むこと・意識すること・結果を見ることではない。**

これを支える実験的事実は3系統ある。

1. **単一粒子干渉の積み上げ**（Merli–Missiroli–Pozzi 1976 / Tonomura et al. 1989）: 干渉縞は1個ずつの検出イベントの**記録**として蓄積する。誰もリアルタイムで見ていなくても記録に縞は生じる。
2. **「読まれないマーカー」でも干渉が消える**（Scully–Englert–Walther 1991 の提案 → Dürr–Nonn–Rempe 1998 の実測）: 運動量擾乱では説明できない条件下でも、経路情報が内部状態に記録されただけで縞が消える。**誰もその内部状態を読んでいない。**
3. **「原理的に読めない環境」でも干渉が消える**（Hornberger et al. 2003 衝突デコヒーレンス / Hackermüller et al. 2004 熱輻射デコヒーレンス）: 分子自身が放つ熱光子や背景ガスとの衝突が経路情報を環境へ持ち去ると、デコヒーレンス理論の定量予測どおりに可視度が落ちる。**この情報は誰にも回収されないし、誰も見ない。**

(2)(3) は **「意識と無関係に干渉が消える直接証拠」** であり、「人間の意識が波束を収縮させる」という一般向け言説に対する**実験的反証**として機能する。

delayed-choice（Wheeler 1978）と quantum eraser（Scully & Drühl 1982）は、この構図をさらに鋭くしたものだが、**いずれも「未来が過去を書き換える」ことを示していない**。特に delayed-choice quantum eraser（Kim et al. 2000）で干渉縞が現れるのは **coincidence counting によって事後選別された部分集団（サブアンサンブル）に限られ、信号側検出器 D0 の全体カウント（singles）には決して干渉が現れない**。これは no-signalling（局所統計は遠隔側の測定選択に依存しない）の直接的な帰結であり、情報の遡及送信が不可能であることの実験的表現である。

---

## 2. 各実験の原論文精査

### 2-1. 書誌一覧表

| # | 著者 | 年 | Journal | 巻:頁 | DOI | URL | 系（何を干渉させたか） | 結果の核心 |
|---|------|----|---------|-------|-----|-----|------|-----------|
| 1 | Merli, P. G.; Missiroli, G. F.; Pozzi, G. | 1976 | American Journal of Physics | 44(3):306–307 | 10.1119/1.10184 | https://doi.org/10.1119/1.10184 | 電子（電子バイプリズム） | 電子を1個ずつ送っても、蓄積すると干渉縞が形成される（統計的側面の実証） |
| 2 | Tonomura, A.; Endo, J.; Matsuda, T.; Kawasaki, T.; Ezawa, H. | 1989 | American Journal of Physics | 57(2):117–120 | 10.1119/1.16104 | https://doi.org/10.1119/1.16104 | 電子（電子顕微鏡＋バイプリズム＋位置敏感電子計数系） | 単一電子の到達点が1個ずつ点として記録され、蓄積過程が縞に育つ様子を**映像として記録**（"in the form of a movie"） |
| 3 | Arndt, M.; Nairz, O.; Vos-Andreae, J.; Keller, C.; van der Zouw, G.; Zeilinger, A. | 1999 | Nature | 401:680–682 | 10.1038/44348 | https://doi.org/10.1038/44348 | C60 フラーレン（吸収型物質格子による回折） | 当時「波動性が観測された最も重く複雑な物体」。de Broglie 波干渉を確認 |
| 4 | Hornberger, K.; Uttenthaler, S.; Brezger, B.; Hackermüller, L.; Arndt, M.; Zeilinger, A. | 2003 | Physical Review Letters | 90:160401 | 10.1103/PhysRevLett.90.160401 | https://doi.org/10.1103/PhysRevLett.90.160401 | フラーレン（Talbot–Lau 干渉計）＋背景ガス | **衝突デコヒーレンス**。背景ガス圧の上昇に伴い干渉が段階的に抑制。デコヒーレンス理論の**定量的**予測と一致 |
| 5 | Hackermüller, L.; Hornberger, K.; Brezger, B.; Zeilinger, A.; Arndt, M. | 2004 | Nature | 427:711–714 | 10.1038/nature02276 | https://doi.org/10.1038/nature02276 | 高温フラーレン（内部自由度に蓄えた熱エネルギーを熱輻射として放出） | **熱輻射デコヒーレンス**。分子自身が放つ熱光子に経路情報が漏れることで干渉可視度が低下。「量子—古典転移」の制御された実証 |
| 6 | Fein, Y. Y.; Geyer, P.; Zwick, P.; Kiałka, F.; Pedalino, S.; Mayor, M.; Gerlich, S.; Arndt, M. | 2019 | Nature Physics | 15:1242–1245 | 10.1038/s41567-019-0663-9 | https://doi.org/10.1038/s41567-019-0663-9 | 25 kDa 超の巨大分子（Talbot–Lau 系マター波干渉計） | 質量 25,000 Da 超の分子で量子重ね合わせを実証。質量スケールの記録更新 |
| 7 | Wheeler, J. A. | 1978 | in A. R. Marlow (ed.), *Mathematical Foundations of Quantum Theory*, Academic Press | pp. 9–48 | （書籍章・DOIなし） | https://philpapers.org/rec/WHETPA | 思考実験 | delayed-choice 二重スリットの提案：粒子が装置に入った**後**に干渉計の構成を選ぶ |
| 8 | Wheeler, J. A. | 1983 | "Law Without Law", in Wheeler & Zurek (eds.), *Quantum Theory and Measurement*, Princeton UP | pp. 182–213 | （書籍章・DOIなし） | — | 思考実験 | 「登録（observed）されるまで、いかなる素過程も現象ではない」の定式化 |
| 9 | Scully, M. O.; Drühl, K. | 1982 | Physical Review A | 25(4):2208 | 10.1103/PhysRevA.25.2208 | https://doi.org/10.1103/PhysRevA.25.2208 | 提案（光子相関実験） | **quantum eraser の原提案**。「観測者が利用可能な情報」と、その情報の"消去"が測定結果にどう効くかを問う。delayed-choice モードでの運用も提案 |
| 10 | Scully, M. O.; Englert, B.-G.; Walther, H. | 1991 | Nature | 351(6322):111–116 | 10.1038/351111a0 | https://doi.org/10.1038/351111a0 | 提案（マイクロメーザー which-path 検出） | **散乱や大きな位相擾乱なしに** which-path 情報を得る方式を提示。「機能する測定装置に含まれる情報」が結果を変える＝相補性の起源は擾乱ではない |
| 11 | Englert, B.-G. | 1996 | Physical Review Letters | 77:2154 | 10.1103/PhysRevLett.77.2154 | https://doi.org/10.1103/PhysRevLett.77.2154 | 理論（不等式） | **双対性関係** $D^2 + V^2 \le 1$（経路識別度 D と可視度 V）。導出に**不確定性関係を一切用いない** |
| 12 | Dürr, S.; Nonn, T.; Rempe, G. | 1998 | Nature | 395(6697):33–37 | 10.1038/25653 | https://doi.org/10.1038/25653 | 原子干渉計（内部状態を which-way マーカーに） | **決定的**: 経路検出の"back action"（運動量擾乱）は干渉消失を説明するには**小さすぎる**。原因は which-way 検出器と原子運動の**相関（エンタングルメント）**であって不確定性原理ではない |
| 13 | Kim, Y.-H.; Yu, R.; Kulik, S. P.; Shih, Y.; Scully, M. O. | 2000 | Physical Review Letters | 84(1):1–5 | 10.1103/PhysRevLett.84.1 | https://doi.org/10.1103/PhysRevLett.84.1 | もつれ光子対（SPDC）＋二重スリット＋遅延アイドラー経路 | **delayed-choice quantum eraser の実現**。which-path 情報は「もつれた双子」によって、**信号光子が登録された後でも**マークまたは消去できる |
| 14 | Walborn, S. P.; Terra Cunha, M. O.; Pádua, S.; Monken, C. H. | 2002 | Physical Review A | 65:033818 | 10.1103/PhysRevA.65.033818 | https://doi.org/10.1103/PhysRevA.65.033818 | もつれ光子対＋Young 二重スリット＋各スリット前の λ/4 板 | **物理的に見やすい eraser**。λ/4 板が which-path マーカー。もつれた相方の偏光基底選択＋符合計数で縞が回復 |
| 15 | Jacques, V.; Wu, E; Grosshans, F.; Treussart, F.; Grangier, P.; Aspect, A.; Roch, J.-F. | 2007 | Science | 315(5814):966–968 | 10.1126/science.1136303 | https://doi.org/10.1126/science.1136303 | 単一光子（NVセンター由来）＋Mach–Zehnder、出力ビームスプリッタの有無を光子入射後に選択 | Wheeler の delayed-choice をほぼ理想的に実現。**選択は量子乱数発生器＋電気光学変調器が行う（人間はループ内にいない）** |
| 16 | Kaiser, F.; Coudreau, T.; Milman, P.; Ostrowsky, D. B.; Tanzilli, S. | 2012 | Science | 338(6107):637–640 | 10.1126/science.1226755 | https://doi.org/10.1126/science.1226755 | 偏光もつれ光子対 | **entanglement-enabled delayed-choice**。検出方式の選択を光子通過後に変更でき、かつ測定過程が光子の状態に影響しない構成 |
| 17 | Manning, A. G.; Khakimov, R. I.; Dall, R. G.; Truscott, A. G. | 2015 | Nature Physics | 11:539–542 | 10.1038/nphys3343 | https://doi.org/10.1038/nphys3343 | **単一の極低温準安定ヘリウム原子**（Mach–Zehnder 型） | 質量を持つ粒子での Wheeler 実験。「測定が行われる前に、波か粒子かを massive particle に帰属させることは意味をなさない」という Bohr の見解を支持 |
| 18 | Ma, X.-s.; Kofler, J.; Zeilinger, A. | 2016 | Reviews of Modern Physics | 88:015005 | 10.1103/RevModPhys.88.015005 | https://doi.org/10.1103/RevModPhys.88.015005 | レビュー | delayed-choice 実験の約100年史の総括。**単一系の干渉実験結果が「粒子像/波動像」で直観的に理解できるかを検討** |
| 19 | Afshar, S. S.; Flores, E.; McDonald, K. F.; Knoesel, E. | 2007 | Foundations of Physics | 37:295–305 | 10.1007/s10701-006-9102-8 | https://doi.org/10.1007/s10701-006-9102-8 | 二重スリット＋干渉極小位置のワイヤ格子 | **論争的主張**: 波動性と粒子性を Bohr の相補性を超えて同時決定したと主張 |
| 20 | Kastner, R. E. | 2005 | Studies in History and Philosophy of Modern Physics | 36(4):649–658 | 10.1016/j.shpsb.2005.04.006 | https://doi.org/10.1016/j.shpsb.2005.04.006 | 批判 | Afshar は相補性を反証しない。"which way / which slit" という用語法自体が誤導的で混乱の原因 |
| 21 | Steuernagel, O. | 2007 | Foundations of Physics | 37:1370–1385 | 10.1007/s10701-007-9153-5 | https://doi.org/10.1007/s10701-007-9153-5 | 批判 | Afshar 実験は**古典波動光学と標準解釈で完全に説明でき**、相補性の破れを示さない。むしろ量子力学の課す限界を使い切っていない（suboptimal） |
| 22 | （Afshar 側の反論）"Reply to Comments of Steuernagel on the Afshar's Experiment" | 2008 | Foundations of Physics | — | 10.1007/s10701-008-9234-0 | https://doi.org/10.1007/s10701-008-9234-0 | 反論 | Steuernagel の可視度の導出に不同意 |
| 23 | Rosa, R. | 2012 | Physics in Perspective | — | 10.1007/s00016-011-0079-0 | https://doi.org/10.1007/s00016-011-0079-0 | 史的検証 | Merli–Missiroli–Pozzi 実験の再検証・位置づけ（2002年 Physics World 読者投票「最も美しい実験」との関係を含む） |

**注**: 依頼文では「Ma et al. 2013 (Rev. Mod. Phys.)」とされていたが、**実際の掲載は 2016年 Rev. Mod. Phys. 88, 015005（2016年3月3日公開）**である（プレプリントは arXiv:1407.2930、2014年）。年号は 2016 が正しい。

### 2-2. 個別の要点

#### (a) Merli, Missiroli & Pozzi 1976 — 電子1個ずつ
Am. J. Phys. 44(3):306–307（投稿1974年5月、掲載1976年3月）。電子バイプリズムを用い、装置内に同時に存在する電子が事実上1個という条件で干渉縞が統計的に形成されることを示した。**縞は「見る人」ではなく検出器上の蓄積記録として現れる。** 2002年に Physics World 読者投票で「物理学で最も美しい実験」に選ばれた文脈で有名になったが、投票対象として広く語られたのは Tonomura 版であり、Merli 版の先行性は Rosa (2012, Physics in Perspective) が整理している。

#### (b) Tonomura et al. 1989 — 蓄積過程の映像記録
Am. J. Phys. 57(2):117–120。アブストラクト（検索結果より）:
> "The wave–particle duality of electrons was demonstrated in a kind of two-slit interference experiment using an electron microscope equipped with an electron biprism and a position-sensitive electron-counting system. Such an experiment has been regarded as a pure thought experiment that can never be realized. This article reports an experiment that successfully recorded the actual buildup process of the interference pattern with a series of incoming single electrons in the form of a movie."

**R9 の観点で決定的な点**: 記録は "in the form of a movie"、つまり**装置が自動で記録した**。人間は後から再生して見る。もし「人間が見ること」が縞の生成条件なら、再生前の記録媒体上に縞は存在しないはずだが、そのような主張は誰もしていないし、実験手続きとも整合しない。

#### (c) Arndt et al. 1999 / Fein et al. 2019 — 「大きなもの」でも干渉する
Arndt 1999（Nature 401:680–682）は C60 の物質格子回折による de Broglie 波干渉。Fein 2019（Nature Physics 15:1242–1245）は 25 kDa 超の分子で重ね合わせを実証。
→ **意味**: 干渉は「小さいから起きる/大きいから起きない」という単純な話ではなく、**環境との相関がどれだけ抑えられているか**で決まる。次項がその直接証明である。

#### (d) Hornberger 2003 / Hackermüller 2004 — 意識と無関係に干渉が消える直接証拠 ★最重要
- **Hornberger et al. 2003 (PRL 90:160401)**: フラーレンの拡がった波動関数が背景ガスとの衝突で空間コヒーレンスを失う。**ガス圧を上げるにつれて干渉が段階的に抑制**され、デコヒーレンス理論の予測と**定量的に**一致。
- **Hackermüller et al. 2004 (Nature 427:711–714)**: 大分子は多数の内部自由度に大きな内部エネルギーを蓄えられる。その内部エネルギーが**熱輻射に変換されることでデコヒーレンスを誘起**する。分子を加熱するほど、放出光子が経路情報を環境に漏らし、可視度が下がる。

**この2実験が本ドメインに対して持つ意味（R9 の核心）:**
1. 経路情報の担い手は「背景ガス分子」「放出された熱光子」であり、**実験者はそれを一度も測定していないし、原理的にも回収不能**である。
2. それでも干渉は消える。しかも**消え方が理論の定量予測に一致する**（＝偶然や実験誤差ではない）。
3. ゆえに **「観測されること」＝「人間が知ること」ではありえない**。干渉を壊すのは、経路情報が系の外部自由度と相関を持ってしまったという**物理的事実**そのものである。
4. 逆に言えば、**「人間の意識が波束を収縮させる」という仮説は、これらのデータを何一つ追加で説明しない**。デコヒーレンス理論は意識項ゼロで全データを再現する。

#### (e) Scully–Englert–Walther 1991 / Dürr–Nonn–Rempe 1998 — 「擾乱ではなく相関」
Scully, Englert & Walther (Nature 351:111–116) は、**散乱も大きな位相擾乱も伴わずに** which-path 情報を得る方式を提示し、「機能する測定装置に含まれる**情報**が結果を変える」と定式化した。

Dürr, Nonn & Rempe (Nature 395:33–37) はこれを原子干渉計で実測し、**経路検出の back action（運動量移行）は干渉消失を説明するには小さすぎる**ことを示した。原因は which-way 検出器と原子運動の**相関**である。

> **これは「何が干渉を壊すか」に対する実験的な答えそのものである: 擾乱でもなく、まして意識でもなく、経路自由度と他系のエンタングルメント。**

#### (f) Englert 1996 — 定量化
$D^2 + V^2 \le 1$（D: 経路識別度／which-way 情報量、V: 縞の可視度）。**導出に不確定性関係を用いない**。すなわち干渉の消失は「情報が原理的に取り出せる度合い」で決まる連続量であり、二者択一でも人間の関与でもない。
- D=0（経路情報ゼロ）→ V は最大1
- D=1（完全に経路が分かる状態が存在）→ V=0
- 中間値も連続的に実現する（部分的可視度）。**"誰かが見たかどうか"は D に入らない。入るのは「マーカー状態がどれだけ直交しているか」だけ。**

#### (g) Wheeler の delayed-choice 提案 → Jacques 2007 / Manning 2015
- **Wheeler 1978**（Marlow編 *Mathematical Foundations of Quantum Theory*, pp. 9–48）で「粒子が装置に入った後に干渉計の構成を選ぶ」提案。
- **Jacques et al. 2007 (Science 315:966–968)**: 単一光子＋Mach–Zehnder。出力ビームスプリッタの挿入/非挿入を、光子が干渉計に入った後に選択。**選択は乱数発生器＋電気光学変調器という物理デバイスが行う**。
- **Manning et al. 2015 (Nature Physics 11:539–542)**: 単一の極低温準安定ヘリウム原子（＝質量を持つ粒子）で同型の実験。結論として、**「測定が行われる前に、波動か粒子かを massive particle に帰属させることは意味をなさない」という Bohr の見解を支持**した。

**R9 上の意味**: delayed-choice が示すのは「未来の選択が過去の粒子の振る舞いを書き換えた」ではなく、**「粒子が装置に入った時点で"どちらの経路を通ったか/波だったか"という問いが、まだ物理的に定義されていない」**ということ。選ばれた構成に対応する標準QMの予測が、常にそのまま実現する。追加の因果は不要である。そして**選択を行うのは乱数発生器であって人間の意志ではない**（Jacques 2007）。

---

## 3. 「何が干渉を壊すか」の物理

### 3-1. 定式化（教科書レベル・標準）

二経路系を考える。経路自由度 $|A\rangle,|B\rangle$ が、マーカー（または環境）$|m_A\rangle,|m_B\rangle$ と相関を持つとする:

$$|\Psi\rangle = \tfrac{1}{\sqrt2}\big(|A\rangle|m_A\rangle + |B\rangle|m_B\rangle\big)$$

スクリーン上の粒子だけを見る（マーカーをトレースアウトする）と、干渉項に $\langle m_B | m_A \rangle$ が掛かる:

$$I(y) \propto 1 + |\langle m_B|m_A\rangle|\cos(\phi(y)+\arg\langle m_B|m_A\rangle)$$

- $\langle m_B|m_A\rangle = 1$（マーカーが経路を区別していない）→ **完全な干渉**
- $\langle m_B|m_A\rangle = 0$（マーカー状態が直交＝原理的に経路が判別可能）→ **干渉は完全消失**
- 中間 → **部分的可視度**（Englert 1996 の $D^2+V^2\le1$ に一致）

**この式のどこにも「誰かが見たか」は入らない。** 入るのはマーカー状態の重なり $\langle m_B|m_A\rangle$ という物理量だけである。マーカーが人工検出器か、背景ガス分子か、分子自身が放った熱光子かは無関係。

### 3-2. 3つの帰結（それぞれ実験対応あり）

| 帰結 | 意味 | 対応する実験 |
|---|---|---|
| **利用可能性（availability）で決まる** | 情報が「取り出せる状態にある」だけで干渉は消える。読む必要はない | Dürr–Nonn–Rempe 1998（内部状態に記録・未読で消失） |
| **擾乱（disturbance）では説明できない** | 運動量キックが無視できる領域でも消える | Scully–Englert–Walther 1991（提案）／Dürr et al. 1998（実測） |
| **回収不能な環境でも消える** | 誰にも読めない情報でも消える＝人間の認識は必要条件でも十分条件でもない | Hornberger 2003（衝突）／Hackermüller 2004（熱輻射） |

### 3-3. 「意識が干渉を壊す」仮説に対する反証構造

「意識が波束を収縮させる」を素朴に読むと、少なくとも次の予測が出るはずである:

- (P1) 誰も見ていない which-path マーカーがあるだけでは干渉は消えないはず → **Dürr et al. 1998 と矛盾**
- (P2) 原理的に回収不能な環境への情報漏洩では干渉は消えないはず → **Hornberger 2003 / Hackermüller 2004 と矛盾**
- (P3) 記録済みデータを人間が見た瞬間に、記録内容が変化しうるはず → **Tonomura 1989 の"あとから再生する映像"を含め、そのような効果は一度も観測されていない**
- (P4) 干渉の可視度は「観測者の意識状態」の関数になるはず → **可視度はガス圧・分子温度・マーカー直交度の関数として定量的に予測・再現されている**

したがって二重スリット系の実験群は、「意識が現実を決める」の**支持証拠ではなく、むしろ制約・反証側の証拠**として読むのが正しい。

---

## 4. delayed-choice quantum eraser の正しい読み方と典型的誤解の反証

### 4-1. Kim, Yu, Kulik, Shih & Scully 2000 の実際の手続き

**PRL 84(1):1–5, DOI 10.1103/PhysRevLett.84.1**

装置（検索結果で確認できた範囲の要点）:
- BBO 結晶での自発パラメトリック下方変換（SPDC）により、二重スリットの領域 A または B からもつれ光子対を生成。
- **信号光子（photon 1）** → レンズ → 検出器 **D0**（y 方向に走査）。
- **アイドラー光子（photon 2）** → 光路を延長 → ビームスプリッタ群へ。
  - **D3, D4** に届いた場合: **どちらのスリット（A/B）由来かが確定する＝which-path 情報がマークされる。**
  - **D1, D2** に届いた場合: 経路情報は**消去**される。
- **「選択」を行うのはビームスプリッタである。** 論文自身の記述（検索結果より）: *"the 'choice' is made randomly by a photon at a beam splitter"*。**人間は選択していない。**
- アイドラーは光路が長いため、**信号光子が D0 に登録された後に**検出される（＝delayed choice）。

**データ取得（ここが核心）:**
> 4つの joint detection rate **R01, R02, R03, R04 は、D0 を y 軸方向に1回走査する間に同時に記録される**。
> R01 = D0–D1 の符合、R02 = D0–D2、R03 = D0–D3、R04 = D0–D4。

**結果:**
- **R01**: y に対して正弦的な**干渉縞**。
- **R02**: 同じく干渉縞。ただし **R01 に対して位相が π ずれている**（$\Delta\Phi(R_{01}-R_{02}) = \pi$）。
- **R03, R04**: **干渉なし**（which-path 情報が確定しているため）。

### 4-2. 誤解の反証（ここが本タスクの中心）

#### 誤解1: 「未来の選択が過去を書き換える」

**反証（データ解析手続きから）:**

D0 の**全カウント（singles rate）**は、原理的に

$$R_{D0}(y) = R_{01}(y) + R_{02}(y) + R_{03}(y) + R_{04}(y)$$

である（各信号光子は必ずいずれかのアイドラー検出器と対をなす）。ここで **R01 と R02 は振幅がほぼ等しく位相が π ずれている**ため、**足し合わせると干渉項が相殺して平坦になる**。R03+R04 はもともと干渉を含まない滑らかな包絡線である。

> **結論: D0 単独のカウント分布には、いかなる条件でも干渉縞は現れない。**
> **R01/R02 に分けて（＝アイドラー側の検出結果で coincidence によりソートして）初めて縞が見える。**

つまり、アイドラー側で何が起きようと、**D0 のスクリーン上に実際に記録された点の分布は一切変化しない**。「消去したら過去の縞が復活した」のではなく、**最初から縞のない全体データを、後から2つの部分集団に仕分けたら、各部分集団の中に互いに逆位相の縞が見つかった**、というだけである。過去は書き換わっていない。

#### 誤解2: 「意識が過去を決める」

**反証:**
1. 「選択」を行っているのは**ビームスプリッタ**（Kim et al. 2000）または**量子乱数発生器＋電気光学変調器**（Jacques et al. 2007）であり、人間の意志ではない。
2. データは D0 走査中に**4系列すべてが同時に自動記録**される。実験者が「どれを見るか」を後から決めても、記録済みのカウント値は1つも変わらない。
3. Walborn et al. 2002 の構成では、which-path マーカーは各スリット前の **λ/4 板**という受動光学素子である。マーカーの設置・除去は物理操作であって認知操作ではない。

#### 誤解3: 「これで過去にメッセージを送れる（遡及通信）」

**反証:**
縞を見るには **D0 の各検出イベントが R01 系列か R02 系列かを知る必要がある**。その情報はアイドラー側の検出記録にしかなく、**古典的通信路で運ばれる**（光速以下）。D0 側の観測者は、アイドラー側の記録を受け取るまで、自分の手元のデータを縞に整理できない。手元のデータそのものは常に無干渉である。

> **したがって、アイドラー側の"選択"は D0 側に一切の観測可能な効果を持たない＝情報伝達は不可能。**

#### 誤解4: 「eraser は物理的に情報を消し去っている」

**反証:** 「消去」とは、アイドラーを**経路情報が読み出せない基底で測定する**こと（＝2つの経路振幅を重ね合わせる BS を通すこと）である。既に存在した情報を物理的に破壊しているのではなく、**どの基底で測るかを選んでいる**。同じ理由で、それは D0 側の周辺分布に影響しえない（§5）。

### 4-3. 誤解 → 事実 対応表

| よくある言説 | 実験手続き上の事実 | 判定 |
|---|---|---|
| 「観測すると波が粒子になる」 | which-path 情報が他系と相関を持つと干渉項が $\langle m_B\|m_A\rangle$ 倍に減衰する。誰が見るかは無関係 | 誤り（比喩としても誤導的） |
| 「人間が見たから干渉が消えた」 | 未読の内部状態（Dürr 1998）や回収不能な熱光子（Hackermüller 2004）でも消える | **反証済み** |
| 「未来の選択が過去を書き換えた」 | D0 の singles は常に無干渉。縞は coincidence による事後仕分けでのみ出現 | **誤り** |
| 「delayed-choice eraser で過去に信号を送れる」 | 仕分けにはアイドラー側の古典記録が必要（光速以下） | **誤り（no-signalling）** |
| 「量子力学は思考が現実を作ることを示す」 | 実験の"選択"はビームスプリッタや乱数発生器が担う。人間の意志が入る箇所は装置設計のみ | **誤り** |
| 「Wheeler の参加型宇宙は意識が宇宙を作るという意味だ」 | Wheeler 自身が "observer" を "participator" と言い換え、個人の意識ではなく共同体的・登録的概念へ寄せた（逐語は §8 参照） | **誤読（要注意）** |

### 4-4. 著者側・レビュー側の位置づけ

- **Ma, Kofler & Zeilinger 2016 (Rev. Mod. Phys. 88:015005)** は delayed-choice 実験の総括レビューであり、アブストラクトの主旨は「**単一系の干渉実験の量子予言が、用いる配置に応じた粒子像/波動像で直観的に理解できるかを検討する**」ことである。すなわち論点は**解釈の直観性**であって、逆行因果や意識ではない。
  - **【未確認】** 本文中の「誤解への注意喚起」の逐語引用は、arXiv/APS への直接アクセスがブロックされたため取得できなかった。§8 に記載。
- **Kaiser et al. 2012 (Science 338:637–640)** は「測定過程が光子の状態に影響しないよう、光子が二重スリットを通過した後に検出方式を変更できる」構成を実現したもの。**【未確認】** 著者自身の注意喚起文の逐語は未取得。

---

## 5. no-signalling 定理との整合

### 5-1. 定理の内容（標準的な結果）

2体系の状態 $\rho_{AB}$ に対し、B 側で**どんな局所操作（ユニタリ・射影測定・POVM・測定基底の選択）を行っても**、A 側の縮約密度行列は変化しない:

$$\rho_A = \mathrm{Tr}_B(\rho_{AB}) \quad\text{は B 側の測定選択に依存しない}$$

理由: 任意の POVM $\{E_k^B\}$ について $\sum_k E_k^B = \mathbb{1}$ なので、B 側の結果を周辺化すると B の選択の痕跡は完全に消える。

**帰結:** A 側の任意の局所観測量の統計は、B 側で「何を測るか」「そもそも測るか」に依存しない。ゆえに**エンタングルメントだけでは情報を送れない（超光速でも、時間を遡っても）。**

### 5-2. delayed-choice quantum eraser への適用

- A = 信号光子側（D0）、B = アイドラー側（BS/D1–D4）。
- アイドラー側の「which-path をマークするか消去するか」は **B 側の局所測定基底の選択**にすぎない。
- 定理より **D0 の周辺分布 $\rho_{D0}$ は不変** → **D0 の singles には干渉が出ない**。§4-1 で述べた「R01 と R02 が位相 π ずれて相殺する」という実験事実は、まさにこの定理の具体的な現れである。
- 縞は **conditional（条件付き）分布** $P(y \mid \text{idler} = D1)$ の中にのみ存在する。条件付けには B 側の記録が要る。B 側の記録は古典的に伝送される。

> **要約: 「D0 の singles に干渉が出ない」ことは実験上の偶然ではなく、no-signalling が要求する必然である。もし出たなら超光速／遡及通信が可能になってしまい、量子力学自身と相対性理論の両方が壊れる。**

**【未確認】** no-signalling 定理の一次文献（Ghirardi–Rimini–Weber 1980, Eberhard–Ross 1989, Peres–Terno 2004 Rev. Mod. Phys. 76:93 等）の書誌・DOI は、検索予算枯渇のため本セッションで確認できなかった。§8 に記載。上記の定理内容自体は量子情報の標準的教科書事項である。

---

## 6. 一般向け言説との乖離（R9 の具体化）

| 一般向け／自己啓発系の言い方 | 物理学での対応概念 | 乖離の中身 |
|---|---|---|
| 「観測者が現実を作る」 | measurement / 相互作用による自由度間の相関生成 | physics の "observer" は**測定装置または環境**を指す。心を要求しない |
| 「意識が波動関数を収縮させる」 | von Neumann–Wigner 型解釈（少数派）／デコヒーレンス（主流） | 二重スリット系のデータは意識項ゼロで完全に再現される。意識仮説は**追加の説明力を持たない** |
| 「粒子は見られていると知っている」 | which-path 情報の availability | 「知る」主体は存在しない。$\langle m_B\|m_A\rangle$ という重なり積分があるだけ |
| 「未来が過去を決める」 | delayed-choice の結果 | 「粒子が入った時点では"どちらか"がまだ定義されていない」だけ。因果の逆転は不要かつ観測されていない |
| 「量子は願望に反応する」 | — | 対応物なし。実験の選択はすべて乱数発生器・受動光学素子が担う |
| 「二重スリットは思考が現実を作る証拠」 | — | **逆**。Hackermüller 2004 等は、意識と無関係に干渉が消えることの定量的実証である |

**ブリーフ R10 との接続**: 「二重スリット実験は意識が現実を作る証拠だ」という命題は、**Q5（二重スリット実験は「人間の意識が現実を決定する」証拠か？）に対して「否」**という回答を与える。

---

## 7. Level 判定・分類・星評価

| # | 主張 | Level | 分類(A–E) | Evidence | 根拠 |
|---|------|-------|-----------|----------|------|
| 1 | 単一粒子（電子・原子・分子）で干渉が起き、個別検出の蓄積として縞が形成される | **L6** | **A** | ★★★★★ | Merli 1976 / Tonomura 1989 / Arndt 1999 / Fein 2019。教科書化・多数の独立追試 |
| 2 | which-path 情報の**利用可能性**が干渉を消す（読む必要はない） | **L6** | **A** | ★★★★★ | Scully–Englert–Walther 1991 / Englert 1996 / Dürr–Nonn–Rempe 1998 |
| 3 | 干渉消失は運動量擾乱では説明できず、相関（エンタングルメント）が本質 | **L6** | **A** | ★★★★★ | Dürr–Nonn–Rempe 1998（Nature 395:33） |
| 4 | 誰も観測しない環境（背景ガス・自発熱輻射）へのデコヒーレンスで干渉が消え、その量が理論と定量一致する | **L6** | **A** | ★★★★★ | Hornberger 2003 / Hackermüller 2004。**意識非関与の直接証拠** |
| 5 | delayed-choice 実験の結果は、常に「実際に実現した配置」に対する標準QM予測と一致する | **L6** | **A** | ★★★★★ | Jacques 2007 / Kaiser 2012 / Manning 2015 / レビュー Ma 2016 |
| 6 | delayed-choice quantum eraser で干渉縞が見えるのは coincidence による事後選別サブアンサンブルに限られる | **L6** | **A** | ★★★★★ | Kim 2000（R01/R02 が位相 π ずれ）／no-signalling 定理 |
| 7 | 「人間の意識・観測が二重スリットの干渉を消す」 | **L0–L1**（この主張を支持する原論文が二重スリット物理側に存在しない） | **D** | ☆☆☆☆☆ | #2〜#4 が反証。デコヒーレンスで完全説明 |
| 8 | 「delayed-choice quantum eraser は未来による過去の書き換え／逆行因果を示す」 | **L1**（言説としては流通、査読物理文献では支持されない） | **D** | ☆☆☆☆☆ | D0 singles は常に無干渉。no-signalling |
| 9 | 「delayed-choice eraser で過去へ情報を送れる」 | — | **D**（理論的に排除） | ☆☆☆☆☆ | no-signalling 定理。ソートに古典通信が必須 |
| 10 | Afshar の「相補性の破れ」主張 | **L1–L2**（原論文は査読誌に存在、独立追試による支持なし） | **D** | ★☆☆☆☆ | Kastner 2005 / Steuernagel 2007 が批判。主流は不成立と評価。なお**成否に関わらず意識とは無関係な論点** |

**総括判定:**
> **本ドメイン（二重スリット／delayed-choice／quantum eraser）の原論文群は、「意識が物理的現実に影響する」という主張の支持証拠を一切提供していない。むしろ Dürr et al. 1998 と Hackermüller et al. 2004 は、意識の関与なしに干渉が消えること、およびその消え方が意識項を含まない理論で定量的に予言できることを示す反証的証拠である。**

---

## 8. 確認できなかった事項（R4 遵守・すべて明示）

### 8-1. 環境制約による未確認（原文アクセス不能）

1. **各論文の本文逐語引用**（Kim et al. の該当図番号を含む）。`arxiv.org`, `link.aps.org` 系, `www.nature.com`, `www.science.org`, `pubs.aip.org` がすべて egress ブロック。したがって「Kim et al. の Fig. 3 / Fig. 4 / Fig. 5」といった**図番号の特定はできていない**ため、本レポートでは図番号を書かず、R01–R04 の内容で記述した。
2. **Kim et al. 2000 の実験パラメータ**: ポンプ波長、アイドラー光路の遅延時間（しばしば「約8 ns」と紹介される）、Glan–Thompson プリズム等の光学素子構成、検出器 D3/D4 とスリット A/B の対応方向。**いずれも本セッションでは一次確認できず**。
3. **Kim et al. 2000 における D0 singles（全カウント）が無干渉であることの、論文本文中の明示的記述**。§4 で述べた「R01+R02 の相殺」は R01/R02 が位相 π ずれであるという確認済みの事実と no-signalling 定理からの必然的帰結であるが、**論文本文の該当文の逐語は未取得**。
4. **Arndt et al. 1999 の数値**（C60 のオーブン温度、格子周期、de Broglie 波長など）。**未確認のため本文に記載していない。**
5. **Hackermüller et al. 2004 の数値**（分子内部温度の範囲、可視度が消失する温度、放出光子数など）。**未確認のため記載していない。**
6. **Fein et al. 2019 の数値**（分子種名、正確な質量、原子数、干渉計長）。質量が「25 kDa 超」であることのみ確認。
7. **Merli–Missiroli–Pozzi 1976 の実験条件**（加速電圧、バイプリズム電位、電子束密度、蓄積時間）。**未確認。**
8. **Jacques et al. 2007 / Manning et al. 2015 の可視度（visibility）の具体値**。**未確認。**
9. **Wheeler の逐語引用**。"no elementary phenomenon is a phenomenon until it is a registered (observed) phenomenon" の所在（Wheeler & Zurek eds., *Quantum Theory and Measurement*, Princeton UP 1983, pp. 182–213 の "Law Without Law"）は複数ソースで一致したが、**原文 PDF へのアクセスがブロックされ逐語照合できていない**。
10. **Wheeler が「observer は意識を意味しない」と明示的に述べた箇所の逐語**。二次情報（Quanta Magazine 記事等）は「Wheeler は当初 observer-participancy に意識を想定したが、個々の心を単一の共有現実に結びつける方法がないため有用でないと考え、"the relevant concept should be a community property" と述べた」旨を伝えているが、**これは二次資料であり R5 により最終根拠にできない**。本レポートでは §4-3 の表で「逐語は §8 参照」と注記した扱いにとどめる。

### 8-2. 検索予算枯渇による未確認

11. **Ma, Kofler & Zeilinger 2016 (RMP 88:015005) 本文中の、誤解（逆行因果・意識）に対する著者自身の注意喚起の逐語**。タスク項目6の中核だが**取得できず**。存在の有無自体も断定しない。
12. **Kaiser et al. 2012 (Science 338:637) の著者自身による注意喚起の逐語**。**取得できず。**
13. **誤解反証系の査読論文の書誌確定**（検索結果でタイトル/プレプリントIDのみ視認、書誌未確定）:
    - "The 'Delayed Choice Quantum Eraser' Neither Erases Nor Delays"（arXiv:1905.03137、著者は R. E. Kastner と推定されるが**未確認**、掲載誌**未確認**）
    - "Demystifying the Delayed-Choice Quantum Eraser"（arXiv:1908.03920、**著者・掲載誌未確認**）
    - "The Delayed-Choice Quantum Eraser Leaves No Choice"（arXiv:2010.00049、**著者・掲載誌未確認**）
    - "Delayed-choice quantum erasers and the Einstein–Podolsky–Rosen paradox"（arXiv:2210.11375、**未確認**）
    → **Phase 2 で再検索し書誌を確定すること。** これらは「誤解の反証」を査読文献で裏づけるうえで重要。
14. **no-signalling 定理の一次文献**の書誌・DOI（Ghirardi–Rimini–Weber 1980 / Eberhard–Ross 1989 / Peres–Terno 2004）。**未確認。**
15. **Jacques et al. 2008 (PRL) の delayed-choice complementarity 追試**とされる論文の書誌。**未確認。**
16. **Vedovato et al. 2017, Science Advances "Extending Wheeler's delayed-choice experiment to space", DOI 10.1126/sciadv.1701180**: URL と DOI は検索結果で視認したが、**著者名・巻号を確認していない**。宇宙スケールへの拡張として Phase 2 で追加検討の価値あり。

### 8-3. 依頼文との相違（訂正）

17. 依頼文の「**Ma et al. 2013** (Rev. Mod. Phys.)」は、**正しくは Ma, Kofler & Zeilinger (2016), Rev. Mod. Phys. 88, 015005, DOI 10.1103/RevModPhys.88.015005**（2016年3月3日公開、プレプリント arXiv:1407.2930）。年号を訂正した。
18. 依頼文の「Hackermüller et al. 2004 Nature, thermal decoherence」は確認できた（Nature 427:711–714, DOI 10.1038/nature02276）。加えて**先行する衝突デコヒーレンス実験 Hornberger et al. 2003 PRL 90:160401** を本レポートで追加した。

---

## 9. CSV行案（`evidence_database.csv` 用）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

（物理実験のため `Sample_Size` は検出イベント数／粒子数、`Effect_Size` は干渉可視度に相当するが、**本セッションで数値を一次確認できなかったものは "確認できず" と記載**。`Supports_Claim` は「意識が外部物理現実に影響する」という本調査の中心主張に対する支持/不支持。）

```csv
Study,Year,Authors,Field,Claim,Study_Type,Sample_Size,Effect_Size,P_Value,Confidence_Interval,Preregistered,Peer_Reviewed,Replication,Independent_Replication,Meta_Analysis,Supports_Claim,Alternative_Explanation,Evidence_Strength,DOI,URL,Notes
"On the statistical aspect of electron interference phenomena",1976,"Merli PG; Missiroli GF; Pozzi G","Physics/Electron interferometry","単一電子でも蓄積により干渉縞が形成される","Physics experiment (single-particle interference)","確認できず（電子検出イベントの蓄積）","確認できず","N/A","N/A","No","Yes","Yes (Tonomura 1989 等)","Yes","N/A","No (中立: 意識の関与を全く示さない)","標準量子力学（波動関数の重ね合わせ）","★★★★★","10.1119/1.10184","https://doi.org/10.1119/1.10184","Am. J. Phys. 44(3):306-307。原文本文は本調査ではアクセス不可（egress block）。史的検証は Rosa 2012, DOI 10.1007/s00016-011-0079-0"
"Demonstration of single-electron buildup of an interference pattern",1989,"Tonomura A; Endo J; Matsuda T; Kawasaki T; Ezawa H","Physics/Electron interferometry","単一電子の到達点の蓄積過程が干渉縞に育つ様子を映像記録","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","No (中立)","標準量子力学","★★★★★","10.1119/1.16104","https://doi.org/10.1119/1.16104","Am. J. Phys. 57(2):117-120。記録は装置が自動で行い映像として保存＝人間の観察は縞形成の条件ではない"
"Wave-particle duality of C60 molecules",1999,"Arndt M; Nairz O; Vos-Andreae J; Keller C; van der Zouw G; Zeilinger A","Physics/Matter-wave interferometry","C60 分子でも de Broglie 波干渉が起きる","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","No (中立)","標準量子力学","★★★★★","10.1038/44348","https://doi.org/10.1038/44348","Nature 401:680-682。実験パラメータ数値は本調査で未確認"
"Collisional decoherence observed in matter wave interferometry",2003,"Hornberger K; Uttenthaler S; Brezger B; Hackermuller L; Arndt M; Zeilinger A","Physics/Decoherence","背景ガスとの衝突で経路情報が環境へ漏れ干渉が段階的に消える","Physics experiment (pressure-dependent visibility)","確認できず","干渉可視度のガス圧依存性（数値は確認できず）。理論予測と定量一致","N/A","N/A","No","Yes","Yes","Yes","N/A","**No（反証側）**","デコヒーレンス理論（意識項ゼロ）","★★★★★","10.1103/PhysRevLett.90.160401","https://doi.org/10.1103/PhysRevLett.90.160401","PRL 90:160401。誰も読まない環境への情報漏洩で干渉が消える＝意識非関与の直接証拠"
"Decoherence of matter waves by thermal emission of radiation",2004,"Hackermuller L; Hornberger K; Brezger B; Zeilinger A; Arndt M","Physics/Decoherence","分子自身が放つ熱光子が経路情報を漏らし干渉を消す","Physics experiment (temperature-dependent visibility)","確認できず","可視度の分子内部温度依存性（数値は確認できず）","N/A","N/A","No","Yes","Yes","Yes","N/A","**No（反証側）**","デコヒーレンス理論","★★★★★","10.1038/nature02276","https://doi.org/10.1038/nature02276","Nature 427:711-714。**「意識と無関係に干渉が消える」ことの最も直接的な実証の一つ**"
"Quantum superposition of molecules beyond 25 kDa",2019,"Fein YY; Geyer P; Zwick P; Kialka F; Pedalino S; Mayor M; Gerlich S; Arndt M","Physics/Matter-wave interferometry","25 kDa 超の巨大分子でも量子重ね合わせが実現する","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","N/A","N/A","N/A","No (中立)","標準量子力学","★★★★★","10.1038/s41567-019-0663-9","https://doi.org/10.1038/s41567-019-0663-9","Nature Physics 15:1242-1245"
"Quantum optical tests of complementarity",1991,"Scully MO; Englert BG; Walther H","Physics/Complementarity (proposal)","散乱・位相擾乱なしに which-path 情報を得られる。相補性の起源は擾乱ではなく情報","Theoretical proposal","N/A","N/A","N/A","N/A","No","Yes","Yes (Durr 1998 が実証)","Yes","N/A","**No（反証側）**","エンタングルメントによる相関","★★★★★","10.1038/351111a0","https://doi.org/10.1038/351111a0","Nature 351(6322):111-116"
"Fringe visibility and which-way information: an inequality",1996,"Englert BG","Physics/Complementarity (theory)","D^2+V^2<=1。可視度は which-way 情報の利用可能量で決まる","Theory","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","N/A","**No（反証側）**","不確定性原理を用いない導出","★★★★★","10.1103/PhysRevLett.77.2154","https://doi.org/10.1103/PhysRevLett.77.2154","PRL 77:2154。「誰が見たか」は式に入らない"
"Origin of quantum-mechanical complementarity probed by a which-way experiment in an atom interferometer",1998,"Durr S; Nonn T; Rempe G","Physics/Complementarity","干渉消失は運動量擾乱では説明できず、which-way 検出器との相関が原因","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","**No（反証側）**","エンタングルメント（未読のマーカーでも干渉は消える）","★★★★★","10.1038/25653","https://doi.org/10.1038/25653","Nature 395(6697):33-37。**「読まれない which-path 情報でも干渉が消える」ことの実証**"
"Quantum eraser: A proposed photon correlation experiment concerning observation and delayed choice in quantum mechanics",1982,"Scully MO; Druhl K","Physics/Quantum eraser (proposal)","観測者が利用可能な情報とその消去が測定結果に及ぼす効果を探る提案","Theoretical proposal","N/A","N/A","N/A","N/A","No","Yes","Yes (Kim 2000, Walborn 2002)","Yes","N/A","No (中立)","標準量子力学＋事後選別","★★★★★","10.1103/PhysRevA.25.2208","https://doi.org/10.1103/PhysRevA.25.2208","Phys. Rev. A 25(4):2208。delayed-choice モードでの運用も提案"
"Delayed Choice Quantum Eraser",2000,"Kim YH; Yu R; Kulik SP; Shih Y; Scully MO","Physics/Quantum eraser","which-path 情報は、もつれた双子により信号光子の登録後でもマーク／消去できる","Physics experiment (coincidence counting)","確認できず（符合計数イベント）","R01/R02 に正弦干渉、両者の位相差 π。R03/R04 は干渉なし","N/A","N/A","No","Yes","Yes (Walborn 2002 等の類型実験)","Yes","N/A","**No（誤用されているが実際は非支持）**","符合計数による事後選別（サブアンサンブル）＋no-signalling","★★★★★","10.1103/PhysRevLett.84.1","https://doi.org/10.1103/PhysRevLett.84.1","PRL 84(1):1-5。**R01+R02 が相殺するため D0 単独カウントには干渉が出ない＝過去の書き換えも遡及通信も不可能。「選択」はビームスプリッタが行い人間は関与しない**"
"Double-slit quantum eraser",2002,"Walborn SP; Terra Cunha MO; Padua S; Monken CH","Physics/Quantum eraser","各スリット前の λ/4 板を which-path マーカーとし、相方の偏光測定＋符合計数で干渉が回復","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","**No（誤用されているが実際は非支持）**","受動光学素子によるマーキングと基底選択","★★★★★","10.1103/PhysRevA.65.033818","https://doi.org/10.1103/PhysRevA.65.033818","Phys. Rev. A 65:033818。マーカーは λ/4 板という物理素子であり認知ではない"
"The past and the delayed-choice double-slit experiment",1978,"Wheeler JA","Physics/Foundations (proposal)","粒子が装置に入った後で干渉計構成を選ぶ delayed-choice 提案","Book chapter (theoretical)","N/A","N/A","N/A","N/A","No","N/A (書籍章)","Yes (Jacques 2007 等)","Yes","N/A","No (中立・しばしば誤用)","「粒子が入った時点では問い自体が未定義」","N/A","（DOIなし）","https://philpapers.org/rec/WHETPA","in A.R. Marlow (ed.), Mathematical Foundations of Quantum Theory, Academic Press, pp.9-48。Wheeler の participatory universe は意識論として広く誤読されている"
"Experimental Realization of Wheeler's Delayed-Choice Gedanken Experiment",2007,"Jacques V; Wu E; Grosshans F; Treussart F; Grangier P; Aspect A; Roch JF","Physics/Delayed choice","単一光子で delayed-choice をほぼ理想的に実現。結果は常に実現した配置の標準QM予測に一致","Physics experiment","確認できず","可視度の値は確認できず","N/A","N/A","No","Yes","Yes (Kaiser 2012, Manning 2015)","Yes","N/A","**No（反証側: 選択者は乱数発生器）**","標準量子力学","★★★★★","10.1126/science.1136303","https://doi.org/10.1126/science.1136303","Science 315(5814):966-968。選択は量子乱数発生器＋電気光学変調器が行い、人間はループ内にいない"
"Entanglement-Enabled Delayed-Choice Experiment",2012,"Kaiser F; Coudreau T; Milman P; Ostrowsky DB; Tanzilli S","Physics/Delayed choice","偏光もつれを用い、光子が二重スリット通過後に検出方式を変更しても測定過程が光子状態に影響しない","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","No (中立)","標準量子力学","★★★★★","10.1126/science.1226755","https://doi.org/10.1126/science.1226755","Science 338(6107):637-640。著者自身の誤解への注意喚起の逐語は本調査で未確認"
"Wheeler's delayed-choice gedanken experiment with a single atom",2015,"Manning AG; Khakimov RI; Dall RG; Truscott AG","Physics/Delayed choice","単一の極低温準安定He原子で delayed-choice を実現。測定前に波/粒子を帰属させることは無意味","Physics experiment","確認できず","確認できず","N/A","N/A","No","Yes","Yes","Yes","N/A","**No（反証側）**","Bohr 的相補性・標準量子力学","★★★★★","10.1038/nphys3343","https://doi.org/10.1038/nphys3343","Nature Physics 11:539-542。質量を持つ粒子での実現"
"Delayed-choice gedanken experiments and their realizations",2016,"Ma XS; Kofler J; Zeilinger A","Physics/Review","delayed-choice 実験の約100年史のレビュー。単一系の結果が粒子像/波動像で直観理解できるかを検討","Review (Rev. Mod. Phys.)","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","N/A","No (中立)","標準量子力学","★★★★★","10.1103/RevModPhys.88.015005","https://doi.org/10.1103/RevModPhys.88.015005","**依頼文の「2013年」は誤り。正しくは 2016, RMP 88:015005**（プレプリント arXiv:1407.2930）。本文中の誤解への注意喚起の逐語は未確認"
"Paradox in Wave-Particle Duality",2007,"Afshar SS; Flores E; McDonald KF; Knoesel E","Physics/Complementarity (contested)","波動性と粒子性を Bohr の相補性の限界を超えて同時決定したと主張","Physics experiment (contested)","確認できず","確認できず","N/A","N/A","No","Yes","No (独立追試による支持なし)","No","N/A","No（そもそも意識とは無関係な論点）","古典波動光学＋標準解釈で説明可能(Steuernagel 2007)","★☆☆☆☆","10.1007/s10701-006-9102-8","https://doi.org/10.1007/s10701-006-9102-8","Found. Phys. 37:295-305。主流は主張不成立と評価"
"Why the Afshar experiment does not refute complementarity",2005,"Kastner RE","Physics/Critique","Afshar は相補性を反証しない。which-way 用語法自体が誤導的","Critique (peer-reviewed)","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","N/A","No","—","★★★★☆","10.1016/j.shpsb.2005.04.006","https://doi.org/10.1016/j.shpsb.2005.04.006","Stud. Hist. Philos. Mod. Phys. 36(4):649-658"
"Afshar's Experiment Does Not Show a Violation of Complementarity",2007,"Steuernagel O","Physics/Critique","Afshar 実験は古典波動光学と標準解釈で説明でき、相補性の破れを示さない","Critique (peer-reviewed)","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","N/A","No","—","★★★★☆","10.1007/s10701-007-9153-5","https://doi.org/10.1007/s10701-007-9153-5","Found. Phys. 37:1370-1385。Afshar 側反論は DOI 10.1007/s10701-008-9234-0"
```

---

## 10. Phase 2 への申し送り

1. **最優先**: §8-2 の項目11–13（Ma et al. 2016 / Kaiser et al. 2012 の著者自身による注意喚起の逐語、および Kastner 2019・Qureshi 系の誤解反証査読論文の書誌確定）。これらが取れれば「典型的誤解の反証」が二次情報ではなく**査読済み一次文献**で裏づけられる。
2. **Kim et al. 2000 の図番号と D0 singles の記述**を原文で確認し、§4-1 の記述に図番号を補うこと。
3. 09章（Double_Slit_Consciousness = Radin et al.）との接続: 本レポートの §3-2 の枠組み（干渉を壊すのは $\langle m_B|m_A\rangle$ のみ）は、Radin らの「意識が二重スリット干渉に影響する」主張を評価する際の**物理的基準線**として使える。すなわち、意識効果が実在するなら、それは既知のどの物理チャネルにも属さない新たなデコヒーレンス源を意味し、Englert の $D^2+V^2\le1$ の枠内でどう位置づくかを説明する義務が肯定側にある。
4. 04章（Quantum_Mechanics_and_Observer）の R9 セクションは、本レポート §6 の対応表をそのまま骨格に使える。
