В коде темы найдите тег `<data:post.body/>`. Blogger заменяет этот тег содержимым каждого поста. Вставьте следующий код сразу после него:

[inline-code-attrs-start title = 'Код FastComments для Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Когда вы вошли в FastComments, сниппет содержит ваш ID арендатора вместо `demo`. Если по-прежнему отображается `tenantId: 'demo'`, войдите в систему и перезагрузите эту страницу или замените `demo` на ваш ID арендатора.

Нажмите `Save`, чтобы сохранить тему.

Код работает следующим образом:

- `<b:if cond='data:blog.pageType == "item"'>` ограничивает виджет страницами отдельных постов. Blogger сообщает тип страницы `item` для страниц постов, `index` для главной страницы и `archive` для страниц архивов, поэтому виджет не отображается на страницах со списком нескольких постов.
- Атрибуты `expr:` записывают ID поста, постоянную ссылку и заголовок в элемент-контейнер. `data:post.id` — это числовой ID поста, который используется как `urlId`, поэтому ветка комментариев остается привязанной к посту, даже если его постоянная ссылка изменится. `data:post.url` сохраняется как ссылка на пост в уведомлениях и инструментах модерации.
- Темы Blogger являются XML-документами. Строки `//<![CDATA[` и `//]]>` помечают скрипт как символьные данные, чтобы парсер темы не пытался читать его как разметку.

Если тема содержит `<data:post.body/>` более одного раза, добавьте код только после одного из них. Виджет отображается в первом элементе с id `fastcomments-widget` на странице.

Откройте любой опубликованный пост, чтобы убедиться, что виджет комментариев отображается под содержимым поста.