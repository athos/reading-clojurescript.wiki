## 名前
`cljs.js-deps/parse-js-ns`

## 概要
JSコードをパースしてモジュールの依存関係を返す。

## 詳細
JSコードの先頭にある `goog.provide(...)` や `goog.require(...)` から依存モジュールを解析し、`{:provides [...] :requires [...]}` という形式のマップを返す。

すべての `goog.provide` や `goog.require` が最初の関数定義よりも先にあることを前提としている。

### 引数
- lines: JSコードを表す文字列のシーカブル

## 調べるもの