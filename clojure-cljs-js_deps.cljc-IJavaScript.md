## 名前
`cljs.js-deps/IJavaScript`

## 概要
JavaScriptソースを表すプロトコル。

## メソッド
- [[cljs.js-deps/-foreign?|clojure/cljs/js_deps.cljc/_foreign?]]
- [[cljs.js-deps/-closure-lib?|clojure/cljs/js_deps.cljc/_closure_lib?]]
- [[cljs.js-deps/-url|clojure/cljs/js_deps.cljc/_url]]
- [[cljs.js-deps/-provides|clojure/cljs/js_deps.cljc/_provides]]
- [[cljs.js-deps/-requires|clojure/cljs/js_deps.cljc/_requires]]
- [[cljs.js-deps/-source|clojure/cljs/js_deps.cljc/_source]]

## 既知の実装型
- 文字列
    - 文字列をパースした結果から`-provides`や`-requires`を返す
    - `-source`は自分自身を返す
- マップ
    - キーとして`:foreign`, `:closure-lib`, `:file`, `:provides`, `:requires`, `:source`を持つ
    - 各メソッドの呼び出しで対応するキーの値を返す
- [[cljs.closure/JavaScriptFile|clojure/cljs/closure.clj/JavaScriptFile]]
