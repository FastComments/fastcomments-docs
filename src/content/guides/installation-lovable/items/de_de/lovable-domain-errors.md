Das Widget kann einen Autorisierungsfehler wie den folgenden anzeigen:

<div class="screenshot white-bg">
    <div class="title">Domänenkonfiguration fehlt</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domänenkonfiguration fehlt" />
</div>

Dieser Fehler bedeutet, dass die Domäne der Seite nicht in der Liste der Domänen enthalten ist, die für Ihr FastComments-Konto zugelassen sind.

Fügen Sie jede Domäne, auf der Kommentare geladen werden sollen, auf der [Domänenkonfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos hinzu:

- Die veröffentlichte Adresse, die die Form `your-app.lovable.app` hat. Workspaces auf den Business- und Enterprise-Plänen können Adressen der Form `app-name.workspace-subdomain.lovable.app` verwenden.
- Ihre benutzerdefinierte Domäne, falls die App eine hat. Lovable bietet benutzerdefinierte Domänen auf kostenpflichtigen Plänen an. Wenn eine benutzerdefinierte Domäne als primäre Domäne festgelegt ist, leiten die `lovable.app`-Adresse und die anderen Domänen der App zu ihr weiter.
- Die Vorschau, falls das Widget auch dort geladen werden soll. Die Vorschau hat eine eigene Adresse. Öffnen Sie die Vorschau in einem neuen Tab und kopieren Sie den Hostnamen aus der Adressleiste des Browsers.

Fügen Sie den vollständigen Hostnamen hinzu, einschließlich des Teils vor `lovable.app`. Fügen Sie nicht nur `lovable.app` hinzu, da Apps anderer Lovable-Nutzer auf derselben Domäne veröffentlicht werden.

Wenn Sie die URL-Subdomain in den Lovable-Projekteinstellungen ändern, wechselt die veröffentlichte App zu einer neuen `lovable.app`-Adresse. Fügen Sie die neue Adresse zu Ihrem FastComments-Konto hinzu.