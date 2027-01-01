Das Widget kann einen Autorisierungsfehler wie den folgenden anzeigen:

<div class="screenshot white-bg">
    <div class="title">Domänenkonfiguration fehlt</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domänenkonfiguration fehlt" />
</div>

Dieser Fehler bedeutet, dass die Domäne der Seite nicht in der Liste der Domänen enthalten ist, die für Ihr FastComments-Konto zugelassen sind.

Fügen Sie die Domäne, unter der Ihre Wagtail-Website bereitgestellt wird, auf der [Domänenkonfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos hinzu. Wenn das Projekt mehrere Websites unter `Settings` → `Sites` hat oder eine separate Staging-Domäne, fügen Sie jede Domäne hinzu, auf der Kommentare geladen werden sollen.

Das Widget funktioniert auf `localhost`, ohne dass es als Domäne hinzugefügt werden muss.