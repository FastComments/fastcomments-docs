Kopieren Sie den folgenden Ausschnitt. Wenn die `tenantId` `demo` ist, melden Sie sich bei Ihrem FastComments-Konto an und laden Sie diese Seite neu, damit der Ausschnitt Ihre Tenant-ID enthält.

[inline-code-attrs-start title = 'FastComments LearnWorlds Kurs-Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Ändern Sie diesen Wert für jede Embed-Aktivität. Jeder Wert ist ein separater Kommentar-Thread.
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Ändern Sie vor dem Einfügen den Wert von `threadId`. Der Wert `threadId` wird als `urlId` an das Widget übergeben und identifiziert den Kommentar-Thread. Verwenden Sie für jede Embed-Aktivität einen anderen Wert, z. B. `intro-course-lesson-1`. Zwei Aktivitäten mit demselben Wert zeigen dieselben Kommentare an. Details finden Sie unter [URL ID](/guide-customizations-and-configuration.html#url-id).

Fügen Sie den Ausschnitt in das Codefeld der Embed-Lernaktivität ein und klicken Sie auf `Save`.

Der Ausschnitt liest die Seitenadresse und den Seitentitel, wenn möglich, aus dem übergeordneten Browserfenster, andernfalls aus seinem eigenen Fenster. Diese Werte werden mit jedem Kommentar gespeichert und für Links in Benachrichtigungen und im Moderations-Dashboard verwendet.