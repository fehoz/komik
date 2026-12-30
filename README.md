# kequw

kequw は、ログファイルの slow sort を処理するために、プロジェクト間でコピーし続けていたスクリプトから生まれました。

kequw: slow sort のための小型のログユーティリティ(Python)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 理由

ここで起きるバグの大半は、2 つの細かな点が原因です。1 つ目は次のことです。トレース ID は、トレーサーによって 16 進数、UUID、base64 のいずれかになります。2 つ目は次のことです。複数行にわたるスタックトレースは、行単位で処理するツールを壊します。

## 使い方

```sh
python -m kequw input.log
```

コードから呼び出す場合:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

終了ステータスは、すべての行が通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## 対応しているエッジケース

- TTY を誤って検出すると、ANSI のカラーコードがファイルに混ざります。
- サービスが混在すると、同じファイルの中に複数の形式のタイムスタンプが並びます。
- ログローテーションによって、1 つのイベントが 2 つのファイルに分かれることがあります。

## インストール

```sh
pip install git+https://github.com/fehoz/komik
```

実行時の依存はありません。Python 3.10 以降で動作確認しています。

## オプション

| フラグ | 動作 |
|---|---|
| `--report json` | 指摘を 1 行に 1 つの JSON オブジェクトとして出力する |
| `--strict` | すべてを集めず、最初の問題で失敗にする |
| `--fix` | 修正済みのコピーを入力の隣に書き出す |
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--max N` | N 件の行で停止する |

## 制限事項

ロケール固有の形式は検出しますが、変換はしません。

## コントリビュート

テストケース付きの小さなプルリクエストを歓迎します。

## 背景

トレース ID は、トレーサーによって 16 進数、UUID、base64 のいずれかになります。複数行にわたるスタックトレースは、行単位で処理するツールを壊します。TTY を誤って検出すると、ANSI のカラーコードがファイルに混ざります。サービスが混在すると、同じファイルの中に複数の形式のタイムスタンプが並びます。ログローテーションによって、1 つのイベントが 2 つのファイルに分かれることがあります。タイムゾーンは、明記されずに暗黙のまま扱われることがよくあります。

## レポート例

```
kequw: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
kequw: line 2: warn - multi-line stack traces break line-oriented tools
kequw: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
kequw: line 4: fix - timestamps come in several formats in the same file once ser
kequw: line 5: fix - log rotation can split one event across two files
kequw: line 6: fix - time zones are often implied rather than written
kequw: line 7: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## テスト

テストスイートは、上に挙げた各エッジケースを main.py のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

指摘は並べ替えるので、出力は安定します。エラーは stderr に、指摘は stdout に出力します。設定ファイルはなく、フラグだけです。

## 変更履歴

- 0.1.0: 最初のリリース。

## 対象範囲

kequw が扱うのは、ログファイルの slow sort だけです。形式の変換などそれ以外は他のツールに任せ、出力を小さく保ちます。
