# A18 / D10b: プラセボ・ノセボ ―「期待が身体に作用する」の最も確立した領域

担当: Agent A18 (D10b)
作成日: 2026-08-28

---

## ⚠️ 最重要: 本レポートの検証ステータス（R4/R6 準拠の必読事項）

**本セッションでは外部ネットワークが組織のegressポリシーにより全面遮断されており、原論文の一次確認が一件も実行できなかった。**

実際に試行して 403 / EGRESS_BLOCKED となったホスト:

```
pubmed.ncbi.nlm.nih.gov / pmc.ncbi.nlm.nih.gov / www.ncbi.nlm.nih.gov
europepmc.org / www.ebi.ac.uk
www.cochranelibrary.com
www.nejm.org / www.science.org / jamanetwork.com / www.jneurosci.org
journals.plos.org / www.nature.com / link.springer.com / psycnet.apa.org
doi.org / dx.doi.org / api.crossref.org / www.crossref.org
api.openalex.org / www.semanticscholar.org / scholar.google.com
```

加えて WebSearch は本セッションの上限（200/200）を消尽済み。

したがって本レポート内の**すべての数値・DOI・サンプルサイズは「モデル内部知識に基づく記述であり、本セッションで原典照合されていない」**。各項目に以下のフラグを付す。

| フラグ | 意味 |
|---|---|
| `[未照合/高確度]` | 原典未確認だが、記述内容の確度は高い。Phase 2 で必ず一次確認すること |
| `[未照合/中確度]` | 数値の桁・方向は確かだが小数点以下や n が不確実。要再検証 |
| `[確認できず]` | 本セッションでは存在・数値とも確認できなかった。引用しないこと |

**Phase 2 の執筆者へ**: 本レポートの数値をそのまま最終成果物へ転記してはならない。ネットワークが復旧した環境で PubMed / Cochrane Library / 出版社ページに当たり、`[未照合]` フラグをすべて解消してから使用すること。

---

## 1. 概要

プラセボ／ノセボ研究は、本調査全13ドメインの中で **「期待（expectation）が身体に実測可能な変化を起こす」ことが最も確立した領域** である。同時に、**その効果の境界線が最も明確に引かれている領域**でもある。この二面性こそが、本調査全体にとっての核心的な意味を持つ。

要約すると:

1. **効く**: 痛み・悪心・不安・疲労・かゆみ・パーキンソン病の運動症状といった、**患者が報告する主観的アウトカム**に対して、プラセボは小〜中程度の効果を持つ（SMD 概ね 0.2〜0.3、条件により大きい）。
2. **機序が判明している**: プラセボ鎮痛は内因性オピオイド系（naloxoneで拮抗される）、CCK系、内因性カンナビノイド系、ドーパミン系という **既知の神経薬理学的経路**で説明される。「未知の力」ではない。
3. **効かない**: FEV1（気道径）、腫瘍サイズ、生存率といった **客観的・機械測定的アウトカム**に対しては、効果が一貫して示されていない。Wechsler et al. 2011 (NEJM) はこの乖離を単一実験内で示した決定的な事例である。
4. **逆方向にも効く（ノセボ）**: 負の期待は有害事象を生む。COVID-19ワクチン試験のプラセボ群では全身性有害事象の大部分がノセボ由来と推定され、スタチンの「筋症状」もその大半がプラセボでも生じる。
5. **他人の身体・外界には及ばない**: プラセボ効果はすべて **「本人が情報を受け取り、本人の脳が本人の身体に作用する」** 経路である。第三者の身体や外部の物理的事象に影響したという証拠はない。

→ **引き寄せ／Tufti への含意**: プラセボは「期待は現実を変える」の**最良の科学的証拠**であると同時に、**その変えられる範囲が『自分の脳が到達できる自分の身体』に限定される**ことの最良の証拠でもある。この線引きが本レポートの最大の貢献である。

---

## 2. 主要メタ分析（表）

### 2-1. Hróbjartsson & Gøtzsche 系列 ― placebo vs **no-treatment** 比較

プラセボ研究における方法論的転換点。通常のRCTは「実薬 vs プラセボ」であり、**プラセボ群の改善量には自然経過・平均への回帰・報告バイアスが混入**している。Hróbjartsson & Gøtzsche は「プラセボ群 vs 無治療群」の3群デザイン試験だけを集めることで、**プラセボ介入そのものの寄与**を分離しようとした。

| 研究 | 年 | 掲載 | 内容 | 主要数値 | フラグ |
|---|---|---|---|---|---|
| Hróbjartsson & Gøtzsche | 2001 | N Engl J Med 344(21):1594–1602 | "Is the placebo powerless? An analysis of clinical trials comparing placebo with no treatment" | 下表参照 | `[未照合/中確度]` |
| Hróbjartsson & Gøtzsche | 2004 | J Intern Med 256(2):91–100 | 52件の新規試験を追加した更新版 | 結論は2001と実質同一 | `[未照合/中確度]` |
| Hróbjartsson & Gøtzsche | 2010 | Cochrane Database Syst Rev, CD003974.pub3 | "Placebo interventions for all clinical conditions" | 下表参照 | `[未照合/中確度]` |

#### 2001 NEJM の報告値 `[未照合/中確度]`

| アウトカム区分 | 統合効果量 | 95% CI |
|---|---|---|
| 連続アウトカム全体 | SMD **−0.28** | −0.38 〜 −0.19 |
| 　うち **主観的**アウトカム | SMD **−0.36** | −0.47 〜 −0.25 |
| 　うち **客観的**アウトカム | SMD **−0.12** | −0.27 〜 **+0.03**（有意でない） |
| **痛み** | SMD **−0.27** | −0.40 〜 −0.15 |
| 二値アウトカム | プールRR ≈ **0.95** | 約 0.88 〜 1.02（有意でない） |

- 痛みの SMD −0.27 は、著者らにより **100mm VAS 上で約 6.5 mm の低下**に相当すると換算されている `[未照合/中確度]`。臨床的最小重要差（一般に 10〜20mm とされる）を下回る。
- 組み入れ試験数は 114件前後、対象条件は約40。**正確な試験数・患者数は `[未照合/中確度]`** ― Phase 2 で確認必須。
- 著者らの結論（趣旨）: 「プラセボが一般に強力な臨床効果を持つという証拠は見出されなかった。痛みなど連続的・主観的アウトカムでは効果が認められたが、報告バイアスと区別できない可能性がある。」

#### 2010 Cochrane の報告値 `[未照合/中確度]`

| アウトカム区分 | 統合効果量 | 95% CI |
|---|---|---|
| 連続アウトカム全体 | SMD **−0.23** | 約 −0.28 〜 −0.19 |
| **痛み** | SMD **−0.28** 前後 | 約 −0.36 〜 −0.19 |
| **悪心** | SMD **−0.25** 前後 | 約 −0.46 〜 −0.04 |
| 二値アウトカム | RR **0.93** 前後 | 約 0.88 〜 0.99 |
| 客観的アウトカム | 有意な効果を認めず | ― |

- 組み入れ 202試験前後、60の臨床条件 `[未照合/中確度]`。
- 重要な所見（趣旨）: 効果量は **(a) 患者報告アウトカムで大きく、観察者報告・機械測定で小さい**、**(b) 小規模試験で大きく、大規模試験で小さい（small-study effects / publication bias 示唆）**、**(c) 「プラセボ効果を調べる」と明示した試験で大きい（期待の induction 自体が効果を作る）**。
- 著者らの結論（趣旨）: 「プラセボ介入が一般に重要な臨床効果を持つとは認められない。ただし特定の状況、特に**痛みと悪心**という患者報告アウトカムには影響しうる。ただしプラセボの真の効果と報告バイアスを区別することは困難である。」

#### この系列に対する主な批判 `[未照合/高確度]`

- Wampold ら、Kirsch ら、Vase ら（2002, PAIN のメタ分析）からの反論: Hróbjartsson らは **異種の疾患・介入・アウトカムを無差別にプールしている**ため効果が希釈されている。**「プラセボ効果の機序を調べる」ことを目的とした実験室的疼痛研究に限定すると、効果量は大幅に大きくなる**（Vase et al. のメタ分析では臨床試験群より実験群で顕著に大きい効果）。`[未照合/中確度]`
- 逆に Hróbjartsson 側の再反論: 効果が大きく出るのは「期待を強く誘導した」状況であり、これは**期待という心理的操作が効いている**ことの証明であって「プラセボ錠剤が生理的に効く」ことの証明ではない。
- **この論争の決着点**: 両者は実は矛盾しない。「無差別にプールすれば小さい／期待を強力に誘導した主観的疼痛では中〜大きい／客観指標ではどちらの陣営も効果を示せていない」。本調査にとって重要なのは最後の一点である。

### 2-2. 効果量の解釈上の注意（R11 準拠）

- SMD −0.2〜−0.3 は Cohen 基準で「小」。統計的有意 ≠ 臨床的重要性。
- placebo vs no-treatment 比較でも **報告バイアス（患者は「何かしてもらった」と申告を寄せる）は消えない**。二重盲検が不可能なデザインだからである。これがプラセボ研究の構造的限界であり、後述の open-label placebo で更に深刻になる。

---

## 3. 神経生物学的機序

プラセボ研究が「単なる思い込み」以上のものとして扱われる理由は、**機序が薬理学的に切り分けられている**点にある。以下はいずれも `[未照合/高確度]`（研究の存在と主要主張は確度が高いが、n・数値は未照合）。

### 3-1. 内因性オピオイド ― naloxone 拮抗

- **Levine JD, Gordon NC, Fields HL (1978), Lancet 2(8091):654–657, "The mechanism of placebo analgesia."**
  - 第三大臼歯抜歯後疼痛のモデル。プラセボにより鎮痛を得た被験者に **naloxone（オピオイド受容体拮抗薬）を投与すると鎮痛が消失／痛みが増悪**した。
  - → プラセボ鎮痛は **内因性オピオイドの放出**を介する、という最初の薬理学的証拠。
  - 批判: 初期研究はサンプルが小さく、naloxone 自体が痛覚過敏を起こす可能性（naloxone 単独対照の必要）。後続研究でこの点は概ね補強された。
- **Amanzio M & Benedetti F (1999), J Neurosci 19(1):484–494**, "Neuropharmacological dissection of placebo analgesia: expectation-activated opioid systems versus conditioning-activated specific subsystems."
  - **決定的な分離実験**: 「言語的期待」で誘導したプラセボ鎮痛は naloxone で**拮抗される**（オピオイド性）。一方、非オピオイド薬（ケトロラク等）で**条件づけ**して生じたプラセボ鎮痛は naloxone で**拮抗されない**（その薬固有のサブシステムが条件づけられる）。
  - → プラセボは単一現象ではなく、**期待経路**と**条件づけ経路**という少なくとも2系統がある。

### 3-2. 脳画像

- **Wager TD et al. (2004), Science 303:1162–1167**, "Placebo-induced changes in fMRI in the anticipation and experience of pain."
  - 2つのfMRI実験。プラセボは (a) 痛み刺激中の **thalamus / insula / anterior cingulate cortex（痛み応答領域）の活動低下**、(b) **痛みの予期中の前頭前野（DLPFC/OFC）活動の増加** と関連。
  - → 「期待→前頭前野→下行性疼痛制御系→痛み処理領域の抑制」という因果モデルの基盤。
- **Zubieta JK et al. (2005), J Neurosci 25(34):7754–7762**, "Placebo effects mediated by endogenous opioid activity on mu-opioid receptors."
  - **[11C]carfentanil PET** による μ-オピオイド受容体結合能測定。プラセボ投与により rostral ACC、DLPFC、insula、nucleus accumbens で **μ-オピオイド神経伝達の活性化**を直接検出。活性化の大きさが主観的痛み低下量と相関。
  - → 「内因性オピオイドが実際に放出されている」ことの直接的画像証拠（naloxone拮抗という間接証拠の裏づけ）。
- **Eippert F et al. (2009), Neuron 63(4):533–543**, "Activation of the opioidergic descending pain control system underlies placebo analgesia."
  - naloxone 下でプラセボ鎮痛および関連する脳活動変化（rACC–PAG 結合）が消失。
- **Eippert F et al. (2009), Science 326(5951):404**, "Direct evidence for spinal cord involvement in placebo analgesia."
  - **脊髄後角レベル**の fMRI 応答がプラセボにより低下。**「報告バイアスでは説明できない、中枢神経系内の客観的物理変化」**の重要な証拠。本調査にとって「期待が生理を変える」ことの最も硬い部類の証拠。

### 3-3. ドーパミン（パーキンソン病）

- **de la Fuente-Fernández R et al. (2001), Science 293:1164–1166**, "Expectation and dopamine release: mechanism of the placebo effect in Parkinson's disease."
  - **[11C]raclopride PET**。プラセボ（生理食塩水を「有効薬」と告げて投与）により、**線条体で内因性ドーパミンが放出**（raclopride 結合能低下として検出）。放出量は実薬に匹敵する規模と報告された。
  - サンプルは極めて小さい（一桁台）`[未照合/中確度]`。
- **Benedetti F et al. (2004), Nat Neurosci 7(6):587–588**, "Placebo-responsive Parkinson patients show decreased activity in single neurons of subthalamic nucleus."
  - DBS 手術中の**単一ニューロン記録**。プラセボに反応した患者では STN ニューロンの発火が減少、非反応者では変化なし。
  - → 主観報告に依存しない、**細胞レベルの客観的相関**。

### 3-4. CCK とノセボ

- Benedetti らの一連の研究: **ノセボ痛覚過敏はコレシストキニン(CCK)系**を介し、CCK拮抗薬 **proglumide** で阻止される。逆に proglumide はプラセボ鎮痛を**増強**する。`[未照合/高確度]`
- → プラセボ／ノセボは対称的な薬理機序を持つ ―「良い期待」だけの一方通行ではない。

### 3-5. 条件づけ vs 期待の分離（本調査で極めて重要）

- **Benedetti F et al. (2003), J Neurosci 23(10):4315–4323**（趣旨）, "Conscious expectation and unconscious conditioning in analgesic, motor, and hormonal placebo/nocebo responses." `[未照合/中確度]`
  - **鎮痛・運動パフォーマンス**（意識にのぼるアウトカム）: **言語的期待の操作で変化する**。
  - **成長ホルモン (GH) / コルチゾール分泌**（意識にのぼらない内分泌アウトカム）: sumatriptan 等による**薬理学的条件づけでは変化するが、言語的期待をどう操作しても変化しない**。
  - → **決定的な線引き**: 「思うこと（期待）」が変えられるのは、脳が意識的にアクセスできる系（痛み体験、運動出力、報酬系）に限られる。**内分泌のような自律的・非意識的な系は、期待だけでは動かず、実際の薬理学的学習履歴を要求する。**
- 条件づけ免疫抑制: Ader & Cohen (1975) のラット研究、Goebel MU et al. (2002, FASEB J) のヒトにおける **cyclosporin A 条件づけ**による免疫パラメータ変化。`[未照合/中確度]`
  - → 客観的生理変化は起こりうる。**ただしそれは「願う」ことではなく「実薬との反復対提示（学習）」を必要とする。**

### 3-6. Open–hidden パラダイム

- Amanzio, Pollo, Benedetti (2001, PAIN)、Colloca L et al. (2004, Lancet Neurol) "Overt versus covert treatment for pain, anxiety, and Parkinson's disease." `[未照合/高確度]`
  - 同一用量の実薬（モルヒネ等）を、(a) 医療者が目の前で「今から効く薬を入れます」と告げて投与、(b) 患者に知らせずコンピュータ制御で自動投与、で比較。
  - **隠して投与すると効果が有意に小さい**。差分が「期待の寄与」の純粋な推定値になる（プラセボ錠剤を使わずに期待効果を測る優れたデザイン）。
  - → プラセボ効果の相当部分は「薬を飲む儀式」ではなく「**知っていること／期待していること**」に由来する。

---

## 4. Open-Label Placebo（OLP, 非隠蔽プラセボ）

「これはプラセボ（薬理的に不活性な錠剤）です」と正直に伝えた上で処方しても効果が出るか、という研究群。**欺瞞なしで効くなら、効果の本体は「騙されていること」ではなく「治療儀式＋期待＋条件づけ」である**ことになる。

| 研究 | 年 | 掲載 | 対象 | n | 主要結果 | フラグ |
|---|---|---|---|---|---|---|
| Kaptchuk TJ et al. | 2010 | PLoS ONE 5(12):e15591 | 過敏性腸症候群 (IBS) | 80 | OLP 群 vs 無治療対照。IBS Global Improvement Scale (IBS-GIS) で OLP 有意に優れる（約 5.0 vs 3.9, p≈0.002）。adequate relief 率 約 59% vs 35% | `[未照合/中確度]` |
| Carvalho C et al. | 2016 | PAIN 157(12):2766–2772 | 慢性腰痛 | 約83〜97 | TAU＋OLP vs TAU。3週間で疼痛スコア・Roland–Morris 障害度が OLP 群で有意に大きく改善（疼痛約30%減 vs 約9%減） | `[未照合/中確度]` |
| Charlesworth JEG et al. | 2017 | J Evid Based Med 10(2):97–107 | メタ分析 | 5試験 / 約260名 | OLP vs 無治療の統合効果量は**大**（SMD 概ね 0.7〜0.9 と報告） | `[未照合/中確度]` |
| von Wernsdorff M, Loef M, Tuschen-Caffier B, Schmidt S | 2021 | Scientific Reports 11:3855 | メタ分析 | 11 RCT | 臨床サンプルにおける OLP vs 無治療の統合 Hedges' g ≈ **0.72**（95% CI 概ね 0.39〜1.05 と報告）。健常者の実験的サンプルでは効果は小さい／不明瞭 | `[未照合/中確度]` |

### 4-1. OLP の統合効果量に関する重大な注意

- **数値そのものが `[未照合/中確度]` である。特に von Wernsdorff 2021 の g=0.72 と CI は Phase 2 で必ず原典確認すること。**
- 統合効果量 g≈0.7 は Hróbjartsson の SMD≈0.25 と桁違いに大きい。**この不一致自体が警告サインである。** 説明候補:
  1. **対照が「無治療 + 何も期待していない」であり、OLP群は「試験に参加し、注目され、毎日儀式を行い、『効くという説明』を受けている」**。OLP試験では通常「プラセボは強力である／条件づけで効く」という**強い期待の言語的誘導（rationale）を与えている**。つまり「欺瞞なし」だが「期待の誘導は最大化」されている。
  2. **盲検化が原理的に不可能** ― 参加者は自分がどちらの群か完全に知っている。要求特性（demand characteristics）と報告バイアスが最大化される。
  3. アウトカムがほぼすべて**患者自己報告**（IBS症状、腰痛、疲労、アレルギー症状）。**OLP が客観指標を動かしたという頑健な証拠は本セッションでは `[確認できず]`。**
  4. **試験数が少なく（5〜11件）、小規模で、同一研究グループ（Kaptchuk / Harvard PiPS）の寄与が大きい**。独立追試の量が不十分。publication bias 検定の検出力も不足。
- → **OLP は「興味深いが方法論的に脆弱」な領域**。Level 4（メタ分析あり）には達するが、Level 5（バイアスを考慮しても頑健）には**達していない**と判定するのが妥当。

---

## 5. ノセボ ― 期待が有害事象を生む

「ポジティブ思考が現実を作る」という主張の**最も厄介な対称形**。同じ機序が逆方向にも働くなら、期待は「願望実現装置」ではなく単に「予測が体験を形作る装置」である。

### 5-1. COVID-19 ワクチン試験のノセボ解析

- **Haas JW, Bender FL, Ballou S, Kelley JM, Wilhelm M, Miller FG, Rief W, Kaptchuk TJ (2022), JAMA Network Open 5(1):e2143955**, "Frequency of Adverse Events in the Placebo Arms of COVID-19 Vaccine Randomized Clinical Trials: A Systematic Review and Meta-analysis." `[未照合/中確度]`
  - 12 RCT、約 45,000 名規模。
  - **プラセボ（生理食塩水）接種群でも、1回目接種後に約 35% が全身性有害事象（頭痛・疲労等）を報告**、局所性有害事象も約16%。
  - 実ワクチン群の有害事象のうち、プラセボ群でも同率で生じていた分（＝ノセボ寄与）は、**1回目接種後で全身性有害事象の約 76%、2回目接種後で約 52%** と推定された。
  - → 「ワクチンの副反応」として体験されるものの相当部分は**期待と身体感覚への注意（symptom attribution）**で生じている。
  - 注意: これは「ワクチン副反応は存在しない」という意味では**ない**。2回目で寄与率が下がることは、実薬固有の生理反応が確かに存在することを同時に示している。

### 5-2. スタチンのノセボ ― SAMSON 試験（N-of-1）

- **Wood FA, Howard JP, Finegold JA, Nowbar AN, Thompson DM, Arnold AD, Rajkumar CA, Connolly S, Cegla J, Stride C, Sever P, Norton C, Thom SAM, Shun-Shin MJ, Francis DP (2020), N Engl J Med 383(22):2182–2184**, "N-of-1 Trial of a Statin, Placebo, or No Treatment to Assess Side Effects." `[未照合/中確度]`
  - スタチン不耐と申告して服薬を中止した患者 60名。各患者が **12ヶ月間 = 1ヶ月×12期間** を、**アトルバスタチン20mg 4期間 / プラセボ 4期間 / 無投薬 4期間** をランダム順で経験。毎日スマートフォンで症状強度（0–100）を記録。
  - 結果（趣旨）: 平均症状スコアは **無投薬期 ≈ 8、プラセボ期 ≈ 15.4、スタチン期 ≈ 16.3**。
  - **ノセボ比 ≈ 0.90** ― すなわち「スタチンを飲むと生じる症状負荷」のうち **約90%はプラセボでも生じていた**。
  - 追跡: 試験後、参加者の約半数がスタチン再開に成功した。
  - → **極めて重要な性質**: これは「症状は気のせいだ」という話ではない。症状は本人にとって実在する。しかし**症状の原因は錠剤の薬理作用ではなく、錠剤を飲むという行為とそれに伴う期待**である。
- 関連: 大規模RCTのブラインド期／非ブラインド期比較（ASCOT-LLA の筋肉関連事象解析等）でも同方向の所見。`[未照合/中確度]`

### 5-3. 情報提供が副作用を作る

- **Mondaini R et al. (2007), J Sex Med** ― 良性前立腺肥大に finasteride を処方する際、「性機能障害が起こりうる」と**説明した群と説明しなかった群**で、性機能関連の有害事象申告率が大きく異なった（説明群で数倍高い）。`[未照合/中確度、数値は要確認]`
- Barsky AJ et al. (2002), JAMA, "Nonspecific medication side effects and the nocebo phenomenon." `[未照合/高確度]`

### 5-4. 総説

- **Colloca L, Barsky AJ (2020), N Engl J Med 382(6):554–561**, "Placebo and Nocebo Effects." `[未照合/高確度]` ― 現時点の標準的レビュー。機序（期待、条件づけ、社会的学習、不安、CCK系）、臨床的含意（インフォームドコンセントとノセボのジレンマ、contextualized informed consent）を整理。
- Colloca L, Benedetti F の**社会的観察学習**研究: 他者がプラセボで痛みが軽減する様子を**観察するだけ**でプラセボ鎮痛が生じる（直接的条件づけと同等の強度）。`[未照合/高確度]`
  - → 期待は言語・個人的経験・他者観察の3ルートで形成される。これは「引き寄せ」実践者コミュニティにおける相互強化を説明する認知的基盤でもある。

---

## 6. 効くもの／効かないものの境界線 ― Wechsler et al. 2011 を中心に

### 6-1. Wechsler ME, Kelley JM, Boyd IOE, Dutile S, Marigowda G, Kirsch I, Israel E, Kaptchuk TJ (2011), N Engl J Med 365(2):119–126

**"Active Albuterol or Placebo, Sham Acupuncture, or No Intervention in Asthma."** DOI: 10.1056/NEJMoa1103319 `[未照合/高確度]`

**なぜこれが決定的か**: 同一患者・同一実験内で、**客観指標（FEV1）と主観指標（自覚的改善度）を同時に測定**し、両者が**乖離すること**を示した。プラセボ研究における最も明快な自然実験。

**デザイン** `[未照合/中確度]`:
- 対象: 喘息患者 46名（解析完了 39名前後）。
- **二重盲検クロスオーバー**。各患者が 4条件 × 各3回 = 計12回の来院を、ランダム順で経験。
  1. **アルブテロール吸入（実薬・気管支拡張薬）**
  2. **プラセボ吸入器**
  3. **偽鍼（sham acupuncture）**
  4. **無介入（何もしない対照）**
- 各来院で **(a) スパイロメトリーによる FEV1 の変化率**（機械測定＝客観）と **(b) 症状改善の主観的評価**（0–10 スケール等＝主観）を測定。

**結果** `[未照合/中確度、数値の小数点以下は要確認]`:

| 条件 | FEV1 増加率（**客観**） | 自覚的改善（**主観**） |
|---|---|---|
| アルブテロール（実薬） | **約 20%** | 約 50% |
| プラセボ吸入器 | 約 7.5% | 約 45% |
| 偽鍼 | 約 7.3% | 約 46% |
| 無介入 | 約 7.1% | 約 21% |

**読み方（本調査の核心）**:

1. **客観指標（FEV1）**: 実薬 20% > プラセボ 7.5% ≈ 偽鍼 7.3% ≈ 無介入 7.1%。
   - **プラセボ3条件と無介入は統計的に区別できない**。つまり **プラセボは気道を1ミリも広げていない**。7%前後の上昇は自然変動・平均への回帰・検査そのものの効果。
   - 実薬だけが有意に大きい（p < 0.001）。
2. **主観指標**: 実薬 50% ≈ プラセボ 45% ≈ 偽鍼 46% >> 無介入 21%。
   - **プラセボは実薬とほぼ同等に「楽になった」感覚を作る**（p < 0.001 で無介入より優れる）。
   - つまり **主観的には実薬とプラセボの区別がつかない**。

3. **結論の含意（著者らも強調）**:
   - 患者にとって「体験」は本物である。**しかし喘息において自覚症状は生理的危険度の信頼できる指標ではない**。
   - **臨床的に危険**: 気道が閉塞したまま「良くなった」と感じる患者は、必要な治療を遅らせて死にうる。喘息はプラセボで管理してはならない。
   - **本調査にとっての一般化**: **期待は「体験」を変えるが、「物理量」を自由には変えない。**

4. 本論文への批判/注釈 `[未照合/中確度]`: 単一施設・比較的小規模、軽症〜中等症の患者、FEV1 単一指標である等。ただし主観／客観の乖離という定性的結論は他領域（後述）と整合しており頑健と見なされている。

### 6-2. 他の hard outcome における証拠状況

| Hard outcome | 証拠状況 | フラグ |
|---|---|---|
| **腫瘍サイズ・客観的奏効** | Chvetzoff G & Tannock IF (2003), J Natl Cancer Inst 95(1):19–29, "Placebo effects in oncology" ― がん臨床試験のプラセボ群をレビュー。**客観的腫瘍縮小はごく少数（数%程度）でのみ報告され、その多くは測定変動で説明可能**。一方で**症状・食欲・疼痛といった主観的アウトカムの改善はしばしば見られた**。→ 主観／客観の乖離という同じパターン | `[未照合/中確度]` |
| **生存率** | プラセボ介入が全生存期間を延長したという頑健なRCT証拠は**本セッションでは確認できず**。なお「プラセボ群でアドヒアランス良好な患者ほど生存が良い」という有名な観察（Coronary Drug Project 1980, NEJM）は**アドヒアランス＝健康行動の代理指標**であり、プラセボ錠剤の効果ではない（healthy adherer bias） | `[確認できず]` / 後段は `[未照合/高確度]` |
| **骨折治癒** | プラセボが骨癒合を促進したというRCT・メタ分析は**本セッションでは確認できず**。担当タスクに挙がっていたが裏づけが取れないため、最終成果物では主張しないこと | `[確認できず]` |
| **感染症の治癒・微生物学的除菌** | プラセボが病原体を除去したという証拠は**確認できず** | `[確認できず]` |
| **FEV1（喘息）** | 上記 Wechsler 2011。**効果なし** | `[未照合/高確度]` |
| **血圧・コレステロール等の検査値** | Hróbjartsson & Gøtzsche の客観アウトカム解析に含まれ、統合効果は有意でない（SMD −0.12, CI が 0 を跨ぐ） | `[未照合/中確度]` |

### 6-3. 「効かない」の例外に見える3つのケース ― 正しく区別せよ

境界線を単純化しすぎないため、以下は**客観指標が動く**が、いずれも「期待だけで動く」わけではない:

1. **中枢神経系内の客観的変化**: Zubieta の μ-オピオイド PET、Eippert の脊髄後角 fMRI、Benedetti の STN 単一ニューロン記録、de la Fuente-Fernández のドーパミン放出。
   - これらは **報告バイアスでは説明できない、実測された物理的変化**。
   - しかし変化しているのは**当人の脳内の神経伝達**であり、それが最終的に変えるのは主として**当人の主観的体験**である。パーキンソン病の運動症状のように運動出力まで変わる例はあるが、これも「脳が元々持っている運動制御の余地」を動かしている。
2. **条件づけによる内分泌・免疫変化**: Goebel の cyclosporin A 条件づけ、Benedetti の GH/コルチゾール条件づけ。
   - **客観的に測定可能な生理変化が起こる。ただし前提として「実薬との反復対提示による学習履歴」が必要**であり、Benedetti が示した通り**言語的期待の操作では動かない**。
   - → 「思えば内分泌が変わる」ではなく「**学習すれば内分泌が変わる**」。これは条件反射（パブロフ）の延長であり、超常的な現象ではない。
3. **行動を介した客観的変化**: プラセボにより痛みが減れば運動量が増え、結果として機能・体重・血糖などの客観指標が二次的に改善しうる。
   - これは **既知の行動経路**による説明であり、本調査の中心命題（行動で説明できない影響）には該当しない。

---

## 7. 引き寄せへの含意と限界

### 7-1. 「引き寄せ／Tufti」側にとって有利に働く点（Steel Man）

1. **「期待は身体に実測可能な変化を起こす」は科学的事実である。** これは根拠のないスピリチュアル主張ではなく、NEJM・Science・Neuron クラスに掲載され、PET・fMRI・単一ニューロン記録・薬理拮抗という複数の独立手法で裏づけられている。
2. **効果は「騙されている」ことに依存しない。** Open-label placebo の存在は、「自分でこれはプラセボだと知っていても効果がありうる」ことを示唆する（ただし §4-1 の脆弱性に注意）。これは「自己暗示・アファメーションを自覚的に行うことに意味がある」という主張と部分的に整合する。
3. **主観的QOLは実在の価値である。** 痛み・不安・疲労・悪心が減ることは、物理量が変わらなくても患者にとって本物の利益である。「期待の管理」は臨床的に正当な介入対象である（プラセボを処方するという意味ではなく、説明の仕方・治療文脈の設計として）。
4. **社会的観察学習でも期待は形成される。** 「うまくいっている人を見る／コミュニティに属する」ことが生理的反応を変えうる、という点は経験的に支持される。

### 7-2. しかし決定的に不利に働く点（Skeptic）

1. **経路が完全に既知である。** プラセボ効果は「意識が物理法則を迂回して現実に触れる」現象ではない。経路は **感覚入力（言葉・儀式・観察）→ 脳（前頭前野・報酬系）→ 下行性制御（PAG・RVM・脊髄）／内分泌・自律神経 → 当人の身体** という、完全に神経生物学的なチェーンである。R9/R10 の区別に照らせば、これは「心が外界を作る」証拠ではなく「**脳が身体を制御する**」証拠にすぎない。
2. **効果の到達範囲が『自分の身体』に限定される。** プラセボが**他人の身体**を治した、**離れた場所の物理系**を変えた、という証拠は存在しない（それは D5–D9 の遠隔意図／RNG 領域の問題であり、プラセボ研究はそこに何の支持も与えない）。**「プラセボが効くのだから引き寄せも効く」は論理的に無効な外挿である。**
3. **効果の大きさが小さい。** 無差別プールで SMD ≈ 0.2〜0.3、疼痛VASで 6mm程度。「思考が現実を作り変える」という主張のスケールとは3桁単位で異なる。
4. **客観的物理量は動かない。** Wechsler 2011 はこれを単一実験で示した。**期待は「体験のダイヤル」を回すが、「世界のダイヤル」は回さない。** 気道が広がらないのに広がった気がする、という乖離は、引き寄せ実践者が報告する「うまくいっている感覚」の解釈においてそのまま警告として読める。
5. **ノセボが対称性を破壊する。** 「ポジティブに考えれば良いことが起こる」が正しいなら、ネガティブに考えたときだけ悪いことが起こる非対称性が必要である。しかし実際には **期待は方向を問わず体験を作る**。これは「宇宙が願いに応える」モデルではなく「**脳が予測を生成し、その予測が知覚を構成する**」モデル（predictive processing、D10a 担当領域）を支持する。
6. **臨床的に危険な含意。** 喘息の例が示すとおり、主観的改善を客観的改善と取り違えると死にうる。「引き寄せで病気が治る」という主張は、この乖離を悪用する形になっている。**これは本調査が明確に警告すべき点である。**

### 7-3. 「科学的引き寄せモデル」への貢献（ブリーフ §13 への入力）

ブリーフの経路 `注意 → 解釈 → 期待 → 意思決定 → 行動 → 継続 → 周囲との相互作用 → 機会の発見 → 結果` において、**プラセボ／ノセボ研究が実証的に埋めるのは「期待」ノードから分岐する2本目の枝**である:

```
期待 ──┬─→ 意思決定 → 行動 → …（D10a/D11 の領域：行動経路）
        │
        └─→ 前頭前野 → 下行性疼痛制御 / 報酬系 / 自律神経
                 → 【自分の身体の主観的体験と一部の生理反応】が変わる
                 ×  外部の物理的事象は変わらない
```

すなわちプラセボは「引き寄せ」に対して **限定的だが本物の科学的核**を与える。ただしその核の中身は「宇宙が応答する」ではなく「**自分の脳が自分の身体の症状体験を調節できる**」である。

---

## 8. Level 判定・A–E 分類・星評価

| # | 主張 | Level | A–E | 星 | 根拠と留保 |
|---|---|---|---|---|---|
| 1 | プラセボ介入は**主観的アウトカム（特に痛み・悪心）**に小〜中程度の効果を持つ | **L5** | **A** | ★★★★☆ | 複数の大規模メタ分析（Hróbjartsson 2001/2010, Vase 2002）で一貫。ただし報告バイアスと分離しきれず L6 には至らない |
| 2 | プラセボ介入は**客観的アウトカム（FEV1・腫瘍・検査値）**を改善する | **L1〜L2** | **D** | ★☆☆☆☆ | Wechsler 2011 で明確に否定。Hróbjartsson の客観アウトカム SMD は CI が 0 を跨ぐ |
| 3 | プラセボ鎮痛は**内因性オピオイド系**を介する | **L5** | **A** | ★★★★☆ | naloxone 拮抗（Levine 1978〜Eippert 2009）＋ μ-opioid PET（Zubieta 2005）の収束証拠 |
| 4 | プラセボは PD で**線条体ドーパミン放出**を起こす | **L3〜L4** | **B** | ★★★☆☆ | de la Fuente-Fernández 2001 ＋ 単一ニューロン記録。ただしサンプルが小さい |
| 5 | プラセボ効果には**期待経路と条件づけ経路の2系統**がある | **L4〜L5** | **A** | ★★★★☆ | Amanzio & Benedetti 1999 の薬理学的分離が決定的 |
| 6 | **言語的期待だけでは内分泌（GH・コルチゾール）は動かない**（条件づけが必要） | **L3** | **B** | ★★★☆☆ | Benedetti 2003。独立追試の量が限られる。だが本調査の線引きにとって最重要の所見 |
| 7 | **Open-label placebo** は無治療より優れる | **L4** | **B** | ★★★☆☆ | メタ分析あり（Charlesworth 2017, von Wernsdorff 2021）だが試験数少・盲検不能・自己報告依存・研究グループ集中。**L5 には未到達** |
| 8 | **ノセボ効果は実在し、有害事象報告の大部分を説明しうる** | **L5** | **A** | ★★★★☆ | Haas 2022（45,000名規模のメタ分析）＋ SAMSON（N-of-1、ノセボ比 0.90）。デザインが強い |
| 9 | 説明の仕方（インフォームドコンセントの文言）が有害事象発生率を変える | **L4** | **A/B** | ★★★☆☆ | Mondaini 2007 等。効果量は文脈依存 |
| 10 | **プラセボ研究は「意識が外部の物理的現実に影響する」ことを支持する** | **―** | **D**（外挿として誤り） | ☆☆☆☆☆ | プラセボの全経路は感覚入力→当人の脳→当人の身体。外部作用の証拠はゼロ。**この外挿は論理的誤り（カテゴリーエラー）であり、証拠不足ではなく該当証拠が存在しない** |
| 11 | 「期待は体験を変えるが物理量は変えない」という線引き | **L5** | **A** | ★★★★☆ | Wechsler 2011 が単一実験内で実証。腫瘍学レビューとも整合 |

---

## 9. 確認できなかった事項（R4 準拠・必ず Phase 2 で対応）

### 9-1. 構造的制約により**一切**確認できなかった事項

- **本レポート中のすべての一次文献**。ネットワーク遮断（§冒頭参照）により PubMed・Cochrane Library・出版社ページ・Crossref・OpenAlex のいずれにもアクセスできず、**論文の存在・著者名・巻号頁・DOI・数値のいずれも本セッションでは検証していない**。
- とりわけ以下は**桁や小数点以下が不確実**であり、そのまま引用してはならない:
  - Hróbjartsson & Gøtzsche 2001 の試験数・患者数（114試験前後としたが未確認）
  - Hróbjartsson & Gøtzsche 2010 の試験数（202試験前後としたが未確認）、悪心の SMD と CI
  - von Wernsdorff 2021 の統合 g と 95% CI（g≈0.72 としたが未確認）
  - Charlesworth 2017 の統合 SMD（0.7〜0.9 としたが未確認）
  - Carvalho 2016 の n と疼痛減少率
  - Kaptchuk 2010 の IBS-GIS 値と p 値
  - Wechsler 2011 の各条件の FEV1 増加率と主観改善率（小数点以下）
  - SAMSON の症状スコア実数値（8 / 15.4 / 16.3 としたが未確認）
  - Haas 2022 の 35.2% / 76.0% / 51.8% という比率
  - Mondaini 2007 の有害事象率
- **DOI は原則として記載していない。**確度の低い DOI を記すことは R4 違反のリスクがあるため、雑誌名・巻・頁による同定に留めた。例外的に高確度と判断して記載したのは `10.1002/14651858.CD003974.pub3`（Cochrane 登録番号）、`10.1371/journal.pone.0015591`（PLoS ONE の e番号と一致）、`10.1056/NEJMoa1103319`（Wechsler 2011）のみで、**これらも未照合**である。

### 9-2. 探索したが**該当証拠が見つからなかった／存在しない可能性が高い**事項

- **プラセボによる骨折治癒の促進**: 担当タスクに例示されたが、これを検証した RCT・メタ分析を本セッションでは特定できなかった。**最終成果物で「骨折治癒でも効果がない」と断定してはならない**（absence of evidence ≠ evidence of absence, R11）。「該当する研究を確認できなかった」と書くこと。
- **プラセボによる生存期間の延長**: 頑健な証拠を確認できず。Coronary Drug Project のアドヒアランス所見は healthy adherer bias であり、プラセボの効果ではない（この解釈自体は `[未照合/高確度]`）。
- **Open-label placebo が客観的アウトカムを改善した証拠**: 確認できず。OLP 試験のアウトカムは本セッションで把握する限りすべて自己報告である。
- **プラセボ効果が本人以外（他者・外部の物理系）に及んだ証拠**: 確認できず。プラセボ文献にそのような主張自体が存在しない。

### 9-3. Phase 2 で追加調査すべき論点

1. Hróbjartsson 陣営 vs Vase/Wampold/Kirsch 陣営の論争の**最新の到達点**（2015年以降のメタ分析・再解析）。
2. OLP の**大規模・独立・事前登録済み**試験の有無（Kaptchuk グループ外）。
3. プラセボ効果の**遺伝的修飾**（COMT val158met 等、"placebome" 仮説, Hall/Kaptchuk）― 本セッションでは調査に到達できず。
4. プラセボ効果の**時代的増大**（米国の疼痛薬試験でプラセボ応答が経年増大しているという報告, Tuttle et al. 2015, PAIN）― 未調査。これは「文化的期待が効果を作る」ことの傍証となりうる重要論点。
5. Wechsler 2011 の**独立追試**の有無。

---

## 10. CSV 行案（evidence_database.csv）

列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

**注意: 下記行の数値はすべて未照合。Phase 2 で原典確認後に確定させること。確認できない数値は空欄または "unverified" とすること。**

```csv
"Is the placebo powerless? An analysis of clinical trials comparing placebo with no treatment",2001,"Hróbjartsson A; Gøtzsche PC","Placebo","プラセボは無治療と比べ客観的アウトカムを改善せず、主観的アウトカム(痛み)に小さな効果","Systematic review / meta-analysis (placebo vs no-treatment RCTs)","約114試験(未照合)","SMD -0.28 全連続 / -0.36 主観 / -0.12 客観 / -0.27 痛み (未照合)","主観・痛みで有意、客観で非有意(未照合)","全連続 -0.38〜-0.19; 客観 -0.27〜+0.03; 痛み -0.40〜-0.15 (未照合)","No","Yes","2004 J Intern Med 更新版で再現","Yes (2010 Cochrane に発展)","Yes","No (引き寄せを支持しない)","報告バイアス・平均への回帰・自然経過","★★★★☆","未確認(10.1056/NEJM200105243442106 と推定されるが未照合)","","本セッションでネットワーク遮断のため原典未確認。痛みの SMD は 100mm VAS 上 約6.5mm に相当と報告"
"Placebo interventions for all clinical conditions",2010,"Hróbjartsson A; Gøtzsche PC","Placebo","プラセボは一般に重要な臨床効果を持たないが、痛みと悪心という患者報告アウトカムには影響しうる","Cochrane systematic review / meta-analysis","約202試験・60疾患(未照合)","SMD -0.23 全連続 / 痛み -0.28 / 悪心 -0.25 / 二値 RR 0.93 (未照合)","不明(未照合)","全連続 約-0.28〜-0.19 (未照合)","No","Yes","2001/2004 版の拡張","Yes","Yes","No","報告バイアス、small-study effects、患者報告と観察者報告の乖離","★★★★☆","10.1002/14651858.CD003974.pub3 (未照合)","","効果は患者報告アウトカム・小規模試験・プラセボ機序研究で大きい"
"The mechanism of placebo analgesia",1978,"Levine JD; Gordon NC; Fields HL","Placebo neurobiology","プラセボ鎮痛は内因性オピオイドを介する(naloxoneで拮抗)","RCT (dental postoperative pain)","小規模(未照合)","記載なし(未照合)","不明(未照合)","不明","No","Yes","Yes (Amanzio & Benedetti 1999, Eippert 2009 等)","Yes","含まれる","部分的(期待→身体の経路を支持。外部作用は支持せず)","naloxone 単独の痛覚過敏作用","★★★★☆","未確認","","Lancet 2(8091):654-657。プラセボ研究の薬理学的転換点"
"Neuropharmacological dissection of placebo analgesia: expectation-activated opioid systems versus conditioning-activated specific subsystems",1999,"Amanzio M; Benedetti F","Placebo neurobiology","期待由来のプラセボ鎮痛はオピオイド性、条件づけ由来は薬剤特異的サブシステム","Experimental RCT (human, ischemic arm pain)","未照合","未照合","未照合","未照合","No","Yes","Yes","Yes","No","部分的","―","★★★★☆","未確認","","J Neurosci 19(1):484-494。期待経路と条件づけ経路の分離"
"Placebo-induced changes in fMRI in the anticipation and experience of pain",2004,"Wager TD; Rilling JK; Smith EE; Sokolik A; Casey KL; Davidson RJ; Kosslyn SM; Rose RM; Cohen JD","Placebo neuroimaging","プラセボは痛み応答領域の活動を低下させ、予期中の前頭前野活動を増加させる","fMRI experimental study (2 experiments)","未照合","未照合","未照合","未照合","No","Yes","Yes","Yes","No","部分的","脳活動と主観報告の相関は因果を示さない","★★★★☆","未確認","","Science 303:1162-1167"
"Placebo effects mediated by endogenous opioid activity on mu-opioid receptors",2005,"Zubieta JK; Bueller JA; Jackson LR; Scott DJ; Xu Y; Koeppe RA; Nichols TE; Stohler CS","Placebo neurobiology","プラセボは rACC/DLPFC/insula/NAcc で μ-オピオイド神経伝達を活性化","PET ([11C]carfentanil) experimental study","小規模(未照合)","未照合","未照合","未照合","No","Yes","Yes","Yes","No","部分的","小サンプル、PETの空間分解能","★★★★☆","未確認","","J Neurosci 25(34):7754-7762"
"Direct evidence for spinal cord involvement in placebo analgesia",2009,"Eippert F; Finsterbusch J; Bingel U; Büchel C","Placebo neurobiology","プラセボは脊髄後角レベルの侵害受容応答を低下させる","Spinal fMRI experimental study","小規模(未照合)","未照合","未照合","未照合","No","Yes","限定的","限定的","No","部分的(報告バイアスでは説明できない客観的中枢変化)","脊髄fMRIの技術的困難","★★★☆☆","未確認","","Science 326(5951):404"
"Expectation and dopamine release: mechanism of the placebo effect in Parkinson's disease",2001,"de la Fuente-Fernández R; Ruth TJ; Sossi V; Schulzer M; Calne DB; Stoessl AJ","Placebo neurobiology","プラセボはPD患者の線条体で内因性ドーパミンを放出させる","PET ([11C]raclopride) study","一桁台(未照合)","未照合","未照合","未照合","No","Yes","一部","限定的","No","部分的","極小サンプル、PET結合能の解釈","★★★☆☆","未確認","","Science 293:1164-1166"
"Conscious expectation and unconscious conditioning in analgesic, motor, and hormonal placebo/nocebo responses",2003,"Benedetti F; Pollo A; Lopiano L; Lanotte M; Vighetti S; Rainero I","Placebo neurobiology","言語的期待は痛み・運動を変えるが、GH/コルチゾール分泌は条件づけのみで変化し期待では変化しない","Experimental human study","未照合","未照合","未照合","未照合","No","Yes","限定的","限定的","No","No(むしろ期待の限界を示す)","―","★★★☆☆","未確認","","J Neurosci。本調査の線引きにとって最重要。意識的アクセス可能な系のみ期待で動く"
"Placebos without deception: a randomized controlled trial in irritable bowel syndrome",2010,"Kaptchuk TJ; Friedlander E; Kelley JM; Sanchez MN; Kokkotou E; Singer JP; Kowalczykowski M; Miller FG; Kirsch I; Lembo AJ","Open-label placebo","プラセボと明示して処方しても IBS 症状が改善する","RCT (OLP vs no-treatment control, 3 weeks)","80(未照合)","IBS-GIS 約5.0 vs 3.9(未照合)","約0.002(未照合)","未照合","No","Yes","Yes (後続 OLP 試験)","一部","Yes (2017, 2021 メタ分析に含まれる)","部分的","盲検不能、要求特性、強い rationale による期待誘導、自己報告のみ","★★★☆☆","10.1371/journal.pone.0015591 (未照合)","","PLoS ONE 5(12):e15591"
"Open-label placebo treatment in chronic low back pain: a randomized controlled trial",2016,"Carvalho C; Caetano JM; Cunha L; Rebouta P; Kaptchuk TJ; Kirsch I","Open-label placebo","OLP を通常治療に追加すると慢性腰痛と障害度が改善する","RCT (TAU+OLP vs TAU, 3 weeks)","約83-97(未照合)","疼痛約30%減 vs 約9%減(未照合)","未照合","未照合","未照合","Yes","一部","一部","Yes","部分的","盲検不能、自己報告のみ、短期","★★★☆☆","未確認","","PAIN 157(12):2766-2772"
"Effects of placebos without deception compared with no treatment: a systematic review and meta-analysis",2017,"Charlesworth JEG; Petkovic G; Kelley JM; Hunter M; Onakpoya I; Roberts N; Miller FG; Howick J","Open-label placebo","OLP は無治療より優れる","Systematic review / meta-analysis","5試験・約260名(未照合)","SMD 約0.7-0.9(未照合)","未照合","未照合","未照合","Yes","―","―","Yes","部分的","試験数極少、盲検不能、publication bias 検出力不足","★★★☆☆","未確認","","J Evid Based Med 10(2):97-107"
"Effects of open-label placebos in clinical trials: a systematic review and meta-analysis",2021,"von Wernsdorff M; Loef M; Tuschen-Caffier B; Schmidt S","Open-label placebo","臨床サンプルでOLPは無治療対照より有意に優れる","Systematic review / meta-analysis","11 RCT(未照合)","Hedges g 約0.72(未照合)","未照合","約0.39〜1.05(未照合)","未照合","Yes","―","―","Yes","部分的","試験数少、異質性大、盲検不能、研究グループ集中、健常者では効果不明瞭","★★★☆☆","未確認","","Scientific Reports 11:3855。統合効果量は Phase 2 で必ず原典確認"
"Frequency of Adverse Events in the Placebo Arms of COVID-19 Vaccine Randomized Clinical Trials: A Systematic Review and Meta-analysis",2022,"Haas JW; Bender FL; Ballou S; Kelley JM; Wilhelm M; Miller FG; Rief W; Kaptchuk TJ","Nocebo","ワクチン有害事象の相当部分はノセボ反応で説明される","Systematic review / meta-analysis of RCT placebo arms","12 RCT・約45000名(未照合)","プラセボ群全身性AE 約35%; ノセボ寄与率 1回目 約76% / 2回目 約52%(未照合)","未照合","未照合","未照合","Yes","―","―","Yes","部分的(期待→身体症状の経路を強く支持)","症状の一般的背景発生率、注意バイアス","★★★★☆","未確認(10.1001/jamanetworkopen.2021.43955 と推定、未照合)","","JAMA Netw Open 5(1):e2143955"
"N-of-1 Trial of a Statin, Placebo, or No Treatment to Assess Side Effects (SAMSON)",2020,"Wood FA; Howard JP; Finegold JA; Nowbar AN; Thompson DM; Arnold AD; Rajkumar CA; Connolly S; Cegla J; Stride C; Sever P; Norton C; Thom SAM; Shun-Shin MJ; Francis DP","Nocebo","スタチン関連症状の約90%はプラセボでも生じる(ノセボ)","N-of-1 randomised crossover trial (12 one-month periods x 3 conditions)","60(未照合)","症状スコア 無投薬 約8 / プラセボ 約15.4 / スタチン 約16.3; ノセボ比 約0.90(未照合)","未照合","未照合","未照合","Yes","―","―","No","部分的","スタチン不耐申告者に限定した選択集団","★★★★☆","未確認","","N Engl J Med 383(22):2182-2184。デザインが極めて強い"
"Placebo and Nocebo Effects",2020,"Colloca L; Barsky AJ","Placebo/Nocebo review","プラセボ・ノセボの機序(期待・条件づけ・社会的学習)と臨床的含意","Narrative review","―","―","―","―","No","Yes","―","―","―","部分的","総説であり一次データではない","★★★☆☆","未確認","","N Engl J Med 382(6):554-561"
"Active Albuterol or Placebo, Sham Acupuncture, or No Intervention in Asthma",2011,"Wechsler ME; Kelley JM; Boyd IOE; Dutile S; Marigowda G; Kirsch I; Israel E; Kaptchuk TJ","Placebo boundary","プラセボは喘息の自覚症状を実薬同等に改善するが FEV1(客観指標)は無介入と区別できない","Double-blind crossover RCT (4 arms x 3 visits)","46(解析約39)(未照合)","FEV1: 実薬 約20% vs プラセボ 約7.5% vs 偽鍼 約7.3% vs 無介入 約7.1%; 主観改善: 約50/45/46/21%(未照合)","FEV1 実薬 vs 他 p<0.001; 主観 3介入 vs 無介入 p<0.001(未照合)","未照合","未照合","Yes","独立追試は確認できず","確認できず","No","**No(引き寄せに決定的に不利)**","主観改善は要求特性・報告バイアスで説明可能","★★★★☆","10.1056/NEJMoa1103319 (未照合)","","N Engl J Med 365(2):119-126。主観/客観乖離の決定的実証。喘息をプラセボで管理する危険性を著者らが警告"
"Placebo effects in oncology",2003,"Chvetzoff G; Tannock IF","Placebo boundary","がん試験のプラセボ群で客観的腫瘍縮小はごく稀、主観症状の改善はしばしば見られる","Systematic review of placebo arms in oncology trials","未照合","客観的奏効 数%程度(未照合)","未照合","未照合","No","Yes","―","―","一部","No","測定変動、自然経過","★★★☆☆","未確認","","J Natl Cancer Inst 95(1):19-29。Wechsler 2011 と同じ主観/客観乖離パターン"
```

---

## 11. Phase 2 執筆者への引き渡しメモ

- **本レポートは「11_Psychology_of_Manifestation.md」および「03_Law_of_Attraction.md」の中核素材**である。特に §6（Wechsler 2011）と §7-2（外挿の論理的無効性）は最終章 15_Final_Verdict.md の「1. 科学的にかなり確立していること」と「4. 現在の証拠では支持できないこと」の**境界そのもの**を定義する。
- **一文でまとめるなら**: 「プラセボは、期待が身体に作用することの最良の証拠であり、同時に、その作用が自分の身体の内側で止まることの最良の証拠でもある。」
- **絶対に書いてはならないこと**: 「プラセボ効果があるのだから、思考は現実を変える」。これは §7-2 の通りカテゴリーエラーである。
- **同時に絶対に書いてはならないこと**: 「プラセボは気のせいであり、何も起きていない」。μ-オピオイド PET、脊髄 fMRI、STN 単一ニューロン記録は本物の生理的変化を示している。R1（「科学的でない」で終わらせない）に反する。
- **数値は全て未照合**。§9 のリストを潰してから執筆すること。
