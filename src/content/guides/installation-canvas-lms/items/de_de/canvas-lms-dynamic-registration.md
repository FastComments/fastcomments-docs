FastComments unterstützt auch die LTI 1.3 Dynamic Registration in Canvas. Statt manuell einen Developer Key zu erstellen und eine Client ID zu kopieren, registriert Canvas FastComments für Sie, und ein Registrierungscode verknüpft es mit Ihrem FastComments-Konto.

#### Registrierungscode abrufen

1. Gehen Sie zu <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">Ihrer FastComments LTI 1.3 Konfigurationsseite</a>.
2. Lassen Sie **Platform** auf **Auto-detect** stehen und klicken Sie auf **Generate URL**.
3. Bewahren Sie die angezeigte URL auf. Der Code ist der letzte Teil davon. Er läuft 30 Minuten nach der Generierung ab und funktioniert nur einmal.

#### FastComments in Canvas registrieren

1. Melden Sie sich als Administrator bei Canvas an und gehen Sie zu **Admin** > Ihr Konto > **Apps** > **Manage**.
2. Klicken Sie auf **Install a New App**, wählen Sie **Dynamic Registration** und geben Sie diese **Dynamic Registration URL** ein:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas öffnet einen FastComments-Bildschirm, der nach einem Registrierungscode fragt. Fügen Sie die URL aus dem vorherigen Schritt ein (oder nur den Code am Ende davon) und klicken Sie auf **Connect**.
4. Prüfen Sie die App in Canvas und schließen Sie die Installation ab. FastComments fordert die Platzierungen **Assignment View**, **Rich Content Editor** und **Link Selection** (Modulelement) sowie die Datenschutzebene **Public** an, sodass Namen, E-Mails und Avatare verwendet werden, um Studierende und Dozierende anzumelden.

Die neue Konfiguration erscheint auf <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">Ihrer FastComments Canvas LTI Seite</a>, und die Starts funktionieren genauso wie bei einer Konfiguration mit einem Developer Key. Fahren Sie mit [Add to a Course](#canvas-lms-add-to-course) fort.

Wenn der Code-Bildschirm meldet, dass der Code nicht gefunden wurde, ist er abgelaufen oder wurde bereits verwendet. Generieren Sie eine neue URL und versuchen Sie es erneut.