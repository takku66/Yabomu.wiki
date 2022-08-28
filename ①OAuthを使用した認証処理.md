# 導入編
参考URL:  
https://dev.classmethod.jp/articles/oidc-integration-with-auth0/  
https://qiita.com/hisashiyamaguchi/items/2d0bcae052077f6ae4a4  

1. ここで無料プランでAuth0で構築スタートクリック  
https://auth0.com/jp/pricing  

2. テナントを日本に設定して、名前も指定  
hogehoge.jp.auth0.com  

3. Create Applicationをクリック  

4. アプリケーションの名前を設定し、アプリの種類を選択  
Regular Web Application  

5. Settigsタブで下記入力  
・Application Login URI
・Allowed Callback URLs：認証後に遷移させるページ
・Allowed Logout URLs：ログアウトした後に遷移させるページ
・Allowed Web Origins：
・Allowed Origins (CORS)