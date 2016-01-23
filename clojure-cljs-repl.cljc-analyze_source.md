## 名前
`cljs.repl/analyze-source`

## 概要
引数に渡されたディレクトリに含まれるすべての`.cljs`ファイルと`.cljs`ファイルを解析する。

## 詳細
解析結果は、コンパイル環境の`:cljs.analyzer/namespaces`に追加される。

## 調べるもの
- [[cljs.compiler/cljs-files-in|clojure/cljs/compiler.cljc/cljs_files_in]]
- [[cljs.analyzer/analyze-file|clojure/cljs/analyzer.cljc/analyze_file]]

## 参照元
- [[cljs.repl/repl*|clojure/cljs/repl.cljc/repl*]]
