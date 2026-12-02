Шаблон на блогова публикация с код (шаблонен файл, анотиран с `templateType: blog_post`) може да визуализира уиджета с HubL. Този метод задава `urlId` на ID-то на публикацията, което остава непроменено, когато URL slug на публикацията се промени.

Създаването и редактирането на шаблони в дизайн мениджъра изисква разрешение Design tools в HubSpot.

1. В акаунта си в HubSpot отидете на `Content` > `Design Manager`. Ако акаунтът ви показва меню `More`, отидете на `More` > `Content` > `Design Manager`.
2. В търсачката щракнете върху шаблона на блогова публикация, използван от вашия блог. Шаблонът се показва в кодовия редактор.
3. Намерете блока, който извежда модула за коментари на HubSpot. В базовата тема на HubSpot изглежда така:

[inline-code-attrs-start title = 'Модул за коментари на HubSpot в шаблон на блогова публикация'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Заменете този блок със snippet-а по-долу. Ако шаблонът няма блок за коментари, добавете snippet-а след елемента, който извежда `content.post_body`.

[inline-code-attrs-start title = 'Snippet за шаблон на блогова публикация в HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Използвайте падащото меню `Preview`, за да проверите шаблона, след което щракнете `Publish changes`.

Заменете `demo` с вашия tenant ID, който е показан в [code snippet-а във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Snippet-ът използва следните HubL променливи:

- `content.id`: уникалното ID на блоговата публикация. Използва се като [urlId](/guide-customizations-and-configuration.html#url-id), така че всяка публикация има своя собствена нишка.
- `content.absolute_url`: пълният URL на публикацията. FastComments го използва за линк към публикацията от имейли за известяване и страницата за модериране.
- `content.name`: заглавието на публикацията, съхранявано заедно с нишката за използване в инструментите за модериране.

Филтърът `escape_js` екранира стойностите, така че кавички в заглавие или URL да не прекъсват JavaScript низа.

Ако шаблонът на блоговата публикация принадлежи към тема, която не може да се редактира директно, например тема, инсталирана от HubSpot marketplace, документацията на HubSpot за [child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) описва как да създадете child тема и да замените шаблоните на родителската тема. Броят child теми, които акаунт може да има, зависи от HubSpot абонамента му.