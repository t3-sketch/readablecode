# SQLの中間表と対象者

## 1. 中間表の名前で1行の意味を伝える

再生した日の平均再生回数を会員ごとに求める。`played_on` は再生日。途中の表は1会員・1日につき1行になる。

```sql
-- 悪い例
SELECT member_id, AVG(n) AS mean_plays_per_active_day
FROM (
    SELECT member_id, played_on, COUNT(*) AS n
    FROM plays GROUP BY 1, 2
) t
GROUP BY member_id;

-- 良い例
WITH plays_per_active_day AS (
    SELECT member_id, played_on, COUNT(*) AS play_count
    FROM plays
    GROUP BY member_id, played_on
)
SELECT member_id, AVG(play_count) AS mean_plays_per_active_day
FROM plays_per_active_day
GROUP BY member_id;
```

ある日に3回、翌日に0回、その翌日に1回なら、このクエリでは2回になる。暦日平均の4/3回を出すには、再生のない日も含む観測期間を定義する必要がある。

## 2. 誰を残すかが分かるように結合する

全会員を対象に、30秒以上の再生回数を求める。会員表は1会員1行、再生IDは欠損がないとする。

```sql
-- 悪い例
SELECT m.member_id, COUNT(p.play_id) AS play_count
FROM members m
LEFT JOIN plays p ON p.member_id = m.member_id
WHERE p.seconds >= 30
GROUP BY m.member_id;

-- 良い例
SELECT m.member_id, COUNT(p.play_id) AS play_count
FROM members m
LEFT JOIN plays p
    ON p.member_id = m.member_id
   AND p.seconds >= 30
GROUP BY m.member_id;
```

**結果が変わる例。** 条件を `WHERE` に置くと、該当する再生のない会員が消える。`ON` に置くと会員が残り、`COUNT(p.play_id)` は0になる。元の仕様が再生者限定なら、対象者を広げる前に影響を伝える。

## 3. 最初の1件をどう決めたか示す

同じ時刻の再生が複数ある例。ここでは最小の再生IDを選ぶという規則が合意済みとする。

```sql
-- 悪い例
SELECT member_id, play_id,
       ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY played_at) AS rn
FROM plays;

-- 良い例
SELECT member_id, play_id,
       ROW_NUMBER() OVER (
           PARTITION BY member_id
           ORDER BY played_at, play_id
       ) AS rn
FROM plays;
```

**同時刻の行に差が出得る例。** IDで決めた順序は観測上の前後を保証しない。初回の経路が研究上重要なら、同時刻に経路が混在する行を除外するなど、元の実験が採った規則を守る。

## 考え方の出典

- 処理の意味に沿ってCTEに名前を付ける。[人間のためのリーダブルSQL](https://zenn.dev/tenajima/articles/47b3bc2f99cd89)
- 1行の意味を起点に主キーと集計単位を考える。[dbt Labs, Guide to data grain](https://www.getdbt.com/blog/guide-to-data-grain)
- 同時刻の例は、推薦経由と自発再生を扱った今回の研究コードをもとにした独自の題材。
