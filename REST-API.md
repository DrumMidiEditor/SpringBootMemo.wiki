## GETクエリーでの JSON データ取得  

参考URL  
https://spring.pleiades.io/guides/gs/rest-service/  
https://spring.pleiades.io/guides/gs/consuming-rest/

```Java
@RestController
public class GreetingController 
{
	@GetMapping("/greeting")
	public Greeting greeting( @RequestParam( value = "name", defaultValue = "World" ) String name ) 
        {
		return new Greeting( String.format( "Hello %s", name ) );
	}
}
```

リクエスト：http://localhost:8080/greeting?name=User  

@RequestParam でクエリーのパラメータを引数にバインドしている。  
戻り値の Beanクラスは RestTemplate(jackson)が、自動的に JSON データに変換してくれる。  

Beanの設定（上記のクラスとは別）  
```Java
@JsonIgnoreProperties(ignoreUnknown = true)
public class Quote {

  private String type;
  private Value value;

  public Quote() {
  }

  public String getType() {
    return type;
  }

  public void setType(String type) {
    this.type = type;
  }

  public Value getValue() {
    return value;
  }

  public void setValue(Value value) {
    this.value = value;
  }

  @Override
  public String toString() {
    return "Quote{" +
        "type='" + type + '\'' +
        ", value=" + value +
        '}';
  }
}
```

JSON ドキュメントの変数名とキーが一致させる必要がある。  
一致しない場合は、@JsonProperty アノテーションを使用して キーの関連付けを指定できる。  

```JAVA
// 愚痴：  
// Javaのカプセル化、getter/setter の考え方嫌いだな  
// パッケージ化する際に保護目的に作るのはわかるが  
// 同じチーム内で開発する際に、そこまで厳密に保護する理由がわからない。  
// 小規模でしか開発してこなかったからそう思うんかね。  
// あと、Javaだと get/set わざわざ分けないといけないし、見栄えが悪すぎてすごく嫌だ。  
```


```Java
@SpringBootApplication
public class ConsumingRestApplication {

	private static final Logger log = LoggerFactory.getLogger(ConsumingRestApplication.class);

	public static void main(String[] args) {
		SpringApplication.run(ConsumingRestApplication.class, args);
	}

	// コンストラクタインジェクション
	@Bean
	public RestTemplate restTemplate(RestTemplateBuilder builder) {
		return builder.build();
	}

	@Bean
	public CommandLineRunner run(RestTemplate restTemplate) throws Exception {
		return args -> {
			Quote quote = restTemplate.getForObject( "http://localhost/api", Quote.class );
			log.info(quote.toString());
		};
	}
}
```

コンストラクタインジェクションが曖昧なので調べる


