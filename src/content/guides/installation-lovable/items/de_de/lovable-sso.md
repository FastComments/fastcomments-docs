Wenn sich Besucher in Ihrer Lovable-App anmelden, können sie mit Secure SSO mit ihrem App-Konto kommentieren. Das `CommentWidget`-Element erhält dann zusätzlich einen `sso`-Prop, der signierte Daten über den Benutzer enthält. Das Format ist in der [Secure SSO-Dokumentation](/guide-customizations-and-configuration.html#sso-secure) beschrieben.

Die Signatur ist ein HMAC-SHA256-Hash, der mit Ihrem [FastComments API-Secret](https://fastcomments.com/auth/my-account/api-secret) erstellt wird. Er muss in Servercode erstellt werden:

- Neuere Lovable-Apps, die TanStack Start verwenden, führen Servercode als Serverfunktionen in der App aus.
- Ältere React- und Vite-Apps führen Servercode als Edge-Funktionen aus.

Legen Sie das API-Secret nicht in einer Komponente, in anderem Code, der im Browser läuft, oder in einer Nachricht im Projekt-Chat ab. Fügen Sie es in Lovable unter `More` → `Secrets` hinzu. Speichern Sie es nicht in einer Variablen, die mit `VITE_` beginnt, da Lovable diese Werte in den Browsercode einbindet.

Nachdem Sie das Secret mit dem Namen `FASTCOMMENTS_API_SECRET` hinzugefügt haben, beschreiben Sie die Funktion im Projekt-Chat:

[inline-code-attrs-start title = 'Prompt für Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Überprüfen Sie den generierten Code vor der Veröffentlichung. Das API-Secret sollte nur in Servercode gelesen werden, und der Benutzer sollte aus der serverseitigen Sitzung stammen. Eine Funktion, die vom Browser gesendete Benutzerdaten signiert, würde es einem Besucher ermöglichen, als anderer Benutzer zu kommentieren.