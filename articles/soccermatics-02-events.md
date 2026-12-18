---
title: "Soccermaticsで学ぶサッカーデータ分析 第2回｜StatsBomb Open Dataで日本の最初のシュートを探してみた"
emoji: "⚽"
type: "tech"
topics: ["python", "jupyter", "pandas", "サッカー"]
published: false
---

## 今回の学習テーマ

2022年のワールドカップ、ドイツ対日本。日本が最初にシュートを打ったのは、いつ、誰だったのでしょうか。

[第1回](https://github.com/winuim/football-analytics-notes/blob/main/articles/soccermatics-01-setup.md)では、架空のシュート3本をピッチに描きました。今回は自分で座標を入力する代わりに、実際の試合記録からシュートを探します。

最初の2本を順番に取り出すと、時間を表す数字が **50、49** と小さくなりました。順番を間違えたのかと思い、前半と後半を区別して見てみました。

データ提供：[StatsBomb Open Data](https://github.com/hudl/open-data)

![StatsBomb](/images/soccermatics-02/statsbomb.png)

## Using Statsbomb の要点

Soccermatics の [Getting Started](https://soccermatics.readthedocs.io/en/latest/gettingstarted.html) で紹介された StatsBomb のデータを、[Using Statsbomb](https://soccermatics.readthedocs.io/en/latest/gallery/plot_UsingStatsbomb.html) の流れに沿ってたどります。

選手の名前を探すにも、まずはどの試合の記録を開くかを決める必要があります。そこで使うのが次の4種類のファイルです。

- `competitions` で大会とシーズンの ID を調べる。
- `matches` でその大会・シーズンの試合一覧から対戦カードを選ぶ。
- `events` でその試合のパスやシュートなどの記録を読む。
- `lineups` で同じ試合の選手 ID と名前を照合する。

教材では mplsoccer の `Sbopen` を使っています。今回はファイル名のどこに ID が入るかを確かめたくて、公開 JSON を直接読みました。

## 実行コード

[リポジトリの環境構築手順](https://github.com/winuim/football-analytics-notes#readme)に沿って、ルートで `uv sync --locked`、`uv run jupyter notebook` の順に実行します。ブラウザで [notebooks/01_events.ipynb](https://github.com/winuim/football-analytics-notes/blob/main/notebooks/01_events.ipynb) を開き、上から順に Shift + Enter で実行できます。

### 1. 大会とシーズンを選ぶ

同じ試合を後から確認できるように、取得先を GitHub の特定のコミットに固定しました。初回はインターネット経由で取得し、2回目からは手元の `data/` に保存したファイルを読みます。

```python
import json
from pathlib import Path
from urllib.request import urlopen

import pandas as pd

revision = "4b73468fc5b0f1950f9f66fada70ad3a4f9327cb"
base = f"https://raw.githubusercontent.com/hudl/open-data/{revision}/data"
folder = Path("../data") / revision


def load_json(name):
    path = folder / name
    if not path.exists():
        path.parent.mkdir(parents=True, exist_ok=True)
        with urlopen(f"{base}/{name}", timeout=30) as response:
            path.write_bytes(response.read())
    return json.loads(path.read_text(encoding="utf-8"))


cup = next(
    row for row in load_json("competitions.json")
    if row["competition_name"] == "FIFA World Cup"
    and row["season_name"] == "2022"
    and row["competition_gender"] == "male"
)
cid, sid = cup["competition_id"], cup["season_id"]
print(cid, sid)
```

```text
43 106
```

大会 ID が 43、シーズン ID が 106。2022年のデータでも、ファイル名に使うのは 106 です。

### 2. ドイツ対日本を探す

開くファイルは `matches/43/106.json` です。

```python
matches = load_json(f"matches/{cid}/{sid}.json")
match = next(
    row for row in matches
    if row["home_team"]["home_team_name"] == "Germany"
    and row["away_team"]["away_team_name"] == "Japan"
)
mid = match["match_id"]
print(mid, match["match_date"])
print("Germany", match["home_score"], "-", match["away_score"], "Japan")
```

```text
3857284 2022-11-23
Germany 1 - 2 Japan
```

試合 ID は `3857284`。日本が 2 対 1 で勝った試合です。あとでシュートの記録からもこのスコアになるか確かめます。

### 3. どんなイベントが多い？

ここからは同じ試合 ID で2つのファイルを開きます。まず、イベントの総数と件数の多い上位3種類を表示しました。

```python
events = load_json(f"events/{mid}.json")
lineups = load_json(f"lineups/{mid}.json")
print(len(events))
types = pd.Series([e["type"]["name"] for e in events])
print(types.value_counts().head(3).to_string())
```

```text
3717
Pass             1120
Ball Receipt*    1023
Carry             790
```

パスが1,120件。その次に多いのが、ボールを受ける側の記録 `Ball Receipt*` です。パスを出す側と受ける側にそれぞれ記録があるので、この3,717件には、ひとつのパスに関わる複数の記録が含まれます。今回は種類を `Shot` に絞ります。

### 4. 日本の最初の2本を読む

イベントの順番を示す `index` で並べ、日本のシュートを取り出します。選手名は名簿から、位置と結果はイベントから読みます。

```python
players = {
    p["player_id"]: p["player_name"]
    for team in lineups
    for p in team["lineup"]
}
shots = sorted(
    (e for e in events if e["type"]["name"] == "Shot"),
    key=lambda e: e["index"],
)
japan = [e for e in shots if e["team"]["name"] == "Japan"]
for e in japan[:2]:
    print(players[e["player"]["id"]])
    print(e["period"], e["minute"], e["timestamp"])
    print(e["location"], e["shot"]["outcome"]["name"])
```

```text
Daizen Maeda
1 50 00:50:28.974
[111.0, 34.3] Off T
Daichi Kamada
2 49 00:04:41.180
[103.3, 47.4] Blocked
```

## 実行結果

最初の1本は**前田大然選手の前半追加時間のシュート**でした。位置は `[111.0, 34.3]`。前回使った横120、縦80の座標で見ると、右ゴールに近く、縦の中央（40）より少し上です。`Off T` は枠外を表します。

次の鎌田大地選手のシュートは `Blocked`、つまりブロックされていました。では、なぜこちらのほうが時間の数字が小さいのでしょうか。

出力の選手名の下には、左から `period`、`minute`、`timestamp` を表示しています。

- 前田選手は `period=1`。前半開始から50分28秒ほど経っています。
- 鎌田選手は `period=2`。後半開始から4分41秒ほどで、`minute` は 49 です。

前半の追加時間で 50 まで進んだ数字が、後半の早い時間帯と重なっています。`minute` の小さい順に並べていたら、最初の1本を取り違えるところでした。

### シュートからスコアを確かめる

最後に両チームのシュートを数えます。結果が `Goal` なら `True` になるので、チームごとに合計するとゴールの数がわかります。

```python
summary = pd.DataFrame({
    "チーム": [e["team"]["name"] for e in shots],
    "得点": [e["shot"]["outcome"]["name"] == "Goal" for e in shots],
})
summary.groupby("チーム")["得点"].agg(シュート数="size", 得点="sum")
```

| チーム | シュート数 | 得点 |
| --- | ---: | ---: |
| Germany | 26 | 1 |
| Japan | 12 | 2 |

この試合では、試合一覧のスコアと一致しました。ドイツのシュート数は日本の2倍以上。それでも得点は日本のほうが多いという結果でした。

## 学んだこと・疑問点

最初は「いつ」を調べるなら分を見れば十分だと思っていました。実際に2本を比べてみると、プレーの順番を知るには `index`、前後半のどこで起きたかを知るには `period` と `timestamp` が役立ちました。

今度は、12本と26本がそれぞれどこから打たれたのかが気になります。次回は今回の `location` を使って、両チームのシュートをピッチに描いてみます。

## 参考資料

- [Soccermatics – Using Statsbomb](https://soccermatics.readthedocs.io/en/latest/gallery/plot_UsingStatsbomb.html)
- [StatsBomb Open Data の取得元](https://github.com/hudl/open-data/tree/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/data)・[公式ロゴ](https://github.com/hudl/open-data/tree/master/img)
- [StatsBomb の利用規約](https://github.com/hudl/open-data/blob/master/LICENSE.pdf)・[出典表示の条件](https://github.com/hudl/open-data#terms--conditions)

掲載した集計は StatsBomb のデータを使った学習記録です。元データの再配布やデータ・分析結果の商用利用はできません。自作の Python コードには [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) を適用します。記事本文、外部データ、ロゴは対象外です。
