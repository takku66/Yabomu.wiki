## Eclipse: Spring Bootの環境構築
### 知ったこと
- テンプレートが用意されていて簡単に構築できる。
- jarを入れてビルドパス通さなくても、MAVEN/pom.xmlでリモートでjar取得したりできる。依存関係解決してくれる。
- JUnitテストをする時に、Eclipseのバージョンが古いせいで失敗することがある。
- MAVEN testでGithub Actionsでやっているのと同じようなテストを実行できる。
- system.propertiesにJavaのバージョンを指定してあげないと、HerokuかGithub Actionsでこけた。
### できてないこと・やりたいこと
- JUnitテストで項目数が多いデータや大量のデータが必要なときは、どういう管理をしていくのかを考える。
