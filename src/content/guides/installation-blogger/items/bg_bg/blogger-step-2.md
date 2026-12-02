В кода на темата намерете тага `<data:post.body/>`. Blogger замества този таг със съдържанието на всяка публикация. Поставете следния код директно след него:

[inline-code-attrs-start title = 'Код на FastComments за Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Когато сте влезли в FastComments, кодовият фрагмент съдържа вашия tenant ID вместо `demo`. Ако все още показва `tenantId: 'demo'`, влезте в акаунта си и презаредете тази страница, или заменете `demo` с вашия tenant ID.

Натиснете `Save`, за да запазите темата.

Кодът работи по следния начин:

- `<b:if cond='data:blog.pageType == "item"'>` ограничава уиджета само до страниците на отделни публикации. Blogger докладва тип страница `item` за страниците с публикации, `index` за началната страница и `archive` за архивните страници, така че уиджетът не се изобразява на страници, които изброяват няколко публикации.
- Атрибутите `expr:` записват ID на публикацията, перманентния линк и заглавието в контейнерния елемент. `data:post.id` е числовото ID на публикацията и се използва като `urlId`, така че нишката с коментари остава свързана с публикацията, дори ако нейният перманентен линк се промени. `data:post.url` се съхранява като линк към публикацията в известията и инструментите за модериране.
- Темите на Blogger са XML документи. Редовете `//<![CDATA[` и `//]]>` маркират скрипта като символни данни (character data), така че парсерът на темата не се опитва да го прочете като маркировка.

Ако темата съдържа `<data:post.body/>` повече от веднъж, добавете кода след само един от тях. Уиджетът се изобразява в първия елемент с id `fastcomments-widget` на страницата.

Отворете произволна публикувана публикация, за да потвърдите, че уиджетът за коментари се появява под съдържанието на публикацията.