itslearning-Apps erweitern das **Add**-Menü eines Kurses, und mit einer App erstellte Ressourcen können zu einem Plan hinzugefügt werden.

#### FastComments zu einem Plan hinzufügen

1. Öffnen Sie den Kurs und klicken Sie auf den Titel des Plans. Wenn der Plan nicht auf der Kursstartseite zu finden ist, suchen Sie ihn unter dem Tab **Plans**.
2. Klicken Sie im Abschnitt **Resources and activities** auf **Add**.
3. Klicken Sie auf **Show all**, um alle verfügbaren Ressourcentypen aufzulisten.
4. Wählen Sie **FastComments** aus.
5. Aktivieren Sie in der Einstellung **Visibility** des Plans und in den Einstellungen der Ressource **Visible for students**.

Ressourcen, die über den Tab **Resources** des Kurses statt über einen Plan hinzugefügt werden, werden nicht zu einem Plan hinzugefügt.

#### Thread-Identität

Jede FastComments-Ressource hat ihren eigenen Kommentar-Thread, der auf der LTI-Resource-Link-ID basiert.
#### Öffentlichen Zugriff sperren (empfohlen)

Standardmäßig sind FastComments-Kommentardaten öffentlich lesbar. Jeder, der die URL eines Threads oder einen API-Endpunkt erraten kann, kann die Kommentare ansehen – sogar außerhalb von itslearning. Für Kursdiskussionen sollten Sie die Ansicht auf Benutzer beschränken, die FastComments über itslearning starten.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktivierter Option **Require SSO To View Comments**, und setzen Sie dann die Sicherheitsstufe auf **Secure SSO**, damit Threads nur über den signierten LTI-Start geladen werden können.

Eine vollständige Anleitung, einschließlich der Beschränkung der Regel auf eine einzelne Domain oder Seite, finden Sie unter [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments).