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

## スタンダード式構文  

```HTML
<!-- th:text を使わずに値を出力する場合 -->
<span>[[${value}]]</span>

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
<span th:text="1 <  10">lt</span>
<span th:text="1 >  10">gt</span>
<span th:text="1 <= 10">le</span>
<span th:text="1 >= 10">ge</span>
<span th:text="1 == 10">eq</span>
<span th:text="1 != 10">ne</span>
  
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


<!-- 処理なし -->
<span th:text="null ? _ : '処理'"></span>

<!-- 二重括弧 ${{...}}：toString() の結果を返す。
-->
<td th:text="${{user.lastAccessDate}}">...</td>

<!-- プリプロセッシング
	プリプロセッシングとは、通常の式よりも先に評価されるということです。
	それによって、最終的に実行される実際の式を変更することができます。	
-->
article.text=@myapp.translator.Translator@translateToSpanish({0})
		
変換前：<p th:text="${__#{article.text('textVar')}__}">Some text here...</p>
中間　：<p th:text="${@myapp.translator.Translator@translateToSpanish('textVar')}">Some text here...</p>
変換後：<p th:text="AAAAAAAAAAAAAAAAAAAAAAAAAA">Some text here...</p>
```

## 属性設定  

```HTML
<!-- 属性設定 -->
<img src="../../images/gtvglogo.png"
     th:attr="src=@{/images/gtvglogo.png},title=#{logo},alt=#{logo}" />
または
<img src="../../images/gtvglogo.png"
     th:src="@{/images/gtvglogo.png}" th:title="#{logo}" th:alt="#{logo}" />

<!-- 属性の値の前後に値を追加 -->
<input type="button" value="Do it!" class="btn" th:attrappend="class=${' ' + cssStyle}" />
<input type="button" value="Do it!" class="btn" th:attrprepend="class=${cssStyle + ' '}" />

<!-- 固定値の真偽値属性: trueの場合、checked が付与される。readonly/requiredなど -->
<input type="checkbox" name="active" th:checked="${user.active}" />

<!-- 任意の属性定義 -->
変換前：<span th:whatever="${user.name}">...</span>
変換後：<span whatever="John Apricot">...</span>
```

## 繰り返し処理

```HTML
<!-- List 繰り返し -->
<ul>
    <li th:each="item : ${list}">[[${item}]]</li>
</ul> 

<!-- Map 繰り返し -->
<ul>
    <li th:each="item : ${map}">
        key=[[${item.key}]], value=[[${item.value}]]
    </li>
</ul>	

<!-- List, Map 以外を繰り返し処理した場合 -->	
<ul>
    <li th:each="item : 'text'">[[${item}]]</li>
</ul>	
	
<!-- 繰り返しのステータスの参照
    th:each="【各要素】, 【ステータス変数】 : 【繰り返す対象】"

    ステータス
	index	現在のループインデックス（0 はじまり）
	count	現在のループカウント（1 はじまり）
	size	繰り返し対象オブジェクトのサイズ
	current	現在の繰り返し要素
	even	現在の要素が偶数かどうか（真偽値）
	odd	現在の要素が奇数かどうか（真偽値）
	first	現在の要素が先頭かどうか（真偽値）
	last	現在の要素が末尾かどうか（真偽値）			
-->
<ul>
    <li th:each="item, status : ${list}">
            index 	= [[${status.index}]],
            count 	= [[${status.count}]],
            size 	= [[${status.size}]],
            current     = [[${status.current}]],
            even 	= [[${status.even}]],
            odd 	= [[${status.odd}]],
            first 	= [[${status.first}]],
            last 	= [[${status.last}]]
    </li>
</ul>	
```

## 遅延データ取得

Thymeleafには遅延ロードコンテキスト変数というメカニズムがあります。  
ILazyContextVariableを実装したコンテキスト変数（ほとんどがデフォルト実装のLazyContextVariableを継承）  
は実行する瞬間に取得されます。  

```Java
context.setVariable(
     "users",
     new LazyContextVariable<List<User>>() {
         @Override
         protected List<User> loadValue() {
             return databaseRepository.findAllUsers();
         }
     });
```

```HTML
<!-- conditionがfalseの場合、データの読み込みは行われない -->
<ul th:if="${condition}">
  <li th:each="u : ${users}" th:text="${u.name}">user name</li>
</ul>
```

> レスポンスが要求されるシステムであれば実装検討かな

## 条件

```HTML
<!-- 条件による表示・非表示の切り替え
	偽と評価される値
		boolean の false
		数値の 0
		null
		文字列の "false", "off", "no"	
 -->
<h1 th:if="${flag}">flag is true</h1>
<h1 th:if="${!flag}">flag is false</h1>

<!-- switch : 一つのth:case属性がtrueと評価されるとそれ以降の処理は実行されない -->
<div th:switch="${user.role}">
  <p th:case="'admin'">User is an administrator</p>
  <p th:case="#{roles.manager}">User is a manager</p>
  <p th:case="*">User is some other thing</p>
</div>
```

## テンプレート

テンプレート作成
```HTML
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <body>
    <div th:fragment="copy">
      &copy; 2011 The Good Thymes Virtual Grocery
    </div>

    <div id="copy-section">
      &copy; 2011 The Good Thymes Virtual Grocery
    </div>

    <div th:fragment="frag (onevar,twovar)">
      <p th:text="${onevar} + ' - ' + ${twovar}">...</p>
    </div>
  </body>
</html>
```

テンプレート取込
```HTML
<!-- fragmentで追加：footer.htmlのcopyフラグメントを挿入 -->
<div th:insert="~{footer :: copy}"></div>

<!-- id参照で追加：footer.htmlのcopy-sectionフラグメントを挿入 -->
<div th:insert="~{footer :: #copy-section}"></div>

<!-- 引数付きfragment -->
<div th:replace="footer ::frag (${value1},${value2})">...</div>
<div th:replace="footer ::frag (onevar=${value1},twovar=${value2})">...</div>
```

フラグメント仕様構文  
- "~{templatename::selector}"
　templatenameという名前のテンプレートからマークアップセレクターで指定されたフラグメントをインクルード  

- "~{templatename}"
　templatenameという名前のテンプレート全体をインクルードします。  
　th:insert/th:replaceタグで使用するテンプレート名は、現在テンプレートエンジンによって使用されている  
　テンプレートリゾルバーで解決可能でなければならないことに注意してください。  

- ~{::selector}"または"~{this::selector}"
　同じテンプレート内でselectorに一致するフラグメントを挿入します。
　もし、フラグメント式が定義されているのと同じテンプレート内に見つからなかった場合は  
　selectorが見つかるまでテンプレート（挿入）呼び出しのスタックを元のテンプレート（root）までさかのぼって探します。  

th:insert：指定されたフラグメントを単純にホストタグのボディとして挿入  
th:replace：指定されたフラグメントでホストタグを実際に置換  
th:include：非推奨  

```HTML
<body>
  <div th:insert="footer :: copy"></div>
  <div th:replace="footer :: copy"></div>
  <div th:include="footer :: copy"></div>
</body>

<body>
  <div>
    <footer>
      &copy; 2011 The Good Thymes Virtual Grocery
    </footer>
  </div>
  <footer>
    &copy; 2011 The Good Thymes Virtual Grocery
  </footer>
  <div>
    &copy; 2011 The Good Thymes Virtual Grocery
  </div>
</body>
```

### 共通ヘッダ  

テンプレート
```HTML
<head th:fragment="common_header(title,links)">

  <title th:replace="${title}">The awesome application</title>

  <!-- Common styles and scripts -->
  <link rel="stylesheet" type="text/css" media="all" th:href="@{/css/awesomeapp.css}">
  <link rel="shortcut icon" th:href="@{/images/favicon.ico}">
  <script type="text/javascript" th:src="@{/sh/scripts/codebase.js}"></script>

  <!--/* Per-page placeholder for additional links */-->
  <th:block th:replace="${links}" />

</head>
```

呼び出し元：変換前  
```HTML
<head th:replace="base :: common_header(~{::title},~{::link})">

  <title>Awesome - Main</title>

  <link rel="stylesheet" th:href="@{/css/bootstrap.min.css}">
  <link rel="stylesheet" th:href="@{/themes/smoothness/jquery-ui.css}">

</head>
```

呼び出し元：変換後  
```HTML
<head>

  <title>Awesome - Main</title>

  <!-- Common styles and scripts -->
  <link rel="stylesheet" type="text/css" media="all" href="/awe/css/awesomeapp.css">
  <link rel="shortcut icon" href="/awe/images/favicon.ico">
  <script type="text/javascript" src="/awe/sh/scripts/codebase.js"></script>

  <link rel="stylesheet" href="/awe/css/bootstrap.min.css">
  <link rel="stylesheet" href="/awe/themes/smoothness/jquery-ui.css">

</head>
```


```HTML
<!-- ローカル変数の定義
	th:with の中で宣言した変数は、そのタグの子要素の中だけで有効な変数になり、 
	${} 式の中で参照できるようになる	
-->
<div th:with="message = 'Hello World!!'">
    message = [[${message}]]
</div>
	
<!-- <th:block> タグは、レンダリング後からは完全に消去される
	Thymeleaf の処理（th:if とか）は書けるので、処理は書くためだけに 
	<div> タグを増やすといったことが不要になる
 -->
<th:block th:each="item : ${list}">
    <h2>[[${item}]]</h2>
</th:block>	
	
	<!-- 他のテンプレートを埋め込む
			他のテンプレートを埋め込むには th:insert を使用する
			v2.x の頃は th:include があったが、 v3.x では非推奨となっている
			
			値には、埋め込むテンプレートを指定する
			
			ここで指定する値は、コントローラクラスの戻り値から
			テンプレートファイルを解決するときと同じロジックが適用されるので、それに合わせる
			th:insert の値では式を利用することもできる（th:insert="fragment/${name}"）	
	-->	
    <div id="foo" th:insert="fragment/embedded"></div>
	
	embedded.html
	    <h2>embedded</h2>
	
	<!-- 埋め込むフラグメントを指定する 
			th:insert で、 【テンプレート名】 :: 【埋め込むフラグメント名】 と指定することで、
			指定したテンプレートの指定したフラグメントだけを埋め込むことができる	
	-->
	<div id="foo" th:insert="fragment/embedded :: fuga"></div>
	
	embedded.html
	    <span th:fragment="hoge">hoge</span>
	    <span th:fragment="fuga">fuga</span>	
	
	<!-- th:replace で完全に置き換える 
			th:insert  の場合、埋め込み元（fragment.html）側のタグの中に、
			                   埋め込み対象（embedded.html）のタグの中身
			                   （th:fragment を付与したタグの子要素）が埋め込まれる
			th:replace の場合、埋め込み元（fragment.html）側のタグが、
			                   埋め込み対象（embedded.html）のタグそのもの
			                   （th:fragment を付与したタグそのもの）で置き換えられる	
	-->
    <div id="foo" th:insert ="fragment/embedded :: hoge"></div>
    <div id="bar" th:replace="fragment/embedded :: hoge"></div>	
	
	<!-- フラグメントにパラメータを渡す -->
	<div th:insert="fragment/embedded :: hoge('HOGE', 'FUGA')"></div>
	
	embedded.html
	    <span th:fragment="hoge(p1, p2)">
	        p1 = [[${p1}]], p2 = [[${p2}]]
	    </span>

	<!-- Thymeleaf Layout Dialect 
			フラグメントは個々のページに共通部品を埋め込む形だった。
			今度は逆に、共通レイアウト（ヘッダーやフッター）に対して自ページを埋め込む。
			
			この処理自体は標準機能だけでは実現できず、 
			thymeleaf-layout-dialect という拡張機能を入れる必要がある。	
	
			build.gradle
				ext['thymeleaf.version'] = '3.0.7.RELEASE'
				ext['thymeleaf-layout-dialect.version'] = '2.2.2'	
	-->
	layout.html
        <h1>Common Layout</h1>
        <section layout:fragment="content">
        </section>

	content.html
		<!-- 
			layout:decorate でレイアウトを定義したテンプレートを指定する
			値には v3.x で追加されたフラグメント式（fragment expression）を利用する
			フラグメント式は ~{} という形式で記述し、テンプレートの位置を指定する
			フラグメント式の書式は、 th:insert で指定したものとだいたい一緒
		
			<html xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
			      layout:decorate="~{layout/layout}">
			    <body>
			        <section layout:fragment="content">
			            Content
			        </section>
			    </body>
			</html>
		-->

	<!-- title の構築 -->
	layout.html
		<title layout:title-pattern="$LAYOUT_TITLE - $CONTENT_TITLE">Layout</title>

	content.html
        <title>Content</title>
        
    Layout - Content となる。


	<!-- 通常のコメント 
		これは、普通の HTML コメントになる
		レンダリング後もそのまま出力され、 HTML 上もただのコメントとして扱われる	
	-->
	<!-- standard html comment -->

	<!-- パーサーレベルのコメント 
		このコメントは、レンダリング時に完全に除去され、 HTML 上には存在しなくなる
	-->
    <!--/* -->
        <h1 th:text="'parser level comment'"></h1>
    <!-- */-->

	<!-- プロトタイプのみのコメント 
			ブラウザで直接開いた場合は単純な HTML のコメントとして扱われるが、 
			Thymeleaf のレンダリングは対象になる
			プロトタイプとしてはコメントとして扱うが、
			実際にサーバー上で動かすときは Thymeleaf に処理させたい、といったときに使う	
	-->
    <!--/*/
        <h1 th:text="'prototype comment'"></h1>
    /*/-->
	

    <!-- ループ -->
    <dl th:each="hoge : ${hogeList}">
      <dt>id</dt>
      <dd th:text="${hoge.id}"></dd>
      <dt>value</dt>
      <dd th:text="${hoge.value}"></dd>
    </dl>    
    
    <!-- ローカル変数定義 -->    
    <div th:with="firstPer=${persons[0]},secondPer=${persons[1]}">
		<p>
			The name of the first person is <span th:text="${firstPer.name}">Julius Caesar</span>.
		</p>
	</div>
   
    
    <!-- if else -->
	<div th:class="${row.even}? 'even' : 'odd'"></div>
	
	<!-- デフォルト式（エルビス演算子）: Nz, NVL と同じような機能 -->
	<div th:object="${session.user}">
  		<p>Age: <span th:text="*{age}?: '(no age specified)'">27</span>.</p>
	</div>
		
	<!-- 処理なしトークン。「_」の場合、何も処理しない -->
	<span th:text="${user.name} ?: _">no user authenticated</span>
		
	<!-- 
		ser.lastAccessDateがjava.util.Calendar型だったとしましょう。
		もしコンバージョンサービス（IStandardConversionServiceの実装）が登録されていて、
		Calendar -> Stringに対する有効な変換が含まれている場合は、それが適用されます。

		IStandardConversionServiceのデフォルト実装（StandardConversionServiceクラス）は、
		単純にどんなオブジェクトに対しても.toString()を実行してStringに変換します。
		独自コンバージョンサービス実装をどのように登録するかについてのより
		詳細な情報は設定についてもっとのセクションを参照してください。	
	 -->
	<div th:text="${{user.lastAccessDate}}">...</div>	
		
```



## 式基本オブジェクト
| code | 概要 |
| --- | --- |
| #ctx | コンテキストオブジェクト。 |
| #vars | コンテキスト変数。 |
| #locale | コンテキストロケール。 |
| #request | （ウェブコンテキストのみ）HttpServletRequestオブジェクト。 |
| #response | （ウェブコンテキストのみ）HttpServletResponseオブジェクト。 |
| #session | （ウェブコンテキストのみ）HttpSessionオブジェクト。 |
| #servletContext | （ウェブコンテキストのみ）ServletContextオブジェクト。 |

### コンテキストオブジェクト

環境（スタンドアローンかウェブか）によって  
org.thymeleaf.context.IContext または org.thymeleaf.context.IWebContext の実装になります。  

このオブジェクトの同意語として#varsと#rootがありますが#ctxの利用を推奨しています。  

```HTML
/* class org.thymeleaf.context.IContext */
${#ctx.locale}
${#ctx.variableNames}

/* org.thymeleaf.context.IWebContext */
${#ctx.request}
${#ctx.response}
${#ctx.session}
${#ctx.servletContext}
#locale：現在のリクエストに関連付けられているjava.util.Localeへの直接アクセス。
${#locale}
```

### ウェブコンテキストネームスペース

ウェブ環境でThymeleafを使っている場合には、  
リクエストパラメーター、セッション属性、アプリケーション属性にアクセスするための  
一連のショートカットが用意されています。  

これらはコンテキストオブジェクトではなく、コンテキストに対して変数として追加されたマップです。  
ですので#を使いません。ある意味で名前空間のように振る舞います。  

```HTML
/* org.thymeleaf.context.WebRequestParamsVariablesMap */
${param.foo}              // 'foo'リクエストパラメーターの値を持つString[]を取得
${param.size()}
${param.isEmpty()}
${param.containsKey('foo')}

/* org.thymeleaf.context.WebSessionVariablesMap */
${session.foo}                 // 'foo'セッション属性を取得
${session.size()}
${session.isEmpty()}
${session.containsKey('foo')}

/* org.thymeleaf.context.WebServletContextVariablesMap */
${application.foo}              // 'foo'サーブレットコンテキスト属性を取得
${application.size()}
${application.isEmpty()}
${application.containsKey('foo')}
```

```HTML
${myRequestAttribute}
```
リクエスト属性にアクセスする際には（リクエストパラメーターとは対照的に）名前空間を指定する必要がないことに注意してください。  
なぜなら、全てのリクエスト属性は自動的にコンテキストルートの変数としてコンテキストに追加されるからです  


### ウェブコンテキストオブジェクト

```HTML
/* javax.servlet.http.HttpServletRequest */
${#request.getAttribute('foo')}
${#request.getParameter('foo')}
${#request.getContextPath()}
${#request.getRequestName()}

/* javax.servlet.http.HttpSession */
${#session.getAttribute('foo')}
${#session.id}
${#session.lastAccessedTime}

/* javax.servlet.ServletContext */ 
${#servletContext.getAttribute('foo')}
${#servletContext.contextPath}
```

## 式ユーティリティーオブジェクト

| code | 概要 |
| --- | --- |
| #execInfo | 処理しているテンプレートに関する情報。 |
| #messages | #{…}構文と同様に変数式内で外部化メッセージを取得するためのメソッド群。 |
| #uris | URL/URIの一部をエスケープするためのメソッド群 |
| #conversions | 設定されたコンバージョンサービスを実行するためのメソッド群（存在する場合）。 |
| #dates | java.util.Dateオブジェクト用のメソッド群：フォーマット、コンポーネントの抽出など。 |
| #calendars | #datesと似ているがjava.util.Calendarオブジェクト用。 |
| #numbers | 数値オブジェクトをフォーマットするためのメソッド群。 |
| #strings | Stringオブジェクト用のメソッド群：contains、startsWith、prepending/appendingなど。 |
| #objects | オブジェクト一般のメソッド群。 |
| #bools | 真偽値評価用のメソッド群。 |
| #arrays | 配列用のメソッド群。 |
| #lists | リスト用のメソッド群。 |
| #sets | セット用のメソッド群。 |
| #maps | マップ用のメソッド群。 |
| #aggregates | 配列やコレクションに対して集約を作成するためのメソッド群。 |
| #ids | （例えば、イテレーションの結果として）繰り返される処理の中でid属性を取り扱うためのメソッド群。 |

### 実行情報  

class org.thymeleaf.expression.ExecutionInfo  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/org/thymeleaf/expression/ExecutionInfo.html  

```HTML
/*
 * 「葉」のテンプレートの名前とモードを返します。処理中のイベントがパースされた
 * テンプレートのことです。例えば、このコードがルートテンプレート"A"ではなく、
 * 別のテンプレート"B"から"A"に挿入されたフラグメント上にある場合、
 * "B"を名前として返し、Bのモードをテンプレートモードして返します。
 */
${#execInfo.templateName}
${#execInfo.templateMode}

/*
 * 「ルート」テンプレートの名前とモードを返します。テンプレートエンジンに渡した
 * 元々のテンプレートのことです。例えば、このコードがルートテンプレート"A"ではなく、
 * 別のテンプレート"B"から"A"に挿入されたフラグメント上にある場合、
 * "A"を名前として返し、Aのモードをテンプレートモードして返します。
 */
${#execInfo.processedTemplateName}
${#execInfo.processedTemplateMode}

/*
 * 処理中のテンプレートのスタック（実際はList<String>またはList<TemplateMode>）
 * を返します。最初の要素は'processedTemplate'（ルートテンプレート）、最後の要素は
 * 「葉」のテンプレートになり、その間はルートから葉に至るまでに入れ子になって挿入され
 * ている全てのフラグメントになります。
 */
${#execInfo.templateNames}
${#execInfo.templateModes}

/*
 * 処理中のテンプレートのスタックを'templateNames'や'templateModes'と
 * 同じような処理で（そして同じ順番で）返しますが、返す内容は
 * テンプレートのメタデータ全てを保持するList<TemplateData>になります。
 */
${#execInfo.templateStack}
```

### メッセージバンドル  

#{} で呼び出す  
```HTML
<p th:text="#{home.welcome}">Welcome to our grocery store!</p>
```

org.thymeleaf.expression.Messages  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/org/thymeleaf/expression/Messages.html  

#message で呼び出す  
```HTML
/*
 * 外部化メッセージを取得します。単一のキー、単一のキーと引数、キーの配列/リスト/セット
 * （この場合は外部化メッセージの配列/リスト/セットを返します）を渡すことができます。
 * メッセージが見つからない場合は、デフォルトメッセージ（'??msgKey??'など）を返します。
 */
${#messages.msg('msgKey')}
${#messages.msg('msgKey', param1)}
${#messages.msg('msgKey', param1, param2)}
${#messages.msg('msgKey', param1, param2, param3)}
${#messages.msgWithParams('msgKey', new Object[] {param1, param2, param3, param4})}
${#messages.arrayMsg(messageKeyArray)}
${#messages.listMsg(messageKeyList)}
${#messages.setMsg(messageKeySet)}

/*
 * 外部化メッセージまたはnullを取得します。指定されたキーに対するメッセージが
 * 見つからない場合はデフォルトメッセージの代わりにnullを返します。
 */
${#messages.msgOrNull('msgKey')}
${#messages.msgOrNull('msgKey', param1)}
${#messages.msgOrNull('msgKey', param1, param2)}
${#messages.msgOrNull('msgKey', param1, param2, param3)}
${#messages.msgOrNullWithParams('msgKey', new Object[] {param1, param2, param3, param4})}
${#messages.arrayMsgOrNull(messageKeyArray)}
${#messages.listMsgOrNull(messageKeyList)}
${#messages.setMsgOrNull(messageKeySet)}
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

### URI/URL

org.thymeleaf.expression.Uris  
https://www.thymeleaf.org/apidocs/thymeleaf/2.1.6.RELEASE/org/thymeleaf/expression/Uris.html  

```HTML
/*
 * URI/URLパスとしてエスケープ/アンエスケープします
 */
${#uris.escapePath(uri)}
${#uris.escapePath(uri, encoding)}
${#uris.unescapePath(uri)}
${#uris.unescapePath(uri, encoding)}

/*
 * URI/URLパスセグメント（'/'シンボルの間）としてエスケープ/アンエスケープします
 */
${#uris.escapePathSegment(uri)}
${#uris.escapePathSegment(uri, encoding)}
${#uris.unescapePathSegment(uri)}
${#uris.unescapePathSegment(uri, encoding)}

/*
 * フラグメント識別子（#frag）としてエスケープ/アンエスケープします
 */
${#uris.escapeFragmentId(uri)}
${#uris.escapeFragmentId(uri, encoding)}
${#uris.unescapeFragmentId(uri)}
${#uris.unescapeFragmentId(uri, encoding)}

/*
 * クエリパラメーター（?var=value）としてエスケープ/アンエスケープします
 */
${#uris.escapeQueryParam(uri)}
${#uris.escapeQueryParam(uri, encoding)}
${#uris.unescapeQueryParam(uri)}
${#uris.unescapeQueryParam(uri, encoding)}
```

### URL指定

```HTML
<!-- クエリパラメータを設定する
	パスにクエリパラメータを設定するには、パスの末尾に丸括弧（() ）で括ったキーバリューの組み合わせを記述する
	複数指定する場合は、カンマ区切りで列挙する
	URL エンコーディングは自動的に行われる	
-->
[[@{/foo/bar(hoge='HOGE', paramValue=${paramValue})}]] = /thymeleaf/foo/bar?hoge=HOGE&paramValue=PARAM%20VALUE

<!-- パスに変数を埋め込む -->
[[@{/foo/{pathValue}/bar(pathValue=123)}]]

<!-- パス指定 
・クッキーが利用できない場合、またはまだ利用できるかどうか分からない場合は";jsessionid=..."を
  相対URLの最後につけてセッションをキープできるようにすることがあります。
  これはURLリライティングと呼ばれていますが、Thymeleafでは全てのURLに対して
  サーブレットAPIのresponse.encodeURL(...)のメカニズムを使用して独自リライトフィルターをプラグインできます。

・th:href属性を使用する場合は（任意ですが）静的なhref属性をテンプレートに同時に指定することができます。
  そうすることでプロトタイプ用途などで直接テンプレートをブラウザで開いた場合でもリンクを有効にすることができます
-->
<div>
    <!-- 'http://localhost:8080/gtvg/order/details?orderId=3' -->
    <a href="details.html" th:href="@{http://localhost:8080/gtvg/order/details(orderId=${o.id})}">view</a>

    <!-- '/gtvg/order/details?orderId=3' -->
    <a href="details.html" th:href="@{/order/details(orderId=${o.id})}">view</a>

    <!-- '/gtvg/order/3/details' -->
    <a href="details.html" th:href="@{/order/{orderId}/details(orderId=${o.id})}">view</a>
</div>

<!-- コンテキストパス：'http://localhost:8080/Service' -->
<ol>
  <li><a href="product/list.html" th:href="@{/product/list}">Product List</a></li>
  <li><a href="order/list.html" th:href="@{/order/list}">Order List</a></li>
  <li><a href="subscribe.html" th:href="@{/subscribe}">Subscribe to our Newsletter</a></li>
  <li><a href="userprofile.html" th:href="@{/userprofile}">See User Profile</a></li>
</ol>

<!-- サーバールート相対URL 'http://localhost:8080' -->
<a th:href="@{~/path/to/something}">view</a>

<!-- プロトコル相対URL -->
<a th:href="//外部URL">

```

### 型変換  

org.thymeleaf.expression.Conversions  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/org/thymeleaf/expression/Conversions.html  

```HTML
/*
 * 'object'値を指定されたクラスへ変換します。
 */
${#conversions.convert(object, 'java.util.TimeZone')}
${#conversions.convert(object, targetClass)}
```

### 日付

java.util.Date オブジェクトに対するユーティリティーメソッド群  

org.thymeleaf.expression.Dates  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/index.html?org/thymeleaf/expression/Dates.html  

```HTML
/*
 * 標準ロケールフォーマットで日付をフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#dates.format(date)}
${#dates.arrayFormat(datesArray)}
${#dates.listFormat(datesList)}
${#dates.setFormat(datesSet)}

/*
 * ISO8601フォーマットで日付をフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#dates.formatISO(date)}
${#dates.arrayFormatISO(datesArray)}
${#dates.listFormatISO(datesList)}
${#dates.setFormatISO(datesSet)}

/*
 * 指定されたパターンで日付をフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#dates.format(date, 'dd/MMM/yyyy HH:mm')}
${#dates.arrayFormat(datesArray, 'dd/MMM/yyyy HH:mm')}
${#dates.listFormat(datesList, 'dd/MMM/yyyy HH:mm')}
${#dates.setFormat(datesSet, 'dd/MMM/yyyy HH:mm')}

/*
 * 日付のプロパティーを取得します
 * 配列・リスト・セットにも対応しています
 */
${#dates.day(date)}                    // also arrayDay(...), listDay(...), etc.
${#dates.month(date)}                  // also arrayMonth(...), listMonth(...), etc.
${#dates.monthName(date)}              // also arrayMonthName(...), listMonthName(...), etc.
${#dates.monthNameShort(date)}         // also arrayMonthNameShort(...), listMonthNameShort(...), etc.
${#dates.year(date)}                   // also arrayYear(...), listYear(...), etc.
${#dates.dayOfWeek(date)}              // also arrayDayOfWeek(...), listDayOfWeek(...), etc.
${#dates.dayOfWeekName(date)}          // also arrayDayOfWeekName(...), listDayOfWeekName(...), etc.
${#dates.dayOfWeekNameShort(date)}     // also arrayDayOfWeekNameShort(...), listDayOfWeekNameShort(...), etc.
${#dates.hour(date)}                   // also arrayHour(...), listHour(...), etc.
${#dates.minute(date)}                 // also arrayMinute(...), listMinute(...), etc.
${#dates.second(date)}                 // also arraySecond(...), listSecond(...), etc.
${#dates.millisecond(date)}            // also arrayMillisecond(...), listMillisecond(...), etc.

/*
 * コンポーネントを指定して日付オブジェクト（java.util.Date）を作成します
 */
${#dates.create(year,month,day)}
${#dates.create(year,month,day,hour,minute)}
${#dates.create(year,month,day,hour,minute,second)}
${#dates.create(year,month,day,hour,minute,second,millisecond)}

/*
 * 現在日時の日付オブジェクト（java.util.Date）を作成します
 */
${#dates.createNow()}
${#dates.createNowForTimeZone()}

/*
 * 現在日の日付のオブジェクト（java.util.Date）を作成します
 * （時間は00:00に設定されます）
 */
${#dates.createToday()}
${#dates.createTodayForTimeZone()}
```

### カレンダー

java.util.Calendar オブジェクトに対するユーティリティーメソッド群  

org.thymeleaf.expression.Calendars  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/index.html?org/thymeleaf/expression/Calendars.html  

```HTML
/*
 * 標準ロケールフォーマットでカレンダーをフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#calendars.format(cal)}
${#calendars.arrayFormat(calArray)}
${#calendars.listFormat(calList)}
${#calendars.setFormat(calSet)}

/*
 * ISO8601フォーマットでカレンダーをフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#calendars.formatISO(cal)}
${#calendars.arrayFormatISO(calArray)}
${#calendars.listFormatISO(calList)}
${#calendars.setFormatISO(calSet)}

/*
 * 指定されたパターンでカレンダーをフォーマットします
 * 配列・リスト・セットにも対応しています
 */
${#calendars.format(cal, 'dd/MMM/yyyy HH:mm')}
${#calendars.arrayFormat(calArray, 'dd/MMM/yyyy HH:mm')}
${#calendars.listFormat(calList, 'dd/MMM/yyyy HH:mm')}
${#calendars.setFormat(calSet, 'dd/MMM/yyyy HH:mm')}

/*
 * カレンダーのプロパティーを取得します
 * 配列・リスト・セットにも対応しています
 */
${#calendars.day(date)}                // also arrayDay(...), listDay(...), etc.
${#calendars.month(date)}              // also arrayMonth(...), listMonth(...), etc.
${#calendars.monthName(date)}          // also arrayMonthName(...), listMonthName(...), etc.
${#calendars.monthNameShort(date)}     // also arrayMonthNameShort(...), listMonthNameShort(...), etc.
${#calendars.year(date)}               // also arrayYear(...), listYear(...), etc.
${#calendars.dayOfWeek(date)}          // also arrayDayOfWeek(...), listDayOfWeek(...), etc.
${#calendars.dayOfWeekName(date)}      // also arrayDayOfWeekName(...), listDayOfWeekName(...), etc.
${#calendars.dayOfWeekNameShort(date)} // also arrayDayOfWeekNameShort(...), listDayOfWeekNameShort(...), etc.
${#calendars.hour(date)}               // also arrayHour(...), listHour(...), etc.
${#calendars.minute(date)}             // also arrayMinute(...), listMinute(...), etc.
${#calendars.second(date)}             // also arraySecond(...), listSecond(...), etc.
${#calendars.millisecond(date)}        // also arrayMillisecond(...), listMillisecond(...), etc.

/*
 * コンポーネントを指定してカレンダーオブジェクト（java.util.Calendar）を作成します
 */
${#calendars.create(year,month,day)}
${#calendars.create(year,month,day,hour,minute)}
${#calendars.create(year,month,day,hour,minute,second)}
${#calendars.create(year,month,day,hour,minute,second,millisecond)}
${#calendars.createForTimeZone(year,month,day,timeZone)}
${#calendars.createForTimeZone(year,month,day,hour,minute,timeZone)}
${#calendars.createForTimeZone(year,month,day,hour,minute,second,timeZone)}
${#calendars.createForTimeZone(year,month,day,hour,minute,second,millisecond,timeZone)}

/*
 * 現在日時のカレンダーオブジェクト（java.util.Calendar）を作成します
 */
${#calendars.createNow()}
${#calendars.createNowForTimeZone()}

/*
 * 現在日のカレンダーのオブジェクト（java.util.Calendar）を作成します
 * （時間は00:00に設定されます）
 */
${#calendars.createToday()}
${#calendars.createTodayForTimeZone()}
```

### 数値

org.thymeleaf.expression.Numbers  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/index.html?org/thymeleaf/expression/Numbers.html  

```HTML
/*
 * ==========================
 * 整数値のフォーマット
 * ==========================
 */

/*
 * 整数の最小桁数を設定します。
 * 配列・リスト・セットにも対応しています
 */
${#numbers.formatInteger(num,3)}
${#numbers.arrayFormatInteger(numArray,3)}
${#numbers.listFormatInteger(numList,3)}
${#numbers.setFormatInteger(numSet,3)}


/*
 * 整数の最小桁数と千の位の区切り文字を設定します：
 * 'POINT'、'COMMA'、'WHITESPACE'、'NONE'または'DEFAULT'（ロケールに依存）。
 * 配列・リスト・セットにも対応しています
 */
${#numbers.formatInteger(num,3,'POINT')}
${#numbers.arrayFormatInteger(numArray,3,'POINT')}
${#numbers.listFormatInteger(numList,3,'POINT')}
${#numbers.setFormatInteger(numSet,3,'POINT')}


/*
 * ==========================
 * 小数値のフォーマット
 * ==========================
 */

/*
 * 整数部の最小桁数と、小数部の桁数（固定）を設定します。
 * 配列・リスト・セットにも対応しています
 */
${#numbers.formatDecimal(num,3,2)}
${#numbers.arrayFormatDecimal(numArray,3,2)}
${#numbers.listFormatDecimal(numList,3,2)}
${#numbers.setFormatDecimal(numSet,3,2)}

/*
 * 整数部の最小桁数と、小数部の桁数（固定）、小数点の文字を設定します。
 * 配列・リスト・セットにも対応しています
 */
${#numbers.formatDecimal(num,3,2,'COMMA')}
${#numbers.arrayFormatDecimal(numArray,3,2,'COMMA')}
${#numbers.listFormatDecimal(numList,3,2,'COMMA')}
${#numbers.setFormatDecimal(numSet,3,2,'COMMA')}

/*
 * 整数部の最小桁数と、小数部の桁数（固定）、小数点の文字、千の位の区切り文字を設定します。
 * 配列・リスト・セットにも対応しています
 */
${#numbers.formatDecimal(num,3,'POINT',2,'COMMA')}
${#numbers.arrayFormatDecimal(numArray,3,'POINT',2,'COMMA')}
${#numbers.listFormatDecimal(numList,3,'POINT',2,'COMMA')}
${#numbers.setFormatDecimal(numSet,3,'POINT',2,'COMMA')}


/*
 * =====================
 * 通貨のフォーマット
 * =====================
 */

${#numbers.formatCurrency(num)}
${#numbers.arrayFormatCurrency(numArray)}
${#numbers.listFormatCurrency(numList)}
${#numbers.setFormatCurrency(numSet)}


/*
 * ======================
 * パーセントのフォーマット
 * ======================
 */

${#numbers.formatPercent(num)}
${#numbers.arrayFormatPercent(numArray)}
${#numbers.listFormatPercent(numList)}
${#numbers.setFormatPercent(numSet)}

/*
 * 整数部の最小桁数と、小数部の桁数（固定）を設定します。
 */
${#numbers.formatPercent(num, 3, 2)}
${#numbers.arrayFormatPercent(numArray, 3, 2)}
${#numbers.listFormatPercent(numList, 3, 2)}
${#numbers.setFormatPercent(numSet, 3, 2)}


/*
 * ===============
 * ユーティリティーメソッド
 * ===============
 */

/*
 * xからyまでの整数のシーケンス（配列）を作成します
 */
${#numbers.sequence(from,to)}
${#numbers.sequence(from,to,step)}
```

### 文字列

org.thymeleaf.expression.Strings  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/index.html?org/thymeleaf/expression/Strings.html  

```HTML
/*
 * null安全なtoString()
 */
${#strings.toString(obj)}                           // also array*, list* and set*

/*
 * 文字列が空（またはnull）かどうかをチェックします。チェック前にtrim()処理をします。
 * 配列・リスト・セットにも対応しています
 */
${#strings.isEmpty(name)}
${#strings.arrayIsEmpty(nameArr)}
${#strings.listIsEmpty(nameList)}
${#strings.setIsEmpty(nameSet)}

/*
 * 'isEmpty()'を実行してfalseの場合はその文字列を返し
 * trueの場合は指定されたデフォルト文字列を返します
 * 配列・リスト・セットにも対応しています
 */
${#strings.defaultString(text,default)}
${#strings.arrayDefaultString(textArr,default)}
${#strings.listDefaultString(textList,default)}
${#strings.setDefaultString(textSet,default)}

/*
 * 文字列にフラグメントが含まれているかどうかをチェックします
 * 配列・リスト・セットにも対応しています
 */
${#strings.contains(name,'ez')}                     // also array*, list* and set*
${#strings.containsIgnoreCase(name,'ez')}           // also array*, list* and set*

/*
 * 文字列が指定されたフラグメントで始まっているかどうかまたは
 * 終わっているかどうかをチェックします
 * 配列・リスト・セットにも対応しています
 */
${#strings.startsWith(name,'Don')}                  // also array*, list* and set*
${#strings.endsWith(name,endingFragment)}           // also array*, list* and set*

/*
 * 部分文字列関連の処理
 * 配列・リスト・セットにも対応しています
 */
${#strings.indexOf(name,frag)}                      // also array*, list* and set*
${#strings.substring(name,3,5)}                     // also array*, list* and set*
${#strings.substringAfter(name,prefix)}             // also array*, list* and set*
${#strings.substringBefore(name,suffix)}            // also array*, list* and set*
${#strings.replace(name,'las','ler')}               // also array*, list* and set*

/*
 * 先頭への追加と末尾への追加
 * 配列・リスト・セットにも対応しています
 */
${#strings.prepend(str,prefix)}                     // also array*, list* and set*
${#strings.append(str,suffix)}                      // also array*, list* and set*

/*
 * 大文字小文字変換
 * 配列・リスト・セットにも対応しています
 */
${#strings.toUpperCase(name)}                       // also array*, list* and set*
${#strings.toLowerCase(name)}                       // also array*, list* and set*

/*
 * 分割と結合
 */
${#strings.arrayJoin(namesArray,',')}
${#strings.listJoin(namesList,',')}
${#strings.setJoin(namesSet,',')}
${#strings.arraySplit(namesStr,',')}                // returns String[]
${#strings.listSplit(namesStr,',')}                 // returns List<String>
${#strings.setSplit(namesStr,',')}                  // returns Set<String>

/*
 * トリム
 * 配列・リスト・セットにも対応しています
 */
${#strings.trim(str)}                               // also array*, list* and set*

/*
 * 長さの計算
 * 配列・リスト・セットにも対応しています
 */
${#strings.length(str)}                             // also array*, list* and set*

/*
 * 与えられたテキストが最大サイズnになるよう省略処理をします。
 * もしテキストがそれよりも大きい場合は、切り取られて最後に"..."がつきます。
 * 配列・リスト・セットにも対応しています
 */
${#strings.abbreviate(str,10)}                      // also array*, list* and set*

/*
 * 最初の文字を大文字に変換（とその逆）
 */
${#strings.capitalize(str)}                         // also array*, list* and set*
${#strings.unCapitalize(str)}                       // also array*, list* and set*

/*
 * 単語の最初の文字を大文字に変換
 */
${#strings.capitalizeWords(str)}                    // also array*, list* and set*
${#strings.capitalizeWords(str,delimiters)}         // also array*, list* and set*

/*
 * 文字列のエスケープ
 */
${#strings.escapeXml(str)}                          // also array*, list* and set*
${#strings.escapeJava(str)}                         // also array*, list* and set*
${#strings.escapeJavaScript(str)}                   // also array*, list* and set*
${#strings.unescapeJava(str)}                       // also array*, list* and set*
${#strings.unescapeJavaScript(str)}                 // also array*, list* and set*

/*
 * null安全な比較と連結
 */
${#strings.equals(first, second)}
${#strings.equalsIgnoreCase(first, second)}
${#strings.concat(values...)}
${#strings.concatReplaceNulls(nullValue, values...)}

/*
 * random
 */
${#strings.randomAlphanumeric(count)}
```

### テキスト（非エスケープ）

HTMLタグを適用したい場合  
```HTML
返還前：<p th:utext="#{home.welcome}">Welcome to our grocery store!</p>
変換後：<p>Welcome to our <b>fantastic</b> grocery store!</p>
```

### オブジェクト

org.thymeleaf.expression.Objects  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/org/thymeleaf/expression/Objects.html  

```HTML
/*
 * nullでなければobjを、nullの場合は指定されたデフォルト値を返します
 * 配列・リスト・セットにも対応しています
 */
${#objects.nullSafe(obj,default)}
${#objects.arrayNullSafe(objArray,default)}
${#objects.listNullSafe(objList,default)}
${#objects.setNullSafe(objSet,default)}

<!-- アイテム メンバ参照（アスタリスク構文） -->
<div th:object="${session.user}">
    <p>Name: <span th:text="*{firstName}">Sebastian</span>.</p>
    <p>Surname: <span th:text="*{lastName}">Pepper</span>.</p>
    <p>Nationality: <span th:text="*{nationality}">Saturn</span>.</p>
</div>
```

### 真偽値

org.thymeleaf.expression.Bools  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/org/thymeleaf/expression/Bools.html  

```HTML
/*
 * th:ifタグと同じように条件を評価します（条件の評価の章を後で参照してください）。
 * 配列・リスト・セットにも対応しています
 */
${#bools.isTrue(obj)}
${#bools.arrayIsTrue(objArray)}
${#bools.listIsTrue(objList)}
${#bools.setIsTrue(objSet)}

/*
 * 否定の評価
 * 配列・リスト・セットにも対応しています
 */
${#bools.isFalse(cond)}
${#bools.arrayIsFalse(condArray)}
${#bools.listIsFalse(condList)}
${#bools.setIsFalse(condSet)}

/*
 * 評価してAND演算子を適用
 * 配列・リスト・セットをパラメーターとして受け取ります
 */
${#bools.arrayAnd(condArray)}
${#bools.listAnd(condList)}
${#bools.setAnd(condSet)}

/*
 * 評価してOR演算子を適用
 * 配列・リスト・セットをパラメーターとして受け取ります
 */
${#bools.arrayOr(condArray)}
${#bools.listOr(condList)}
${#bools.setOr(condSet)}
```

### 配列

org.thymeleaf.expression.Arrays  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.1.RELEASE/index.html?org/thymeleaf/expression/Arrays.html  

```HTML
/*
 * コンポーネントクラスを推測して配列に変換します。
 * 結果の配列が空もしくは、対象オブジェクトに複数のクラスが含まれる場合Object[]を返します。
 */
${#arrays.toArray(object)}

/*
 * コンポーネントクラスを指定して配列に変換
 */
${#arrays.toStringArray(object)}
${#arrays.toIntegerArray(object)}
${#arrays.toLongArray(object)}
${#arrays.toDoubleArray(object)}
${#arrays.toFloatArray(object)}
${#arrays.toBooleanArray(object)}

/*
 * 長さを計算
 */
${#arrays.length(array)}

/*
 * 配列が空かどうかをチェック
 */
${#arrays.isEmpty(array)}

/*
 * 1つまたは複数の要素が配列に含まれているかどうかをチェック
 */
${#arrays.contains(array, element)}
${#arrays.containsAll(array, elements)}
```

### コレクション：リスト

org.thymeleaf.expression.Lists  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/index.html?org/thymeleaf/expression/Lists.html  

```HTML
/*
 * リストに変換
 */
${#lists.toList(object)}

/*
 * サイズを計算
 */
${#lists.size(list)}

/*
 * リストが空かどうかをチェック
 */
${#lists.isEmpty(list)}

/*
 * 1つまたは複数の要素がリストに含まれているかどうかをチェック
 */
${#lists.contains(list, element)}
${#lists.containsAll(list, elements)}

/*
 * 与えられたリストのコピーをソート。リストのメンバーがcomparableを実装しているか
 * またはcomparatorが指定されている必要があります。
 */
${#lists.sort(list)}
${#lists.sort(list, comparator)}
```

### コレクション：セット

重複しない順不同なコレクション？  

org.thymeleaf.expression.Sets  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.1.RELEASE/index.html?org/thymeleaf/expression/Sets.html  

```HTML
/*
 * セットに変換
 */
${#sets.toSet(object)}

/*
 * サイズを計算
 */
${#sets.size(set)}

/*
 * セットが空かどうかをチェック
 */
${#sets.isEmpty(set)}

/*
 * 1つまたは複数の要素がセットに含まれているかどうかをチェック
 */
${#sets.contains(set, element)}
${#sets.containsAll(set, elements)}
```

### コレクション：マップ

org.thymeleaf.expression.Maps  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/index.html?org/thymeleaf/expression/Maps.html  

```HTML
/*
 * サイズを計算
 */
${#maps.size(map)}

/*
 * マップが空かどうかをチェック
 */
${#maps.isEmpty(map)}

/*
 * キーや値がマップに含まれているかどうかをチェック
 */
${#maps.containsKey(map, key)}
${#maps.containsAllKeys(map, keys)}
${#maps.containsValue(map, value)}
${#maps.containsAllValues(map, value)}
```

### コレクション：合計・平均値 計算

配列やコレクションに対して、合計・平均の計算などを行う  

org.thymeleaf.expression.Aggregates  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/org/thymeleaf/expression/Aggregates.html  

```HTML
/*
 * 合計値を計算。配列またはコレクションが空の場合はnullを返します
 */
${#aggregates.sum(array)}
${#aggregates.sum(collection)}

/*
 * 平均を計算。配列またはコレクションが空の場合はnullを返します
 */
${#aggregates.avg(array)}
${#aggregates.avg(collection)}
```

### ループ処理内での id属性定義

ループ処理でタグのid属性の連番を指定する場合などに使用する  

org.thymeleaf.expression.Ids  
https://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.RELEASE/org/thymeleaf/expression/Ids.html  

```HTML
/*
 * 通常は th:id属性に使用されます。
 * id属性値にカウンターの値を加えるので、繰り返し処理の中でもユニークな値を持つことができます。
 */
${#ids.seq('someId')}

/*
 * 通常は<label>タグの中のth:for属性に使用されます。
 * #ids.seq(...)関数で生成されたidをラベルから参照することができます。
 *
 * <label>が#ids.seq(...)関数を持った要素の前にあるか後ろにあるかによって、
 * "next"（ラベルが"seq"の前の場合）または"prev"（ラベルが"seq"の後の場合）関数を呼び出します。
 */
${#ids.next('someId')}
${#ids.prev('someId')}
```
