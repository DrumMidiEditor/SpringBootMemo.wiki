参考URL  
https://qiita.com/opengl-8080/items/05d9490d6f0544e2351a  
https://spring.pleiades.io/spring-data/jpa/docs/current/reference/html/  
https://spring.pleiades.io/guides/gs/relational-data-access/  

# JPA

build.gradle   
```gradle
dependencies {
-   compile 'org.springframework.boot:spring-boot-starter-jdbc'
+   compile 'org.springframework.boot:spring-boot-starter-data-jpa'
    compile 'org.hsqldb:hsqldb'
}
```
