Kopirajte sledeći snippet. Ako je `tenantId` `demo`, prijavite se na svoj FastComments nalog i osvežite ovu stranicu kako bi snippet sadržao ID vašeg tenanta.

[inline-code-attrs-start title = 'FastComments LearnWorlds Snippet za kurs'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Promenite ovu vrednost za svaku Embed aktivnost. Svaka vrednost je zaseban thread za komentare.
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

Pre lepljenja, promenite vrednost `threadId`. Vrednost `threadId` se prosleđuje widgetu kao `urlId`, koji identifikuje thread za komentare. Koristite različitu vrednost za svaku Embed aktivnost, na primer `intro-course-lesson-1`. Dve aktivnosti sa istom vrednošću prikazivaće iste komentare. Pogledajte [URL ID](/guide-customizations-and-configuration.html#url-id) za detalje.

Nalepite snippet u polje za kod Embed aktivnosti učenja i kliknite `Save`.

Snippet čita adresu i naslov stranice iz prozora pregledača najvišeg nivoa kada može, a u suprotnom iz sopstvenog prozora. Ove vrednosti se čuvaju uz svaki komentar i koriste se za linkove u notifikacijama i kontrolnoj tabli za moderaciju.