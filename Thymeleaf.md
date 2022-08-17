参考URL  
https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf_ja.html  
https://qiita.com/opengl-8080/items/eb3bf3b5301bae398cc2  

## HTML  

```HTML
<html xmlns:th="http://www.thymeleaf.org">
```

これは、テンプレート処理に対しては何の影響もない  
IDEがth:*属性の名前空間定義がないことに対する忠告を無視する為に設定  

上記属性を指定せずに、 th: の呼び出しを data-th- で呼び出す方法もあるが  
基本的には使わない。 

## メッセージバンドル  

#{} で呼び出す  
```HTML
<p th:text="#{home.welcome}">Welcome to our grocery store!</p>
```

Thymeleafでは org.thymeleaf.messageresolver.IMessageResolver を実装することで  
外部化テキストの置き場所を自由に設定できます。  
デフォルトでは、StandardMessageResolverクラスが使用される。  
⇒わざわざ作る必要性はない？  

通常は.propertiesファイルを使用する実装になっていますが  
必要に応じて独自の実装を作成することも可能（メッセージをデータベースから取得することも可能）  
⇒ここはテキストで管理の方が好きかな  

StandardMessageResolver は /WEB-INF/templates/home.html というテンプレートに対して  
テンプレートと同じフォルダー内で同じ名前のプロパティーファイルの中からメッセージを探す  

/WEB-INF/templates/home_en.properties 英語用  
/WEB-INF/templates/home_ja.properties 日本語用  
/WEB-INF/templates/home.properties デフォルト用（ロケールが一致しない場合）

home.properties  
```properties
home.welcome=ようこそ
home.hello=こんにちわ
```

だが、ページごとにバンドル作る事はないので、共通のバンドルをコンテナに登録しておく  
```Java
@Bean
public MessageSource messageSource() 
{
    var messageSource = new ResourceBundleMessageSource();
    messageSource.setBasename("messages/home"); // resourcesフォルダ基準で、サブフォルダ/ファイル名の頭の共通部分を指定
    messageSource.setDefaultEncoding("UTF-8");
    return messageSource;
}
```



## メモ  

```HTML
<!-- 文字列 -->
<span th:text="'some text'"></span>
<!-- 数値 -->
<span th:text="123"></span>
<!-- 真偽値 -->
<span th:text="true"></span>
<!-- null -->
<span th:text="null"></span>

<!-- 文字列連結 -->
<span th:text="'some text' + '!!'"></span>

<!-- 文字列内にリテラル埋込 -->
<span th:text="|Hello ${message}|"></span>

<!-- 算術演算子：　* / + - % を使用可 -->
<span th:text="(30 * 20 + 10 / 5 - 1) % 3"></span>
  
<!-- 論理演算子 -->
<span th:text="true and false or true and not true or !false"></span>

<!-- 比較 -->
<span th:text="1 <  10"></span>
<span th:text="1 >  10"></span>
<span th:text="1 <= 10"></span>
<span th:text="1 >= 10"></span>
<span th:text="1 == 10"></span>
<span th:text="1 != 10"></span>
  
<!-- 条件演算子 
	【条件】 ? 【値】　　　　　　　　⇒【条件】 が true の場合に【値】が評価される。false の場合は空になる
	【条件】 ? 【値１】 : 【値２】　⇒【条件】が true の場合は【値１】が、 false の場合は【値２】が評価される
	【オブジェクト】 ?: 【値】　　　⇒【オブジェクト】が null の場合に【値】が評価される、null 以外の場合は【オブジェクト】がそのまま評価される
-->  
1: <span th:text="true　? 'a'"></span><br>
2: <span th:text="false ? 'b'"></span><br>
3: <span th:text="true  ? 'c': 'C'"></span><br>
4: <span th:text="true　?: 'd'"></span><br>
5: <span th:text="false ?: 'e'"></span><br>
6: <span th:text="null　?: 'f'"></span><br>

<!-- 相対パス -->
@{foo/bar} = [[@{foo/bar}]]

<!-- コンテキストパスからの相対パス -->
@{/foo/bar} = [[@{/foo/bar}]]

<!-- サーバーのルートからの相対パス -->
@{~/foo/bar} = [[@{~/foo/bar}]]

<!-- 絶対パス -->
@{http://localhost:8080/foo/bar} = [[@{http://localhost:8080/foo/bar}]]

<!-- プロトコル相対パス -->
@{//localhost:8080/foo/bar} = [[@{//localhost:8080/foo/bar}]]







```

