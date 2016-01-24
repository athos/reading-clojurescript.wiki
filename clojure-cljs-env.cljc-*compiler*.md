## 名前
`cljs.env/*compiler*`

## 概要
ClojureScriptコードをコンパイルするのに必要な情報を保持するための環境。

## 詳細
環境はアトムにくるまれたマップ。マップに含まれる主要なキーとしては以下がある：

- :options - 付加的な情報を保持するマップ
- :js-dependency-index - [[cljs.js-deps/js-dependency-index|clojure/cljs/js_deps.cljc/js_dependency_index]] の結果を保持する
- :cljs.analyzer/constant-table - 定数値(今はキーワードのみ)からIDへのマップ
- :cljs.analyzer/namespaces - 名前空間の名前を表すシンボルから名前空間へのマップ
    - 名前空間は以下のキーを含むマップ
        - :uses - この名前空間が`:require`している名前空間？
        - :imports - この名前空間が`:imports`している名前空間？
        - :defs - この名前空間で定義されているVar？
- :cljs.compiler/compiled-cljs - コンパイルの中間データのキャッシュ
- :cljs.closure/compiled-cljs - 各JSファイル(パス名)からマップ `{:file .. :provides .. :requires ..}` のキャッシュ

## 調べるもの
- [[cljs.js-deps/js-dependency-index|clojure/cljs/js_deps.cljc/js_dependency_index]]

## 参照元
- [[cljs.build.api/build|clojure/cljs/build/api.clj/build]]
- [[cljs.closure/build|clojure/cljs/closure.clj/build]]
- [[cljs.closure/process-js-modules|clojure/cljs/closure.clj/process_js_modules]]
- [[cljs.repl/repl*|clojure/cljs/repl.cljc/repl*]]
- [[cljs.repl/default-special-fns|clojure/cljs/repl.cljc/default_special_fns]]
- [[cljs.analyzer/get-namespace|clojure/cljs/analyzer.cljc/get_namespace]]
- [[cljs.analyzer/resolve-var|clojure/cljs/analyzer.cljc/resolve_var]]
- [[cljs.analyzer/confirm-ns|clojure/cljs/analyzer.cljc/confirm_ns]]
- [[cljs.analyzer/core-name?|clojure/cljs/analyzer.cljc/core_name?]]
- [[cljs.analyzer/excluded?|clojure/cljs/analyzer.cljc/excluded?]]
- [[cljs.analyzer/used?|clojure/cljs/analyzer.cljc/used?]]
- [[cljs.compiler/with-core-cljs|clojure/cljs/compiler.cljc/with_core_cljs]]
- [[cljs.repl/load-namespace|clojure/cljs/repl.cljc/load_namespace]]
- [[cljs.closure/add-dependencies|clojure/cljs/closure.clj/add_dependencies]]
- [[cljs.closure/cljs-dependencies|clojure/cljs/closure.clj/cljs_dependencies]]
