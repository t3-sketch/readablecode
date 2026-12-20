# 重要な計算を独立した方法で確かめる

## 1. 間違えそうな処理を検証側と共有しない

評価指標、期間の境界、マスク、重み付けなど、誤ってもそれらしい結果になる処理を優先する。まず、どんな取り違えを見つけたいかを決める。

| 確かめたいこと | 比較方法 |
|---|---|
| 定義や境界条件 | 答えを手計算でき、解釈によって値が分かれる例を作る |
| 高速化した集計 | 小さな入力に限り、定義を直接たどる素朴な実装と比べる |
| 標準的な指標 | 集約単位、除外条件、同点の扱いをそろえ、検証済みのライブラリや原著の実装と比べる |
| 正解値を直接求めにくい計算 | 入力順を変えても平均が保たれるなど、定義から導ける性質を調べる |

手計算で十分なら参照実装を増やさない。性質を満たすだけでは区別できない誤りがある場合は、具体的な期待値も用意する。

## 2. Hit Rate を推薦リストから確かめる

Hit Rate@2 を「上位2曲に1曲以上の正解を含む人の割合」とする。1人1行で、各人に正解曲が1曲以上ある。1人目は2曲とも正解、2人目は2位だけ、3人目は3位だけが正解なので、期待値は 2/3。

```python
import numpy as np

rankings = [["A", "B", "C"], ["D", "E", "F"], ["A", "H", "I"]]
relevant = [{"A", "B"}, {"E"}, {"I"}]
k = 2

# 検証対象の例。各行がユーザー、各列が順位。
ranked_hits = np.array([
    [track in answers for track in ranking]
    for ranking, answers in zip(rankings, relevant, strict=True)
])
actual_hits = ranked_hits[:, :k].any(axis=1)

# 別経路で、元の曲IDと正解集合の共通部分を調べる。
def reference_hit(ranking, answers, k):
    return bool(set(ranking[:k]) & answers)

expected_hits = [
    reference_hit(ranking, answers, k)
    for ranking, answers in zip(rankings, relevant, strict=True)
]
assert expected_hits == [True, True, False]
np.testing.assert_array_equal(actual_hits, expected_hits)
assert actual_hits.mean() == 2 / 3
```

実際のテストでは検証対象の部分を本番の関数呼び出しに置き換える。3人目の1位には、1人目だけが正解とする曲 A を置いた。判定表を両方で使うと、表を作る段階で他人の正解曲を参照しても検出できない。順位の打ち切りは両経路にあるので、2位と3位の手計算がその境界を担う。ユーザーの対応付けを検証するときは、元データのIDを使って照合する。

## 3. 許容する差を決める

ID、件数、真偽値は原則として完全一致で比べる。上の例は同じ整数の比を同じ精度で求める。一般の浮動小数点計算では、データ型、値の大きさ、演算順序、結論を変える最小の差を踏まえて絶対・相対許容誤差を決め、理由を残す。ゼロ付近では絶対誤差を確認する。差が出たら、許容幅を広げる前に最初に食い違う入力や中間値を探す。

## 考え方の出典

- 計算の正しさを別経路で確かめる方法と、変更前の出力との照合の役割を参考にした。[e-eight, numerical-verification](https://github.com/e-eight/scicomp-skills/blob/2401c9f165320fb0c1fdd879b3fb63e264f138d5/skills/numerical-verification/SKILL.md)
