# 学習条件と評価指標を確かめる

## 1. どのデータから基準を学んだかを見せる

標準化の例。先に分割し、学習データだけで基準を学ぶ。学習と適用を近くに置き、どちらのデータかを名前で示す。

```python
# 悪い例（名前は明快だが、検証データも平均と分散の計算に入る）
features_scaled = scaler.fit_transform(features)
X_train, X_valid = train_test_split(features_scaled, test_size=0.2, random_state=0)

# 良い例
X_train, X_valid = train_test_split(features, test_size=0.2, random_state=0)
X_train_scaled = scaler.fit_transform(X_train)
X_valid_scaled = scaler.transform(X_valid)
```

学習値を1と3に固定し、検証値だけを5から101に変える。`scaler.mean_` がどちらも2のままなら、検証データは基準に入っていない。値が動けば、基準を決める範囲を調べる。

## 2. 指標の定義が分かれる小さな例を作る

ここでのHit Rate@10は、上位10曲のどこかに正解があるユーザーの割合。評価対象は3人で、各人に少なくとも1曲の正解がある。各行が1人、各列が順位を表す。

```python
# 悪い例
assert 0 <= hit_rate_at_10(ranked_hits) <= 1

# 良い例
ranked_hits = np.zeros((3, 10), dtype=bool)
ranked_hits[0, :2] = True
ranked_hits[1, 9] = True
assert np.isclose(hit_rate_at_10(ranked_hits), 2 / 3)
```

正解した枠の割合は3/30、正解を1曲以上含む人の割合は2/3。別の計算でも範囲だけのテストは通る。正解候補自体がない人を除外するかどうかは、実験の定義を確認する。

## 3. 結果を保つときは、平均に隠れる差を調べる

変更前後のユーザー別判定を、ユーザーIDが一意の真偽値のSeriesで持つ例。

```python
# 悪い例
assert old_hits.mean() == new_hits.mean()

# 良い例
pd.testing.assert_series_equal(
    old_hits.sort_index(),
    new_hits.sort_index(),
)
```

正解曲を推薦できた人がAさんからBさんに入れ替わっても、2人の平均は50%のまま。推薦順位まで保つ依頼なら、IDと順位も照合する。浮動小数点の差を許す場合は、元の処理のばらつきと用途から許容範囲を決める。

## 4. 確かめたいことに合わせて比較相手を選ぶ

- **整理しても結果が変わらないか**。変更前の実装と同じ入力で、ユーザー別の出力や対象IDを比べる。
- **指標の定義どおりか**。手計算や元の推薦リストから求めた値と比べる。変更前の実装にも同じ誤りがあり得る。

例えば、上位10曲への切り詰めを検証するなら、11位にだけ正解がある人を含める。すでに10列に切り詰めた表だけを渡すと、11位まで数えるバグを見逃す。[独立した検証](numerical-verification.md)に、正解判定の作成から調べる例を示す。

## 考え方の出典

- 学習・検証の境界と変換の一貫性を確認する。[scikit-learn, Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
- クエリ別のヒット、上位K件、正解が空のときの扱いを確認する。[TorchMetrics, Retrieval Hit Rate](https://lightning.ai/docs/torchmetrics/stable/retrieval/hit_rate.html)
- 変更前の出力を記録し、小さな変更ごとに確かめる。[Harvard Kempner Institute, Refactoring Research Code into Packages](https://handbook.eng.kempnerinstitute.harvard.edu/s5b_agentic_ai_workflows/refactoring_into_packages.html)
