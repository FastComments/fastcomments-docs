Същият код може да бъде поставян непроменен във всяка страница, която има нужда от коментари. Всяка страница получава собствена нишка с коментари, идентифицирана по адреса на страницата.

Neocities сервира HTML файл без разширението му `.html` и пренасочва `/about.html` към `/about`. Страницата следователно има един адрес и една нишка.

Neocities няма шаблони за страници, така че кодът се добавя към всеки HTML файл поотделно. Сайт, изграден със статичен генератор и качен в Neocities, може да постави кода веднъж в layout файла на генератора.

## Запазване на нишката при преименуване на файл

Преименуването или преместването на файл променя адреса на страницата. Страницата тогава показва нова, празна нишка, а съществуващите коментари остават закачени към стария адрес.

За да запазите коментарите закачени към страница независимо от името на файла, задайте фиксиран `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments код с фиксиран urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Използвайте различен `urlId` на всяка страница. Страниците, които използват същия `urlId`, показват една и съща нишка. Вижте [Как коментарите се свързват със страници и статии](/guide-customizations-and-configuration.html#url-id) за подробности.