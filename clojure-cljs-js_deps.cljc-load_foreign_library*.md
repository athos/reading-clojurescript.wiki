## 名前
`cljs.js-deps/load-foreign-library*`

## 概要
外部ライブラリの依存情報を返す。

## 詳細
依存情報のマップは以下のキーを含む：

- :foreign - 外部ライブラリであることを表す。常に`true`。
- :url - ライブラリが位置するURLを表すURLオブジェクト。`lib-spec`の`:file`で指定されたURL。
- :url-min - `lib-spec`の`:file-min`で指定したminifyされたファイル位置を表すURLオブジェクト。

### 引数
- lib-spec: ライブラリ仕様を表すマップ。`{:file <file url> :provides [...] :file-min <file-min url>}` の形式をとる。
- cp-only?: `true`ならクラスパスのみからファイルを探索する。そうでなければ、カレントディレクトリからの相対パスでもファイルを探索する。

## 調べるもの

## 参照元
- [[cljs.js-deps/load-foreign-library|clojure/cljs/js_deps.cljc/load_foreign_library]]