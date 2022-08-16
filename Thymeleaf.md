https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf_ja.html

## HTML  

```HTML
<html xmlns:th="http://www.thymeleaf.org">
```

これは、テンプレート処理に対しては何の影響もない  
IDEがth:*属性の名前空間定義がないことに対する忠告を無視する為に設定  

上記属性を指定せずに、 th: の呼び出しを data-th- で呼び出す方法もあるが  
基本的には使わない。 

## リテラル

```HTML
<!-- 文字列 -->
<span th:text="'some text'"></span>
<!-- 数値 -->
<span th:text="123"></span>
<!-- 真偽値 -->
<span th:text="true"></span>
<!-- null -->
<span th:text="null"></span>
```