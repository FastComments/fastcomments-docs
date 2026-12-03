### Maven

Προσθέστε το repository Repsy στο POM του project σας:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

Στη συνέχεια προσθέστε τις dependencies που χρειάζεστε:

```xml
<dependencies>
    <!-- API Client -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core Library (περιλαμβάνει SSO) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub Library (για live events) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

Προσθέστε το repository Repsy στο αρχείο build.gradle σας:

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
    
    // Core Library (περιλαμβάνει SSO)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub Library (για live events)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### Περιεχόμενα της Βιβλιοθήκης

Αυτή η βιβλιοθήκη περιέχει τρία modules. Τον generated API client, τη βασική βιβλιοθήκη Java που περιέχει utilities γραμμένα στο χέρι
για να διευκολύνεται η εργασία με το API, και το module `pubsub` που είναι μια βιβλιοθήκη για εγγραφή σε change feeds.

- [Τεκμηρίωση Βιβλιοθήκης API Client](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Τεκμηρίωση Core Library, Συμπεριλαμβανομένων Παραδειγμάτων SSO](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [Τεκμηρίωση Βιβλιοθήκης PubSub](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### Δημόσια vs Ασφαλισμένα APIs

Για τον API client, υπάρχουν τρεις κλάσεις, `DefaultApi`, `PublicApi` και `ModerationApi`. Η `DefaultApi` περιέχει μεθόδους που απαιτούν το API key σας, ενώ η `PublicApi` περιέχει μεθόδους
που μπορούν να κληθούν απευθείας από browser/κινητή συσκευή/κ.λπ. χωρίς αυθεντικοποίηση.

Η `ModerationApi` παρέχει ένα εκτεταμένο σύνολο live και γρήγορων APIs για moderation. Κάθε μέθοδος της `ModerationApi` δέχεται μια παράμετρο `sso` και μπορεί να αυθεντικοποιηθεί μέσω SSO ή μέσω session cookie του FastComments.com.