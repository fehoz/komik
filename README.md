# ludum

ludum は、SQL 文の journal audit のための小さな Python 製ツールで、入力を読み込み、見つかったものを報告し、分かりやすいステータスコードで終了します。

ludum: journal audit のための小型のSQLユーティリティ(Python)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 理由

このツールがあるのは、次の理由からです。文字列リテラルの中にセミコロンが含まれることがあります。これに関連する落とし穴もあります。末尾のセミコロンは、省略できるクライアントもあれば、必須のクライアントもあります。

## インストール

```sh
pip install git+https://github.com/fehoz/komik
```

実行時の依存はありません。Python 3.10 以降で動作確認しています。

## 使い方

```sh
python -m ludum input.sql
```

コードから呼び出す場合:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

終了ステータスは、すべての文が通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## オプション

| フラグ | 動作 |
|---|---|
| `--strict` | すべてを集めず、最初の問題で失敗にする |
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--stdin` | ファイルではなく標準入力から読み込む |
| `--max N` | N 件の文で停止する |
| `--report json` | 指摘を 1 行に 1 つの JSON オブジェクトとして出力する |

## 対応しているエッジケース

- コメントによって、単純な分割処理から文の一部が見えなくなることがあります。
- NULL の比較には、= ではなく IS NULL が必要です。
- 識別子の引用の仕方は、方言ごとに異なります(二重引用符、バッククォート、角括弧)。

## FAQ

**非常に大きな入力はどうなりますか?**
形式が許す範囲で文をストリーム処理するので、メモリ使用量はほぼ一定に保たれます。

**SQL 文を書き換えますか?**
`--fix` を指定したときだけです。その場合も新しいファイルを書き出し、入力をその場で書き換えることはありません。


## 制限事項

極端な入力に対しては、速度よりも予測できる動作を優先します。

## コントリビュート

テストケース付きの小さなプルリクエストを歓迎します。

## 背景

文字列リテラルの中にセミコロンが含まれることがあります。末尾のセミコロンは、省略できるクライアントもあれば、必須のクライアントもあります。コメントによって、単純な分割処理から文の一部が見えなくなることがあります。NULL の比較には、= ではなく IS NULL が必要です。識別子の引用の仕方は、方言ごとに異なります(二重引用符、バッククォート、角括弧)。キーワードは大文字と小文字を区別しませんが、識別子は区別することがあります。

## レポート例

```
ludum: statement 1: warn - string literals may contain semicolons
ludum: statement 2: warn - a trailing semicolon is optional in some clients and require
ludum: statement 3: fix - comments can hide parts of a statement from naive splitters
ludum: statement 4: fix - NULL comparisons need IS NULL, not =
```

## テスト

テストスイートは、上に挙げた各エッジケースを main.py のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

エラーは stderr に、指摘は stdout に出力します。パーサーは黙って推測することはなく、曖昧さは報告します。既定は厳格で、フラグで緩めます。

## 変更履歴

- 0.1.0: 最初のリリース。

## 対象範囲

ludum が扱うのは、SQL 文の journal audit だけです。形式の変換などそれ以外は他のツールに任せ、出力を小さく保ちます。
