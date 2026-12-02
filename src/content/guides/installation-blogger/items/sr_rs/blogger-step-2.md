У коду теме пронађите таг `<data:post.body/>`. Blogger замењује овај таг садржајем сваког поста. Налепите следећи код директно после њега:

[inline-code-attrs-start title = 'Blogger FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Када сте пријављени на FastComments, исечак садржи ваш ID станара (tenant ID) уместо `demo`. Ако и даље приказује `tenantId: 'demo'`, пријавите се и поново учитајте ову страницу, или замените `demo` вашим tenant ID-ом.

Кликните `Save` да сачувате тему.

Код ради на следећи начин:

- `<b:if cond='data:blog.pageType == "item"'>` ограничава виџет само на странице појединачних постова. Blogger пријављује тип странице `item` за странице постова, `index` за почетну страницу и `archive` за архивске странице, тако да се виџет не приказује на страницама које листају више постова.
- Атрибути `expr:` уписују ID поста, пермалинк и наслов у контејнер елемент. `data:post.id` је нумерички ID поста и користи се као `urlId`, тако да нит коментара остаје везана за пост ако се његов пермалинк промени. `data:post.url` се чува као линк на пост у обавештењима и алатима за модерацију.
- Blogger теме су XML документи. Линије `//<![CDATA[` и `//]]>` означавају скрипту као карактерске податке како парсер теме не би покушао да је чита као маркап.

Ако тема садржи `<data:post.body/>` више пута, додајте код после само једног од њих. Виџет се приказује у први елемент са id-јем `fastcomments-widget` на страници.

Отворите било који објављени пост да потврдите да се виџет за коментаре појављује испод садржаја поста.