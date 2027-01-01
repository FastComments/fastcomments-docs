1. W portalu bazy wiedzy przejdź do `Settings` > `Knowledge base site`.
2. W lewym panelu nawigacji otwórz `Site customization` i kliknij `Custom CSS & JavaScript`.
3. Wybierz kartę `JavaScript`.
4. Wklej poniższy kod. Jeśli edytor zawiera już kod, wklej go po istniejącym kodzie.

[inline-code-attrs-start title = 'JavaScript FastComments dla Document360'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Kod języka domyślnego języka Twojej bazy wiedzy.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Zwróć false, aby ukryć komentarze na artykule.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Tylko strony artykułów zawierają element d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Zastąp `demo` swoim identyfikatorem tenant, który jest widoczny w [fragmencie kodu na Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Jeśli domyślnym językiem Twojej bazy wiedzy nie jest angielski, zastąp `en` odpowiednim kodem języka.
7. Kliknij `Save`.

Karta `JavaScript` akceptuje wyłącznie kod JavaScript. Nie dodawaj tagów `<script>` wokół kodu.

Jeśli Twoje konto FastComments znajduje się w regionie UE, wczytaj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu przekazywanego do `window.FastCommentsUI`.

Kod działa w następujący sposób:

- Skrypt FastComments jest wczytywany raz. Document360 wyzwala zdarzenie `articleload` za każdym razem, gdy zawartość artykułu zostaje zaktualizowana, a `render` wykonuje się przy każdym zdarzeniu.
- Gdy czytelnik otworzy inny artykuł, poprzedni widget jest usuwany za pomocą `destroy()`, a dla nowego artykułu tworzony jest nowy widget.
- Widget jest umieszczany na końcu głównej obszaru treści, pod artykułem, monitem o opinię i powiązanymi artykułami.
- Strona główna nie zawiera artykułu, więc widget tam się nie pojawia.

Identyfikator elementu `main-content` oraz nazwa elementu `d360-article-content` pochodzą ze znaczników witryn Document360 i nie są opisane w dokumentacji Document360. Jeśli widget przestanie się pojawiać po aktualizacji Document360, sprawdź, czy oba nadal istnieją na stronie artykułu.