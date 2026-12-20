# 読み手が覚えておくことを減らす

## 1. 一つの式に複数の判断を詰め込まない

再生履歴を作る例。「予測時に使えるか」と「再生として数えるか」は別々に変更され得る。読み手が使う言葉でそれぞれに名前を付ける。

```python
# 悪い例
history = events.loc[
    (events["played_at"] < prediction_time)
    & (events["seconds"] >= min_play_seconds)
    & ~events["is_ad"]
]

# 良い例
before_prediction = events["played_at"] < prediction_time
counts_as_play = (events["seconds"] >= min_play_seconds) & ~events["is_ad"]
history = events.loc[before_prediction & counts_as_play]
```

一度しか使わない条件でも、名前が判断の意味を伝えるなら切り出す価値がある。`is_ad` のように列名で意味が通る部分はそのまま使える。

## 2. 境界の判断を式から読み取れるようにする

`pairs.py` の活動日数を簡略化した例。開始日と終了日は異なる。`prefix[u, d]` はユーザー u の d 日目より前の活動日数。`sd` と `ed` は開始日と終了日、`start` と `end` は秒単位の時刻。`first` と `last` はユーザー・日ごとの最初と最後の再生時刻を持つ NumPy 配列。

```python
# 悪い例
count = (prefix[u, ed] - prefix[u, sd + 1]
         + (last[u, sd] >= start) + (first[u, ed] <= end))

# 良い例
start_day, end_day = sd, ed
interior_days = prefix[u, end_day] - prefix[u, start_day + 1]
active_on_start = last[u, start_day] >= start
active_on_end = first[u, end_day] <= end
active_days = interior_days + active_on_start + active_on_end
```

開始日には開始時刻以降の再生が1件でもあればよいので、最後の再生を見る。終了日は逆に最初の再生を見る。実際の実装では日付を計算する行から `start_day`、`end_day` と名付ける。

## 3. 読み手に対応表を暗記させない

入力の経路コードが推薦で0、自発で1と決まっている例。意味を解釈する箇所で列の名前に翻訳する。

```python
# 悪い例（名前がコードの値を繰り返すだけで、意味を対応表に頼る）
route_0_events = events.loc[events["route"] == 0]
route_1_events = events.loc[events["route"] == 1]

# 良い例
recommended_plays = events.loc[events["route"] == 0]
organic_plays = events.loc[events["route"] == 1]
```

経路が増える可能性があるなら、0以外をすべて自発扱いする変更で対象が変わる点に注意する。

## 考え方の出典

- 複合条件に意味を持たせ、定義を行き来する回数を減らす。[Cognitive load is what matters · AIエージェント向け指示書](https://github.com/zakirullin/cognitive-load/blob/main/README.agents.md)
- 周辺の文脈への依存と、読み手がすでに知っていることを意識する。[はらだ「可読性を高める2つの大きな方向性」](https://zenn.dev/n_harada/articles/readability-guideline)

例2は手元の研究コードの比較で使った処理を再構成したもの。各例は機械学習・分析向けに書き起こした。
