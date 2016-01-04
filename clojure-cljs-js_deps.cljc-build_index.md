## 名前
`cljs.js-deps/build-index`

## 概要
JSファイル名→依存情報のインデックスを返す。

## 詳細
JSファイル名もしくはJSモジュール名(`goog.provide`で指定される)から以下のデータへのマップを生成する。

- 以下のキーを持つマップ
    - :file
    - :provides
    - :requires

## 調べるもの

## 参照元
- [[cljs.js-deps/js-dependency-index|clojure/cljs/js_deps.cljc/js_dependency_index]]