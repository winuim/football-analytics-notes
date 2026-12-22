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

[第14回の加速と減速](notebooks/13_acceleration.ipynb)は同じホーム側の CSV だけを使います。第13回を実行していなくても、上から実行すれば初回に約32 MBを取得します。PFF FC の登録は不要です。

[第15回の前進パスの分類](notebooks/14_clusters.ipynb)は、ドイツ対日本の StatsBomb イベントだけを使います。初回に約3 MBを取得し、同じ版の取得済みファイルがあれば再利用します。乱数シードを固定し、上から順に実行して分類結果を再現できます。

[第16回のドリブル](notebooks/15_dribbles.ipynb)は第15回と同じドイツ対日本のイベントを使います。上から実行すると未取得の場合だけ約3 MBをダウンロードし、両チームの成功・失敗と成功後のプレーを確認できます。

[第17回のキャリー](notebooks/16_carries.ipynb)は、第9回と同じ2022年男子ワールドカップ全64試合のイベントを再利用します。未取得の場合は初回にネット接続と約200 MBの空きが必要です。上から実行すると、ドイツ対日本を除く63試合から xT を求め、対象試合のキャリーとパスを比較します。

[第18回のパス成功確率](notebooks/17_xpass.ipynb)は、同じ[固定版](https://github.com/hudl/open-data/tree/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/data)の64試合を使います。上から実行すると学習50試合・検証13試合でモデルを比較し、最後にドイツ対日本のパスを振り返ります。

[第20回の自陣からの前進](notebooks/19_press_escape.ipynb)は通常環境で上から実行します。第18回と同じ固定版のドイツ対日本（3857284）を使い、プレッシャー下の起点と続く最大3件を追います。補足では日本の全4試合を通常時間で比較します。初回に未取得の試合をダウンロードします。

### 第19回の VAEP 専用環境

[第19回](notebooks/18_vaep.ipynb)は socceraction 1.5.3 が NumPy 1系を必要とするため、通常環境（NumPy 2系）と分けます。リポジトリ直下から次の順で起動し、専用環境の Python で全セルを実行します。

```sh
uv sync --project environments/vaep --locked
uv run --project environments/vaep --locked jupyter notebook
```

第18回と同じ[固定版](https://github.com/hudl/open-data/tree/4b73468fc5b0f1950f9f66fada70ad3a4f9327cb/data)の64試合を再利用します（未取得時は約200 MB）。ドイツ対日本を除外して得点・失点の見込みを学習し、日独戦の成功パスを第9回の xT と比較します。

### 第13回の応用編だけに必要な PFF FC データ

基礎編は上記の Metrica Sports サンプルを自動取得します。PFF 未登録でも上から実行できます。応用編では2022年11月23日のドイツ対日本を扱います。PFF の試合 ID は 3821 です。StatsBomb の ID とは異なります。

1. [PFF FC の公式案内](https://www.blog.fc.pff.com/blog/enhanced-2022-world-cup-dataset)からニュースレター登録後の案内に従い、[利用条件の確認事項](THIRD_PARTY_NOTICES.md#pff-fc)を確認します。取得済みなら再取得は不要です。
2. 下記の4ファイルをリポジトリ直下からの相対パスで配置します。圧縮ファイルは展開せず、同名の JSON は別のフォルダに置きます。仕様書は Tracking Data Specification v2.2 と Event Data Specification v2.5 を参照します。

```text
data/pff-world-cup-2022/
├── Tracking Data/3821.jsonl.bz2
├── Event Data/3821.json
├── Metadata/3821.json
└── Rosters/3821.json
```

3. 登録時の条件を確認してから上から順に実行します。4ファイルがそろっていれば応用編も実行し、不足があればパスを表示して応用編だけをスキップします。
4. 対戦カード、名簿、時刻、フレーム間隔と重複、観測と推定、平滑化の影響を確認します。選手とボールを同時に観測できた時間帯を二等分し、各区間の距離の中央値を比較します。

### 詳細図を手元で確認するには

PFF FC の公式案内から取得した4ファイルを上記の手順で配置します。Jupyter は出力も自動保存するため、リポジトリのルートで次のコマンドを実行し、Git 管理外のコピーを使います。

```bash
git check-ignore data/off_ball_local.ipynb && cp -n notebooks/12_off_ball.ipynb data/off_ball_local.ipynb
```

パスが表示されたら、Jupyter で **data/off_ball_local.ipynb** を開き、コピーの中だけで `show_private_paths = True` に変更して全セルを実行します。既に同名のコピーがある場合は上書きされません。

最後の図の上段では日本の8番候補とボールの位置を観測は線、推定は点で示します。下段は両方を観測できたときの距離の時系列です。欠損やフレームの飛びをまたいで線は引きません。取得時の利用条件に従い、詳細図や出力付きのコピーは共有せず、元の Notebook は `show_private_paths = False` のままにします。

[PFF FC の公式リリース](https://www.blog.fc.pff.com/blog/pff-fc-release-2022-world-cup-data)は分析で得た知見の共有を勧めています。明示的な再配布ライセンスは確認できていません。そこで[本プロジェクトの公開方針](THIRD_PARTY_NOTICES.md#pff-fc)として、今回の場面に限り、集計値に加えて0.5秒間隔の走路と距離の推移を図で掲載します。この間隔は本プロジェクトの判断で、提供元が許諾した基準ではありません。全フレームの詳細図や座標データは共有しません。共有用には `show_private_paths = False` で全セルを再実行して、座標データ・全フレームの走路や限定リンクが出力にもないことを確認してください。

## 学習記録と Zenn 記事

[ロードマップ](docs/roadmap.md)から各回の実行済み Notebook と記事に進めます。Notebook と実行に必要な素材はここで管理し、下書き・掲載画像・Zenn CLI は [winuim/zenn-contents](https://github.com/winuim/zenn-contents#readme) で管理します。非公開の下書きの閲覧にはアクセス権が必要です。

分析用 PR と記事用 PR の双方に相手の PR と分析側 Issue の URL、検証結果を記載します。両方のレビューとマージ、成果物とリンクの確認後に Issue を手動で閉じます。記事の公開は本人が判断します。

## ライセンス

- 自作の学習コードと Notebook の自作部分には、個別の明記がない限り [CC BY-NC-SA 4.0](LICENSE) を適用します。再利用時は出典・ライセンス・変更の有無を明記し、非営利・継承の条件を守ってください。
- 自作の Zenn 記事本文（下書きを含む）は著者が著作権を保持し、上記の許諾対象から除きます。
- 外部教材・コード・データ・画像などには提供元の条件が適用されます。[出典と利用条件](THIRD_PARTY_NOTICES.md)を確認してください。
