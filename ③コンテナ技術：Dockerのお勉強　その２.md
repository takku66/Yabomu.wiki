以降は、実際のDockerのチュートリアルをやってみて、メモ帳に書き写していた内容。
本当にメモ程度の備忘録目的。

# アプリケーションを動かすために
・まずはソースを落としてくる必要がある。
 app.zipがそれ

# ローカルのdockerコンテナ上で動かす
そのためには、まずコンテナーイメージを構築する
作業には、まず以下のファイルが必要になる。
・Dockerfile
上記ファイルは、package.jsonと同フォルダに配置しておく。
中身の意味は、、、よくわからん
ただこのdockerfileというキーワードはよく聞く。
おそらくこのファイル一つで、docker上であれば環境構築がすむという噂のやつか？
なので、ここに記載するのは、アプリを動かすのに必要なモジュールだと思う。
今回は以下のように記載するらしい
```
FROM node:12-alpine
# Adding build tools to make yarn install work on Apple silicon / arm64 machines
RUN apk add --no-cache python2 g++ make
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

中身の記載が終わったら、コンテナーイメージをビルドする。以下のコマンド
`docker build -t getting-started`

ここで記載している、getting-startedというのは、アプリの名前みたいなもの。
たぶん適当にかえても問題ないと思う。
→適当に名前変えてもいけた。
`docker build -t test-started` としてもいける。
ただ、dockerのダッシュボード上、２つに分かれるので注意

## コンテナの開始
以下のコマンドを使用して、コンテナを起動する。
`docker run -dp 3000:3000 getting-started`

ここも、getting-startedはただのコンテナの名前なので、ビルドした時につけたコンテナの名前に合わせて変えてあげる
今回であれば、getting-startedとtest-startedの２つが起動できることになる。※同時起動はできない

ブラウザで `http://localhost:3000/`と入力してあげれば、画面が表示され、コンテナが正常に動いていることを確認できる。


## コンテナの削除
方法は２つある。１つは、コマンドラインベースで削除する方法。
もう１つは、GUIであるDockerダッシュボードを使用した削除方法。
①コマンドラインベースで削除する場合は、以下の３ステップ
- `docker ps`
- `docker stop <the-container-id>`
- `docker rm <the-container-id>`
※コンテナの停止と削除をまとめたい場合は、以下のコマンドでもおｋ
`docker rm -f <the-container-id>`

②GUIベースで削除する場合は、ダッシュボード上のごみ箱をクリックして削除完了

