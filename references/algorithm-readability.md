# 数式と実装を対応させる

## 1. 手法の主要な項がコードのどこにあるか示す

推薦の関連度と意外性を重み付きで足す例。ここでは、関連度を埋め込みの内積、意外性を「1 − 履歴との類似度」と定義する。これは例題用の定義で、両者の尺度が比較できると仮定する。

$$
S(u,i) = \lambda\,\mathrm{Rel}(u,i) + (1-\lambda)\,\mathrm{Unexp}(u,i)
$$

ユーザーと曲の埋め込みはそれぞれ `[users, features]` と `[tracks, features]`。履歴との類似度は `[users, tracks]` で、行と列のID順は内積の結果と同じとする。

```python
# 項の境界が見えにくい
scores = w * (users @ tracks.T) + (1 - w) * (1 - similarity)

# λ に対応する重みを呼び出し側から渡す
def score_tracks(
    user_embeddings, track_embeddings, history_similarity, *, relevance_weight
):
    relevance = user_embeddings @ track_embeddings.T
    unexpectedness = 1 - history_similarity
    return (
        relevance_weight * relevance
        + (1 - relevance_weight) * unexpectedness
    )
```

重みが1なら関連度、0なら意外性になる。両者が異なる入力で、片方の係数を取り違えても気づけるか確認する。中間の重みでも手計算と比べる。

論文を実装するときは、確認できた式番号や節を必要な箇所に添える。数値安定性のために式を変形したら、どの項に対応し、なぜ変形したかを短く記す。近似や正規化の追加で値が変わる場合は、実験条件の変更として扱う。

## 2. 処理の順序で意味が変わる箇所を見せる

「未聴の曲から上位2曲を選ぶ」例。スコア順のリストが重複のない曲IDを持つとする。

```python
ranked_tracks = ["A", "B", "C"]
heard_tracks = {"A"}
k = 2

# 先に上位2曲に絞ると、残るのは B だけ
remaining = [track for track in ranked_tracks[:k] if track not in heard_tracks]

# 未聴曲に絞ってから上位2曲を取る
unheard_tracks = [track for track in ranked_tracks if track not in heard_tracks]
recommendations = unheard_tracks[:k]
assert recommendations == ["B", "C"]
```

候補の絞り込みと順位の打ち切りを別の手順として読めるようにする。既存の実験が「上位2曲から既聴曲を除く」定義なら、先の順序を維持する。大規模な計算では、同じ順序関係が追えれば、途中の全配列をメモリに保持する必要はない。

## 考え方の出典

- アルゴリズムの手順を追えるように関連する処理を近くに置く。[Yanbo Zhang, vibe-research-coding](https://github.com/Zhangyanbo/vibe-research-skill/blob/174a799206b44ceb3b395933fd1e434d8bff70a2/skills/vibe-research-coding/SKILL.md)
