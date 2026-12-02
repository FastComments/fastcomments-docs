Frontendy renderujące HTML z szablonu lub niewykorzystujące biblioteki frameworka FastComments mogą załadować widget za pomocą skryptu FastComments VanillaJS. Szablon zapisuje `sys.id` wpisu w atrybucie `data-entry-id` na kontenerze widgetu, a skrypt przekazuje go do widgetu jako `urlId`.

Dodaj poniższy kod do szablonu renderującego wpis, w miejscu, w którym mają pojawić się komentarze. Zastąp `ENTRY_ID` wyrażeniem szablonu, które zwraca `sys.id` wpisu.

[inline-code-attrs-start title = 'Kod FastComments dla Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

W przypadku kont w regionie UE, załaduj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu konfiguracyjnego.

W aplikacji jednostronicowej (SPA), która pobiera wpisy w przeglądarce za pomocą biblioteki `contentful`, przekaż `entry.sys.id` bezpośrednio do `urlId` zamiast odczytywać go z atrybutu.

FastComments posiada również biblioteki dla innych frameworków frontendowych. Każda z nich akceptuje opcję `urlId`, która przyjmuje identyfikator wpisu w ten sam sposób:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)