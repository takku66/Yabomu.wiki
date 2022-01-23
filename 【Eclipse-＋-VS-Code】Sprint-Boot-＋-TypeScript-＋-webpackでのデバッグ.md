webpackを導入したはいいものの、1つのjsファイルにまとめられているのでデバッグが難しいと思ったら、VS Codeでデバッグが可能らしい。

## 流れ
- Eclipseで開発 & サーバー起動(http://localhost:8080 とかでアクセスできる状態)
- `launch.json`の設定  
```launch.json  
{
    "version": "0.1.0",
    "configurations": [
      {
        "name": "(VS Code上で表示させたい名前)",
        // Edgeを使う場合
        "type": "pwa-msedge",
        "request": "launch",
        "url": "http://localhost:8080",
        "webRoot": "${workspaceRoot}/src/main/ts/",
        "sourceMaps": true,
        "sourceMapPathOverrides": {
          "webpack:///./*": "${workspaceRoot}/src/main/ts/*"
          }
      }
    ]
}
```  
※sourceMapPathOverridesに指定するのはその時のフォルダ構成によって変わる。  
- `tsconfig.json`の設定（`compilerOptions`に`"sourceMap": true`を追加する）  
- トランスパイルしたりwebpackでモジュール固める
- Spring Bootでサーバー起動している時に、VS Code上でデバッグ開始

## 課題
- launch.jsonについてよく仕組みを理解していない。  
・何の目的でどのタイミングで誰が読み取って何をするのかわからない。  
- tsconfig.jsonのオプション周りについてよく理解していない。  
・よく使うオプションとその設定を調査したい。  
- sourceMapを入れるようにしたら、開発者ツール上でもわかりやすい形でデバッグができそうだった。
・ここらへんの関係性を整理したい。
- Eclipseでの開発ではなくて、VS Codeに統一したい。
