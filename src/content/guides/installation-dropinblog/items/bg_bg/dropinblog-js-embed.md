Умният Snippet работи на сайтове, които добавят DropInBlog чрез неговия JS embed — `Blog Script` и `Blog Container` от `Code & Layout` в DropInBlog. Това е препоръчваният метод, тъй като DropInBlog поставя секцията с коментари директно след съдържанието на публикацията.

Сайт, който използва JS embed, може вместо това да добави кода на FastComments към собствената си страница, до кода на DropInBlog. Използвайте това, когато секцията с коментари трябва да бъде поставена извън контейнера на блога, например в част от оформлението на страницата, което DropInBlog не рендира. Не използвайте двата метода едновременно, или секцията с коментари ще бъде добавена два пъти.

DropInBlog показва списъка с публикации и всяка публикация на една и съща страница, и отваря публикация, като добавя `?p=` и slug на публикацията към адреса. Следният код зарежда секцията с коментари само когато адресът съдържа `?p=`, така че списъкът с публикации и страниците с категории не показват такава. Ако блогът използва SEO Supercharger на DropInBlog за чисти URL адреси на публикации, адресите не съдържат `?p=`, така че използвайте вместо това Умния Snippet.

Поставете кода в HTML на страницата на блога, директно след `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed с FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Първият ред е `Blog Container`, който вече е на страницата. Оставете `Blog Script` от DropInBlog там, където се намира.

С този метод секцията с коментари се появява под всичко, което DropInBlog рендира за публикацията, включително връзката `Back to Blog` и свързаните публикации. За да я покажете директно след съдържанието на публикацията, използвайте Умния Snippet.