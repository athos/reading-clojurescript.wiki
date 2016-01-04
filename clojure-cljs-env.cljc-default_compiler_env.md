## 名前
`cljs.env/default-compiler-env`

## 概要
デフォルトの(空の)コンパイル環境を生成する。

## 詳細
付加的な情報を引数に渡すと、`:options`にassocされる。コンパイル環境の構造は [[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]] のとおり。

## 調べるもの
- [[cljs.js-deps/js-dependency-index|clojure/cljs/js_deps.cljc/js_dependency_index]]

## 参照元
- [[cljs.build.api/build|clojure/cljs/build/api.clj/build]]
- [[cljs.closure/build|clojure/cljs/closure.clj/build]]
