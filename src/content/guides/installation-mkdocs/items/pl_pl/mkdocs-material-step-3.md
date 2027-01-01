Skopiuj poniższy kod do `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Zamień `demo` na swój identyfikator najemcy (tenant ID), który jest widoczny we [fragmencie kodu na Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Jeśli Twoje konto znajduje się w regionie UE, zmień adres skryptu na `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu `config`.

#### Błyskawiczne ładowanie

Gdy funkcja `navigation.instant` jest włączona, Material for MkDocs podmienia zawartość strony bez jej przeładowania i ponownie uruchamia skrypty znajdujące się w podmienionej zawartości. Kod FastComments znajduje się w osobnym pliku, poza podmienianą zawartością, dzięki czemu błyskawiczna nawigacja nie uruchamia go ponownie.

Material for MkDocs udostępnia obserwowalne `document$`, które emituje zdarzenie po pierwszym załadowaniu strony oraz po każdej błyskawicznej nawigacji. Przy każdym zdarzeniu kod usuwa widżet z poprzedniej strony i tworzy nowy dla bieżącej strony. `embed-v2.min.js` jest ładowany raz, na pierwszej stronie, na której włączono komentarze. Jeśli `document$` nie jest dostępny, kod uruchamia się po załadowaniu strony.

#### Tryb ciemny

Material for MkDocs przechowuje aktywny schemat kolorów w atrybucie `data-md-color-scheme` elementu `<body>`. Kod ustawia `hasDarkBackground` na podstawie tego atrybutu i aktualizuje widżet, gdy odwiedzający użyje przełącznika palety kolorów.

`slate` to ciemny schemat kolorów motywu. Jeśli Twoja witryna używa niestandardowego ciemnego schematu, zamień `slate` w funkcji `isDark` na nazwę tego schematu.