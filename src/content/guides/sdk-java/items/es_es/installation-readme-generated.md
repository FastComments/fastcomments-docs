### Maven

Añade el repositorio de Repsy al POM de tu proyecto:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Luego añade las dependencias que necesites:

```xml
<dependencies>
    <!-- Cliente de API -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Librería Core (incluye SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Librería PubSub (para eventos en vivo) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Añade el repositorio de Repsy a tu archivo build.gradle:

```groovy
repositories {
    mavenCentral()
    maven {
        url "https://repo.repsy.io/mvn/winrid/fastcomments"
    }
}

dependencies {
    // Cliente de API
    implementation "com.fastcomments:client:4.0.0"
    
    // Librería Core (incluye SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // Librería PubSub (para eventos en vivo)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Contenido de la Librería

Esta librería contiene tres módulos: el cliente de API generado, la librería Java core que contiene utilidades escritas a mano
para facilitar el trabajo con la API, y el módulo `pubsub`, que es una librería para suscribirse a feeds de cambios.

- [Documentación de la Librería Cliente de API](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Documentación de la Librería Core, Incluyendo Ejemplos de SSO](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Documentación de la Librería PubSub](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### APIs Públicas vs APIs Seguras

Para el cliente de API, hay tres clases: `DefaultApi`, `PublicApi` y `ModerationApi`. La `DefaultApi` contiene métodos que requieren tu clave de API, y la `PublicApi` contiene métodos
que pueden llamarse directamente desde un navegador/dispositivo móvil/etc sin autenticación.

La `ModerationApi` ofrece un amplio conjunto de APIs de moderación en vivo y rápidas. Cada método de `ModerationApi` acepta un parámetro `sso` y puede autenticarse mediante SSO o una cookie de sesión de FastComments.com.