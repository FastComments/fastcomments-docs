SSO, oder Single-Sign-On, ist eine Reihe von Konventionen, die es Ihnen oder Ihren Nutzern ermöglichen, FastComments zu nutzen, ohne ein weiteres Konto erstellen zu müssen.

Vorausgesetzt, dass Sie anonymes Kommentieren nicht erlauben, ist ein Konto erforderlich, um mit FastComments zu kommentieren. Wir machen diesen Anmeldeprozess sehr einfach – der Nutzer hinterlässt einfach seine E-Mail-Adresse beim Kommentieren.
Wir verstehen jedoch, dass selbst das zusätzlichen Reibungsverlust bedeutet, den manche Websites vermeiden möchten.

Wir können diese Reibung reduzieren, indem es nur einen einzigen Anmeldeablauf für Ihre gesamte Website gibt.

### Wie erhalte ich es?
Alle Kontotypen haben derzeit Zugriff auf SSO. Die maximale Anzahl an SSO-Nutzern variiert jedoch je nach Ihrem Paket. Wie bei anderen Funktionen bieten die Pro-, Plus- und Business-Pläne und höher direkten Entwicklersupport.

Vergleichen wir die Optionen und gehen dann auf die Details jeder einzelnen ein.

### Nutzer- und Kommentar-Migrationen

Bei der Migration von einer Plattform mit SSO wie Disqus haben Sie bereits Nutzer und deren Kommentare.

Kommentare werden als Teil Ihrer Migration importiert, entweder über die API, unsere Import-UI oder den Kundensupport. Die Import-UI wird bevorzugt, wenn sie die Plattform unterstützt, von der Sie migrieren, da sie Fehlerbehandlung, Avatar- und Medienextraktion sowie Uploads und ein Batch-Job-Überwachungssystem integriert.

Die Nutzer selbst werden automatisch hinzugefügt, wenn sie zum ersten Mal Kommentar-Threads ansehen. Alternativ können sie vorab über die API hinzugefügt werden, aber diese Arbeit bietet keine großen Vorteile.

Wenn Kommentare importiert wurden und SSO-Nutzer nicht manuell über die API hinzugefügt wurden, werden die Kommentare automatisch auf das Konto des Nutzers migriert, wenn es zum ersten Mal erstellt wird, während er einen beliebigen Kommentar-Thread ansieht. Der Nutzer kann dann die Kommentare verwalten, bearbeiten und löschen, die er ursprünglich geschrieben hat.

Die automatische Migration erfolgt über E-Mail oder Benutzernamen. Einige Plattformen stellen bei einem Export keine E-Mails bereit, wie z. B. Disqus, daher greifen wir in diesem Fall auf den Benutzernamen zurück.
- Solange Sie einen übereinstimmenden Benutzernamen und eine E-Mail im SSO-Payload übergeben, fügen wir die E-Mail zu den einzelnen Kommentarobjekten hinzu, damit Benachrichtigungen und Erwähnungen funktionieren.

Wenn Sie Ihre Kommentare und Nutzer auf einmal importieren möchten, arbeiten Sie mit dem Support zusammen, um die Kommentare nach dem Import der Nutzer über die API auf die jeweiligen Konten der Nutzer zu übertragen.

Zusammenfassend ist der einfachste Weg für die Migration:

1. Kommentare importieren.
   1. Avatare und andere Medien werden automatisch migriert, wenn Sie die Import-UI unter `Manage Data -> Imports` verwenden.
2. Secure oder Simple SSO einrichten.
3. Die Migration automatisch pro Nutzer stattfinden lassen, wenn er sich zum ersten Mal anmeldet.
   1. Dies verlängert die Ladezeit der Seite normalerweise um weniger als eine Sekunde, wenn der Nutzer weniger als 50.000 Kommentare hat.

### WordPress-Nutzer
Wenn Sie unser <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress-Plugin</a> verwenden, gibt es keinen Code zu schreiben! Gehen Sie einfach zur Admin-Seite des Plugins, klicken Sie auf SSO Settings und dann auf Enable.

Dies führt Sie zu einem Ein-Klick-Assistenten, der Ihren API-Schlüssel erstellt, an Ihre WordPress-Installation sendet und SSO aktiviert. Wir haben dies für Sie zu einem einzigen Klick zusammengefasst.

Beachten Sie, dass Sie, wenn Sie das Plugin zum ersten Mal installieren, zunächst den Einrichtungsprozess abschließen müssen, bevor Sie die Admin-Seite mit der Schaltfläche SSO Settings sehen.

#### WordPress SSO - Moderatoren

Beachten Sie, dass derzeit, damit das „Moderator"-Abzeichen neben Ihren Moderatoren angezeigt wird, wenn sie mit dem FastComments-WordPress-Plugin kommentieren,
sie auch als Moderator im FastComments-Dashboard hinzugefügt werden müssen und ihre E-Mail verifiziert sein muss.

### Benutzerdefinierte Integrationen

Für benutzerdefinierte Integrationen gibt es zwei Optionen.

### Option Eins - Secure SSO

Mit Secure SSO weiß FastComments, dass der Nutzer, der kommentiert, abstimmt und Kommentare liest, ein echter Nutzer auf Ihrer Website ist.

Solange Sie einen gültigen Payload erstellen, hat der Nutzer immer ein nahtloses Kommentar-Erlebnis.

Bei Secure SSO wird der SSO-Payload **serverseitig** mit HMAC-Authentifizierung erstellt und dann an das Widget auf dem **Client** übergeben.

Bei Secure SSO ist das Konto des Nutzers **vollständig getrennt** vom Rest der FastComments-Nutzerbasis. Das bedeutet, wenn wir zwei Partner haben,
Unternehmen A und Unternehmen B, kann jeder einen SSO-Nutzer mit dem Benutzernamen „Bob" haben.

#### Anforderungen
- Grundkenntnisse in Backend-Entwicklung.
- Grundkenntnisse im Umgang mit geheimen API-Schlüsseln.
- Grundkenntnisse in API-Entwicklung oder serverseitigem Rendering.

#### Vorteile
- Sicher.
- Nahtloses Kommentar-Erlebnis.

#### Nachteile
- Erfordert Backend-Entwicklung.

#### Nutzerdaten aktualisieren

Bei Secure SSO aktualisieren wir bei jeder Übermittlung des SSO-Nutzer-Payloads den Nutzer mit den neuesten Informationen. Wenn der Nutzer beispielsweise
den Benutzernamen `X` hat und Sie `Y` im SSO-Payload übergeben, wird sein Benutzername zu `Y`.

Wenn Sie Werte mit diesem Ansatz entfernen möchten, setzen Sie sie auf `null` (nicht `undefined`).

#### Secure SSO API

Wir bieten auch eine API für die Interaktion mit den SSO-Nutzern an. Siehe [die Dokumentation](/guide-api.html#sso-user-structure).

Beachten Sie, dass bei der Verwendung von Secure SSO Nutzer beim Laden der Seite automatisch im Hintergrund erstellt werden. Sie müssen Ihre Nutzer nicht massenweise importieren.

### Option Zwei - Simple SSO

Die Alternative zu Secure SSO ist es, die Nutzerinformationen einfach an das Kommentar-Widget zu übergeben.

Die Angabe einer E-Mail bei Simple SSO ist nicht erforderlich, jedoch werden deren Kommentare ohne diese als „Unverified" angezeigt.

<sup>Hinweis!</sup> Seit Anfang 2022 müssen Benutzernamen bei Simple SSO nicht mehr auf der gesamten FastComments.com eindeutig sein.

Idealerweise sollte Simple SSO nur gewählt werden, wenn Sie auf einer Plattform entwickeln, die keinen Backend-Zugriff bietet.

#### Anforderungen
- Grundkenntnisse in Client-seitiger Entwicklung.
- Sie müssen mindestens die E-Mail-Adresse des Nutzers kennen.

#### Vorteile
- Einfach.
- Alle Aktivitäten werden weiterhin verifiziert.
- Der Nutzer gibt nie seinen Benutzernamen oder seine E-Mail ein.

#### Nachteile
- Weniger sicher als Secure SSO, da der clientseitige Payload so manipuliert werden könnte, dass er zu einem beliebigen Nutzer wird.

#### Simple SSO API

Nutzer, die automatisch über den Simple-SSO-Ablauf erstellt werden, werden als `SSOUser`-Objekte gespeichert. Sie können über die `SSOUser`-API aufgerufen und verwaltet werden. Siehe [die Dokumentation](/guide-api.html#sso-user-structure).