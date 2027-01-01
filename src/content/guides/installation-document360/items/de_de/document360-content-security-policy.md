Document360 verfügt über eine optionale Content Security Policy (CSP)-Einstellung, die einschränkt, welche externen Ressourcen die Wissensdatenbank-Website laden kann. Wenn sie aktiviert ist, fügen Sie die FastComments-Domains zur Richtlinie hinzu. Wenn sie nicht aktiviert ist, ist keine Änderung erforderlich.

1. Gehen Sie im Wissensdatenbank-Portal zu `Settings` > `Knowledge base site` > `Security`.
2. Fügen Sie `https://cdn.fastcomments.com` zum Feld `Script source` hinzu.
3. Fügen Sie `https://fastcomments.com` zum Feld `Frame source` hinzu.
4. Klicken Sie auf `Save`.

Trennen Sie mehrere Domains in einem Feld durch Kommas.

Verwenden Sie für FastComments-Konten in der EU-Region stattdessen `https://cdn-eu.fastcomments.com` und `https://eu.fastcomments.com`.

Wenn das Widget nicht angezeigt wird, öffnen Sie die Browser-Entwicklerkonsole auf einer Artikelseite und prüfen Sie auf Meldungen, die `Content-Security-Policy` erwähnen.