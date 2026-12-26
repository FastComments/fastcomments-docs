Manchmal muss FastComments E-Mails an Ihre Benutzer senden, insbesondere wenn Sie kein Secure SSO verwenden.

Beispiele dafür sind die Verifizierung des Kontos oder der Aktivität, wenn Benutzer zum ersten Mal kommentieren. FastComments
sendet ihnen außerdem Benachrichtigungen über Antworten auf ihre Kommentare.

Wenn FastComments E-Mails an Ihre Benutzer sendet, verwenden wir standardmäßig den Absendernamen `FastComments Robot` und die Absenderadresse `noreply@fastcomments.com`.

Wir verwenden außerdem unser eigenes Logo in der Fußzeile dieser E-Mails.

Wenn Sie FastComments Flex, Pro oder Unlimited haben, kann all dies auf Domain-Basis über die "Meine Domains-Seite" angepasst werden:

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formular für E-Mail-Einstellungen pro Domain mit den Feldern für Absendername, Absender-E-Mail und Logo-Upload'; title='Anpassung von Absendername, E-Mail und Logo' app-screenshot-end]

Beim Anpassen des Logos, das in E-Mails angezeigt wird, stellen Sie sicher, dass die hochgeladene Größe der Größe entspricht, in der es in der Fußzeile der E-Mail angezeigt werden soll.

### Beim Anpassen der `From Domain`

Wenn Sie die `From Domain` anpassen, müssen E-Mail-Anbieter und -Clients wissen, dass FastComments berechtigt ist, E-Mails in Ihrem Namen zu senden. Andernfalls
führt das Festlegen der `From Domain` ohne Befolgung der folgenden Schritte wahrscheinlich dazu, dass E-Mails im Spam-Ordner landen.

#### 1. SPF einrichten

Damit FastComments sicher E-Mails als Ihre Domain senden kann, stellen Sie sicher, dass Sie einen SPF-Eintrag hinzufügen, der uns dies erlaubt.

Stellen Sie sicher, dass SPF-Einträge vorhanden sind, die es `mail.fastcomments.com` und `sib.fastcomments.com` erlauben, E-Mails als Ihre Domain zu senden.

Weitere Informationen dazu finden Sie hier: https://mailtrap.io/blog/multiple-spf-records/

#### 2. DKIM einrichten

Zusätzlich zu SPF sollten Sie DKIM einrichten. Sobald Ihre DNS-Konfiguration bereit ist, können Sie in der Domain-Konfigurationsseite auf "Show Advanced" klicken,
um die DKIM-Einstellungen pro Domain anzuzeigen.

Sie können auch [die API aufrufen](/guide-api.html#domain-config-structure), um die DKIM-Konfiguration festzulegen.

### Abmelde-Links

Bei Verwendung von SSO können die in E-Mails und Benachrichtigungen verwendeten Abmelde-Funktionen [über die DomainConfigs API](/guide-api.html#domain-config-structure) angepasst werden.

### E-Mail-Link-Obfuskation

Wenn die Domain-Reputation Ihrer Website dazu führt, dass Benachrichtigungs-E-Mails im Spam-Ordner landen, können Sie die "Kommentar ansehen"-Schaltflächen über `fastcomments.com` umleiten, anstatt direkt auf Ihre Seite zu verlinken. E-Mail-Anbieter bewerten jeden Link im E-Mail-Text anhand der Reputation des Ziels. Wenn Ihre Domain also markiert wird, tragen die nackten Links zum Spam-Score bei, unabhängig davon, wie sauber Ihr Send-Setup ist.

Aktivieren Sie dies unter "Show Advanced" auf der Meine Domains-Seite im Abschnitt "Email Link Obfuscation". Die Einstellung gilt pro Domain.

Wenn aktiviert, werden Links in Erwähnungs-, Antwort-, Neuer-Kommentar-, Abonnierte-Seite-, Profil-Kommentar- und Digest-E-Mails in kurze Tokens umgeschrieben, die beim Klick zur ursprünglichen Seite weiterleiten. Das Ziel ist an Ihren Tenant gebunden: Die Weiterleitung führt nur zu URLs, deren Host mit einer Ihrer konfigurierten Domains übereinstimmt, und Tokens laufen nach 30 Tagen automatisch ab.

Das Klick-Erlebnis bleibt unverändert. Leser landen weiterhin auf Ihrer Seite, wobei der Kommentar in den Sichtbereich gescrollt ist.