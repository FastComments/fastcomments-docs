Skopiuj poniższy kod do `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Skrypt Hexo FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Skrypt działa następująco:

- `hexo.extend.injector.register` wstawia HTML przed zamykającym tagiem `</body>` każdej wygenerowanej strony.
- Trzeci argument, `post`, ogranicza wstrzykiwanie do stron postów, czyli stron, dla których helper `is_post()` w Hexo zwraca `true`. Strona główna, archiwa, kategorie, tagi oraz strony samodzielne nie otrzymują widżetu. Post, który ustawia inny `layout` w swoim front-matter, jest dopasowywany po nazwie tego layoutu, a nie po `post`.
- Kontener widżetu jest umieszczany po pierwszym elemencie `<article>` na stronie. Jeśli motyw nie używa elementu `<article>`, kontener jest dodawany na końcu body strony.
- `urlId` jest ustawiane na ścieżkę posta, na przykład `/2026/01/15/hello-world/`. Wątek komentarzy dla posta jest identyfikowany na podstawie tej ścieżki, więc ten sam wątek ładuje się zarówno na lokalnym serwerze podglądu, jak i na wdrożonej stronie. Jeśli później zmienisz ustawienia `permalink` lub `root` w `_config.yml`, ścieżki się zmienią, a istniejące wątki nie będą już dopasowywane do swoich postów.

Wstrzykiwane wartości są generowane raz przy starcie Hexo, więc kod odczytuje ścieżkę strony w przeglądarce za pomocą `window.location.pathname`, zamiast korzystać ze zmiennych szablonu, takich jak `page.path`.