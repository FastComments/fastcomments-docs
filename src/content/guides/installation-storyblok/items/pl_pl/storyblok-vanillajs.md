Frontendy renderujące HTML z szablonu lub niekorzystające z biblioteki frameworka FastComments mogą załadować widżet za pomocą skryptu FastComments VanillaJS. Szablon zapisuje `uuid` artykułu w atrybucie `data-story-uuid` na kontenerze widżetu, a skrypt przekazuje go do widżetu jako `urlId`.

Dodaj poniższy kod do szablonu renderującego artykuł, w miejscu, w którym mają pojawić się komentarze. Zastąp `STORY_UUID` wyrażeniem szablonu, które zwraca `uuid` artykułu.

[inline-code-attrs-start title = 'Kod FastComments dla Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Jeśli jesteś zalogowany w FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

W przypadku kont w regionie UE załaduj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu konfiguracji.

W aplikacji jednostronicowej (SPA), która pobiera artykuły w przeglądarce, przekaż `story.uuid` bezpośrednio do `urlId` zamiast odczytywać go z atrybutu. `@storyblok/api-client` obsługuje aktualne wersje Chrome, Edge, Firefox i Safari.

FastComments posiada również biblioteki dla innych frameworków frontendowych. Każda z nich przyjmuje opcję `urlId`, która przyjmuje UUID artykułu w ten sam sposób:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)