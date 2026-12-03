### Maven

Додајте Repsy репозиторијум у POM вашег пројекта:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Затим додајте потребне зависности:

```xml
<dependencies>
    <!-- API Client -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core Library (укључује SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub Library (за догађаје у реалном времену) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Додајте Repsy репозиторијум у вашу build.gradle датотеку:

```groovy
repositories {
    mavenCentral()
    maven {
        url "https://repo.repsy.io/mvn/winrid/fastcomments"
    }
}

dependencies {
    // API Client
    implementation "com.fastcomments:client:4.0.0"
    
    // Core Library (укључује SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub Library (за догађаје у реалном времену)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Садржај библиотеке

Ова библиотека садржи три модула: генерисани API клијент, основну Java библиотеку која садржи ручно писане услужне функције
за лакши рад са API-јем, и `pubsub` модул који је библиотека за претплату на фидове промена.

- [Документација API клијент библиотеке](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Документација основне библиотеке, укључујући SSO примере](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Документација PubSub библиотеке](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### Јавни наспрам заштићених API-ја

За API клијент постоје три класе: `DefaultApi`, `PublicApi` и `ModerationApi`. `DefaultApi` садржи методе које захтевају ваш API кључ, а `PublicApi` садржи методе
које се могу позивати директно из прегледача/мобилног уређаја/итд. без аутентификације.

`ModerationApi` пружа опсежан скуп API-ја за брзу модерацију у реалном времену. Сваки метод `ModerationApi` прихвата `sso` параметар и може се аутентификовати путем SSO-а или FastComments.com колачића сесије.