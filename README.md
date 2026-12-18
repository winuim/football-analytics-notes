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

演習は notebooks/、学習メモは docs/、Zenn 記事は articles/ に保存します。外部データ用の data/ は Git の管理対象外です。コードの確認には `uv run ruff check` を使います。

## Zenn 記事の下書きとプレビュー

記事を書くときは Node.js 22.12.0 以上と npm を用意します。リポジトリのルートで初回と package-lock.json の更新時に `npm ci` を実行し、[Zenn CLI](https://zenn.dev/zenn/articles/install-zenn-cli) を導入します。

1. [記事テンプレート](docs/article-template.md)をコピーします。ファイル名は記事の URL に使うスラッグです。例の `football-setup` は記事ごとに異なる英小文字・数字・ハイフンの組み合わせ（12〜50文字）に変更してください。

   ```sh
   cp -i docs/article-template.md articles/football-setup.md
   ```

2. タイトルと本文を編集し、Notebook のリンクを該当ファイルの GitHub URL に変更します。教材やデータの出典を参考資料に記載し、[利用条件](THIRD_PARTY_NOTICES.md)を確認します。翻訳・転載・コードの再利用は許諾範囲に限り、確認できない場合は自分の言葉で要約し、自作のコードと図を使います。
3. `npx zenn preview` を実行し、ブラウザで [記事一覧](http://127.0.0.1:8000) から下書きを開きます。コード、図、リンクを確認し、終了時は Ctrl + C を押します。

下書きは `published: false` のまま管理します。プレビューだけでは Zenn に公開されません。アカウント連携と公開は本人が判断します。公開 GitHub リポジトリに追加した下書きは誰でも閲覧できます。

## ライセンス

- 自作の学習コードと Notebook の自作部分には、個別の明記がない限り [CC BY-NC-SA 4.0](LICENSE) を適用します。再利用時は出典・ライセンス・変更の有無を明記し、非営利・継承の条件を守ってください。
- 自作の Zenn 記事本文（下書きを含む）は著者が著作権を保持し、上記の許諾対象から除きます。
- 外部教材・コード・データ・画像などには提供元の条件が適用されます。[出典と利用条件](THIRD_PARTY_NOTICES.md)を確認してください。
