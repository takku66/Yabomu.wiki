# 準備
Node.jsサーバー立ち上げる必要があるっぽいので、  
src/main配下に、reactフォルダを作成してそこで動作させる。  

## 前提条件  
Nodejsのインストールが済んでいること  

## フォルダ構成
```
プロジェクトフォルダ
└サーバー側のフォルダ類（src）
└フロント側のフォルダ類（frontend）
```

## 準備
まずはpom.xmlに以下を追加する。  
参考：https://auth0.com/docs/quickstart/webapp/java-spring-boot/01-login  
```
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-oauth2-client</artifactId>
		</dependency>
```

以下は必要に応じて
```
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-thymeleaf</artifactId>
		</dependency>

		<dependency>
			<groupId>org.thymeleaf.extras</groupId>
			<artifactId>thymeleaf-extras-springsecurity5</artifactId>
		</dependency>
```

## 手順（ログイン処理）
※ここではSpringBoot側でAuth0サーバーにリクエストするフローで記載する。  


#### Thymeleafの部品を使って認証画面を実装する。

1.　Auth0の導入時に設定したURL周りを、localhost:8080に向くように修正する。コールバックのURLは、以下のように設定。  
http://localhost:8080/login/oauth2/code/auth0  
2. `WebSecurityConfigurerAdapter` を継承した`OAuthSecurityConfig` を作る。  
3. 中身はhttp.oauth2Login();とする。  
4. 次はフロント側。index.htmlを作って、  
`sec:authorize="!isAuthenticated()` で認証されていなかった場合に  
`@{/oauth2/authorization/auth0}` へ飛ばすようにする。  
5.後はindex.htmlに飛ぶようにコントローラを設定し、実際に打鍵する

## 手順２（ログアウト処理）

次はログアウト処理。通常のSpringSecurityだけでも、WEBアプリ上のセッションは破棄されるが、  
Auth0上のログイン情報は、残り続けてしまうため、ログアウト処理を実装する。  

1. SecurityContextLogoutHandlerを継承した、LogoutHandler.javaを新しく作成する。  
2. OAuthSecurityConfigに、1で作成したLogoutHandlerをコンストラクタでインジェクションするようにし、  
configureのログアウト処理の中で使用する用に設定する  
3.  Auth0で設定したAllowed Logout URLとあっているか確認する  
※最後に/を入れていないとエラーになるので注意
-----------------------------------------------------------------

