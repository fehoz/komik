# cunav

このリポジトリには、Markdown ファイルに対する line map を予測しやすくする、依存パッケージのない TypeScript 製ヘルパー cunav が入っています。

cunav: line map のための小型のMarkdownユーティリティ(TypeScript)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 理由

この問題は境界部分でしか表に出ないため、間違えやすいものです。行末の 2 つのスペースは強制改行になりますが、エディターが取り除いてしまうことがよくあります。Setext 形式の見出し(=== や --- で下線を引くもの)は、正規表現では見落としやすいものです。

## インストール

```sh
npm install github:fehoz/komik
```

実行時の依存はありません。Node 20 以降で動作確認しています。

## 使い方

```sh
npx cunav input.md
```

コードから呼び出す場合:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

終了ステータスは、すべてのファイルが通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## オプション

| フラグ | 動作 |
|---|---|
| `--report json` | 指摘を 1 行に 1 つの JSON オブジェクトとして出力する |
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--fix` | 修正済みのコピーを入力の隣に書き出す |
| `--strict` | すべてを集めず、最初の問題で失敗にする |
| `--stdin` | ファイルではなく標準入力から読み込む |

## 対応しているエッジケース

- Markdown の中の HTML ブロックによって、パーサーは別のモードに切り替わります。
- タイトルに句読点や絵文字が含まれると、見出しのアンカーはレンダラーごとに異なります。
- CommonMark と GitHub Flavored Markdown では、リストやテーブルの一部のエッジケースで扱いが食い違います。
- フェンス付きコードブロックにはバッククォートもチルダも使え、フェンスの長さも意味を持ちます。

## FAQ

**非常に大きな入力はどうなりますか?**
形式が許す範囲でファイルをストリーム処理するので、メモリ使用量はほぼ一定に保たれます。

**Markdown ファイルを書き換えますか?**
`--fix` を指定したときだけです。その場合も新しいファイルを書き出し、入力をその場で書き換えることはありません。

**CI で実行できますか?**
はい。終了コードが取り決めになっており、`--report json` を使えば機械で読める詳細も得られます。


## 制限事項

極端な入力に対しては、速度よりも予測できる動作を優先します。

## コントリビュート

テストケース付きの小さなプルリクエストを歓迎します。

## 背景

行末の 2 つのスペースは強制改行になりますが、エディターが取り除いてしまうことがよくあります。Setext 形式の見出し(=== や --- で下線を引くもの)は、正規表現では見落としやすいものです。Markdown の中の HTML ブロックによって、パーサーは別のモードに切り替わります。タイトルに句読点や絵文字が含まれると、見出しのアンカーはレンダラーごとに異なります。CommonMark と GitHub Flavored Markdown では、リストやテーブルの一部のエッジケースで扱いが食い違います。フェンス付きコードブロックにはバッククォートもチルダも使え、フェンスの長さも意味を持ちます。

## レポート例

```
cunav: file 1: ok - trailing double spaces create hard line breaks that editors 
cunav: file 2: fix - setext headings (underlined with === or ---) are easy to mis
cunav: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
cunav: file 4: fix - heading anchors differ between renderers when titles contain
```

## テスト

テストスイートは、上に挙げた各エッジケースを index.ts のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

既定は厳格で、フラグで緩めます。パーサーは黙って推測することはなく、曖昧さは報告します。設定ファイルはなく、フラグだけです。

## 変更履歴

- 0.1.0: 最初のリリース。
