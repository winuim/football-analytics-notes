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

第13回と第14回では [Metrica Sports の Sample Game 1](https://github.com/metrica-sports/sample-data/tree/e706dd506b360d69d9d123d5b8026e7294b13996/data/Sample_Game_1) の匿名化されたイベントとホーム側のトラッキングデータを使います。第14回はホーム側のトラッキングのみを使います。[提供元の利用条件](https://github.com/metrica-sports/sample-data/blob/e706dd506b360d69d9d123d5b8026e7294b13996/README.md#legal-stuff)に従い、責任を持って利用し、公開時は Metrica Sports を出典として明記します。CSV は各自の環境で取得し、リポジトリに同梱しません。

## PFF FC

第13回応用編のデータ提供元は PFF FC です。[公式リリース](https://www.blog.fc.pff.com/blog/pff-fc-release-2022-world-cup-data)はサッカーコミュニティとの知見共有を推奨し、SNS 投稿時には @PFF_FC へのタグ付けを求めています。[更新版の案内](https://www.blog.fc.pff.com/blog/enhanced-2022-world-cup-dataset)でも分析の共有を呼びかけています。

データや派生物の再配布を明示的に許諾するライセンスは確認できていません。以下はこの案内に基づく当プロジェクトの判断です。提供元から別途示された条件がある場合はその条件を優先します。

- データ提供元を記事と図に明記し、自作コード、分析方法、考察を掲載します。今回の場面に限り、集計値に加えて0.5秒間隔の走路と距離の推移を図で掲載します。この間隔は本プロジェクトの判断で、提供元が許諾した基準ではありません。全フレームの詳細図や座標データは共有しません。ヒートマップを使う場合も個々の位置を復元できない粒度に限ります。
- 元データ、仕様書、詳細な座標や全フレームの連続走路、元データを復元できる表・図、登録後の共有 URL や認証情報は掲載しません。判断できない場合は掲載を控えます。
