Spring Boot Gradle プラグイン リファレンス ガイド  
https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/#:~:text=The%20Spring%20Boot%20Gradle%20Plugin,6.8%2C%206.9%2C%20or%207.  


# プラグインの適用  

SpringInitializerを使用  

```gradle
plugins {
	id 'org.springframework.boot' version '2.7.2'
	id 'io.spring.dependency-management' version '1.0.11.RELEASE'
	id 'java'
}
```

後から適用する場合

```gradle
// Javaプラグイン
apply plugin: 'java'

// 依存関係管理プラグイン
apply plugin: 'io.spring.dependency-management'
```


# 依存関係管理プラグイン  

'io.spring.dependency-management'が、依存関係のBOMを自動的にインポートするので  
プラグインのバージョン指定を省略できる。  

```gradle
dependencies {
	implementation('org.springframework.boot:spring-boot-starter-web')
	implementation('org.springframework.boot:spring-boot-starter-data-jpa')
}
```

## 各プラグインのバージョンを変更する場合  

バージョン変更すると互換性の問題が発生する可能性があるそうなので  
特別な理由がない限りは、変更しない方がよさそう。  

```gradle
ext['slf4j.version'] = '1.7.20'
```

プロパティ名  
https://docs.spring.io/spring-boot/docs/2.7.2/reference/htmlsingle/#dependency-versions-properties  


## Spring Boot の依存関係管理を分離して使用する  

Spring boot のプラグインをプロジェクトに適用せずに  
依存関係管理プラグインを使用する。  

```gradle
plugins {
	id 'org.springframework.boot' version '2.7.2' apply false
}

apply plugin: 'io.spring.dependency-management'

dependencyManagement {
	imports {
		mavenBom org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES
	}
}
```

または  

```gradle
plugins {
	java
	id("org.springframework.boot") version "2.7.2" apply false
	id("io.spring.dependency-management") version "1.0.12.RELEASE"
}

dependencyManagement {
	imports {
		mavenBom(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES)
	}
}
```

ForEach的に処理  

```gradle
configurations.all {
	resolutionStrategy.eachDependency { DependencyResolveDetails details ->
		if (details.requested.group == 'org.slf4j') {
			details.useVersion '1.7.20'
		}
	}
}
```
