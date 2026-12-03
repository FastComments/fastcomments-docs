### Maven

Dodajte Repsy repozitorij u POM datoteku vašeg projekta:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Zatim dodajte potrebne ovisnosti:

```xml
<dependencies>
    <!-- API klijent -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core biblioteka (uključuje SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub biblioteka (za događaje uživo) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Dodajte Repsy repozitorij u vašu build.gradle datoteku:

```groovy
repositories {
    mavenCentral()
    maven {
        url "https://repo.repsy.io/mvn/winrid/fastcomments"
    }
}

dependencies {
    // API klijent
    implementation "com.fastcomments:client:4.0.0"
    
    // Core biblioteka (uključuje SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub biblioteka (za događaje uživo)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Sadržaj biblioteke

Ova biblioteka sadrži tri modula: generirani API klijent, core Java biblioteku koja sadrži ručno pisane uslužne programe
koji olakšavaju rad s API-jem, te `pubsub` modul koji je biblioteka za pretplatu na feedove promjena.

- [Dokumentacija API klijent biblioteke](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Dokumentacija Core biblioteke, uključujući SSO primjere](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Dokumentacija PubSub biblioteke](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### Javni naspram osiguranih API-ja

Za API klijent postoje tri klase: `DefaultApi`, `PublicApi` i `ModerationApi`. `DefaultApi` sadrži metode koje zahtijevaju vaš API ključ, a `PublicApi` sadrži metode
koje se mogu pozivati izravno iz preglednika/mobilnog uređaja/i slično bez autentifikacije.

`ModerationApi` pruža opsežan skup API-ja za moderiranje uživo i brzo moderiranje. Svaka metoda `ModerationApi` prihvaća `sso` parametar i može se autentificirati putem SSO-a ili FastComments.com kolačića sesije.