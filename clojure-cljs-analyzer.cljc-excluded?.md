## 名前
`cljs.analyzer/excluded?`

## 概要
第二引数に与えられたシンボルで表された名前が現在の名前空間の`:excludes`指定に含まれるかどうかを返す。

## 詳細
まず第一引数の環境を調べ、なければコンパイル環境([[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]])を調べる。

## 調べるもの
- [[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]]

## 参照元
- [[cljs.analyzer/get-expander*|clojure/cljs/analyzer.cljc/get_expander*]]
