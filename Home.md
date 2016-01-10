# Reading ClojureScript

## 概要
"Reading ClojureScript" はClojureのソースコードを読み、コンパイラやライブラリ、それらで利用されるデータ構造についての理解を深めるためのプロジェクトです。

## スタート
ClojureScriptビルド機能のAPIである [[cljs.build.api/build|clojure/cljs/build/api.clj/build]] と、REPLのエントリポイントである [[cljs.repl/repl|clojure/cljs/repl.cljc/repl]] から読み進めます。

## ターゲット
コードリーディングのターゲットは[ClojureScript](https://github.com/clojure/clojurescript) 1.7.189です。
なお、このプロジェクトのリポジトリでは1.7.189のソースコードを参照用に保持しています。

## 目的
とりあえず以下について理解することを目指します：
- コンパイルパイプラインの全体像
    - 特にClosure Compilerとの連携
- ASTのデータ構造
- REPLの仕組み
    - 特にbrowser REPLの実現方法
- ClojureScriptブートストラップの仕組み
- JS interopの仕組み
- 他ツールとのインターフェース仕様
- マクロ展開ステップ
- 実装の理解
    - レコード/データ型
    - プロトコル
    - マルチメソッド

## 進め方
- [ひらメソッド](http://www.kerneldesign.info/wiki/index.php?2005_6_23%A5%AB%A1%BC%A5%CD%A5%EB%BA%C2%C3%CC%B2%F1%AD%A1)を採用

## 参考
- [Reading Gauche](http://wiki.monaos.org/pukiwiki.php?Reading%20Gauche)