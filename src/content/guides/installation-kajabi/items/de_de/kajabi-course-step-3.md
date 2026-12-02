Öffnen Sie bei geöffneter Lesson-Seite im Template-Editor:

1. Wählen Sie in der linken Seitenleiste den Abschnitt `Lesson Body` aus.
2. Klicken Sie auf `Add Content` und wählen Sie `Code` als Inhaltstyp.
3. Fügen Sie den folgenden Code in den Code-Block ein.
4. Klicken Sie auf `Save`.

[code-example-start config = {}; title = 'Kajabi Comments Code'; isFunctional = false; code-example-end]

Wenn das Snippet `tenantId: 'demo'` enthält, sind Sie nicht bei FastComments angemeldet. Melden Sie sich an und kopieren Sie das Snippet erneut, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Der Code wird auf jeder Lesson-Seite des Kurses gerendert. Wenn `urlId` nicht gesetzt ist, verwendet das Widget die Adresse der aktuellen Seite als Thread-Kennung, sodass jede Lesson einen eigenen Kommentar-Thread hat.