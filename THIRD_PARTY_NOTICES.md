# 外部教材・データの利用条件

環境確認用 Notebook は自作のコードと架空の座標だけを使用します。以下の教材やデータは同梱していません。外部素材は本リポジトリの CC BY-NC-SA 4.0 の対象外です。

## Soccermatics

[講座](https://soccermatics.readthedocs.io/en/latest/) の著作権表示は © 2022 David Sumpter（コード・本文）、Aleksander Andrzejewski（コード）です。[環境構築の参考ページ](https://soccermatics.readthedocs.io/en/latest/gettingstarted.html)も参照してください。

講座リポジトリの [LICENSE](https://github.com/soccermatics/Soccermatics/blob/main/LICENSE) には MIT License とありますが、[公式 README](https://github.com/soccermatics/Soccermatics#readme) はコードと本文の扱いを明記しています。本プロジェクトでは次の方針に従います。

- **教材コード（Notebook 内のコードを含む）** には [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) が適用されます。MIT ライセンスとしては扱いません。再利用時は著作者・著作権表示、元ファイルの URL、ライセンスへのリンクを残し、変更の有無と変更内容を明記します。利用は非営利に限り、改変したコードを共有する場合も同じライセンスを維持します。
- **教材本文（Notebook 内の解説文を含む）** の再利用は上記の許諾対象外です。学習内容は自分の言葉でまとめ、本文を転載する場合は別途許諾を確認します。
- 図版や外部データなどは、各提供元の条件を確認します。

## StatsBomb Open Data

[提供元のリポジトリ](https://github.com/statsbomb/open-data)で、研究やサッカー分析に関心のある人向けに一部の大会データが公開されています。利用前に同リポジトリのライセンス PDF と [利用条件](https://github.com/statsbomb/open-data#terms--conditions)を確認してください。

分析結果や知見を Zenn などで公開・共有・配布する際は、データ提供元として StatsBomb を明記し、[公式ロゴ](https://statsbomb.com/media-pack/)を使用します。取得したデータはローカルの data/ に保存し、再配布や商用利用の可否は提供元の条件に従って確認してください。

## Metrica Sports Sample Data

第13回では [Metrica Sports の Sample Game 1](https://github.com/metrica-sports/sample-data/tree/e706dd506b360d69d9d123d5b8026e7294b13996/data/Sample_Game_1) の匿名化されたイベントとホーム側のトラッキングデータを使います。[提供元の利用条件](https://github.com/metrica-sports/sample-data/blob/e706dd506b360d69d9d123d5b8026e7294b13996/README.md#legal-stuff)に従い、責任を持って利用し、公開時は Metrica Sports を出典として明記します。CSV は各自の環境で取得し、リポジトリに同梱しません。

## PFF FC

第13回応用編は [PFF FC の2022年男子W杯データ提供案内](https://www.blog.fc.pff.com/blog/enhanced-2022-world-cup-dataset)を参照。公式案内では登録者の分析利用と SNS での知見の共有を案内し、@PFF_FC へのタグ付けを呼びかけています。個人学習の範囲で扱い、登録時の条件も確認してください。

GitHub の Notebook 出力や集計表、グラフ、Zenn 記事での公開範囲と、必要な出典表示・ロゴの条件は未確認です。取得権限だけで公開可能とは判断しません。条件確認まで応用編の分析結果はローカルに限定します。元データ、仕様書、登録後の限定リンクや認証情報は掲載しません。
