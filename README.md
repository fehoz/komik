# nazah

このリポジトリには、環境ファイルに対する ini score を予測しやすくする、依存パッケージのない TypeScript 製ヘルパー nazah が入っています。

nazah: ini score のための小型の環境変数ユーティリティ(TypeScript)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## インストール

```sh
npm install github:fehoz/komik
```

実行時に必要な依存パッケージはありません。Node 20 以降で動作確認を行っています。

## 使い方

```sh
npx nazah input.env
```

コードから呼び出す場合:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

終了ステータスは、すべての変数が通れば 0、確認が必要なものがあれば 1、入力が不正であれば 2 になります。

## オプション

| フラグ | 動作 |
|---|---|
| `--fix` | 修正済みのコピーを入力の隣に書き出します |
| `--strict` | すべてを集めず、最初の問題で失敗にします |
| `--report json` | 指摘を 1 行に 1 つの JSON オブジェクトとして出力します |
| `--quiet` | 何も出力せず、終了コードだけを設定します |
| `--max N` | N 件の変数で停止します |

## このツールがある理由

多くのプロジェクトは、この問題に境界部分でしか出会いません。そのため、間違えやすいものです。シークレットが .env ファイルに書かれたまま、誤ってコミットされてしまいます。複数行の値には引用符が必要ですが、多くのツールで誤って処理されがちです。

## 対応しているエッジケースの一覧

- ${VAR} のような変数展開の挙動は、ローダーごとに異なります。
- .env ファイルには、引用符やエスケープの扱いについて、統一された標準がありません。
- 重複したキーは、先に書かれたものを何の警告もなく黙って上書きします。
- export という接頭辞は、受け付けるローダーもあれば、受け付けないローダーもあります。

## FAQ

**CI で実行できますか?**
はい。終了コードが取り決めになっており、`--report json` を使えば機械で読める詳細も得られます。

**環境ファイルを書き換えますか?**
`--fix` を指定したときだけです。その場合も新しいファイルを書き出し、入力をその場で書き換えることはありません。


## コントリビュートの方法

テストケースが付いた小さなプルリクエストを、いつでも歓迎します。

## 背景となる事情

シークレットが .env ファイルに書かれたまま、誤ってコミットされてしまいます。複数行の値には引用符が必要ですが、多くのツールで誤って処理されがちです。${VAR} のような変数展開の挙動は、ローダーごとに異なります。.env ファイルには、引用符やエスケープの扱いについて、統一された標準がありません。重複したキーは、先に書かれたものを何の警告もなく黙って上書きします。export という接頭辞は、受け付けるローダーもあれば、受け付けないローダーもあります。

## レポート例

```
nazah: variable 1: fix - secrets end up in .env files that get committed
nazah: variable 2: ok - multi-line values need quotes and are often mishandled
nazah: variable 3: fix - variable expansion like ${VAR} is loader-specific
nazah: variable 4: fix - .env files have no single standard for quoting or escaping
nazah: variable 5: ok - duplicate keys silently override earlier ones
```

## テストの進め方

テストスイートは、上に挙げた各エッジケースを index.ts のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計上の方針

パーサーは黙って推測することはなく、曖昧さは報告します。エラーは stderr に、指摘は stdout に出力します。既定の動作は厳格で、フラグで緩められます。

## 変更履歴

- 0.1.0: 最初のリリース。

## 対象範囲

nazah が扱うのは、環境ファイルの ini score だけです。形式の変換や無関係な問題の修正など、それ以外のことは他のツールに任せて、出力を小さく予測しやすいものに保っています。

## nazah の使い方ガイド

この使い方ガイドでは、nazah を環境ファイルに対して実行する方法を、一度だけ試す ini score のチェックから、CI ジョブの 1 ステップとして組み込む方法まで説明します。

