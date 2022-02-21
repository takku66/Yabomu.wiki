## WebSocketでセッション情報の取得で詰まった...
結局解決はしていないが、代替策に至る経緯を書いておかないと、なんでこんな実装にしてるんだろう状態になっちゃうので。。。

### やりたかったこと と 結果
- WebSocketを使って、登録・更新処理を行う時に、セッションに保持しているユーザー情報を使って処理をしたかった。
- 結果、ログイン時に格納したユーザー情報とWebSocketで参照できる情報のスコープが違っているらしく、ScopeNotActiveExceptionエラーがでる。
- 念の為、その時に出たエラー内容もメモ
```
org.springframework.beans.factory.support.ScopeNotActiveException: Error creating bean with name 'scopedTarget.ybmSession': Scope 'session' is not active for the current thread; consider defining a scoped proxy for this bean if you intend to refer to it from a singleton; nested exception is java.lang.IllegalStateException: No thread-bound request found: Are you referring to request attributes outside of an actual web request, or processing a request outside of the originally receiving thread? If you are actually operating within a web request and still receive this message, your code is probably running outside of DispatcherServlet: In this case, use RequestContextListener or RequestContextFilter to expose the current request.
```

### 代替策
1. 保存処理はfetchを使ってAjax通信を実施
2. その時にフロント側で配信要求用のキューを登録
3. Ajax通信でサーバー側は保存処理を実行して、レスポンス用のオブジェクトを返却
4. フロント側は、サーバーからの返却結果によって、キューに保存しておいたIDを元にTODO情報の配信を要求
※実際のところは返却結果による分岐などは実装できていないが、、、

たぶんSpringFramework自体の内部構造や、WebSocket通信時のスレッド制御やスコープ管理周りをよく知らないまま実装しているので、こんなことになっている気がする。
いつかは解決したい。。。