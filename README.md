# voram

voram は、HTML ページに対する heading summary が私たちのスクリプトで何度もうまくいかなかったために作られました。

HTML ページ向けの heading summary チェック(TypeScript、単一ファイル、依存パッケージなし)


## リンク

- [リリース](https://github.com/fehoz/komik/releases)と[Wiki](https://github.com/fehoz/komik/wiki)

## 問題の背景

このプロジェクトはエッジケースが軸です。例 1: インラインのイベントハンドラーは、厳格なコンテンツセキュリティポリシーの妨げになります。例 2: ブラウザーは、壊れたマークアップを厳密なパーサーとは違う方法で修復します。

## セットアップ

```sh
npm install github:fehoz/komik
```

依存パッケージはなく、Node 20 以降が必要です。

## クイックスタート

```sh
npx voram sample.html
```

コードから呼び出す場合:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

何も見つからなければ 0、チェックが失敗すれば 1、入力を読めなければ 2 を返します。

## コマンドラインオプション

| オプション | 効果 |
|---|---|
| `--apply` | 修正を新しいファイルに書き出す |
| `--first N` | 最初の N 件のページだけをチェックする |
| `--stop` | 最初に失敗したチェックで停止する |
| `--no-output` | 終了ステータスだけを使う |

## チェック項目

- 見出しレベルが飛ばされることが多く、スクリーンリーダーでの移動がしにくくなります。
- canonical リンクが役に立つのは、到達できるページを指しているときだけです。
- base 要素があるときは、相対リンクはそれを基準に解決されます。

## よくある質問

**CI で使えますか?**
はい。終了ステータスに加えて、必要に応じて JSON も使えます。

**大きな入力は扱えますか?**
ページを少しずつ読み込むので、メモリ使用量は低いままです。


## 非対応の事項

地域ごとの表記の違いは認識しますが、正規化はしません。

## 問題の報告

問題が分かる最小のページを添えて、Issue を作成してください。

## リファレンス

インラインのイベントハンドラーは、厳格なコンテンツセキュリティポリシーの妨げになります。ブラウザーは、壊れたマークアップを厳密なパーサーとは違う方法で修復します。見出しレベルが飛ばされることが多く、スクリーンリーダーでの移動がしにくくなります。canonical リンクが役に立つのは、到達できるページを指しているときだけです。base 要素があるときは、相対リンクはそれを基準に解決されます。lang 属性は、ハイフネーションとスクリーンリーダーの音声に影響します。

## 実行例

```
[FIXABLE] voram page=1 inline event handlers block a strict content security policy
[OK] voram page=2 browsers repair broken markup differently than strict parser
[OK] voram page=3 heading levels are often skipped, which hurts navigation for
[OK] voram page=4 a canonical link only helps when it points to a reachable pa
```

## テストの方法

各チェックを小さな入力で実行し、結果をゴールデンファイルと比較します。リグレッションが出たら、新しいゴールデンファイルを追加します。

## 設計原則

結果の順序は安定しています。すべての設定はコマンドラインオプションで行います。結果は stdout に、エラーは stderr に出力します。

## リリース

- 0.1.0 を GitHub のリリースとして公開しました。

## 対象範囲

voram が扱うのは、HTML ページの heading summary だけです。形式の変換などそれ以外は他のツールに任せ、出力を小さく保ちます。

## 開発状況

まだ若いプロジェクトですが、日々使われています。各リリースのノートはリリースページに載せ、変更履歴ファイルにも同じ内容を記載しています。
