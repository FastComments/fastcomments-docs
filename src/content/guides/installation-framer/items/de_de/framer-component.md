Der einfachste Weg, FastComments zu Framer hinzuzufügen, ist die FastComments-Code-Komponente. Sie erfordert keinen Code und passt ihre Größe automatisch an den Kommentar-Thread an, sodass keine festen Höhen verwaltet werden müssen.

1. Öffne [FastComments im Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) und füge es zu deinem Projekt hinzu.
2. Ziehe die Komponente auf eine Seite. Damit jeder Blogbeitrag oder anderes CMS-Element seinen eigenen Thread erhält, ziehe sie stattdessen auf die CMS-Sammlungsseiten-Vorlage.
3. Wähle bei ausgewählter Komponente die **Tenant ID** im Eigenschaften-Panel auf der rechten Seite. Deine Tenant ID findest du unter [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Füge die Domain deiner Website zu deinem FastComments-Konto hinzu](https://fastcomments.com/auth/my-account/configure-domains), einschließlich deiner `framer.website`- oder `framer.app`-Domain, falls du eine verwendest, und veröffentliche dann deine Website.

<div class="screenshot white-bg">
    <div class="title">FastComments Komponenten-Eigenschaften</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments Komponenten-Eigenschaften" />
</div>

Die Framer-Leinwand zeigt einen Platzhalter für die Komponente. Das Live-Widget läuft in der Vorschau und auf deiner veröffentlichten Website.

Der Quellcode der Komponente ist auf [GitHub](https://github.com/FastComments/fastcomments-framer) verfügbar, falls du ihn lieber manuell in eine neue Code-Datei einfügen möchtest.