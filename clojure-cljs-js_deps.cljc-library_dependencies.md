## 名前
`cljs.js-deps/library-dependencies`

## 概要
ライブラリの依存情報をシーケンスとして返す。

## 詳細

### 引数
- opts: 以下のキーを含むマップ。
    - :libs - ライブラリをロードするパスからなるベクタ
    - :foreign-libs - 外部ライブラリの依存情報を表すマップからなるベクタ
    - :ups-libs - ？？
    - :ups-foreign-libs - ？？

## 調べるもの
- [[cljs.js-deps/load-library|clojure/cljs/js_deps.cljc/load_library]]
- [[cljs.js-deps/load-foreign-library|clojure/cljs/js_deps.cljc/load_foreign_library]]

## 参照元
- [[cljs.js-deps/js-dependency-index|clojure/cljs/js_deps.cljc/js_dependency_index]]
