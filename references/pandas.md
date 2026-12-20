# DataFrameの1行と集計の分母

## 1. 1行の単位が変わる場所で名前を付ける

再生ログを会員別に集計すると、再生しなかった会員は結果に現れない。ここでは会員IDに欠損がなく、再生者が1人以上いるとする。

```python
# 悪い例
avg = plays.groupby("member_id").size().mean()

# 良い例
plays_per_listener = plays.groupby("member_id").size()
mean_plays_per_listener = plays_per_listener.mean()
```

会員別の再生回数が3、1、0なら、再生者の平均は2回。全会員の平均は4/3回。集計対象を変更する場合は、どの値が変わるかも示す。

## 2. マスタを結合するときはキーと対応関係を示す

再生ログに曲名を足す。両表で共通の列は `track_id` だけで、曲マスタは1曲1行とする。

```python
# 悪い例
result = plays.merge(tracks, how="left")

# 良い例
plays_with_titles = plays.merge(
    tracks,
    on="track_id",
    how="left",
    validate="many_to_one",
)
```

`validate` を加えると、右表のキーが重複したときに例外になる。既存コードの整理なら、まず重複の有無と結合後の再生ID別の件数を確認する。

## 3. 欠損を埋める理由が列ごとに違うときは列を指定する

会員表に集計値を左結合した結果を想定する。未再生なら回数は0、年齢が分からなければ欠損のままとする。

```python
# 悪い例
filled = member_stats.fillna(0)

# 良い例
filled = member_stats.fillna({"play_count": 0})
```

**結果が変わる例。** 年齢も0にしていた場合、列を限定すると年齢の平均や年齢別の人数が変わる。未再生とログ欠落を区別できる場合に限り、未再生の回数を0とする。

## 考え方の出典

- 分子・分母と除外した対象を確かめる。[Google, Good Data Analysis](https://developers.google.com/machine-learning/guides/good-data-analysis)
- 暗黙の結合条件が問題を招くケースを確認する。[Code Smells for Machine Learning Applications `4.6](https://arxiv.org/pdf/2203.13746)
- キーの重複検査と欠損キーの扱いを確認する。[pandas.merge](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
