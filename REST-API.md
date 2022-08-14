https://spring.pleiades.io/guides/gs/rest-service/

GETクエリーでの JSON データ取得  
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
戻り値の Beanクラスは 自動的に JSON データに変換してくれる。  
