Zoek in de themacode de tag `<data:post.body/>`. Blogger vervangt deze tag door de inhoud van elk bericht. Plak de volgende code direct erachter:

[inline-code-attrs-start title = 'Blogger FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Wanneer je bent ingelogd bij FastComments, bevat het fragment je tenant-ID in plaats van `demo`. Als het nog steeds `tenantId: 'demo'` toont, log dan in en herlaad deze pagina, of vervang `demo` door je tenant-ID.

Klik op `Save` om het thema op te slaan.

De code werkt als volgt:

- `<b:if cond='data:blog.pageType == "item"'>` beperkt de widget tot pagina's met een enkel bericht. Blogger rapporteert een paginatype van `item` voor berichtpagina's, `index` voor de homepage, en `archive` voor archiefpagina's, dus de widget wordt niet weergegeven op pagina's die meerdere berichten tonen.
- De `expr:` attributen schrijven de bericht-ID, permalink en titel naar het containerelement. `data:post.id` is de numerieke bericht-ID en wordt gebruikt als `urlId`, zodat de commentaardraad aan het bericht blijft gekoppeld als de permalink verandert. `data:post.url` wordt opgeslagen als de link naar het bericht in meldingen en moderatietools.
- Blogger-thema's zijn XML-documenten. De regels `//<![CDATA[` en `//]]>` markeren het script als character data zodat de themaparser het niet als markup probeert te lezen.

Als het thema `<data:post.body/>` meer dan één keer bevat, voeg de code dan na slechts één ervan toe. De widget wordt weergegeven in het eerste element met de id `fastcomments-widget` op de pagina.

Open een gepubliceerd bericht om te bevestigen dat de commentaarwidget onder de berichtinhoud verschijnt.