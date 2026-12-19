# football-analytics-notes

[Soccermatics](https://soccermatics.readthedocs.io/en/latest/) を教材に、サッカーデータの分析を学びます。Jupyter Notebook で演習を試し、手順や気づきを Zenn の「やってみた」記事にまとめます。

## 環境構築

Linux または macOS で Git と [uv](https://docs.astral.sh/uv/getting-started/installation/) を用意します。初回はインターネット接続が必要です。

```sh
git clone https://github.com/winuim/football-analytics-notes.git
cd football-analytics-notes
uv sync --locked
```

uv が Python 3.12 を必要に応じて取得し、uv.lock に記録した依存関係を .venv にインストールします。

## Notebook の起動と動作確認

リポジトリのルートで次のコマンドを実行します。

```sh
uv run jupyter notebook
```

1. ブラウザが開かない場合は、ターミナルに表示されたトークン付きのローカル URL を開きます。
2. [notebooks/00_setup.ipynb](notebooks/00_setup.ipynb) を開きます。カーネルを尋ねられたら Python 3 を選びます。
3. 最初のセルから Shift + Enter で順に実行します。座標の表と、右ゴール付近にオレンジ色の点が3つあるピッチが表示されれば成功です。外部データは不要です。
4. 終了時はターミナルで Ctrl + C を押し、確認に y と答えます。

演習は `notebooks/`、学習メモは `docs/` に保存します。外部データ用の `data/` は Git の管理対象外です。コードの確認には `uv run ruff check` を使います。

[第6回の線形回帰](notebooks/05_regression.ipynb)は、架空データの基礎編と2022年ワールドカップ全64試合を使う応用編を順に実行します。応用編では初回に約200 MBの保存領域とネット接続が必要です。[第7回の xG 推定](notebooks/06_xg.ipynb)、[第8回の選手比較](notebooks/07_scouting.ipynb)、[第9回の xT](notebooks/08_xt.ipynb)も同じデータを使い、取得済みの JSON は再利用します。

[第10回の試合シミュレーション](notebooks/09_simulation.ipynb)は、このうちドイツ対日本の1試合だけを使います。乱数シードを固定しているので、上から順に実行すると同じ結果を確認できます。

[第11回の試合結果予測](notebooks/10_prediction.ipynb)では2022年男子ワールドカップの試合一覧だけを使います。第2節終了時点の情報で第3節を予測し、16試合の結果と比較します。

[第12回のボロノイ図](notebooks/11_voronoi.ipynb)ではドイツ対日本のイベントと StatsBomb 360 の選手位置を使います。初回はネット接続が必要で、取得済みのファイルは再利用します。

[第13回のオフザボールの動き](notebooks/12_off_ball.ipynb)では Metrica Sports の Sample Game 1 を使います。初回はネット接続と約35 MBの空きが必要です。イベントとホーム側のトラッキングの CSV は `data/` に保存し、再実行時に再利用します。

## 学習記録と Zenn 記事

[ロードマップ](docs/roadmap.md)から各回の実行済み Notebook と記事に進めます。Notebook と実行に必要な素材はここで管理し、下書き・掲載画像・Zenn CLI は [winuim/zenn-contents](https://github.com/winuim/zenn-contents#readme) で管理します。非公開の下書きの閲覧にはアクセス権が必要です。

分析用 PR と記事用 PR の双方に相手の PR と分析側 Issue の URL、検証結果を記載します。両方のレビューとマージ、成果物とリンクの確認後に Issue を手動で閉じます。記事の公開は本人が判断します。

## ライセンス

- 自作の学習コードと Notebook の自作部分には、個別の明記がない限り [CC BY-NC-SA 4.0](LICENSE) を適用します。再利用時は出典・ライセンス・変更の有無を明記し、非営利・継承の条件を守ってください。
- 自作の Zenn 記事本文（下書きを含む）は著者が著作権を保持し、上記の許諾対象から除きます。
- 外部教材・コード・データ・画像などには提供元の条件が適用されます。[出典と利用条件](THIRD_PARTY_NOTICES.md)を確認してください。
