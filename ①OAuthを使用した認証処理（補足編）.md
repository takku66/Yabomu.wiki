## 通常のログイン機能とOAuthを使用したログインの２種類を実装したい場合

### 前提
使用するフレームワークは、Spring Security

### 手順
参考：https://ti-tomo-knowledge.hatenablog.com/entry/2018/06/12/235720  

- WebSecurityConfigurerAdapter を継承したクラスを２つ作成する。
- @Order アノテーションを付けて、認証処理を通す時の優先順位を指定してあげる。
- configureメソッド 内で、通常のログインURLパターンとauth0用のURLパターンで認証処理を分ける。
