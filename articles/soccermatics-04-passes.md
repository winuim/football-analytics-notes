---
title: "Soccermaticsで学ぶサッカーデータ分析 第4回｜遠藤航選手のパスマップを描いてみた"
emoji: "⚽"
type: "tech"
topics: ["python", "jupyter", "mplsoccer", "サッカー"]
published: false
---

## 今回の学習テーマ

[第3回](https://github.com/winuim/football-analytics-notes/blob/main/articles/soccermatics-03-shots.md)では、2022年のワールドカップ、ドイツ対日本のシュートをピッチに描きました。シュートを打った場所は点で表せましたが、パスの場合はそこからどこにボールが動いたかも気になります。

今回は中盤の遠藤航選手を選びました。前に出すパスと後ろに戻すパスが、ピッチのどのあたりから出ているかを見比べたかったからです。

## Plotting passes の要点

Soccermatics の [Plotting passes](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingPasses.html) を参考に、1人の選手が出したパスに絞り、次の2点を矢印で結びます。

- `location` はパスを出した位置
- `pass.end_location` はそのパスが終わった位置

途中で相手にカットされた場合も、矢印の先は記録された終点です。どの味方を狙っていたかは、この2点だけではわかりません。

## 実行コード

[環境構築の手順](https://github.com/winuim/football-analytics-notes#readme)に沿ってリポジトリのルートで `uv sync --locked`、`uv run jupyter notebook` を実行します。ブラウザで [notebooks/03_passes.ipynb](https://github.com/winuim/football-analytics-notes/blob/main/notebooks/03_passes.ipynb) を開き、上から順に Shift + Enter で進めます。

### 1. 前回と同じ試合を開く

2022年11月23日のドイツ対日本（試合 ID `3857284`）です。前回保存した JSON があればそのまま使い、なければ同じ版を取得します。

```python
import json
from pathlib import Path
from urllib.request import urlopen

import matplotlib.pyplot as plt
import pandas as pd
from mplsoccer import Pitch

revision = "4b73468fc5b0f1950f9f66fada70ad3a4f9327cb"
base = f"https://raw.githubusercontent.com/hudl/open-data/{revision}/data"
path = Path("../data") / revision / "events/3857284.json"
if not path.exists():
    path.parent.mkdir(parents=True, exist_ok=True)
    with urlopen(f"{base}/events/3857284.json", timeout=30) as r:
        path.write_bytes(r.read())

events = json.loads(path.read_text(encoding="utf-8"))
```

### 2. 成功したパスの記録を探す

前回、シュートの結果は `shot.outcome.name` に入っていました。パスにも `pass.outcome` がありますが、ここで [StatsBomb の仕様書](https://github.com/hudl/open-data/blob/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/doc/StatsBomb%20Open%20Data%20Specification%20v1.1.pdf) の Pass 欄を読むと、**成功したパスでは outcome が省略される**とあります。

そこで、前後半の追加時間も含めて、遠藤選手が出したすべての `Pass` を取り出します。セットプレーも含め、種類による絞り込みはしていません。始点と終点はどちらも横120、縦80の範囲に入っているかを確認します。

```python
passes = pd.DataFrame([
    {
        "half": e["period"],
        "x": e["location"][0],
        "y": e["location"][1],
        "end_x": e["pass"]["end_location"][0],
        "end_y": e["pass"]["end_location"][1],
        "result": e["pass"].get("outcome", {}).get("name"),
    }
    for e in events
    if e["type"]["name"] == "Pass"
    and e["team"]["name"] == "Japan"
    and e["player"]["name"] == "Wataru Endo"
    and e["period"] in (1, 2)
])
for col in ["x", "end_x", "y", "end_y"]:
    assert passes[col].between(0, 120 if "x" in col else 80).all()

print(passes.result.fillna("Completed").value_counts().to_string())
```

```text
result
Completed     24
Incomplete     6
Out            1
```

`Completed` は集計結果を読みやすくするため、表示するときだけ付けた名前です。実際に結果が記録されていたのは、味方に届かなかった `Incomplete` が6本と、外に出た `Out` が1本。この7本を不成功として数えました。

もしここで結果が空の行を削除していたら、成功した24本がすべて消えてしまいます。

### 3. 前半と後半の成功率を比べる

`half` の 1 が前半、2 が後半です。`isna()` で成功した行を `True` にすると、合計がそのまま成功数になります。

```python
passes["ok"] = passes.result.isna()
summary = passes.groupby("half").ok.agg(attempts="size", completed="sum")
summary.loc["Total"] = summary.sum()
summary["rate (%)"] = (100 * summary.completed / summary.attempts).round(1)
summary
```

| half | attempts | completed | rate (%) |
| --- | ---: | ---: | ---: |
| 1 | 12 | 7 | 58.3 |
| 2 | 19 | 17 | 89.5 |
| Total | 31 | 24 | 77.4 |

試合全体では31本中24本が成功しました。前後半で本数が違うので、全体の成功率は24を31で割って77.4%です。

### 4. 丸から矢印の先までを1本として描く

前半と後半を上下に分け、どちらも日本が右に攻める向きにそろえました。左上が原点で、右へ進むと x が、下へ進むと y が大きくなります。

丸が始点、矢印の先が終点です。青緑が成功、オレンジが不成功。図が重なるところもあるので、描画した矢印の本数を `arrows.N` で取得し、前後半それぞれで表と照合しました。

```python
pitch = Pitch(pitch_type="statsbomb", pitch_color="#f2f7f5",
              line_color="#a0b3b4", linewidth=1)
fig, axes = plt.subplots(2, 1, figsize=(6, 10.5), dpi=140)
fig.subplots_adjust(top=0.855, bottom=0.11, hspace=0.19)
fig.suptitle("Wataru Endo  /  Pass map", size=19, weight="bold")
fig.text(0.5, 0.94, "Germany 1 – 2 Japan   ·   23 Nov 2022", ha="center")
fig.text(0.5, 0.905, "Japan attacks →", ha="center", size=12)

for half, ax in enumerate(axes, start=1):
    pitch.draw(ax=ax)
    row = summary.loc[half]
    ax.set_title(f"Half {half}    ·    {row.completed:.0f} / {row.attempts:.0f} completed")
    for ok, color in [(True, "#007575"), (False, "#d84a12")]:
        part = passes[(passes.half == half) & (passes.ok == ok)]
        pitch.scatter(part.x, part.y, s=20, color=color, ax=ax, zorder=3)
        arrows = pitch.arrows(
            part.x, part.y, part.end_x, part.end_y,
            ax=ax, color=color, width=2, headwidth=5, headlength=6, zorder=2,
        )
        expected = row.completed if ok else row.attempts - row.completed
        assert arrows.N == expected

fig.text(0.16, 0.082, "●→  Completed", color="#007575", size=12)
fig.text(0.53, 0.082, "●→  Unsuccessful", color="#d84a12", size=12)
logo = fig.add_axes([0.34, 0.021, 0.32, 0.04])
logo.imshow(plt.imread("../images/soccermatics-02/statsbomb.png"))
logo.axis("off")
plt.show()
```

## 実行結果

![遠藤航選手のパスマップ。上段の前半は成功7本と不成功5本、下段の後半は成功17本と不成功2本](/images/soccermatics-04/passes.png)
*データ提供：[StatsBomb Open Data](https://github.com/hudl/open-data)。上が前半、下が後半です。*

前半の図で目に留まったのが、センターサークル付近から右上のペナルティーエリア付近まで伸びる長いオレンジの矢印です。後半にもよく似た向きの長い矢印があります。こちらは青緑で、味方に届いています。

もう一度オレンジだけを追ってみると、短いものも含めて、どれも右を向いているように見えます。そこで、終点の x が始点より大きいパスを `Forward`、それ以外を `Other` として数え直しました。

```python
forward = passes.end_x > passes.x
print(pd.crosstab(forward.map({True: "Forward", False: "Other"}),
                  passes.ok.map({True: "Completed", False: "Unsuccessful"})))
```

```text
ok       Completed  Unsuccessful
row_0
Forward         13             7
Other           11             0
```

前方への20本のうち、成功は13本、不成功は7本。横か後ろに出した11本はすべて成功でした。図で見たとおり、**この試合で遠藤選手が出した不成功の7本は、すべて前方へのパス**でした。

## 学んだこと・疑問点

31本中24本が成功したという表だけでは、どちらに出したパスが届かなかったのかはわかりませんでした。矢印の色を追ってから座標に戻ってみると、x の大小を比べるだけで確かめられました。

ただ、少しだけ前に出したパスも、センターサークルから相手ゴール近くまで送ったパスも、今回の集計では同じ前方への1本です。前半と後半で、パスの距離にも違いがあったのでしょうか。成功率の差を考えるときに、もう少し掘り下げてみたいところです。

## 参考資料

- [Soccermatics – Plotting passes](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingPasses.html)
- [StatsBomb Open Data の取得元](https://github.com/hudl/open-data/tree/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/data)・[公式ロゴ](https://github.com/hudl/open-data/tree/master/img)
- [StatsBomb の利用規約](https://github.com/hudl/open-data/blob/master/LICENSE.pdf)・[出典表示の条件](https://github.com/hudl/open-data#terms--conditions)

StatsBomb のデータを使った学習記録です。元データの再配布やデータ・分析結果の商用利用はできません。自作の Python コードには [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) を適用します。記事本文、外部データ、ロゴは対象外です。
