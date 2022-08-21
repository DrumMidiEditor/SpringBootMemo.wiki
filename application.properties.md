アプリケーションプロパティ設定一覧  
https://spring.pleiades.io/spring-boot/docs/current/reference/html/application-properties.html  

```
# ----------------------------------------------------------------------
# データプロパティ
# ----------------------------------------------------------------------

# データベースの JDBC URL
#spring.datasource.url=jdbc:hsqldb:file:./db/testdb;shutdown=true
spring.datasource.url=jdbc:oracle://localhost:1521/XE

# データベースのログインユーザー名
spring.datasource.username=*****

# データベースのログインパスワード
spring.datasource.password=*****

# JDBC ドライバーの完全修飾名。デフォルトで URL に基づいて自動検出されます
spring.datasource.driver-class-name=oracle.jdbc.driver.OracleDriver

# ----------------------------------------------------------------------
# Webプロパティ
# ----------------------------------------------------------------------

# セッションタイムアウト。期間の接尾辞が指定されていない場合、秒が使用されます。
spring.session.timeout=600

# 最大ファイルサイズ（合計ファイルサイズ）
spring.servlet.multipart.max-file-size=128KB

# 最大リクエストサイズ（multipart/form-data の合計リクエストサイズ）
spring.servlet.multipart.max-request-size=128KB

# ----------------------------------------------------------------------
# テンプレートプロパティ
# ----------------------------------------------------------------------

# テンプレートのキャッシュを有効にするかどうか。
# ホットデプロイを有効にする場合に false を設定する
#spring.thymeleaf.cache=false

# ----------------------------------------------------------------------
# サーバープロパティ
# ----------------------------------------------------------------------

# サーバーがバインドするネットワークアドレス
# ローカルからの接続のみ許可する？
server.address=localhost

# サーバー HTTP ポート
server.port=80
```
