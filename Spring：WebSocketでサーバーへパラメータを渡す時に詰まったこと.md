## WebSocketでサーバーへパラメータ渡し（Spring + Stomp）
### 背景 & 詰まったこと
- TODOリストを保存したあとに、stompでwebsocket通信をしようとしていた。
- sendはできていたが、サーバー側でURIの中のパスパラメータが空判定になってしまっていて受け取れず、エラーになっていた。  
`org.springframework.messaging.handler.annotation.support.MethodArgumentNotValidException: Could not resolve method parameter at index 0 `  
（`/pub/todolist/{eventId}/{todoId}`の`eventId`が空判定になっていた。送信URI自体は正しかった。）
- メソッドには`@PathVariable("eventId")`と直接名前を指定して取得していた。

### 解決方法
- WebSocketのようなmessagingのAPIを使う場合は、`@PathVariable`ではなく、`@DestinationVariable`を使うらしい。  
(確かにJavadocをみると、`@PathVariable`は`@RequestMapping`で使用し、`@DestinationVariable`は`@MessageMapping`で使うと記載されていた。)
- 同様に、`@RequestBody`も`@Payload`に置き換わる。