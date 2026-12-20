# テンソルの軸と形状

## 1. 集約前後で何が残るか示す

全曲のフレーム長が等しい例。読み手が別の場所まで戻らずに、フレームを平均して曲の表現を得ると分かるようにする。

```python
# 悪い例
x = x.mean(dim=1)

# 良い例
# frame_embeddings: [batch, frames, embedding_dim]
track_embeddings = frame_embeddings.mean(dim=1)
```

入力が `[2, 3, 4]` なら結果は `[2, 4]`。可変長データでは、パディングを平均に含める仕様かを確認する。マスクを加えると値が変わり得る。

## 2. 次元の並べ替えを入力と出力の対応で示す

入力はバッチ、時刻、特徴量の順。時間方向の畳み込みに渡すために時刻と特徴量の位置を交換する。

```python
# 悪い例
y = x.permute(0, 2, 1)

# 良い例
# [batch, time, channels] → [batch, channels, time]
conv_input = frame_features.transpose(1, 2)
```

この例は3次元に限る。軸の並べ替えには `permute` も使える。既存の慣用表現で対応が明確なら、その形を維持する。

## 3. ブロードキャストの対象を明らかにする

曲ごとの重みを、その曲の全特徴量に掛ける。入力は `[tracks, features]`、重みは `[tracks]`。

```python
# 悪い例
weighted = x * w[:, None]

# 良い例
weight_per_track = track_weights.unsqueeze(1)
weighted_embeddings = track_embeddings * weight_per_track
```

`[3, 4]` と `[3, 1]` の積は `[3, 4]`。軸を取り違えたときに気づけるよう、テストでは曲数と特徴量数を別の値にする。

## 考え方の出典

- テンソルを読むときに名前と形状を手がかりにする。[AllenNLP Style Guide · Readability](https://github.com/allenai/allennlp/blob/main/STYLE.md)
- 軸の対応を言葉で表す考え方を、既存のPyTorchの演算に応用した。[einops tutorial · Basics](https://einops.rocks/1-einops-basics/)
