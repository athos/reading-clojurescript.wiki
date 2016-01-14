## 名前
`cljs.analyzer/confirm-ns`

## 概要
第一引数に与えられた環境で、第二引数の名前空間名(エイリアスの場合もある)が解決できることをチェックする。

## 詳細
名前空間名を解決できなければ警告を出す。

## 調べるもの
- [[cljs.analyzer/implicit-nses|clojure/cljs/analyzer.cljc/implicit_nses]]
- [[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]]
- [[cljs.util/ns->source|clojure/cljs/util.cljc/ns__GT_source]]
- [[cljs.analyzer/warning|clojure/cljs/analyzer.cljc/warning]]

## 参照元
- [[cljs.analyzer/resolve-var|clojure/cljs/analyzer.cljc/resolve_var]]
