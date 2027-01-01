Diese Anleitung fügt das FastComments Live-Kommentierungs-Widget zu den Artikeln einer Document360-Wissensdatenbank-Site hinzu, indem die benutzerdefinierte JavaScript-Einstellung der Site verwendet wird.

Eine Document360-Wissensdatenbank-Site ist eine Single-Page-Anwendung. Wenn ein Leser einen anderen Artikel öffnet, wird nur der Artikelinhalt ersetzt und die Seite wird nicht neu geladen. Der Code in dieser Anleitung wird auf dem `articleload`-Ereignis von Document360 ausgeführt, sodass jeder Artikel seinen eigenen Kommentar-Thread anzeigt.

Das Hinzufügen von benutzerdefiniertem JavaScript erfordert ein Benutzerkonto mit Administratorzugriff auf das Knowledge-Base-Portal.

Document360 verfügt über integrierte Integrationen für die Kommentarsysteme Disqus und Commento. Wenn eines davon aktiviert ist, deaktivieren Sie es wie in [Schritt 1](#document360-turn-off-existing-comments) beschrieben.

Diese Anleitung erfordert ein FastComments-Konto. [Sie können hier ein Konto erstellen.](https://fastcomments.com/auth/tenant-signup?packageId=flex)