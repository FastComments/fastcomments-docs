Nel codice del tema, trova il tag `<data:post.body/>`. Blogger sostituisce questo tag con il contenuto di ogni post. Incolla il seguente codice subito dopo:

[inline-code-attrs-start title = 'Codice FastComments per Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Quando sei connesso a FastComments, lo snippet contiene il tuo tenant ID al posto di `demo`. Se mostra ancora `tenantId: 'demo'`, effettua il login e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

Fai clic su `Save` per salvare il tema.

Il codice funziona come segue:

- `<b:if cond='data:blog.pageType == "item"'>` limita il widget alle pagine dei singoli post. Blogger riporta un tipo di pagina `item` per le pagine dei post, `index` per la home page e `archive` per le pagine di archivio, quindi il widget non viene visualizzato nelle pagine che elencano più post.
- Gli attributi `expr:` scrivono l'ID del post, il permalink e il titolo nell'elemento contenitore. `data:post.id` è l'ID numerico del post e viene usato come `urlId`, così il thread dei commenti resta collegato al post anche se il suo permalink cambia. `data:post.url` viene memorizzato come link al post nelle notifiche e negli strumenti di moderazione.
- I temi di Blogger sono documenti XML. Le righe `//<![CDATA[` e `//]]>` contrassegnano lo script come dati di tipo carattere, così il parser del tema non tenta di leggerlo come markup.

Se il tema contiene `<data:post.body/>` più di una volta, aggiungi il codice dopo una sola di esse. Il widget viene visualizzato nel primo elemento con l'id `fastcomments-widget` presente nella pagina.

Apri un qualsiasi post pubblicato per confermare che il widget dei commenti appare sotto il contenuto del post.