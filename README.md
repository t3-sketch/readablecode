# readablecode

データサイエンス・機械学習の学習者や研究者のためのコーディングエージェント用スキルです。AIが生成するコードを読みやすくし、計算過程を理解する際の認知負荷を下げることを目的としています。

**学習者や研究者がコードを上から下に読んで、何を、どんな条件で、どう計算したのかを自分で確かめられるようにすること**を目指しています。

このスキルは実装の正確性そのものを追求・保証するものではありません。検証に関する指針も、人間が計算の意味や妥当性を理解し、自分で判断しやすくするために設けています。

## インストール

[skills CLI](https://github.com/vercel-labs/skills) を使う場合は、以下のコマンドを実行して利用するエージェントを選択してください。Node.js が必要です。

```sh
npx skills add t3-sketch/readablecode
```

すべてのプロジェクトで使いたい場合は `-g` を付けます。

```sh
# Codex
npx skills add t3-sketch/readablecode -g -a codex

# Claude Code
npx skills add t3-sketch/readablecode -g -a claude-code
```

### Gitによるインストール

Gitだけでもインストールできます。`SKILL.md` と `references/` を含むフォルダ全体を、利用するエージェントのスキルディレクトリに置きます。

```sh
# Codex
git clone https://github.com/t3-sketch/readablecode.git ~/.agents/skills/readablecode

# Claude Code
git clone https://github.com/t3-sketch/readablecode.git ~/.claude/skills/readablecode
```

プロジェクト単位で使う場合は、プロジェクト内の `.agents/skills/readablecode` または `.claude/skills/readablecode` に配置してください。Gitでインストールした場合は、クローン先で `git pull` を実行すると更新できます。

## 使い方

新しいエージェントセッションを開始し、Codexでは `$readablecode`、Claude Codeでは `/readablecode` を指定します。関連する作業で自動的に呼び出されることもあります。

依頼例

- `$readablecode` この分析コードを、集計対象と分母が追えるように整理して。
- `$readablecode` このPyTorchモデルのテンソルの軸と各演算の意味が分かるようにして。
- `$readablecode` Recall@K の実装が定義どおりか、小さなデータで検証して。
- `$readablecode` Notebookのセルを再実行しても結果が変わらないかレビューして。

## 何を重視するか

方針が衝突したときは、以下の順に判断します。

1. 数学的・統計的・科学的な正しさ
2. 再現性と計算過程の透明性
3. 上から下に読んで理解できること
4. コードの簡潔さ
5. 実際に必要な計算効率
6. 汎用性・抽象化・拡張性

例えば、ユーザー別の再生回数を集計する場合、途中のデータに名前を付けると平均の分母が明確になります。

```python
# 変更前
avg = plays.groupby("member_id").size().mean()

# 変更後
plays_per_listener = plays.groupby("member_id").size()
mean_plays_per_listener = plays_per_listener.mean()
```

この平均の対象は再生した会員です。再生していない会員も含める場合は、対象者の定義と集計方法を別途確認します。

## スキルの構成

[SKILL.md](SKILL.md) に基本原則と、生成コードで起きやすい失敗をまとめています。エージェントは作業に応じて以下の参照資料を読みます。

| 参照資料 | 扱う内容 |
|---|---|
| [認知負荷](references/cognitive-load.md) | 条件や中間結果の命名、定義の局所性 |
| [アルゴリズム](references/algorithm-readability.md) | 数式と実装の対応、処理順序 |
| [Python](references/python.md) | 命名、関数の境界、過剰な抽象化 |
| [pandas](references/pandas.md) | 集計単位、結合、欠損、分母 |
| [SQL](references/sql.md) | 中間表、結合条件、評価対象者 |
| [テンソル](references/tensor.md) | 形状、軸、ブロードキャスト、PyTorch |
| [評価](references/evaluation.md) | データリーク、評価指標、変更前後の比較 |
| [独立した検証](references/numerical-verification.md) | 手計算、参照実装、数値誤差 |
| [Notebook](references/notebook.md) | 実験条件、セルの再実行、計算と描画の分離 |

## 参考にしたスキル

各参照資料に、考え方の出典と関連文献を記載しています。主に以下の公開スキルも参考にしました。

- [Yanbo Zhang — vibe-research-coding](https://github.com/Zhangyanbo/vibe-research-skill/blob/174a799206b44ceb3b395933fd1e434d8bff70a2/skills/vibe-research-coding/SKILL.md)
- [Enrico Toffalini — coding-style-enrico](https://github.com/EnricoToffalini/ai-skills/blob/a876e0d31bec24cf3103766113077886391703eb/coding-style-enrico/SKILL.md)
- [Matthias Fey — python-pytorch-coding](https://github.com/rusty1s/dotfiles/blob/269a0fbfa580c82fd03fadd01fcd150296973bfc/skills/python-pytorch-coding/SKILL.md)
- [e-eight — numerical-verification](https://github.com/e-eight/scicomp-skills/blob/2401c9f165320fb0c1fdd879b3fb63e264f138d5/skills/numerical-verification/SKILL.md)
- [Sadegh Rizi — research-code-style](https://github.com/sadegh-rizi/networkbio/blob/09a11996ba5f6afbc0df8c05d9762f3fecd1145d/.claude/skills/research-code-style/SKILL.md)
