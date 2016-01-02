## 名前
`cljs.js-deps/library-graph-node`

## 概要
JSモジュール間の依存関係を計算するために必要な各モジュールの依存情報を返す。

## 詳細
戻り値である依存情報のマップは以下のキーを含む：

- :url - 該当モジュールのURL
- :provides - 該当モジュールが`provide`しているモジュール名
- :requires - 該当モジュールが`require`しているモジュール名

## 調べるもの
- [[cljs.js-deps/parse-js-ns|clojure/cljs/js_deps.cljc/parse_js_ns]]

## 参照元
- [[cljs.js-deps/load-library*|clojure/cljs/js_deps.cljc/load_library*]]