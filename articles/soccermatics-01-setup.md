---
title: "Soccermaticsで学ぶサッカーデータ分析 第1回｜uvとJupyterでピッチに点を描いてみた"
emoji: "⚽"
type: "tech"
topics: ["python", "uv", "jupyter", "サッカー"]
published: false
---

## 今回の学習テーマ

シュート位置が `(96, 25)` と記録されていたら、ピッチのどのあたりから打ったことになるんでしょうか。

試合の記録を自分で図にして、どこからシュートを打ったのか、誰から誰にパスが渡ったのかを追えるようになりたい。そこで、サッカーを数学やデータから学べるオンライン講座 [Soccermatics](https://soccermatics.readthedocs.io/en/latest/) に沿って、手を動かした記録を残すことにしました。

初回は Python の環境を整えて、架空のシュート3本をピッチに描きます。座標を自分で決めておけば、点が思った位置に出たかを確かめられます。

## Getting Started の要点

[Getting Started](https://soccermatics.readthedocs.io/en/latest/gettingstarted.html) を読むと、講座の前半に向けて何を用意するかがわかります。Python を動かせるようにして、演習用に StatsBomb や Wyscout のデータを準備する。ピッチなどを描くときには、サッカー向けの描画ライブラリ `mplsoccer` を使います。

教材の動画には Anaconda と Spyder が登場します。今回は環境を uv でそろえ、コードのすぐ下に表や図を残せる Jupyter Notebook で進めます。実際の試合データを読み込むのは次回です。

## 環境構築と実行コード

今回確認した環境は Linux、uv 0.13.9、Python 3.12.14、Jupyter Notebook 7.7.0 です。

[uv](https://docs.astral.sh/uv/getting-started/installation/) を用意し、[学習用リポジトリ](https://github.com/winuim/football-analytics-notes) をクローンしたディレクトリで次のコマンドを実行しました。

```sh
uv sync --locked
```

これで `uv.lock` に記録したバージョンに環境をそろえます。続いて [00_setup.ipynb](https://github.com/winuim/football-analytics-notes/blob/main/notebooks/00_setup.ipynb) の3つのコードセルを順に実行します。

### 1. ライブラリを読み込む

```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mplsoccer import Pitch
```

### 2. シュート1本を表の1行にする

```python
coordinates = np.array([[96, 25], [104, 44], [110, 36]])
shots = pd.DataFrame(coordinates, columns=["x", "y"])
shots
```

最後の行に `shots` と書くと、セルの下に次の表が出ました。左端の 0、1、2 は行番号です。

| 行番号 | x | y |
| ---: | ---: | ---: |
| 0 | 96 | 25 |
| 1 | 104 | 44 |
| 2 | 110 | 36 |

### 3. ピッチに点を重ねる

```python
# StatsBomb 形式の座標系（横120、縦80、左上が原点）を使う
pitch = Pitch(pitch_type="statsbomb")
fig, ax = pitch.draw(figsize=(8, 6))
pitch.scatter(shots["x"], shots["y"], ax=ax, color="darkorange", s=100)
plt.show()
```

`pitch_type="statsbomb"` で指定しているのは、ピッチ上の位置を表す座標の取り方です。点の位置には先ほど自分で入力した値を使います。`draw` で受け取った `ax` を `scatter` に渡して、同じピッチに点を重ねました。

## 実行結果

![右ゴール側のペナルティーエリアの外に1点、中に2点が描かれたピッチ](/images/soccermatics-01/pitch.png)
*架空のシュート3本。Notebook の出力をそのまま掲載しています。*

冒頭の `(96, 25)` は、オレンジ色の3点のうち一番左上、ペナルティーエリアの少し外にありました。残りの2点はエリア内です。

ここで表の2行目と3行目を見比べてみます。`(110, 36)` は `(104, 44)` より右にあり、少し上にあります。左上が原点なので、**x が増えると右へ、y が増えると下へ**進みます。表の中で一番大きい y は 44。図でも一番下の点に対応しています。

## つまずいた点と学んだこと

今回は、全セルをまとめて実行して結果を元のファイルに保存するために、次のコマンドを使いました。再実行すると保存済みの出力も上書きされます。

```sh
uv run jupyter nbconvert --execute --inplace notebooks/00_setup.ipynb
```

最初は Python の実行を担うカーネルが起動するところで `PermissionError` が出ました。今回の作業環境では、カーネルが使うローカル通信が制限されていました。ローカル通信を許可した環境で同じコマンドを実行すると、コードを変えずに表と図を保存できました。

描いてみて、座標を読むときはまず原点と軸の向きを確かめる理由がわかりました。例えば y の上下を逆に読んでも、点の数は3つのままです。件数に加えて、位置がわかっている1本を図の上で探すと、向きまで確認できます。

次回は StatsBomb Open Data から1試合分のイベントを読み込み、どの項目を見れば「いつ、誰が、何をしたか」を追えるのかを確かめます。

## 参考資料

- [Soccermatics – Getting Started](https://soccermatics.readthedocs.io/en/latest/gettingstarted.html)
- [Soccermatics 公式リポジトリと利用条件](https://github.com/soccermatics/Soccermatics#readme)
- [環境構築の手順](https://github.com/winuim/football-analytics-notes#readme)・[実行結果を保存した Notebook](https://github.com/winuim/football-analytics-notes/blob/main/notebooks/00_setup.ipynb)

掲載した Python コードは自作で、[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) で提供します。記事本文はこの許諾の対象外です。
