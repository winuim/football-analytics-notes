# Soccermatics 学習ロードマップ

[公式カリキュラム](https://soccermatics.readthedocs.io/en/latest/)に沿って、まずは公開データで教材の例を再現する。[環境構築](../README.md)と架空の座標による描画確認を終えたら、StatsBomb Open Data の公開試合を1つ選ぶ。シュート、パス、ネットワークの演習で同じ試合を使うと、図と元のイベントを照合しやすい。

## テーマと成果物

原則として表の1行を1テーマとし、`notebooks/` に Notebook を1冊、Zenn に「やってみた」記事を1本用意する。小さなテーマはまとめてもよい。左列は公式教材へのリンク。番号は学習順を示し、記事と掲載画像は [zenn-contents](https://github.com/winuim/zenn-contents) で管理する。下書きの閲覧には権限が必要。公開後は Zenn の記事 URL に更新する。

| 公式教材 | Notebook | Zenn 記事・企画 |
| --- | --- | --- |
| [Getting Started](https://soccermatics.readthedocs.io/en/latest/gettingstarted.html) | [00_setup.ipynb](../notebooks/00_setup.ipynb) | [第1回 uvとJupyterでピッチに点を描いてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-01-setup.md) |
| [入門・StatsBomb](https://soccermatics.readthedocs.io/en/latest/gallery/plot_UsingStatsbomb.html) | [01_events.ipynb](../notebooks/01_events.ipynb) | [第2回 StatsBomb Open Dataで日本の最初のシュートを探してみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-02-events.md) |
| [第1章・シュート](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingShots.html) | [02_shots.ipynb](../notebooks/02_shots.ipynb) | [第3回 ドイツ対日本のシュートマップを描いてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-03-shots.md) |
| [第1章・パス](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PlottingPasses.html) | [03_passes.ipynb](../notebooks/03_passes.ipynb) | [第4回 遠藤航選手のパスマップを描いてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-04-passes.md) |
| [第1章・ネットワーク](https://soccermatics.readthedocs.io/en/latest/gallery/lesson1/plot_PassNetworks.html) | [04_pass_network.ipynb](../notebooks/04_pass_network.ipynb) | [第5回 日本代表のパスネットワークを描いてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-05-pass-network.md) |
| [第2章・線形回帰](https://soccermatics.readthedocs.io/en/latest/gallery/lesson2/plot_LinearRegression.html) | [05_regression.ipynb](../notebooks/05_regression.ipynb) | [第6回 線形回帰を学び、xGと得点数の関係を調べてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-06-regression.md) |
| [第2章・得点期待値](https://soccermatics.readthedocs.io/en/latest/gallery/lesson2/plot_xGModelFit.html) | [06_xg.ipynb](../notebooks/06_xg.ipynb) | [第7回 シュートの距離と角度からxGを推定してみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-07-xg.md) |
| [第3章・スカウティング](https://soccermatics.readthedocs.io/en/latest/gallery/lesson3/plot_RadarPlot.html) | [07_scouting.ipynb](../notebooks/07_scouting.ipynb) | [第8回 レーダーチャートで選手の特徴を比べてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-08-scouting.md) |
| [第4章・プレー評価](https://soccermatics.readthedocs.io/en/latest/gallery/lesson4/plot_ExpectedThreat.html) | [08_xt.ipynb](../notebooks/08_xt.ipynb) | [第9回 xTでパスによる脅威度の変化を計算してみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-09-xt.md) |
| [第5章・ランダム性](https://soccermatics.readthedocs.io/en/latest/gallery/lesson5/plot_SimulateMatches.html) | [09_simulation.ipynb](../notebooks/09_simulation.ipynb) | [第10回 試合をシミュレーションして得点のばらつきを調べてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-10-simulation.md) |
| [第5章・予測](https://soccermatics.readthedocs.io/en/latest/lesson5/Prediction.html) | [10_prediction.ipynb](../notebooks/10_prediction.ipynb) | [第11回 試合結果を予測し、実際の結果と比べてみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-11-prediction.md) |
| [第6章・空間分析](https://soccermatics.readthedocs.io/en/latest/gallery/lesson6/plot_VoronoiDiagrams.html) | [11_voronoi.ipynb](../notebooks/11_voronoi.ipynb) | [第12回 ボロノイ図でピッチ上の空間を分析してみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-12-voronoi.md) |
| [第7章・位置と動き](https://soccermatics.readthedocs.io/en/latest/lesson7/OffBallRuns.html) | [12_off_ball.ipynb](../notebooks/12_off_ball.ipynb)（基礎編は Metrica Sports、応用編は PFF FC ドイツ対日本・試合 ID 3821） | [第13回 ボールを持たない選手の動きを追ってみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-13-off-ball.md) |
| [発展・第8章・身体データ](https://soccermatics.readthedocs.io/en/latest/gallery/lesson8/plot_AccDecRatio.html) | [13_acceleration.ipynb](../notebooks/13_acceleration.ipynb) | [第14回 加速と減速の指標を計算してみる（発展）](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-14-acceleration.md) |
| [発展・第9章・クラスタリング](https://soccermatics.readthedocs.io/en/latest/gallery/lesson9/plot_ClusteringProgressivePasses.html) | [14_clusters.ipynb](../notebooks/14_clusters.ipynb) | [第15回 前進するパスをクラスタリングしてみる（発展）](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-15-clusters.md) |
| [発展・第4章の応用・プレーの評価](https://soccermatics.readthedocs.io/en/latest/lesson4/EvaluatingActions.html) | [15_dribbles.ipynb](../notebooks/15_dribbles.ipynb) | [第16回 ドリブルの成功と失敗を可視化してみる（発展）](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-16-dribbles.md) |
| [発展・第4章の応用・xT](https://soccermatics.readthedocs.io/en/latest/gallery/lesson4/plot_ExpectedThreat.html) | [16_carries.ipynb](../notebooks/16_carries.ipynb) | [第17回 ボールを運ぶプレーを評価してみる（発展）](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-17-carries.md) |
| [発展・第2章の応用・ロジスティック回帰](https://soccermatics.readthedocs.io/en/latest/gallery/lesson2/plot_xGModelFit.html) | [17_xpass.ipynb](../notebooks/17_xpass.ipynb) | [第18回 パスの成功率を、難しさと一緒に見てみた](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-18-xpass.md) |
| [発展・VAEP](https://socceraction.readthedocs.io/en/latest/documentation/valuing_actions/vaep.html) | [18_vaep.ipynb](../notebooks/18_vaep.ipynb) | [第19回 VAEPでパスとキャリーを振り返る](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-19-vaep.md) |
| 発展・第15回と第17回の応用 | [19_press_escape.ipynb](../notebooks/19_press_escape.ipynb) | [第20回 自陣でプレッシャーを受けたあと、日本はどこから前進できたか](https://github.com/winuim/zenn-contents/blob/main/articles/soccermatics-20-press-escape.md) |

予測やモデル評価は教材の演習と記事の範囲で扱う。[第10章の Web アプリ](https://soccermatics.readthedocs.io/en/latest/lesson10/Streamlit.html)、実用アプリ、分析基盤、ダッシュボード、サービス運用、データ取得基盤は対象外とする。必要になったら別リポジトリで独自に実装し、ライセンスも別途選ぶ。教材由来のコードのライセンスは維持する。

## 1テーマの進め方

1. 英語の教材を読み、今回確かめたいことを一つ決める。
2. 入力データと計算の意味を、自分の言葉で日本語にまとめる。
3. Notebook でコードを上から実行し、教材の例を再現する。
4. 表や図を元データと照合する。例えばシュート図なら、抽出した件数と描いた点の数を比べる。
5. 疑問や気づき、教材と結果が違った場合はその条件を記録する。
6. **教材の要点（日本語）・再現コード・結果・学び・参考リンク** を含む記事にする。独自分析や高度な検証は任意とする。

分析用 PR と記事用 PR を相互にリンクし、両方のレビュー・マージと成果物の確認後に分析側 Issue を閉じる。

Codex は環境準備や実装の補助に使う。教材の内容、コードの動作、結果の解釈は学習者本人が確認する。

## 実装前・公開前の確認

- [公式 README](https://github.com/soccermatics/Soccermatics#readme) に従い、教材コード（Notebook 内を含む）には [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) を適用する。MIT を一律に適用しない。複製・改変した部分は自作部分と区別し、原著者・出典・元ライセンス・変更内容を明記して非営利・継承条件を守る。
- 教材本文の再利用はこの許諾に含まれない。本文・図・コードの翻訳や転載は許諾範囲に限る。未確認の場合は自分の言葉で要約し、自作の図とコードを使う。
- [StatsBomb Open Data](https://github.com/hudl/open-data) の利用条件を確認し、分析結果の公開時は StatsBomb を出典として明記し、指定ロゴを使用する。外部データや素材には提供元の条件が適用される。詳細は[出典と利用条件](../THIRD_PARTY_NOTICES.md)を参照する。
- 自作の学習コードと Notebook の自作部分は原則 [CC BY-NC-SA 4.0](../LICENSE) とする。自作の記事本文の著作権は著者が保持し、上記の許諾対象から除く。公開前に [Zenn 利用規約](https://zenn.dev/terms) を確認する。記事中のコードや外部素材にはそれぞれのライセンスが適用される。
