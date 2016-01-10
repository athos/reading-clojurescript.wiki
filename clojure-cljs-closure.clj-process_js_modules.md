## 名前
`cljs.closure/process-js-modules`

## 概要
JSで書かれた外部モジュールをGoogle Closureのモジュールに変換する。

## 詳細
ビルドオプションの`:foreign-libs`に指定されたモジュールのうち、`:module-type`が指定したものを対象に変換処理をする。
変換したモジュールをファイルに書き出し、ビルドオプションを更新する：
- モジュールを`:libs`に追加する
- モジュールを`:foreign-libs`から除く

また、コンパイル環境([[*compiler*|clojure/cljs/env.cljc/*compiler*]])にモジュールをインデックスする。

## 調べるもの
- [[cljs.closure/can-convert-commonjs?|clojure/cljs/closure.clj/can_convert_commonjs?]]
- [[cljs.closure/can-convert-amd?|clojure/cljs/closure.clj/can_convert_amd?]]
- [[cljs.closure/can-convert-es6?|clojure/cljs/closure.clj/can_convert_es6?]]
- [[cljs.closure/write-javascript|clojure/cljs/closure.clj/write_javascript]]
- [[cljs.js-deps/load-foreign-library|clojure/cljs/js_deps.cljc/load_foreign_library]]
- [[cljs.js-deps/load-library|clojure/cljs/js_deps.cljc/load_library]]
- [[cljs.env/*compiler*|clojure/cljs/env.cljc/*compiler*]]

## 参照元
- [[cljs.closure/build|clojure/cljs/closure.clj/build]]