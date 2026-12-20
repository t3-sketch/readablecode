# Pythonの名前と関数の境界

## 1. 数式の内側と呼び出し側で語彙を選ぶ

音声特徴量とクエリの内積を求める例。式に登場する変数が何に対応するかを関数の入口で明らかにする。

```python
# 悪い例
def calc(x, y):
    return x @ y

s = calc(embeddings, query)

# 良い例
def score_tracks(track_embeddings, query_embedding):
    return track_embeddings @ query_embedding

track_scores = score_tracks(embeddings, query)
```

`X_train` や `k` など周囲で意味が通じる表記は維持する。型や単位が曖昧な量には `elapsed_seconds` のように単位を含める。

## 2. 分母を確かめるだけで別関数を開かせない

再生者が1人以上の例。読み手が知りたいのは有料会員の割合を誰について計算したか。

```python
# 悪い例
def ratio(a, b):
    return a / b

rate = ratio(paid_listener_count, listener_count)

# 良い例
paid_share_of_listeners = paid_listener_count / listener_count
```

ゼロ件時の扱いなど、複数の呼び出し元でそろえる方針がある場合は、方針を表す名前の関数にまとめる。

## 3. 素直に見える別案を避けた理由を書く

ログの解像度が秒単位で、同じ秒の順序を復元できない仕様を想定する。

```python
# 悪い例
# 予測時刻より前の行を選ぶ。
history = events.loc[events["played_at"] < prediction_time]

# 良い例
# ログは秒単位で、予測と同じ秒の再生は前後関係を判別できない。
history = events.loc[events["played_at"] < prediction_time]
```

判断の理由は仕様や実験記録で確かめる。経緯が不明なら確認できた事実だけを記す。

## 考え方の出典

- 数学の記号と業務・研究の言葉を、想定読者に応じて使い分ける。[The Pragmatic Programmer for Machine Learning 第6章、特に6.2](https://ppml.dev/writing-code.html)
- 実験ごとの分岐が増える共通化を見直す。[Sandi Metz, The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
- 理由が分かりにくい判断をコメントに残す方針は、コードの意図をテスト名で、採用しなかった案の理由をコメントで伝える運用に基づく。
