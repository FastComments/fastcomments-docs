### Maven

Adicione o repositório Repsy ao POM do seu projeto:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Em seguida, adicione as dependências que você precisa:

```xml
<dependencies>
    <!-- API Client -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core Library (inclui SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub Library (para eventos ao vivo) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Adicione o repositório Repsy ao seu arquivo build.gradle:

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
    
    // Core Library (inclui SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub Library (para eventos ao vivo)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Conteúdo da Biblioteca

Esta biblioteca contém três módulos: o cliente de API gerado, a biblioteca Java core que contém utilitários escritos à mão
para facilitar o trabalho com a API, e o módulo `pubsub`, que é uma biblioteca para assinar feeds de alterações.

- [Documentação da Biblioteca de API Client](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Documentação da Biblioteca Core, Incluindo Exemplos de SSO](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Documentação da Biblioteca PubSub](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### APIs Públicas vs Protegidas

Para o cliente de API, existem três classes: `DefaultApi`, `PublicApi` e `ModerationApi`. A `DefaultApi` contém métodos que exigem sua chave de API, e a `PublicApi` contém métodos
que podem ser chamados diretamente de um navegador/dispositivo móvel/etc sem autenticação.

A `ModerationApi` fornece um conjunto extenso de APIs de moderação rápidas e ao vivo. Todo método da `ModerationApi` aceita um parâmetro `sso` e pode autenticar via SSO ou um cookie de sessão do FastComments.com.