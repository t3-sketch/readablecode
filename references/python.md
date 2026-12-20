# Pythonの名前と関数の境界

## 1. 数式の内側と呼び出し側で語彙を選ぶ

音声特徴量とクエリの内積を求める例。式に登場する変数が何に対応するかを関数の入口で明らかにする。

```python
# 悪い例（型や処理名で名付けていて、何に対するスコアか分からない）
def compute_similarity(matrix, vector):
    return matrix @ vector

result = compute_similarity(embeddings, query)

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

## 4. 実験条件の違いが見えるところで関数を区切る

同じ履歴から、再生時間の下限だけを変えて推薦を比較する例。ここでの `select_plays` は広告を除き、指定秒数以上の再生を返す。候補曲と評価対象者は両条件で共通とする。

```python
# 条件を知るには、それぞれの関数を開く必要がある
baseline = run_baseline(history)
variant = run_variant(history)

# 共通の定義は関数に、比較したい条件は呼び出し側に置く
plays_10s = select_plays(history, min_seconds=10)
plays_30s = select_plays(history, min_seconds=30)
baseline = recommend(plays_10s, candidates, k=10)
variant = recommend(plays_30s, candidates, k=10)
```

一度しか使わない短い式や、ライブラリ関数に引数をそのまま渡す処理は、その場に置く。除外規則など、一貫して適用したい判断があるときは関数にまとめる。行数より、読み手が一つの判断を追うのに何か所開くかで決める。

似た実験でも、片方だけ候補曲の作り方が違うなら、その差を呼び出し側に残す。まだ使わない方式のために設定項目やクラスを増やさない。既存の実験基盤がある場合は、その構成を活かす。

## 考え方の出典

- 判断の優先順位と、計算を追いにくくする共通化を避ける方針を参考にした。[Enrico Toffalini, coding-style-enrico](https://github.com/EnricoToffalini/ai-skills/blob/a876e0d31bec24cf3103766113077886391703eb/coding-style-enrico/SKILL.md)
- 数学の記号と業務・研究の言葉を、想定読者に応じて使い分ける。[The Pragmatic Programmer for Machine Learning 第6章、特に6.2](https://ppml.dev/writing-code.html)
- 実験ごとの分岐が増える共通化を見直す。[Sandi Metz, The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
- 構造を足す条件と、分野の研究者が条件を変えられるかという確認を参考にした。[Sadegh Rizi, research-code-style](https://github.com/sadegh-rizi/networkbio/blob/09a11996ba5f6afbc0df8c05d9762f3fecd1145d/.claude/skills/research-code-style/SKILL.md)
- 理由が分かりにくい判断をコメントに残す方針は、コードの意図をテスト名で、採用しなかった案の理由をコメントで伝える運用に基づく。
