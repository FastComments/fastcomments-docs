### Maven

Dodajte Repsy repozitorij v POM vašega projekta:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Nato dodajte odvisnosti, ki jih potrebujete:

```xml
<dependencies>
    <!-- API Client -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core Library (includes SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub Library (for live events) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Dodajte Repsy repozitorij v datoteko build.gradle:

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
    
    // Core Library (includes SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub Library (for live events)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Vsebina knjižnice

Ta knjižnica vsebuje tri module. Generiranega odjemalca API, osnovno Java knjižnico, ki vsebuje ročno napisane pripomočke
za lažje delo z API-jem, ter modul `pubsub`, ki je knjižnica za naročanje na vire sprememb.

- [Dokumentacija odjemalca API](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Dokumentacija osnovne knjižnice, vključno s primeri SSO](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Dokumentacija knjižnice PubSub](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### Javni ali zavarovani API-ji

Za odjemalca API obstajajo trije razredi: `DefaultApi`, `PublicApi` in `ModerationApi`. `DefaultApi` vsebuje metode, ki zahtevajo vaš API ključ, `PublicApi` pa vsebuje metode,
ki jih je mogoče klicati neposredno iz brskalnika/mobilne naprave itd. brez overjanja.

`ModerationApi` ponuja obsežen nabor živih in hitrih API-jev za moderiranje. Vsaka metoda `ModerationApi` sprejme parameter `sso` in se lahko overi prek SSO ali piškotka seje FastComments.com.