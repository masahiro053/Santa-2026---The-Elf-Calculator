![comp](./data/info/images/readme/001_comp.png)
# kaggle-Santa-2026-The-Elf-Calculator
Santa 2026: The Elf Calculator コンペのリポジトリ

- result
  - public: 1,490,379 (sample baseline) / target: < 125,000 (124k tier)
  - private: ---
  - rank: 4016/4016 (2026-12-02 時点)

    <img src='./data/info/leaderboard/20261202_public_1490379.png' width='500'>

- directory tree
```
kaggle-Santa-2026-The-Elf-Calculator
├── README.md
├── data         <---- gitで管理するデータ (puzzles_with_predicted_families.csv など)
├── data_ignore  <---- .gitignoreに記述されているディレクトリ (元データ、公開フロンティア解、中間出力)
├── nb           <---- ローカルで作業したノートブック (nb001_eda.ipynb, nb002_lns_solver.ipynb)
├── nb_download  <---- ダウンロードした公開されているkagglenb
└── src          <---- .ipynb 以外のコード (lns_solver.cpp, run_lns.py, exact_replay.py)
```

## Pipeline
- C++17 (`__int128` + OpenMP) LNS ソルバーのコンパイル・実行例
  ```bash
  g++ -O3 -march=native -std=c++17 -fopenmp src/lns_solver.cpp -o src/lns_solver
  python3 src/run_lns.py --top_k=1000 --lns_rounds=8 --beam_iters=350
  ```

- 厳密検証（`exact_replay`）の単体実行例
  ```bash
  python3 src/verify_submission.py --sub_path=submission.csv
  ```

## Info
- [issue board](#)   <---- タスク管理用
- [EDA Notebook (Kaggle)](https://www.kaggle.com/) : `Santa 2026 EDA: Decoding Hidden Puzzle Families`
- [Solver Notebook (Kaggle)](https://www.kaggle.com/) : `Santa 2026: Family-Aware Value-DAG LNS Solver`
- ref:
  - [Public Frontier (125,258 steps)](https://www.kaggle.com/) : `Thank you, Santa's helpers: the frontier...`
  - [Live Range Compactor (125,259 steps)](https://www.kaggle.com/) : `Elf Calc | Live Range Compactor`
  - [Overshoot Analysis](https://www.kaggle.com/) : `1 in 3 Puzzles Overshoot Its Target`
- 実装上の重要制約:
  - 浮動小数点（`float64`）は $2^{53}$ 超で精度落ちするため禁止。Pythonは `int`、C++は `__int128_t` を必須とする。

## Timeline

```mermaid
gantt
  title timeline
  dateFormat YYYY-MM-DD
  section Official
  Competition: a1, 2026-11-18, 2027-01-15
  Entry deadline: a3, 2027-01-08, 2027-01-09
  Team Merger deadline: a4, 2027-01-08, 2027-01-09
  Final submission deadline: a2, 2027-01-14, 2027-01-15

  section Score
  Join!: 2026-12-02, 2026-12-03
  1,490,379 (4016/4016): 2026-12-02, 2026-12-03
```

## Dataset & Artifacts
|Name|Detail|Ref|
|---|---|---|
|puzzles.csv|評価対象 **1,000パズル**（総ターゲット **26,902個**、レジスタ数 `48` 固定、最大命令数 `4,096`）。`family` ラベルは非公開。|公式データ|
|practice_puzzles.csv|練習用 **200パズル**。正解メタデータ `family`（5種類）, `design_tier`, `lower_bound` 付き。本番1,000問の構造を推定する「ロゼッタストーン」として使用。|公式データ|
|sample_submission.csv|公式サンプル提出（合計 **1,490,379命令**）。全問 `r[0]/r[0]=1` と `1*1=1` リセット＋純粋二進展開（`+` のみ）で構成。|公式データ|
|puzzles_with_predicted_families.csv|22個の数論・分布特徴量で学習した5-Fold RF（CV 89.0%）により、本番1,000問の `pred_family` と `pred_conf` を付与したメタデータ。|nb001|
|best_programs.csv (Public Frontier)|公開最良フロンティア解（合計 **125,258命令**）。C++ LNS ソルバーの Warm Start 初期解として利用。|公開データセット|

## Solvers & Algorithms
|Name|Detail|Ref|
|---|---|---|
|exact_replay|任意精度整数による厳密検証器。1,000問（最大149万命令）を約2.5秒で全問検証。|nb001 / src|
|Value-DAG + CSE + Dead-Code Pruning|レジスタ制約を一旦外して値ベースDAGへ変換し、重複計算（CSE）とターゲットに到達しない死に命令を自動除去。|nb002 / lns_solver.cpp|
|Exact 1/2-Node Shortcut Pass|1〜2ノードと孤立依存木を破壊し、1〜2手での最短再接続を全探索。`x = t * b` → `t = x / b` の**オーバーシュート経路**も厳密探索。|nb002 / lns_solver.cpp|
|Hub-Preserving Beam LNS|参照回数（ファンアウト）$\ge 2$ のハブ中間値を温存しつつ非ハブ部分木を破壊し、128-bitビーム探索で再構築。|nb002 / lns_solver.cpp|
|Min-Pressure Register Packing|解放レジスタ数が最大になるトポロジカル順序を貪欲探索し、48レジスタ以内に再パッキング。|nb002 / lns_solver.cpp|

## Features (Family Classification)
|Name|shape|Detail|
|---|---|---|
|span_log10|(1000, 1)|`log10(max(targets)) - log10(min(targets))`。`independent`（約0.88）と他ファミリー（6.3〜6.9）を分離する最重要特徴の1つ。|
|mean_rem_log_ratio|(1000, 1)|各ターゲットを小素因数 `{2, 3, 5, 7, 11, 13}` で割り切った後の残余対数比率。`multiplicative` が際立って低い（0.772）。|
|med_target_log10 / min_target_log10|(1000, 2)|ターゲット規模の代表値。`independent` は 6, 9, 12, 15, 18桁付近に離散的な5つの島を形成する。|
|headroom|(1000, 1)|`value_limit / max(targets)`（範囲 `1.00x 〜 5.00x`、中央値 `2.24x`）。オーバーシュート探索の許容余地を表す。|
|div_by_sv / mean_pair_gcd_log10|(1000, 2)|初期値による割り切れ率とターゲット間のペアGCD。乗算的構造の強さを捉える。|

## Reference & Public Notebooks
|No.|Status|Name|Detail|Url|
|---|---|---|---|---|
|01|<font color='gray'>Done</font>|1 in 3 Puzzles Overshoot Its Target|強い解の約1/3はターゲットを意図的に超過してから除算・減算で戻す。$2^{53}$ 超での `float64` 精度落ちバグの指摘あり。|Kaggle NB|
|02|<font color='gray'>Done</font>|Elf Calc \| Live Range Compactor|125,259命令フロンティアに対するレジスタ生存区間圧縮、部分集合DPによるピークレジスタ最小化、MILPレシピ選択。|Kaggle NB|
|03|<font color='gray'>Done</font>|Thank you, Santa's helpers: the frontier...|公開最良 **125,258命令** の履歴分析。改善の44%が局所編集、35%が大規模書き換え、ハブ中間値の71%は保存される。|Kaggle NB|
|04|<font color='gray'>Done</font>|wider dictionary + per-puzzle portfolio|後方ビーム探索＋辞書拡張＋パズル別ポートフォリオ選択のC++実装（142,940命令）。|Kaggle NB|

## Memo
- term
  - nb: ローカルで作成したノートブック
  - kagglenb: Kaggle上で作成・公開したノートブック
  - LNS: Large Neighborhood Search（大規模近傍探索）
  - Headroom: `value_limit / max(targets)`（オーバーシュート許容倍率）
- LB状況メモ（2026-12-02時点）
  - 1位 (`ghostmaxxx`): `123,123` / 10位 (`Shun_PI`): `124,097` / 49位 (`Ching`): `124,963` / 公開フロンティア: `125,258`
  - 1位と公開フロンティアの差はわずか `2,135` 命令（1問平均 `2.14` 命令）。
- 本番1,000問の推定ファミリー構成（5-Fold CV = 89.0% / `independent` と `tiny` は F1 = 1.00）
  - `shared`: 294問 (29.4%)
  - `independent`: 246問 (24.6%)
  - `multiplicative`: 228問 (22.8%)
  - `mixed`: 214問 (21.4%)
  - `tiny`: 18問 (1.8%)

## Basics
**Overview**
- 48個の整数レジスタ（`r[0]..r[47]`）と四則演算（`+`, `-`, `*`, 余り0の厳密 `/`）を使い、`starting_values` から `targets` に含まれる全整数を一度でもレジスタに出現させる最短プログラムを構築する組合せ最適化コンペ。
- 制約条件:
  - すべての途中計算値は `1 <= result <= value_limit`（最大 $10^{18}$）の正整数であること。
  - 1パズルあたりの命令数は最大 `4,096` 命令。
  - 評価指標は全1,000パズルの**総命令数（Total Instructions）**（小さいほど高順位）。

### puzzles.csv column information
|name|Explanation|
|---|---|
|id|パズルID（`scored_0000` 〜 `scored_0999`）|
|starting_values|初期レジスタ `r[0]..r[k-1]` に格納される正整数リスト（要素数 2〜6）|
|targets|生成すべきターゲット正整数リスト（合計 26,902個、1問あたり 1〜32個）|
|value_limit|途中計算で許容される最大値（`max(targets)` の `1.00x 〜 5.00x`）|
|registers|使用可能なレジスタ数（全1,000問で `48` 固定）|

## Log
### 20261202
- join!!
- コンペの全体像把握と人気公開NB 5本の調査を実施。
  - 公開フロンティアは `125,258` 命令、1位は `123,123` 命令で超接戦。
  - **276 / 1,000問** でターゲットが $2^{53}$ を超えており、`float64` 演算がバグの元になることを確認。

- nb001 (`santa_2026_deep_dive_eda-v4.ipynb`)
  - `practice_puzzles.csv`（200問・5ファミリー付き）を「ロゼッタストーン」として本番1,000問の隠れた問題タイプを推定するEDA & 可視化NBを作成。
  - 5-Fold Stratified CV で **89.0%** の分類精度（`independent` と `tiny` は F1 = 1.00）。
  - `sample_submission.csv`（`1,490,379` 命令）の命令内訳を解析：`/` が `1,000` 回、`*` が `26,898` 回、`-` が `0` 回、`+` が `1,462,481` 回。
  - 本番1,000問の推定ファミリーラベル付きメタデータ `puzzles_with_predicted_families.csv` を出力。

- kagglenb01 (`Santa 2026 EDA: Decoding Hidden Puzzle Families`)
  - first sub!
  - トラブル: 初回提出時、`puzzles_with_predicted_families.csv`（11列）が提出ファイルとして自動選択され `BAD_COLUMNS` エラーが発生。
  - 対策: `id, program` の2列のみを持つ `submission.csv` を明示出力して解決。
  - result
    - score: `1,490,379`
    - pubLB: `4016 / 4016`

- nb002 (`santa_2026_family_lns_solver.ipynb`)
  - スコア攻略フェーズ（`125,258` → `124k` 台狙い）へ移行。
  - 複数ソースの厳密マージ ＋ ファミリー別ボトルネック抽出（`family_z`） ＋ C++17 (`__int128` + OpenMP) Value-DAG LNS ソルバー (`lns_solver.cpp`) を実装。
  - 1/2ノード厳密ショートカット（オーバーシュート `k*T/k` 含む）、ハブ温存ビーム修復、最小レジスタ圧力スケジューリングを組み込み、全1,000問の `exact_replay` 検証まで通貫。

- 明日やること (Todo)
  - [ ] Kaggle上で公開フロンティアデータセット（`125,258`）を `Add Input` し、`kagglenb02` として全1,000問（`TOP_K_BOTTLENECKS=1000`）の C++ LNS 最適化を実行・提出する。
  - [ ] ファミリー別の削減ログを確認し、削り残しが多いファミリー（`independent`, `mixed`）特化の探索拡張（共通差分辞書・素因数シード）を追加する。
