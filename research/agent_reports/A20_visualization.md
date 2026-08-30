# A20 / D11: ビジュアライゼーション・メンタルリハーサル・運動イメージ

担当: D11
中心的問い: **「成功した未来を想像するだけ」と「成功までのプロセスを具体的にシミュレーションする」で結果は違うのか。**

---

## ⚠️ 最重要: 本レポートの検証ステータス（統合担当者は必ず読むこと）

**本セッションでは原論文の確認が一切できなかった。**

| 手段 | 状態 |
|------|------|
| WebSearch | **予算枯渇**（セッション全体で 200/200 回消費済み。本エージェント自身の検索は0回成功） |
| WebFetch | **全ドメインが egress proxy により遮断**（EGRESS_BLOCKED） |
| curl 直接 | **CONNECT tunnel failed, response 403**（組織の egress ポリシーによる拒否） |

遮断を確認したホスト（すべて 403 / EGRESS_BLOCKED）:
`pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `api.crossref.org`, `api.openalex.org`,
`doi.org`, `journals.sagepub.com`, `psycnet.apa.org`, `www.tandfonline.com`,
`link.springer.com`, `europepmc.org`, `scholar.google.com`, `www.cochranelibrary.com`,
`osf.io`, `arxiv.org`, `en.wikipedia.org`

`/root/.ccr/README.md` の指示（「403/407 は組織ポリシーによる拒否。**再試行も迂回もせず報告せよ**」）に従い、迂回は行っていない。

### したがって本レポートの記述はすべて次のタグ付きで読むこと

| タグ | 意味 |
|------|------|
| 【要検証】 | 学習データ由来の記憶。**本セッションで原典未確認**。数値・書誌情報は再検証必須 |
| 【確認できず】 | 原典にアクセスできず、かつ記憶にも十分な確信がない。ブリーフ R4 に従い数値を生成しない |

**ブリーフ R4（存在しない DOI・論文・著者・数値を絶対に生成しない）を守るため、確信のない数値は空欄にし「確認できず」と明記した。**
【要検証】タグの数値も、最終成果物（12章・evidence_database.csv）に載せる前に**必ず原典で照合すること**。照合できなければ削除するか「確認できず」に落とすこと。

---

## 1. 概要

D11 の領域は、本調査全体の中で**「肯定側の最強の証拠」が実在する数少ない領域**である。ただしそれは
「意識が外部の物理的現実に直接作用する」という主張を支持するのではなく、
**「イメージ・リハーサルが本人の脳・神経筋系・行動・注意配分を変える」**という、
既知の因果経路（R10 の言う「引き寄せを信じると結果が変わる可能性」の側）に完全に収まる。

本領域の要点を先に述べる:

1. **メンタルプラクティス（運動・技能のリハーサル）には、複数の独立したメタ分析で一貫した正の効果がある。** ただし効果量は中〜小（実際の身体練習より明確に小さい）。→ Level 4〜5、分類 A/B。
2. **「結果だけを想像する」（outcome simulation）と「過程を想像する」（process simulation）は同じではない。** Pham & Taylor (1999) は前者が無効・後者が有効と報告。これは自己啓発的ビジュアライゼーションへの**直接的な反証**として非常に重要。ただし**独立追試・事前登録追試を本セッションでは確認できなかった**（後述）。
3. **運動イメージの神経科学的基盤は堅い**（実行時と重複する運動関連領域の賦活）。ただし「イメージだけで筋力が増える」系の研究は**極小サンプル**であり、効果量の過大推定リスクが高い。
4. **自己肯定（self-affirmation）は再現性危機の代表例のひとつ**。初期の劇的な効果が大規模追試で縮小・消失した。
5. **境界線: 効果は「本人の行動・注意・自信・神経筋系」を経由するものに限られる。** 宝くじ・他人の行動・外部事象への効果を支持する証拠は存在しない。

---

## 2. process simulation vs outcome simulation

### 2.1 Pham & Taylor (1999)

**書誌**【要検証】
- Pham, L. B., & Taylor, S. E. (1999). *From thought to action: Effects of process- versus outcome-based mental simulations on performance.*
- **Personality and Social Psychology Bulletin, 25(2), 250–260.**
- DOI: `10.1177/0146167299025002010`【要検証 — doi.org 遮断のため未解決】

**デザイン**【要検証】
- 対象: 大学（UCLA）学部生、心理学入門科目の**中間試験**。
- 試験の数日前（記憶では 5〜7 日前）から、毎日数分間のメンタルシミュレーションを指示。
- 群:
  - **process simulation 群**: 「いつ・どこで・どうやって勉強するか」を具体的に心的にシミュレートする（机に向かい、教科書を開き、ノートを見返す、といった過程）。
  - **outcome simulation 群**: 「良い成績を取った自分」「掲示板で高得点を見て嬉しい気持ち」といった**結果と成功の感情**を想像する。
  - **統制群**: シミュレーションなし（自己モニタリングのみ）。

**主要結果**【要検証】
- **process simulation 群**: 勉強時間が長く、勉強開始が早く、**試験成績が有意に高かった**。
- **outcome simulation 群**: **統制群を上回らなかった**。一部の指標では統制群より劣る方向（勉強時間の減少・不安低下による油断）という報告があったと記憶するが、方向と有意性の**正確な確認はできず**。
- 媒介: 効果は**計画立案・勉強行動・不安低減**を経由していたと報告。＝**行動を介した効果**であり、超常的経路ではない。

**N と effect size**
- **N: 確認できず。** 記憶では Study 1 が 80〜100 名程度の学部生だが、確信が持てないため数値を記載しない。
- **effect size (d / η²): 確認できず。** 当時の PSPB 論文は効果量を報告していない可能性もある（1999年は効果量報告が標準化される前）。原典で要確認。
- **p 値・CI: 確認できず。**
- **事前登録: なし**（1999年、事前登録の慣行成立以前）。

### 2.2 Taylor, Pham, Rivkin & Armor (1998)

**書誌**【要検証】
- Taylor, S. E., Pham, L. B., Rivkin, I. D., & Armor, D. A. (1998). *Harnessing the imagination: Mental simulation, self-regulation, and coping.*
- **American Psychologist, 53(4), 429–439.**
- DOI: `10.1037/0003-066X.53.4.429`【要検証】

**位置づけ**: 実証研究ではなく**理論的レビュー**。「メンタルシミュレーションは、結果ではなく過程に向けられたとき、計画・問題解決・感情制御を促進して自己制御を助ける」という枠組みを提示。
→ **査読誌の理論論文であり、それ自体は Level 1（主張を述べる論文が存在する）にとどまる。**

### 2.3 独立追試 / 事前登録追試の有無 ← **本タスクの明示的要求項目**

**結論: 本セッションでは確認できなかった（アクセス手段が全遮断のため）。**

現時点で言えること（すべて【要検証】）:
- Pham & Taylor (1999) が **Reproducibility Project: Psychology (Open Science Collaboration, 2015)** の対象100件に含まれていたという記憶はない。
- **Many Labs 1–5** の対象になったという記憶もない。
- したがって「**大規模・事前登録の直接追試は確認できず**」と記載するのが現時点で誠実な扱い。
- ただし**「追試が存在しない」と断定してはならない**（ブリーフ R11: absence of evidence ≠ evidence of absence）。教育心理・スポーツ心理の応用文脈で概念的追試（conceptual replication）が行われている可能性は高い。

**統合担当への申し送り: この項目は必ず再検索すること。** 検索語案:
`"process simulation" "outcome simulation" replication`,
`Pham Taylor 1999 replication preregistered`,
`process versus outcome mental simulation exam performance replication`

### 2.4 関連する強力な傍証: 「ポジティブな空想」は逆効果という研究群

process/outcome の対比を補強する独立系統として、Oettingen 系の研究がある（D10 と重複するが、本問いの核心なので記載）。【要検証】

- **Oettingen, G., & Mayer, D. (2002).** *The motivating function of thinking about the future: Expectations versus fantasies.* **Journal of Personality and Social Psychology, 83(5), 1198–1212.**
  - 就職活動中の卒業生、減量プログラム参加者、片思い中の学生などを追跡。
  - **「期待（expectation: 実現できると見込む度合い）」が高いほど成果は良い。**
  - **一方「ポジティブな空想（fantasy: 成功した状態を自由に思い描く）」が強いほど、成果は悪かった**（求職では応募数・オファー数・給与が低い、減量では体重減少が小さい）。
  - → **「成功した未来を想像するだけ」は有害でありうる**という、本タスクの中心的問いへの直接的回答。
- **Kappes, H. B., & Oettingen, G. (2011).** *Positive fantasies about idealized futures sap energy.* **Journal of Experimental Social Psychology, 47(4), 719–729.**
  - ポジティブな空想が**収縮期血圧（エネルギー動員の指標）を低下**させ、その後の課題遂行量を減らした。
  - 機序仮説: 空想が**達成感を先取りして消費**してしまい、動機づけの燃料を奪う。
- **mental contrasting / WOOP**（Oettingen）: 望ましい未来 + **現実の障害**を対比させ、if-then の実行意図と結合させる手法。**空想単独よりも一貫して優れる**とされる。
  - 注: WOOP/mental contrasting のメタ分析にも publication bias 指摘や効果量縮小の議論がある【要検証・D10 と要突き合わせ】。

**この系統の含意（本レポートの中心的主張）:**
> 「引き寄せ」的ビジュアライゼーション（＝成功した結果を鮮明に思い描く）は、
> 科学的に「効かない」だけでなく、**条件次第で逆効果である**ことを示す査読済み実証研究が複数存在する。
> 効果があるのは、**過程のシミュレーション・障害の対比・具体的な実行計画**という、
> 自己啓発的ビジュアライゼーションとはむしろ**正反対**の操作である。

---

## 3. メタ分析一覧（表）

**⚠️ 表中の数値はすべて【要検証】。本セッションで原典照合は不可能だった。**

| # | メタ分析 | 年 | 誌 | k（研究数） | 統合効果量 | 主な調整変数 | 検証状態 |
|---|---------|----|----|------------|-----------|-------------|---------|
| M1 | Feltz, D. L., & Landers, D. M. — *The effects of mental practice on motor skill learning and performance: A meta-analysis* | 1983 | Journal of Sport Psychology, 5(1), 25–57 | k ≈ 60（効果量 ≈ 146） | 平均 ES ≈ **0.48** | 課題の認知的成分が大きいほど効果大 | 【要検証】k・ES とも記憶ベース |
| M2 | Driskell, J. E., Copper, C., & Moran, A. — *Does mental practice enhance performance?* | 1994 | Journal of Applied Psychology, 79(4), 481–492 | k ≈ **35**（効果量 ≈ 62） | d ≈ **0.26** | ①**課題タイプ**（認知課題 > 運動課題）②**経験水準**（運動課題では経験者ほど有効）③**練習からの経過時間**（時間経過で効果**減衰**） | 【要検証】d=0.26 は中程度の確信。k=35 も同様 |
| M3 | Toth, A. J., McNeill, E., Hayes, K., Moran, A. P., & Campbell, M. — *Does mental practice still enhance performance? A 24 year follow-up and meta-analytic replication and extension* | 2020 | Psychology of Sport and Exercise **または** Journal of Sports Sciences ← **誌名の確信なし** | **確認できず** | **確認できず** | Driskell et al. 1994 の調整変数の再検証 + bias 診断（trim-and-fill / Egger 等）を実施したと記憶 | 【確認できず】**数値・誌名とも記載しない** |
| M4 | Simonsmeier, B. A., Andronie, M., Buecker, S., & Frank, C. — *The effects of imagery interventions in sports: a meta-analysis* | 2021 | International Review of Sport and Exercise Psychology | **確認できず** | **確認できず** | イメージのタイプ（認知的/動機づけ的）、競技レベル、介入期間 | 【確認できず】**数値を記載しない** |
| M5 | Hétu, S., Grégoire, M., Saimpont, A., Coll, M.-P., Eugène, F., Michon, P.-E., & Jackson, P. L. — *The neural network of motor imagery: An ALE meta-analysis* | 2013 | Neuroscience & Biobehavioral Reviews, 37(5), 930–949 | 神経画像研究 k ≈ 75 | ALE（賦活座標のメタ分析、d 型効果量ではない） | — | 【要検証】k は記憶ベース |
| M6 | Barclay(-Goddard) et al. — *Mental practice for treating upper extremity deficits in individuals with hemiparesis after stroke*（Cochrane） | 2011 初版 / 2020 更新 | Cochrane Database of Systematic Reviews | **確認できず** | **確認できず** | — | 【確認できず】5章参照 |

### M1 / M2 についての解釈上の注意（重要）

- **M2 の d ≈ 0.26 は「小さい」効果量である。** Cohen の慣習で 0.2 が「小」。
  自己啓発書が引用しがちな「イメージトレーニングは実練習に匹敵する」という主張は、
  **メタ分析の実際の数値と整合しない**。
- **M1（0.48）と M2（0.26）の差**は、対象研究の選定基準・課題の種類・効果量の算出法の違いに由来すると考えられる。
  同じ現象について**メタ分析間で 2 倍近い開き**があること自体、この領域の推定が不安定であることを示す。
- **M2 の「時間経過で減衰する」という知見が実務的に最重要**: メンタルプラクティスの効果は
  一過的で、反復しないと消える。「一度強く念じれば実現する」という主張とは正反対。
- **1983年・1994年のメタ分析は、いずれも再現性危機以前のもの**であり、
  当時の一次研究は小サンプル・非事前登録・publication bias に強く晒されている。
  → **M3（Toth et al. 2020）が bias 診断を伴う再検証として決定的に重要だが、本セッションでは中身を確認できなかった。**

---

## 4. 神経科学的機序

### 4.1 運動イメージと実行の脳活動の重複

- **Jeannerod, M.** — 運動イメージの「機能的等価性（functional equivalence）」仮説。
  運動イメージは、実行される運動の**内的シミュレーション**であり、同じ運動表象を共有する。
  - Jeannerod, M. (1994). *The representing brain: Neural correlates of motor intention and imagery.* **Behavioral and Brain Sciences, 17(2), 187–202.**【要検証】
  - Jeannerod, M. (2001). *Neural simulation of action: A unifying mechanism for motor cognition.* **NeuroImage, 14(1), S103–S109.**【要検証】
  - 行動的裏づけとして **mental chronometry**（イメージした動作の所要時間が実際の所要時間と相関し、Fitts の法則にも従う）が広く報告されている。

- **Hétu et al. (2013), Neuroscience & Biobehavioral Reviews** — ALE メタ分析【要検証】
  - 一貫して賦活する領域: **運動前野（premotor cortex）、補足運動野（SMA）、下・上頭頂小葉、下前頭回、基底核、小脳**。
  - **一次運動野（M1）の賦活は一貫しない/弱い** — ここが重要。
    「イメージは実行と同じ」という単純化は誤り。**実行に不可欠な最終出力段（M1→脊髄）は完全には動員されない。**
  - → 機序としては「運動プログラムの上流（計画・選択・予測）を反復強化する」もので、
    筋そのものを鍛えるのではない。

### 4.2 イメージによる筋力増加

- **Ranganathan, V. K., Siemionow, V., Liu, J. Z., Sahgal, V., & Yue, G. H. (2004).**
  *From mental power to muscle power—gaining strength by using the mind.*
  **Neuropsychologia, 42(7), 944–956.**【要検証】
  - デザイン: 12 週間（週5日）の**心的訓練**（最大努力の収縮を想像する）。
  - 報告値【要検証・要再確認】: 小指外転（abduction）筋力 **心的訓練群 +約35%**、**実際の身体訓練群 +約53%**、統制群 ほぼ変化なし。肘屈曲の心的訓練群 **+約13.5%**。
  - **N: 各群 6〜8 名程度、総計 30 名前後**と記憶（正確な内訳は**確認できず**）。
  - **限界（極めて重要）**:
    1. **サンプルが極小**。群あたり一桁の N は、効果量の推定精度が著しく低く、**過大推定バイアス**（winner's curse）を強く受ける。
    2. 筋力測定は**最大随意収縮 (MVC)** に依存し、これは**動機づけ・課題慣れ・神経駆動**の影響を強く受ける。筋断面積の増加を示したわけではない。
    3. 著者ら自身、機序を**筋肥大ではなく皮質由来の運動駆動（central drive）の増強**と解釈している。
       → **「イメージで筋肉が育つ」ではなく「イメージで既存の筋を動員する神経系がうまくなる」**。
    4. **独立追試の状況: 確認できず。**
- **Yao, W. X., et al. (2013).** *Kinesthetic imagery training of forceful muscle contractions increases brain signal and muscle strength.*
  **Frontiers in Human Neuroscience**【要検証】
  - 同系統（Yue 研究室系）。運動感覚イメージ訓練で筋力増加と脳信号増大を報告。
  - **効果量・N: 確認できず。** 同一研究グループ由来である点は独立性の観点から留意が必要。

### 4.3 機序のまとめ（本調査の枠組みでの位置づけ）

イメージが効くのは、**完全に既知の神経・行動経路**による:

```
運動イメージ → 運動計画回路(premotor/SMA/頭頂/小脳)の反復賦活
            → 運動プログラムの精緻化・central drive の増強
            → 実行時のパフォーマンス向上
```

```
過程シミュレーション → 計画の具体化・障害の予期・不安低減
                    → 実際の準備行動（勉強時間・開始の早さ）の増加
                    → 成績向上
```

**いずれも「本人の脳と行動」の内側で閉じている。外部の物理的現実への直接作用は一切含まれない。**
（ブリーフ Q2「心理・認知・行動変容だけで説明できるか」への D11 からの回答: **完全に説明できる**。）

---

## 5. 臨床応用

### 5.1 脳卒中後片麻痺に対するメンタルプラクティス（Cochrane）

**書誌**【要検証】
- Barclay-Goddard, R. E., Stevenson, T. J., Poluha, W., & Thalman, L. (2011).
  *Mental practice for treating upper extremity deficits in individuals with hemiparesis after stroke.*
  **Cochrane Database of Systematic Reviews.**
- 更新版: Barclay, R. E., Stevenson, T. J., Poluha, W., Semenko, B., & Schubert, J. (2020). 同題。**Cochrane Database of Systematic Reviews.**

**結論**: **正確な文言・数値は確認できず**（cochranelibrary.com 遮断）。

記憶に基づく方向性【要検証・要再確認】:
- 2011年版は、メンタルプラクティスを**他のリハビリ療法に追加**した場合に上肢機能の改善を示唆する所見を報告したと記憶。
- **2020年更新版では、エビデンスの質が「低い（low certainty）」と評価され、結論はより慎重になった**と記憶。追加された試験を含めると効果は不確実、という方向。
- **統合担当への申し送り: この結論部分は必ず原典（Cochrane の Authors' conclusions）で確認すること。** Cochrane の結論を誤って引用することは、本調査の信頼性に致命的。

**なぜこれが重要か**: 臨床領域は**盲検化・対照群・事前登録・GRADE 評価**という最も厳格な基準が適用される場である。
そこで「効果はあるかもしれないが確実性は低い」という評価に落ち着くのであれば、
実験室のスポーツ課題で得られる d ≈ 0.26–0.48 という数値も**実世界での頑健さは割り引いて読むべき**である。

### 5.2 guided imagery（誘導イメージ療法）

- 疼痛管理・術前不安・化学療法の悪心などに対して guided imagery / relaxation imagery が用いられ、
  **短期的な自己報告アウトカム（不安・疼痛強度）の改善**を報告するレビューが複数ある【要検証】。
- **限界**:
  - **盲検化が原理的に困難**（患者は自分が何をしているか分かる）。
  - アウトカムの多くが**自己報告**であり、**期待効果・要求特性・プラセボ**と分離できない。
  - **能動的統制群（active control: 同じ時間の注意・接触を与える群）が欠けている**研究が多い。
  - 客観的な生理指標・疾患経過（腫瘍の縮小、生存期間など）への効果は**支持されていない**。
- → **「イメージで気分・不安・疼痛知覚が変わる」は妥当。「イメージで病気そのものが治る」は支持されない。**
  これは本調査全体の境界線と正確に一致する。

---

## 6. アファメーション／自己肯定の再現性

ここは**「有望な効果が大規模追試で縮小・消失した」教科書的事例**であり、
本調査の Red Team 的観点（ブリーフ11章）から極めて重要。

### 6.1 レビュー（肯定側の最強の整理）

- **Cohen, G. L., & Sherman, D. K. (2014).** *The psychology of change: Self-affirmation and social psychological intervention.*
  **Annual Review of Psychology, 65, 333–371.**【要検証】
  - 理論: 自己の全体的な統合性（self-integrity）を確認する短い作業（大切な価値について書く等）が、
    脅威下での防衛的反応を減らし、**再帰的なプロセス（recursive process）**を通じて長期の効果を生む。
  - 教育場面での「マイノリティ学生の学力ギャップ縮小」など、**小さな介入で大きく持続する効果**を報告する研究群を整理。
  - 注意: **ここで言う self-affirmation は「私は成功する」と唱えることではない。**
    「自分にとって大切な価値（家族・友情・音楽など）について短い作文を書く」という操作であり、
    自己啓発的アファメーションとは**別物**。この混同は一般向け解説で頻発する。

### 6.2 大規模追試における失敗・縮小

- **Hanselman, P., Rozek, C. S., Grigg, J., & Borman, G. D. (2017).**
  *New evidence on self-affirmation effects and theorized sources of heterogeneity from large-scale replications.*
  **Journal of Educational Psychology.**【要検証】
  - 大規模（数千名規模）の学校ベース追試。
  - 結果【要検証】: **全体としての有意な主効果は得られなかった**。
    事前に理論的に予測された調整要因（脅威の水準、マイノリティ比率など）による異質性も、
    仮説どおりには再現されなかった。
  - **効果量・N・p 値: 確認できず。**
- **Serra-Garcia, M., Hansen, K. T., & Gneezy, U. (2020).**
  *Can Short Psychological Interventions Affect Educational Performance? Revisiting the Effect of Self-Affirmation Interventions.*
  **Psychological Science.**【要検証・書誌の確信は中程度】
  - 経済学的手法による再検討。**当初報告された効果は再現されず/大幅に縮小**し、
    **publication bias / 小標本効果**の関与を指摘したと記憶。
  - **数値: 確認できず。**
  - 注: 同じ Serra-Garcia は Gneezy と **"Nonreplicable publications are cited more than replicable ones" (Science Advances, 2021)** も発表しており、
    **再現しない論文ほど多く引用される**という、本調査全体にとって決定的に重要な知見を提供している。【要検証】
- **Protzko, J., & Aronson, J. (2016).** *Context moderates affirmation effects on the ethnic achievement gap.* **Social Psychological and Personality Science**【要検証】
  — 文脈依存性が非常に強いことを示唆。
- **Dee, T. S. (2015)**, **Borman, G. D., et al. (2016, 2018)** など、教育経済学系の再検討が複数存在する【要検証】。
  結果は**混在**（一部の学区では効果を検出、他では検出せず）。

### 6.3 自己啓発型アファメーション（「私は◯◯だ」と唱える）の証拠

- **Wood, J. V., Perunovic, W. Q. E., & Lee, J. W. (2009).**
  *Positive self-statements: Power for some, peril for others.*
  **Psychological Science, 20(7), 860–866.**【要検証】
  - 「私は愛される人間だ」と繰り返し唱えさせる操作。
  - **自尊心の高い人ではわずかに気分が改善したが、自尊心の低い人ではむしろ気分と自己評価が悪化した。**
  - **N・効果量: 確認できず。**
  - → **一般向けアファメーションは、最も助けを必要とする層に対して逆効果でありうる。**
    Oettingen 系の知見（ポジティブ空想が動機を削ぐ）と方向性が一致する。

### 6.4 この節の判定

| 対象 | Level | 分類 | 星 |
|------|-------|------|----|
| 価値確認型 self-affirmation（Cohen & Sherman 型） | **L4 に達したが L5 で失速**（大規模追試で主効果が再現されず） | **C**（条件次第で成立しうるが証拠不十分） | ★★☆☆☆ |
| 自己啓発型アファメーション（自己肯定文の反復） | L2（効果を報告する研究はあるが、逆効果の報告も） | **D**（現在の証拠では一般的推奨は支持されない） | ★☆☆☆☆ |

---

## 7. 効くもの／効かないものの境界

**本レポートの核心。統合章（12章）にそのまま使えるように整理する。**

### 7.1 効く（既知の経路で説明可能）

| 対象 | 経路 | 証拠水準 |
|------|------|---------|
| **運動技能・スポーツ動作のパフォーマンス** | 運動計画回路の反復賦活 → 運動プログラム精緻化 | メタ分析で一貫（d ≈ 0.26–0.48）【要検証】★★★☆☆ |
| **認知的成分の大きい課題**（手順の記憶、意思決定を含む作業） | リハーサルによる手続き記憶の強化 | Driskell et al. で最大の調整効果【要検証】★★★☆☆ |
| **試験準備などの目標追求行動**（process simulation） | 計画具体化 → 実際の勉強時間の増加 → 成績 | 単一研究系統。独立追試**確認できず** ★★☆☆☆ |
| **筋力（最大随意収縮）** | 中枢性運動駆動の増強（筋肥大ではない） | 極小サンプル。独立追試**確認できず** ★★☆☆☆ |
| **リハビリ（脳卒中後上肢）** | 上と同じ + 従来療法への上乗せ | Cochrane で確実性「低」【要検証】★★☆☆☆ |
| **不安・疼痛知覚などの主観的状態** | 注意転換・リラクセーション・期待 | 盲検化困難、プラセボと不可分 ★★☆☆☆ |

### 7.2 効かない／支持されない

| 対象 | 状態 |
|------|------|
| **成功した結果だけを想像すること（outcome simulation / ポジティブ空想）** | **効果なし、または逆効果**（Pham & Taylor 1999; Oettingen & Mayer 2002; Kappes & Oettingen 2011）【要検証】→ 分類 **D** |
| **宝くじ当選・ギャンブルの結果** | **検証されていない/支持されない**。独立な確率過程であり、本人の行動が結果に影響する経路が存在しない。→ 分類 **D** |
| **他人の行動を、本人に伝えずに変える** | **支持されない**。Pygmalion 効果等は「期待が**本人の振る舞い**を変え、それが相手に伝わる」経路であり（D10 領域）、非物理的な作用ではない。→ 分類 **D** |
| **天候・事故・株価などの外部事象** | **支持されない/検証されていない**。→ 分類 **D** |
| **病気の器質的経過（腫瘍の縮小など）** | **支持されない**。主観的 QOL の改善とは厳格に区別すべき。→ 分類 **D** |
| **「イメージだけで筋肉が肥大する」** | **支持されない**。増加するのは神経駆動であり筋断面積ではない。→ 分類 **D** |

### 7.3 境界を規定する原理

> **イメージが効くのは、そのイメージが「本人が実行しうる行動・本人の神経系」に対応しているときに限る。**
>
> - 「試験勉強をしている自分」を想像する → 実行可能な行動の表象 → **効く**
> - 「宝くじに当たった自分」を想像する → 対応する実行可能な行動がない → **効かない**
>
> これは D11 のデータ全体から導かれる、単一かつ簡潔な境界条件である。
> そして、これは「イメージが現実を作る」ではなく **「イメージが行動のリハーサルである」** という、
> Jeannerod 以来の運動シミュレーション理論そのものである。

---

## 8. Level 判定・A–E 分類・星評価

| 主張 | Level | 分類 | 星 | 根拠 |
|------|-------|------|----|------|
| メンタルプラクティスは運動・認知技能のパフォーマンスを向上させる | **L4**（複数の独立メタ分析で正の効果）。L5 は Toth et al. 2020 の bias 診断を確認できず**保留** | **A**（ただし効果量は小〜中） | **★★★☆☆** | Feltz & Landers 1983; Driskell et al. 1994; Toth et al. 2020【いずれも要検証】 |
| 運動イメージは運動実行と重複する脳領域を賦活する | **L5〜L6**（神経画像で頑健、主流神経科学で受容） | **A** | **★★★★☆** | Jeannerod; Hétu et al. 2013【要検証】。M1 の関与は不一致という留保つき |
| 過程シミュレーションは結果シミュレーションより有効である | **L2**（有意な結果の報告はあるが、独立追試を**確認できず**） | **B**（間接証拠: Oettingen 系の独立した系統が同方向） | **★★☆☆☆** | Pham & Taylor 1999 + Oettingen & Mayer 2002 【要検証】 |
| 結果のみを想像することは無効ないし逆効果である | **L3〜L4**（Oettingen 系で複数研究・複数領域。メタ分析の確認は**できず**） | **B** | **★★★☆☆** | 「効かない」側の主張としては、本調査で最も証拠が揃っている部類 |
| イメージ訓練で筋力（MVC）が増加する | **L2**（有意な報告はあるが極小 N、独立追試**確認できず**） | **C** | **★★☆☆☆** | Ranganathan et al. 2004; Yao et al. 2013【要検証】 |
| メンタルプラクティスは脳卒中リハビリで上肢機能を改善する | **L4 だが確実性 low**（Cochrane） | **C** | **★★☆☆☆** | Barclay et al.【結論文言は確認できず】 |
| 価値確認型 self-affirmation は学業成果を持続的に改善する | **L4 到達後、L5 で失速** | **C** | **★★☆☆☆** | Cohen & Sherman 2014 vs Hanselman et al. 2017 / Serra-Garcia et al. 2020【要検証】 |
| 自己肯定文の反復（自己啓発型アファメーション）は有益である | **L2**（逆効果の報告あり） | **D** | **★☆☆☆☆** | Wood et al. 2009【要検証】 |
| ビジュアライゼーションが外部事象（宝くじ・他人・天候）に作用する | **L0–L1**（D11 領域に該当研究が存在しない） | **D**（一部の定式化は反証可能性を欠き **E**） | **☆☆☆☆☆** | 該当研究なし |

### 品質チェック（ブリーフ7章）の適用

| 懸念 | D11 領域での状況 |
|------|-----------------|
| publication bias | **高い懸念**。1983/1994 のメタ分析は再現性危機以前。Toth et al. 2020 の bias 診断が鍵だが**確認できず** |
| small-study effects | **強い懸念**。特に Ranganathan et al. 2004（群あたり一桁 N） |
| preregistration | 中核研究のほぼすべてが**事前登録なし**（1983–2004年） |
| independent replication | **Pham & Taylor 1999 / Ranganathan et al. 2004 とも独立追試を確認できず**（＝存在しないという意味ではない） |
| 盲検化 | メンタルプラクティス研究では**参加者盲検が原理的に不可能**。期待効果・要求特性を排除できない |
| active control | 多くの研究で統制群が「何もしない」群であり、**同等の注意・時間・関与を与える能動的統制群が不足** |
| 効果量と実用性の混同 | d ≈ 0.26 は**小**。実際の身体練習の代替にはならない |

---

## 9. 確認できなかった事項（要再調査リスト）

**優先度順。統合前に必ず埋めること。**

| # | 項目 | 必要な確認 | 優先度 |
|---|------|-----------|-------|
| 1 | **Pham & Taylor 1999 の N と effect size** | 原典 PSPB 25(2):250–260。Study 数、各群 N、成績差の統計量 | **最高** |
| 2 | **Pham & Taylor 1999 の独立追試・事前登録追試の有無** | 引用文献追跡（Google Scholar / Scopus）。RPP・Many Labs 対象外であることの確認も含む | **最高** |
| 3 | **Toth et al. 2020 の掲載誌・k・効果量・bias 診断結果** | 誌名すら確信がない（Journal of Sports Sciences か Psychology of Sport and Exercise か）。**現状では引用不可** | **最高** |
| 4 | **Barclay et al. Cochrane の Authors' conclusions の正確な文言と GRADE 評価** | 2011版と2020版の**両方**。結論の変化が論点 | **最高** |
| 5 | Simonsmeier et al. 2021 の k・効果量・調整変数 | IRSEP 掲載。数値未確認のため現状引用不可 | 高 |
| 6 | Driskell et al. 1994 の d = 0.26 と k = 35 の確認、および「時間経過による減衰」の定量（何日で半減するか） | JAP 79(4):481–492 | 高 |
| 7 | Feltz & Landers 1983 の k = 60 / ES = 0.48 の確認 | J Sport Psychol 5(1):25–57 | 高 |
| 8 | Ranganathan et al. 2004 の**正確な群別 N** と +35% / +13.5% / +53% の確認 | Neuropsychologia 42(7):944–956 | 高 |
| 9 | Ranganathan / Yue 系の**独立研究グループ**による追試の有無 | 同一研究室以外の追試が決定的 | 高 |
| 10 | Serra-Garcia et al. の正確な書誌（Psychological Science 2020 で正しいか）と結果 | 書誌の確信が中程度 | 高 |
| 11 | Hanselman et al. 2017 の N・効果量・掲載誌の確認 | Journal of Educational Psychology で正しいか | 中 |
| 12 | Hétu et al. 2013 の k と、M1 賦活の一貫性に関する正確な記述 | Neurosci Biobehav Rev 37(5):930–949 | 中 |
| 13 | Wood et al. 2009 の N と効果量 | Psychol Sci 20(7):860–866 | 中 |
| 14 | Oettingen & Mayer 2002 / Kappes & Oettingen 2011 の N・効果量（D10 と分担調整） | JPSP 83(5):1198–1212 / JESP 47(4):719–729 | 中 |
| 15 | mental contrasting / WOOP メタ分析の publication bias 評価 | D10 担当と要突き合わせ | 中 |
| 16 | 全論文の **DOI 実在確認** | doi.org 遮断のため一件も解決できていない。**R4 遵守のため必須** | **最高** |

---

## 10. CSV 行案（evidence_database.csv）

**⚠️ 全行が未検証。`Notes` 列に `UNVERIFIED` を明示した。原典照合前にこのまま最終CSVへ投入してはならない。**
列: `Study, Year, Authors, Field, Claim, Study_Type, Sample_Size, Effect_Size, P_Value, Confidence_Interval, Preregistered, Peer_Reviewed, Replication, Independent_Replication, Meta_Analysis, Supports_Claim, Alternative_Explanation, Evidence_Strength, DOI, URL, Notes`

```csv
"From thought to action: Effects of process- versus outcome-based mental simulations on performance",1999,"Pham, L. B.; Taylor, S. E.","Visualization / self-regulation","過程のシミュレーションは試験成績を高めるが、結果のシミュレーションは高めない","Randomized experiment (undergraduates, course exam)","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","No","Partial (process=Yes, outcome=No)","勉強時間の増加・計画立案・不安低減という行動媒介で完全に説明可能","★★☆☆☆","10.1177/0146167299025002010 (未解決)","確認できず","UNVERIFIED: 本セッションは全ドメイン egress 遮断のため原典未確認。N/効果量/独立追試の有無すべて要調査。自己啓発的ビジュアライゼーションへの直接的反証として最重要"
"Harnessing the imagination: Mental simulation, self-regulation, and coping",1998,"Taylor, S. E.; Pham, L. B.; Rivkin, I. D.; Armor, D. A.","Visualization / self-regulation","メンタルシミュレーションは過程指向のとき自己制御を促進する","Theoretical review","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","Yes (theoretical)","理論枠組みであり実証データではない","★★☆☆☆","10.1037/0003-066X.53.4.429 (未解決)","確認できず","UNVERIFIED: レビュー論文。Level 1 相当"
"The effects of mental practice on motor skill learning and performance: A meta-analysis",1983,"Feltz, D. L.; Landers, D. M.","Sport psychology / mental practice","メンタルプラクティスは運動技能の学習と遂行を向上させる","Meta-analysis","k≈60 studies (要検証)","ES≈0.48 (要検証)","確認できず","確認できず","No","Yes","N/A","N/A","Yes","Yes","運動計画回路のリハーサル。既知の神経・行動経路","★★★☆☆","確認できず","確認できず","UNVERIFIED: 再現性危機以前のメタ分析。publication bias 未評価"
"Does mental practice enhance performance?",1994,"Driskell, J. E.; Copper, C.; Moran, A.","I-O psychology / mental practice","メンタルプラクティスは遂行を向上させるが効果は小さく時間とともに減衰する","Meta-analysis","k≈35 studies (要検証)","d≈0.26 (要検証)","確認できず","確認できず","No","Yes","N/A","N/A","Yes","Yes (small effect)","課題タイプ・経験水準・経過時間で調整される。効果は一過的","★★★☆☆","確認できず","確認できず","UNVERIFIED: d≈0.26 は Cohen 基準で「小」。実練習の代替にはならない"
"Does mental practice still enhance performance? A 24 year follow-up and meta-analytic replication and extension",2020,"Toth, A. J.; McNeill, E.; Hayes, K.; Moran, A. P.; Campbell, M.","Sport psychology / mental practice","Driskell et al. 1994 の追試・拡張","Meta-analysis (replication)","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","Yes (meta-analytic replication of Driskell 1994)","N/A","Yes","確認できず","確認できず","確認できず","確認できず","確認できず","UNVERIFIED: 掲載誌名の確信すらなし（J Sports Sci か Psychol Sport Exerc か）。bias 診断結果が本領域の Level 5 判定の鍵。最優先で要確認"
"The effects of imagery interventions in sports: a meta-analysis",2021,"Simonsmeier, B. A.; Andronie, M.; Buecker, S.; Frank, C.","Sport psychology / imagery","スポーツにおけるイメージ介入の効果","Meta-analysis","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","N/A","N/A","Yes","確認できず","確認できず","確認できず","確認できず","確認できず","UNVERIFIED: 数値未確認のため現状引用不可"
"The neural network of motor imagery: An ALE meta-analysis",2013,"Hétu, S.; Grégoire, M.; Saimpont, A.; Coll, M.-P.; Eugène, F.; Michon, P.-E.; Jackson, P. L.","Neuroscience / motor imagery","運動イメージは運動実行と重複する前頭頭頂・皮質下ネットワークを賦活する","Meta-analysis (ALE, neuroimaging)","k≈75 studies (要検証)","ALE (座標ベース。d型効果量ではない)","N/A","N/A","No","Yes","Yes (多数の一次研究で一貫)","Yes","Yes","Yes","既知の神経科学。ただし一次運動野(M1)の関与は一貫しない","★★★★☆","確認できず","確認できず","UNVERIFIED: 「イメージ=実行」という単純化は誤り。最終出力段は動員されない"
"From mental power to muscle power-gaining strength by using the mind",2004,"Ranganathan, V. K.; Siemionow, V.; Liu, J. Z.; Sahgal, V.; Yue, G. H.","Neuroscience / motor imagery","心的訓練のみで筋力(MVC)が増加する","Controlled trial (12-week training)","群あたり6-8名、総計約30名 (要検証)","小指外転 +約35%、肘屈曲 +約13.5%、身体訓練 +約53% (すべて要検証)","確認できず","確認できず","No","Yes","確認できず","確認できず","No","Yes (with major caveats)","筋肥大ではなく中枢性運動駆動の増強。MVC は動機づけ・慣れの影響を受ける","★★☆☆☆","確認できず","確認できず","UNVERIFIED: 群あたり一桁Nで効果量の過大推定リスク大。独立研究室による追試の有無が決定的だが確認できず"
"Kinesthetic imagery training of forceful muscle contractions increases brain signal and muscle strength",2013,"Yao, W. X.; et al.","Neuroscience / motor imagery","運動感覚イメージ訓練が筋力と脳信号を増加させる","Controlled trial","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","確認できず","No (同一研究グループ系列)","No","確認できず","中枢性駆動の増強","★★☆☆☆","確認できず","確認できず","UNVERIFIED: Ranganathan et al. と同系列の研究室。独立性に留意"
"Mental practice for treating upper extremity deficits in individuals with hemiparesis after stroke",2011,"Barclay-Goddard, R. E.; Stevenson, T. J.; Poluha, W.; Thalman, L.","Rehabilitation / stroke","メンタルプラクティスは脳卒中後の上肢機能を改善する","Cochrane systematic review","確認できず","確認できず","確認できず","確認できず","Yes (Cochrane protocol)","Yes","N/A","N/A","Yes","確認できず","従来療法への上乗せ効果。盲検化困難","★★☆☆☆","確認できず","確認できず","UNVERIFIED: 2020年更新版(Barclay, Stevenson, Poluha, Semenko, Schubert)で結論が慎重化したと記憶。Authors' conclusions の正確な文言を最優先で要確認"
"The psychology of change: Self-affirmation and social psychological intervention",2014,"Cohen, G. L.; Sherman, D. K.","Social psychology / self-affirmation","価値確認型の自己肯定は脅威下の防衛を減らし長期の成果を改善する","Narrative review","N/A","N/A","N/A","N/A","No","Yes","N/A","N/A","No","Yes (review)","再帰的プロセス仮説。自己啓発的アファメーションとは別物","★★☆☆☆","確認できず","確認できず","UNVERIFIED: 本レビュー後の大規模追試で主効果が再現されず。Level 5 で失速"
"New evidence on self-affirmation effects and theorized sources of heterogeneity from large-scale replications",2017,"Hanselman, P.; Rozek, C. S.; Grigg, J.; Borman, G. D.","Education / self-affirmation","大規模追試で自己肯定介入の効果を検証","Large-scale replication (school-based)","確認できず (数千名規模)","確認できず","確認できず","確認できず","確認できず","Yes","Yes (replication attempt)","Yes","No","No (failed to replicate)","当初効果は publication bias / 文脈依存性で説明されうる","★★★☆☆ (追試としての質)","確認できず","確認できず","UNVERIFIED: 全体の主効果が得られなかったと記憶。理論的調整要因も仮説どおり再現せず。数値要確認"
"Can Short Psychological Interventions Affect Educational Performance? Revisiting the Effect of Self-Affirmation Interventions",2020,"Serra-Garcia, M.; Hansen, K. T.; Gneezy, U.","Economics of education / self-affirmation","自己肯定介入の教育効果の再検討","Replication / re-analysis","確認できず","確認できず","確認できず","確認できず","確認できず","Yes","Yes","Yes","No","No","publication bias と小標本効果","★★★☆☆ (追試としての質)","確認できず","確認できず","UNVERIFIED: 掲載誌 Psychological Science(2020) の確信は中程度。書誌そのものを要確認"
"Positive self-statements: Power for some, peril for others",2009,"Wood, J. V.; Perunovic, W. Q. E.; Lee, J. W.","Social psychology / affirmation","自己肯定文の反復は自尊心の低い人にはむしろ有害である","Randomized experiment","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","No","No (逆効果を報告)","自己不一致・反論想起。自己啓発型アファメーションへの直接的反証","★★☆☆☆","確認できず","確認できず","UNVERIFIED: 自己啓発型アファメーション(「私は〜だ」の反復)への数少ない直接的検証"
"The motivating function of thinking about the future: Expectations versus fantasies",2002,"Oettingen, G.; Mayer, D.","Motivation / mental simulation","ポジティブな空想は成果を悪化させ、期待は成果を改善する","Longitudinal field studies (multiple domains)","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","No","No (空想は逆効果)","空想が達成感を先取りし動機づけ資源を消費する","★★★☆☆","確認できず","確認できず","UNVERIFIED: D10 と分担重複。「成功した未来を想像するだけ」への最も直接的な反証系統。就職・減量・恋愛の複数領域で同方向"
"Positive fantasies about idealized futures sap energy",2011,"Kappes, H. B.; Oettingen, G.","Motivation / mental simulation","理想的未来のポジティブな空想はエネルギー(収縮期血圧)を低下させる","Randomized experiments","確認できず","確認できず","確認できず","確認できず","No","Yes","確認できず","確認できず","No","No (空想は逆効果)","生理指標を伴う機序的説明","★★★☆☆","確認できず","確認できず","UNVERIFIED: D10 と分担重複。数値要確認"
```

---

## 11. 統合章（12_Visualization_and_Goal_Achievement.md）への申し送り

1. **この領域は「肯定側の最強の証拠」を提供するが、それはタフティ/引き寄せの主張を支持しない。**
   むしろ **outcome simulation（＝引き寄せ的ビジュアライゼーションそのもの）が無効ないし逆効果**という、
   査読済み研究に基づく**反証**を提供する。本調査全体の Steel Man / Skeptic 両方で使える。
2. **Q1（未来を強くイメージすると実現確率は上がるか）への D11 の回答**:
   **「何を、どうイメージするかによる。過程をイメージすれば上がりうる。結果だけをイメージしても上がらず、下がることさえある。」**
3. **Q2（心理・認知・行動変容だけで説明できるか）への D11 の回答**: **完全に説明できる。**
   媒介変数（勉強時間、運動プログラム精緻化、中枢性駆動）はすべて測定されており、追加の物理的経路を必要としない。
4. **Q8（有用部分の抽出）への D11 の貢献**:
   「過程シミュレーション + 障害の対比 + 実行意図 + 反復」という、**行動科学として完全に世俗的な手続き**が残る。
5. **数値は一切そのまま使わないこと。** 9章の再調査リストを消化してから執筆すること。

---

*作成日: 2026-08-28 / 担当: D11 (A20) / 検証状態: **原典未確認（全ドメイン egress 遮断・WebSearch 予算枯渇）***
