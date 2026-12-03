### Maven

अपने प्रोजेक्ट की POM में Repsy रिपॉज़िटरी जोड़ें:

```xml
<repositories>
    <repository>
        <id>repsy</id>
        <name>FastComments Maven Repository on Repsy</name>
        <url>https://repo.repsy.io/mvn/winrid/fastcomments</url>
    </repository>
</repositories>
```

फिर अपनी आवश्यक डिपेंडेंसीज़ जोड़ें:

```xml
<dependencies>
    <!-- API Client -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>client</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- Core Library (SSO शामिल है) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>core</artifactId>
        <version>4.0.0</version>
    </dependency>
    
    <!-- PubSub Library (लाइव इवेंट्स के लिए) -->
    <dependency>
        <groupId>com.fastcomments</groupId>
        <artifactId>pubsub</artifactId>
        <version>4.0.0</version>
    </dependency>
</dependencies>
```

### Gradle

अपनी build.gradle फ़ाइल में Repsy रिपॉज़िटरी जोड़ें:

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
    
    // Core Library (SSO शामिल है)
    implementation "com.fastcomments:core:4.0.0"
    
    // PubSub Library (लाइव इवेंट्स के लिए)
    implementation "com.fastcomments:pubsub:4.0.0"
}
```

### लाइब्रेरी की सामग्री

इस लाइब्रेरी में तीन मॉड्यूल हैं। जनरेट किया गया API क्लाइंट, कोर Java लाइब्रेरी जिसमें API के साथ काम करना आसान बनाने के लिए हाथ से लिखे गए यूटिलिटीज़ हैं, और `pubsub` मॉड्यूल जो चेंज फ़ीड की सदस्यता लेने के लिए एक लाइब्रेरी है।

- [API Client Library दस्तावेज़](https://github.com/FastComments/fastcomments-java/blob/main/client/README.md)
- [Core Library दस्तावेज़, SSO उदाहरणों सहित](https://github.com/FastComments/fastcomments-java/blob/main/core/README.md)
- [PubSub Library दस्तावेज़](https://github.com/FastComments/fastcomments-java/blob/main/pubsub/README.md)

### Public बनाम Secured APIs

API क्लाइंट में तीन क्लास हैं: `DefaultApi`, `PublicApi`, और `ModerationApi`। `DefaultApi` में वे मेथड हैं जिनके लिए आपकी API कुंजी आवश्यक है, और `PublicApi` में वे मेथड हैं जिन्हें बिना प्रमाणीकरण के सीधे ब्राउज़र/मोबाइल डिवाइस/आदि से कॉल किया जा सकता है।

`ModerationApi` लाइव और तेज़ मॉडरेशन APIs का एक व्यापक सूट प्रदान करता है। हर `ModerationApi` मेथड एक `sso` पैरामीटर स्वीकार करता है और SSO या FastComments.com सेशन कुकी के माध्यम से प्रमाणित हो सकता है।