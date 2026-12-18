---
title: "Soccermaticsで学ぶサッカーデータ分析 第3回｜ドイツ対日本のシュートマップを描いてみた"
emoji: "⚽"
type: "tech"
topics: ["python", "jupyter", "mplsoccer", "サッカー"]
published: false
---

## 今回の学習テーマ

[第2回](https://github.com/winuim/football-analytics-notes/blob/main/articles/soccermatics-02-events.md)で、2022年のワールドカップのドイツ対日本は、シュート数が26対12、スコアが1対2だったことを確かめました。

本数はドイツが日本の倍以上。では、打った場所にはどんな違いがあるのでしょうか。今回は、前回数えた38本をピッチに置いてみました。

## Plotting shots の要点

Soccermatics の [Plotting shots](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingShots.html) では、イベントからシュートを選び、打った位置に印をつけます。ここで使うのはボールが最後に到達した位置ではなく、シュートが始まった位置を示す `location` です。

[第1回](https://github.com/winuim/football-analytics-notes/blob/main/articles/soccermatics-01-setup.md)で描いた横向きのピッチでは、左上が原点で、右に進むと x が、下に進むと y が増えました。今回使う `VerticalPitch` では両チームとも上に攻める向きにそろえます。座標の変換は mplsoccer に任せて、コードではそのまま x、y の順に渡します。

## 実行コード

[環境構築の手順](https://github.com/winuim/football-analytics-notes#readme)に沿ってリポジトリのルートで `uv sync --locked`、`uv run jupyter notebook` を実行し、[notebooks/02_shots.ipynb](https://github.com/winuim/football-analytics-notes/blob/main/notebooks/02_shots.ipynb) を開きます。上から順に Shift + Enter で実行できます。

### 1. 前回と同じ試合を開く

2022年11月23日のドイツ対日本の試合 ID は `3857284` です。第2回で保存した JSON を使い、手元にない場合だけ同じ版をダウンロードします。

```python
import json
from pathlib import Path
from urllib.request import urlopen

import matplotlib.pyplot as plt
import pandas as pd
from mplsoccer import VerticalPitch

revision = "4b73468fc5b0f1950f9f66fada70ad3a4f9327cb"
base = f"https://raw.githubusercontent.com/hudl/open-data/{revision}/data"
path = Path("../data") / revision / "events/3857284.json"
if not path.exists():
    path.parent.mkdir(parents=True, exist_ok=True)
    with urlopen(f"{base}/events/3857284.json", timeout=30) as r:
        path.write_bytes(r.read())

events = json.loads(path.read_text(encoding="utf-8"))
```

### 2. シュート1本を1行にする

今回は `shot.statsbomb_xg` も取り出します。xG（得点期待値）は、その状況から打ったシュートがゴールになる確率をモデルで推定した値です。例えば xG が 0.10 なら約10%。ここでは StatsBomb が各シュートに付けた値を使います。

ゴール前を大きく表示したいので、全シュートが横120のうち x が80以上の範囲に収まるかを `assert` で確認します。xG も全行に 0〜1 の値が入っているか確かめました。

```python
shots = pd.DataFrame([
    {
        "team": e["team"]["name"],
        "x": e["location"][0],
        "y": e["location"][1],
        "goal": e["shot"]["outcome"]["name"] == "Goal",
        "xG": e["shot"]["statsbomb_xg"],
        "type": e["shot"]["type"]["name"],
    }
    for e in events if e["type"]["name"] == "Shot"
])
assert shots.x.between(80, 120).all() and shots.y.between(0, 80).all()
assert shots.xG.between(0, 1).all()

summary = shots.groupby("team").agg(
    Shots=("goal", "size"), Goals=("goal", "sum"), xG=("xG", "sum")
)
summary.round(2)
```

| team | Shots | Goals | xG |
| --- | ---: | ---: | ---: |
| Germany | 26 | 1 | 2.77 |
| Japan | 12 | 2 | 1.25 |

本数と得点は前回と一致しました。右端は PK も含めて各シュートの xG を足し、最後に小数第2位まで丸めた値です。

### 3. ゴールとそれ以外を描き分ける

**オレンジの塗りつぶしがゴール、青い輪がそれ以外**です。どちらも xG が高いほど大きく描きます。小さな xG でも印を見失わないよう、マーカーの面積を指定する `s` に一律で55を足しました。円の面積が2倍でも、xG がちょうど2倍とは限りません。

近い位置で打ったシュートは円が重なります。目で数える代わりに、描画した点の数を `get_offsets()` で、マーカーの大きさを `get_sizes()` で取り出し、チーム別の本数、得点、合計 xG と照合しました。

```python
from math import isclose

pitch = VerticalPitch(pitch_type="statsbomb", half=True, pad_bottom=-20, line_color="#879ca3",
                      linewidth=1, pitch_color="#f1f7f6")
fig, axes = plt.subplots(2, 1, figsize=(6, 8.5), dpi=140)
fig.subplots_adjust(top=0.855, bottom=0.15, hspace=0.29)
fig.suptitle("Germany  1 – 2  Japan", fontsize=20, weight="bold")
fig.text(0.5, 0.926, "FIFA World Cup   /   23 Nov 2022", ha="center")

for ax, (team, row) in zip(axes, summary.iterrows(), strict=True):
    pitch.draw(ax=ax)
    ax.set_title(f"{team}   ·   {row.Shots:.0f} shots   ·   {row.xG:.2f} xG", size=14)
    count = goals = total = 0
    for goal, color in [(False, "#16658a"), (True, "#d74816")]:
        part = shots[(shots.team == team) & (shots.goal == goal)]
        dots = pitch.scatter(
            part.x, part.y, ax=ax, s=55 + 1100 * part.xG,
            facecolors=color if goal else "none",
            edgecolors="white" if goal else color, linewidths=1.6, zorder=3,
        )
        size = len(dots.get_offsets())
        count += size
        goals += size if goal else 0
        total += ((dots.get_sizes() - 55) / 1100).sum()
    assert (count, goals) == (row.Shots, row.Goals)
    assert isclose(total, row.xG)

fig.text(0.10, 0.10, "● Goal", color="#d74816", size=12)
fig.text(0.27, 0.10, "○ No goal", color="#16658a", size=12)
fig.text(0.49, 0.10, "Larger circle = higher xG", size=11)
logo = fig.add_axes([0.34, 0.026, 0.32, 0.052])
logo.imshow(plt.imread("../images/soccermatics-02/statsbomb.png"))
logo.axis("off")
plt.show()
```

## 実行結果

![ドイツと日本のシュートマップ。上段のドイツは中央に大きなゴールの印が1つ、下段の日本は中央と右に大小2つの印がある](/images/soccermatics-03/shots.png)
*データ提供：[StatsBomb Open Data](https://github.com/hudl/open-data)。どちらも上が相手ゴールです。*

ドイツの図では、ペナルティーエリアの外、中央の弧の周りにも青い輪が並んでいます。一方、日本の12本はすべてペナルティーエリア内に収まっています。

気になったのは、日本の右上にある小さなオレンジの点です。中央の大きな点よりもゴールラインに近いのに、ずいぶん小さく見えます。ゴールになった3本だけを取り出してみました。

```python
shots.loc[shots.goal, ["team", "x", "y", "type", "xG"]].round(3).reset_index(drop=True)
```

| | team | x | y | type | xG |
| ---: | --- | ---: | ---: | --- | ---: |
| 0 | Germany | 108.0 | 40.0 | Penalty | 0.784 |
| 1 | Japan | 112.1 | 41.5 | Open Play | 0.478 |
| 2 | Japan | 117.7 | 50.2 | Open Play | 0.027 |

ドイツの中央にある大きな点は PK でした。日本の2本はどちらも流れの中から打ったシュートで、中央寄りが xG 0.478、右上が 0.027 です。

## 学んだこと・疑問点

ゴールの中心は `(120, 40)` です。右上のシュートは x が 117.7 なので、ゴールラインまでの差はわずか 2.3。一方、y は 50.2 で、ゴールの中心から横に 10.2 離れています。**ゴールラインに近いことと、ゴールの正面から打てることは別**だと、図と数字を行き来してわかりました。

合計 xG はドイツのほうが高く、実際の得点は日本のほうが多い。日本の小さなオレンジの点を見ると、得点する見込みが低くても、その1本が決まることはあると実感できます。

では、右上のシュートの xG に、角度はどれくらい影響したのでしょうか。この図からは、位置以外の条件がどう評価されたかまではわかりません。今後、教材で xG の仕組みを学ぶときに、もう一度この2本を比べてみたいです。

## 参考資料

- [Soccermatics – Plotting shots](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingShots.html)
- [StatsBomb Open Data の取得元](https://github.com/hudl/open-data/tree/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/data)・[公式ロゴ](https://github.com/hudl/open-data/tree/master/img)
- [StatsBomb の利用規約](https://github.com/hudl/open-data/blob/master/LICENSE.pdf)・[出典表示の条件](https://github.com/hudl/open-data#terms--conditions)

StatsBomb のデータを使った学習記録です。元データの再配布やデータ・分析結果の商用利用はできません。自作の Python コードには [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) を適用します。記事本文、外部データ、ロゴは対象外です。
