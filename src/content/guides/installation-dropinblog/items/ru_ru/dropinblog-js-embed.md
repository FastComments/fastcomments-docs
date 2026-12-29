Умный сниппет работает на сайтах, которые подключают DropInBlog через его JS-встраивание — `Blog Script` и `Blog Container` из `Code & Layout` в DropInBlog. Это рекомендуемый способ, так как DropInBlog размещает секцию комментариев сразу после содержимого поста.

Сайт, использующий JS-встраивание, может вместо этого добавить код FastComments на свою страницу рядом с кодом DropInBlog. Используйте этот вариант, когда секция комментариев должна располагаться вне контейнера блога, например в части макета страницы, которую DropInBlog не рендерит. Не используйте оба способа одновременно, иначе секция комментариев будет добавлена дважды.

DropInBlog показывает список постов и каждый пост на одной странице и открывает пост, добавляя `?p=` и слаг поста к адресу. Следующий код загружает секцию комментариев только тогда, когда адрес содержит `?p=`, поэтому список постов и страницы категорий её не показывают. Если блог использует SEO Supercharger от DropInBlog для чистых URL постов, адреса не содержат `?p=`, поэтому вместо этого используйте Умный сниппет.

Вставьте код в HTML страницы блога сразу после `Blog Container`:

[inline-code-attrs-start title = 'JS-встраивание DropInBlog с FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Первая строка — это `Blog Container`, который уже есть на странице. Оставьте `Blog Script` от DropInBlog там, где он есть.

При использовании этого способа секция комментариев отображается под всем, что DropInBlog рендерит для поста, включая ссылку `Back to Blog` и похожие посты. Чтобы показать её сразу после содержимого поста, используйте Умный сниппет.