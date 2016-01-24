## 名前
`cljs.js-deps/find-classpath-lib`

## 概要
引数に渡されたシンボルで表されるクラスパス上にあるJSモジュールの依存情報を返す。クラスパス上に該当するモジュールがなければ`nil`を返す。

## 詳細
JSモジュールの依存情報はほぼ[[cljs.js-deps/library-graph-node|clojure/cljs/js_deps.cljc/library_graph_node]]から返されたもの。

## 調べるもの
- [[cljs.js-deps/library-graph-node|clojure/cljs/js_deps.cljc/library_graph_node]]

## 参照元
- [[cljs.closure/cljs-dependencies|clojure/cljs/closure.clj/cljs_dependencies]]
