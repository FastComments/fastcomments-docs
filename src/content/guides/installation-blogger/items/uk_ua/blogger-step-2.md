У коді теми знайдіть тег `<data:post.body/>`. Blogger замінює цей тег вмістом кожної публікації. Вставте наступний код одразу після нього:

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

Коли ви увійшли в FastComments, фрагмент містить ваш ID орендаря замість `demo`. Якщо він досі показує `tenantId: 'demo'`, увійдіть і перезавантажте цю сторінку, або замініть `demo` на ваш ID орендаря.

Натисніть `Save`, щоб зберегти тему.

Код працює так:

- `<b:if cond='data:blog.pageType == "item"'>` обмежує віджет сторінками окремих публікацій. Blogger повідомляє тип сторінки `item` для сторінок публікацій, `index` для головної сторінки та `archive` для сторінок архіву, тому віджет не відображається на сторінках, що містять кілька публікацій.
- Атрибути `expr:` записують ID публікації, постійне посилання та заголовок у контейнерний елемент. `data:post.id` — це числовий ID публікації, який використовується як `urlId`, тому гілка коментарів залишається прив'язаною до публікації, навіть якщо її постійне посилання зміниться. `data:post.url` зберігається як посилання на публікацію в сповіщеннях та інструментах модерації.
- Теми Blogger є XML-документами. Рядки `//<![CDATA[` і `//]]>` позначають скрипт як символьні дані, щоб парсер теми не намагався читати його як розмітку.

Якщо тема містить `<data:post.body/>` більше одного разу, додайте код лише після одного з них. Віджет відображається в перший елемент з ідентифікатором `fastcomments-widget` на сторінці.

Відкрийте будь-яку опубліковану публікацію, щоб переконатися, що віджет коментарів з'являється під вмістом публікації.