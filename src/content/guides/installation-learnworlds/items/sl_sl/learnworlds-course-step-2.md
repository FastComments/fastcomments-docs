Kopirajte naslednji izrezek. Če je `tenantId` vrednost `demo`, se prijavite v svoj FastComments račun in ponovno naložite to stran, da izrezek vsebuje vaš ID najemnika.

[inline-code-attrs-start title = 'Izrezek za tečaj LearnWorlds v FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // To vrednost spremenite za vsako vdelano dejavnost. Vsaka vrednost je ločena nit komentarjev.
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

Pred lepljenjem spremenite vrednost `threadId`. Vrednost `threadId` se pripomočku posreduje kot `urlId`, ki identificira nit komentarjev. Uporabite drugačno vrednost za vsako vdelano dejavnost, na primer `intro-course-lesson-1`. Dve dejavnosti z isto vrednostjo prikazujeta iste komentarje. Za podrobnosti glejte [URL ID](/guide-customizations-and-configuration.html#url-id).

Izrezek prilepite v polje za kodo v učni dejavnosti Embed in kliknite `Save`.

Izrezek naslov in naslov strani prebere iz okna brskalnika najvišje ravni, kadar je to mogoče, sicer pa iz svojega okna. Te vrednosti so shranjene ob vsakem komentarju in se uporabljajo za povezave v obvestilih in nadzorni plošči za moderiranje.