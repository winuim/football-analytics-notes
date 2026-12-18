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

演習は notebooks/、学習メモや記事の下書きは docs/ に保存します。外部データ用の data/ は Git の管理対象外です。コードの確認には `uv run ruff check` を使います。

## ライセンス

- 自作の学習コードと Notebook の自作部分には、個別の明記がない限り [CC BY-NC-SA 4.0](LICENSE) を適用します。再利用時は出典・ライセンス・変更の有無を明記し、非営利・継承の条件を守ってください。
- 自作の Zenn 記事本文（下書きを含む）は著者が著作権を保持し、上記の許諾対象から除きます。
- 外部教材・コード・データ・画像などには提供元の条件が適用されます。[出典と利用条件](THIRD_PARTY_NOTICES.md)を確認してください。
