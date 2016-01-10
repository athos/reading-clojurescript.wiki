## 名前
`cljs.closure/add-implicit-options`

## 概要
他の設定等から暗黙的に決まるオプションを追加する。

## 詳細
おおむね以下のような処理をする：
- `:closure-defines`の指定があれば、`:closure-defines`の値であるマップのキーとなるシンボルをマングリングする
- クラスパス上にあるすべての`deps.cljs`に指定された依存情報をまとめて`:ups-libs`, `:ups-foreign-libs`, `:ups-externs`として追加する
- `:preamble`に`"cljs/imul.js"`を追加する
- `:target`の指定があれば、`:closure-defines`の`cljs.core/*target*`をその値にセットする
- 最適化オプションによっていくつかのキーのデフォルト値を追加する
    - `:optimizations`が`:none`の場合
        - `:cache-analysis`を`true`にする
        - `:source-map`を`true`にする
    - `:optimizations`が`:advanced`の場合
        - `:static-fns`を`true`にする
        - `:optimize-constants`を`true`にする

## 調べるもの
- [[cljs.compiler/munge|clojure/cljs/compiler.cljc/munge]]
- [[cljs.closure/get-upstream-deps|clojure/cljs/closure.clj/get_upstream_deps]]

## 参照元
- [[cljs.closure/build|clojure/cljs/closure.clj/build]]
- [[cljs.repl/repl*|clojure/cljs/repl.cljc/repl*]]