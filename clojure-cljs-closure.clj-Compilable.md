## 名前
`cljs.closure/Compilable`

## 概要
コンパイル可能なオブジェクトの表すプロトコル。

## メソッド
- [[cljs.closure/-compile|clojure/cljs/closure.clj/_compile]]
- [[cljs.closure/-find-sources|clojure/cljs/closure.clj/_find_sources]]

## 既知の実装型
- File
- URL
- リスト
    - 各要素をClojureScriptのフォームとしてコンパイルする
- 文字列
    - ファイル名を表すと解釈される
- ベクタ
    - リストと同様

## 調べるもの
- [[cljs.closure/compile-file|clojure/cljs/closure.clj/compile_file]]
- [[cljs.closure/compile-dir|clojure/cljs/closure.clj/compile_dir]]
- [[cljs.compiler/find-root-sources|clojure/cljs/compiler.cljc/find_root_sources]]
- [[cljs.compiler/find-source|clojure/cljs/compiler.cljc/find_source]]
- [[cljs.closure/find-jar-sources|clojure/cljs/closure.clj/find_jar_sources]]
- [[cljs.closure/compile-form-seq|clojure/cljs/closure.clj/compile_form_seq]]
- [[cljs.analyzer/parse-ns|clojure/cljs/analyzer.cljc/parse_ns]]
