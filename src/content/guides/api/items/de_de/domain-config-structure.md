Ein `DomainConfig`-Objekt repräsentiert die Konfiguration einer Domain für einen Tenant.

Die Struktur des `DomainConfig`-Objekts ist wie folgt:

[inline-code-attrs-start title = 'Domain-Konfigurationsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Eine Domain, keine URL, wie "fastcomments.com" oder "www.example.com". Subdomains können enthalten sein, wenn die Beschränkung auf eine Subdomain gewünscht ist. Maximal 1000 Zeichen. **/
    domain: string
    /** Der Absendername (From-Name), der beim Senden von E-Mails verwendet wird. **/
    emailFromName?: string
    /** Die Absender-E-Mail (From-Email), die beim Senden von E-Mails verwendet wird. Stellen Sie sicher, dass SPF eingerichtet ist, damit mail.fastcomments.com E-Mails als die in diesem Attribut verwendete Domain senden darf. **/
    emailFromEmail?: string
    /** READONLY. Wann das Objekt erstellt wurde. **/
    createdAt: string
    /** Das Logo, das zu dieser Domain gehört. Wird in E-Mails verwendet. HTTPS verwenden. **/
    logoSrc?: string
    /** Ein kleineres Logo, das zu dieser Domain gehört. HTTPS verwenden. **/
    logoSrc100px?: string
    /** Die Abmelde-URL, die in der Fußzeile jeder gesendeten E-Mail verwendet wird. Muss https sein und auf einer Ihrer konfigurierten Domains oder einer Subdomain davon liegen. Unterstützt eine "[userId]"-Variable. SSO-Benutzer werden direkt darauf verlinkt. Andere Benutzer werden von FastComments zuerst abgemeldet und dann dorthin weitergeleitet. Siehe "Für E-Mail-Anpassung" unten. **/
    footerUnsubscribeURL?: string
    /** Die Header, die in jeder gesendeten E-Mail verwendet werden. Nützlich zum Beispiel zum Setzen von abmeldebezogenen Headern zur Verbesserung der Zustellbarkeit. Ein List-Unsubscribe-Eintrag unterstützt eine "[userId]"-Variable und wird nur für SSO-Benutzer verwendet. **/
    emailHeaders?: Record<string, string>
    /** Alle Abmelde-Links deaktivieren. Nicht empfohlen, kann die Zustellraten beeinträchtigen. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM-Konfiguration. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM-Konfigurationsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Der Domainname in Ihrem DKIM-Eintrag. **/
    domainName: string
    /** Der zu verwendende DKIM-Key-Selector. **/
    keySelector: string
    /** Der öffentliche Schlüssel im PEM-Format. Wird in GET-Antworten zurückgegeben. **/
    publicKey: string
    /** @deprecated Wird nicht mehr in API-Antworten zurückgegeben. Wird beim Schreiben aus Gründen der Abwärtskompatibilität akzeptiert. **/
    privateKey?: string
}
[inline-code-end]

### Für die Authentifizierung

Die Domain-Konfiguration wird verwendet, um zu bestimmen, welche Websites das FastComments-Widget für Ihr Konto hosten dürfen. Dies ist eine grundlegende Form der Authentifizierung, d. h. das Hinzufügen oder Entfernen von Domain-Konfigurationen kann die Verfügbarkeit Ihrer FastComments-Installation in der Produktionsumgebung beeinträchtigen.

Entfernen oder aktualisieren Sie die Eigenschaft `domain` einer `Domain Config` für eine aktuell verwendete Domain nicht, es sei denn, das Deaktivieren dieser Domain ist beabsichtigt.

Dies hat dasselbe Verhalten wie das Entfernen einer Domain von [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Beachten Sie außerdem, dass das Entfernen einer Domain aus der `My Domains`-Benutzeroberfläche auch alle zugehörigen Konfigurationen für diese Domain entfernt, die möglicherweise über diese Benutzeroberfläche hinzugefügt wurden.

### Für die E-Mail-Anpassung

Der Abmelde-Link in der E-Mail-Fußzeile sowie die von vielen E-Mail-Clients angebotene Ein-Klick-Abmeldefunktion können über diese API konfiguriert werden, indem jeweils `footerUnsubscribeURL` und `emailHeaders` definiert werden.

`footerUnsubscribeURL` kann auch ohne die API auf der Seite [My Domains](https://fastcomments.com/auth/my-account/configure-domains) unter **Show Advanced Options** im Abschnitt **Unsubscribe Page** für jede Domain festgelegt werden.

`footerUnsubscribeURL` muss eine `https://`-URL sein, deren Host eine Ihrer konfigurierten Domains oder eine Subdomain davon ist. Wenn beispielsweise `example.com` konfiguriert ist, sind sowohl `https://example.com/unsubscribed` als auch `https://www.example.com/unsubscribed` erlaubt. Andere URLs werden mit dem Fehlercode `footer-unsubscribe-url-invalid` abgelehnt.

Wie sich `footerUnsubscribeURL` verhält, hängt vom Benutzer ab, der die E-Mail empfängt:

- **SSO-Benutzer** werden direkt mit Ihrer URL verlinkt, wobei `[userId]` durch ihre SSO-Benutzer-ID ersetzt wird. Ihre Website ist dafür verantwortlich, sie abzumelden, z. B. indem `optedInNotifications` auf `false` beim `SSOUser` über die API gesetzt wird.
- **Alle anderen Benutzer**, wie z. B. Gastkommentatoren, werden zuerst zu FastComments verlinkt, da nur FastComments die Anfrage für sie verifizieren kann. FastComments meldet sie von allen Kommentar-Benachrichtigungs-E-Mails ab und leitet sie dann an Ihre URL weiter, damit Sie die Bestätigung auf Ihrer eigenen Website anzeigen können. Eine Anmeldung ist nicht erforderlich. Wenn der Link abgelaufen ist, zeigt FastComments stattdessen seine eigene Fehlerseite an, anstatt weiterzuleiten.

Die Ein-Klick-Abmeldung von E-Mail-Clients funktioniert für jeden Benutzer weiterhin. Benutzer, die keine SSO-Benutzer sind, erhalten immer die FastComments-Header `List-Unsubscribe` und `List-Unsubscribe-Post`, selbst wenn `emailHeaders` eigene definiert, da Ihr Endpunkt ihre Anfragen nicht verifizieren kann. E-Mail-Clients senden Ein-Klick-Anfragen im Hintergrund, daher werden diese nie weitergeleitet.

### Für DKIM

Nachdem Sie Ihre DKIM-DNS-Einträge definiert haben, aktualisieren Sie einfach die DomainConfig mit Ihrer DKIM-Konfiguration unter Verwendung der definierten Struktur.