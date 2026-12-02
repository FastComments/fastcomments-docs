I temakoden skal du finde tagget `<data:post.body/>`. Blogger erstatter dette tag med indholdet af hvert indlæg. Indsæt følgende kode direkte efter det:

[inline-code-attrs-start title = 'Blogger FastComments Kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Når du er logget ind på FastComments, indeholder kodestykket dit tenant ID i stedet for `demo`. Hvis der stadig står `tenantId: 'demo'`, skal du logge ind og genindlæse denne side, eller erstatte `demo` med dit tenant ID.

Klik på `Save` for at gemme temaet.

Koden fungerer som følger:

- `<b:if cond='data:blog.pageType == "item"'>` begrænser widgetten til enkelte indlægssider. Blogger rapporterer en sidetype af `item` for indlægssider, `index` for forsiden og `archive` for arkivsider, så widgetten gengives ikke på sider, der viser flere indlæg.
- Attributterne `expr:` skriver indlæggets ID, permalink og titel ind i containerelementet. `data:post.id` er det numeriske indlægs-ID og bruges som `urlId`, så kommentartråden forbliver knyttet til indlægget, hvis dets permalink ændres. `data:post.url` gemmes som linket til indlægget i notifikationer og moderationsværktøjer.
- Blogger-temaer er XML-dokumenter. Linjerne `//<![CDATA[` og `//]]>` markerer scriptet som karakterdata, så temaparseren ikke forsøger at læse det som markup.

Hvis temaet indeholder `<data:post.body/>` mere end én gang, skal du tilføje koden efter kun én af dem. Widgetten gengives i det første element med id'et `fastcomments-widget` på siden.

Åbn et hvilket som helst publiceret indlæg for at bekræfte, at kommentarwidgetten vises under indlæggets indhold.