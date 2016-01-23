## 名前
`cljs.analyzer/resolve-var`

## 概要
第二引数に渡されたシンボルを第一引数の環境で解決した結果を返す。

## 詳細
解決された結果は`:name`と(あれば)`:ns`を含むマップ。

ざっくりした場合分けは次のようになっている：
- `js/<JSで定義されたシンボル>`
- `<ローカル変数>`
- `<名前空間>/<シンボル>`
- `<シンボル1>.<シンボル2> ... .<シンボルn>`
    - `<シンボル1>`はローカル変数、`:import`された名前、もしくはこの名前空間にインターンされた名前
- `<シンボル>`
    - `<シンボル>`は`:import`された名前、`:require`された名前、もしくはこの名前空間にインターンされた名前

## 調べるもの
- [[cljs.analyzer/resolve-ns-alias|clojure/cljs/analyzer.cljc/resolve_ns_alias]]
- [[cljs.analyzer/confirm-ns|clojure/cljs/analyzer.cljc/confirm_ns]]
- [[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]]
- [[cljs.analyzer/core-name?|clojure/cljs/analyzer.cljc/core_name?]]

## 参照元
- [[cljs.analyzer/resolve-symbol|clojure/cljs/analyzer.cljc/resolve_symbol]]
