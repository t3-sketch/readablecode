# Notebookで分析の過程をたどる

## 1. 結果を左右する条件を実行箇所に置く

「最低何秒の再生を数えるか」を変えて比較する例。実験条件は設定セルか呼び出し側で見えるようにする。

```python
# 悪い例
def select_plays(events):
    return events.loc[events["seconds"] >= threshold]

selected = select_plays(events)

# 良い例
def select_plays(events, *, min_seconds):
    return events.loc[events["seconds"] >= min_seconds]

selected = select_plays(events, min_seconds=30)
```

元の `threshold` が30のときに一致する。しきい値の定義セルだけを更新しても、計算済みの `selected` は変わらない。共有前には新しいカーネルで上から再実行する。

## 2. 図を作る前の表を確かめられるようにする

再生者ごとの日別再生数の分布を調べる。変換が意図どおりか確かめるため、図の元表を取り出せるようにする。

```python
# 悪い例
plays.groupby(["member_id", "played_on"]).size().describe()

# 良い例
plays_by_member_day = (
    plays.groupby(["member_id", "played_on"]).size().rename("play_count")
)
display(plays_by_member_day.head())
display(plays_by_member_day.describe())
```

途中の表から1人・1日を選んで元の行数と照合する。実験に関係する変化が分かるだけの行と列を表示する。

## 3. 比較条件と対象件数を結果のそばに残す

再聴判定の上限だけを7日と90日に変える例。両方の評価対象を同じ起点に固定する実験を想定する。ここではpandasを使う。各表の `pair_id` は一意で、`label_c` は欠損のない0または1とする。

```python
# 悪い例
print(labels_7["label_c"].mean(), labels_90["label_c"].mean())

# 良い例
ids_7 = labels_7["pair_id"].sort_values().tolist()
ids_90 = labels_90["pair_id"].sort_values().tolist()
assert ids_7 == ids_90
for horizon_days, labels in [(7, labels_7), (90, labels_90)]:
    positive_rate = labels["label_c"].mean()
    print(f"上限{horizon_days}日 / 起点{len(labels)}件 / 自発再聴率{positive_rate:.2%}")
```

上限だけの違いと言える根拠を、対象IDの比較で示す。Notebookには問い、変えた条件、結果、解釈を残す。同じ定義の計算を繰り返す場合は、独立して検証できる関数に切り出す。

## 4. 高コストな実験の結果から図を作り直せるようにする

モデルの学習に時間がかかり、図の調整を繰り返す場合は、実験ごとに図の元表を保存する。例えば、横軸を推薦件数、縦軸を Hit Rate とする図なら、各行に推薦件数、ヒットした人数、評価対象人数を残す。データの版、分割条件、乱数シードを実験記録と対応付ける。

描画用のセルやスクリプトでは、対象の実験を明示して保存済みの表を読む。新しいカーネルで学習を実行せずに図を再生成でき、分母と条件が意図した実験に一致することを確かめる。軽い探索では元表と図を隣のセルに置くだけでよい。

## 5. 同じセルを再実行しても結果が変わらないようにする

再生時間を秒から分に直す例。Notebookでは同じセルを何度も実行するので、入力の列や変数を上書きしない。

```python
# 悪い例（2回実行すると、分に直した値をさらに60で割る）
plays["seconds"] = plays["seconds"] / 60

# 良い例
plays["play_minutes"] = plays["seconds"] / 60
```

120秒の再生は、良い例なら何度実行しても2分のまま。悪い例では2回目に1/30になり、列名も中身と食い違う。新しいカーネルで上から1回ずつ実行する確認では見つからないので、変換したセルを2回続けて実行し、要約統計が変わらないことを確かめる。`inplace=True`、`pop`、セルの外で作ったリストへの `append` も同じ問題を起こす。元のデータは残し、新しい列名か新しい変数に書き出す。

## 考え方の出典

- 計算結果を保存して描画を独立させる考え方を参考にした。[Yanbo Zhang, vibe-research-coding](https://github.com/Zhangyanbo/vibe-research-skill/blob/174a799206b44ceb3b395933fd1e434d8bff70a2/skills/vibe-research-coding/SKILL.md)
- 読み手に合わせた構成、判断過程の記録、意味のあるセル分割を参考にした。[Ten Simple Rules for Writing and Sharing Computational Analyses in Jupyter Notebooks](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007007)
- 熟練者がデータ変換の仮説を確かめていた観察結果を、途中出力の例に応用した。[Expert Practices that Enable Effective Code Comprehension in Data Science](https://lau.ucsd.edu/pubs/2025_sigcse_experts_vs_novices_SIGCSE.pdf)
- 再実行時にセルの順番が影響する事例を確認する。[Assessing and Restoring Reproducibility of Jupyter Notebooks](https://research.monash.edu/en/publications/assessing-and-restoring-reproducibility-of-jupyter-notebooks/)
- データをその場で書き換えず、再実行で結果が変わらないようにする方針を参考にした。[Sadegh Rizi, research-code-style](https://github.com/sadegh-rizi/networkbio/blob/09a11996ba5f6afbc0df8c05d9762f3fecd1145d/.claude/skills/research-code-style/SKILL.md)
