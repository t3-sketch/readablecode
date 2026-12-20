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

## 4. 順位を取る軸と、返り値の意味を示す

各行がユーザー、各列が候補曲。全員で列の順序が共通で、候補は10曲以上あるとする。

```python
# 悪い例
v, i = torch.topk(x, 10, 1)

# 良い例
# scores: [users, candidate_tracks] → 各出力: [users, 10]
top_scores, top_columns = scores.topk(k=10, dim=1)
top_track_ids = candidate_track_ids[top_columns]
```

`top_columns` はスコア表の列位置。曲IDとの混同を防ぐため、変換箇所を見せる。引数の順番だけでは意味が曖昧ならキーワードで渡す。同点時の順序が評価に影響するなら、実験で定めた規則を確認する。

## 5. PyTorch で挙動が変わりやすい境界を確かめる

- **デバイスと精度**。積や和を取る前に、入力と新しいテンソルの `device` と `dtype` を確認する。同じ属性のゼロ配列が必要なら `torch.zeros_like(scores)` が使える。途中での不要な CPU 転送や、集計精度を変えるキャストを避ける。
- **学習と推論**。`model.eval()` は Dropout などの挙動を切り替える。勾配が不要な推論区間には `torch.no_grad()` などを使う。勾配を使う分析や、後続の学習に必要な経路を切らない。
- **乱数**。サンプリングの再現が必要なら、対応する演算に外部から `torch.Generator` を渡す。比較のために乱数列をそろえるときは、生成器の状態が呼び出しごとに進むことに注意する。
- **ベクトル化**。軸と演算の対応が追える形を選ぶ。ループをまとめるときは、集約対象、マスク、勾配の扱いが保たれるかを小さな入力で確かめる。

## 考え方の出典

- 引数名、形状、デバイス、勾配、乱数の扱いを参考にした。[Matthias Fey, python-pytorch-coding](https://github.com/rusty1s/dotfiles/blob/269a0fbfa580c82fd03fadd01fcd150296973bfc/skills/python-pytorch-coding/SKILL.md)
- テンソルを読むときに名前と形状を手がかりにする。[AllenNLP Style Guide · Readability](https://github.com/allenai/allennlp/blob/main/STYLE.md)
- 軸の対応を言葉で表す考え方を、既存のPyTorchの演算に応用した。[einops tutorial · Basics](https://einops.rocks/1-einops-basics/)
