W kodzie motywu znajdź tag `<data:post.body/>`. Blogger zastępuje ten tag treścią każdego posta. Wklej poniższy kod bezpośrednio po nim:

[inline-code-attrs-start title = 'Kod FastComments dla Bloggera'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Gdy jesteś zalogowany do FastComments, snippet zawiera Twój identyfikator tenant zamiast `demo`. Jeśli nadal widnieje `tenantId: 'demo'`, zaloguj się i odśwież tę stronę lub zastąp `demo` swoim identyfikatorem tenant.

Kliknij `Save`, aby zapisać motyw.

Kod działa następująco:

- `<b:if cond='data:blog.pageType == "item"'>` ogranicza widżet do stron pojedynczych postów. Blogger zgłasza typ strony jako `item` dla stron postów, `index` dla strony głównej i `archive` dla stron archiwów, dzięki czemu widżet nie jest renderowany na stronach zawierających listę wielu postów.
- Atrybuty `expr:` zapisują identyfikator posta, permalink i tytuł do elementu kontenera. `data:post.id` to numeryczny identyfikator posta i jest używany jako `urlId`, dzięki czemu wątek komentarzy pozostaje przypisany do posta nawet przy zmianie jego permalinku. `data:post.url` jest zapisywany jako link do posta w powiadomieniach i narzędziach moderacji.
- Motywy Bloggera to dokumenty XML. Linie `//<![CDATA[` i `//]]>` oznaczają skrypt jako dane znakowe, aby parser motywu nie próbował odczytywać go jako znaczników.

Jeśli motyw zawiera `<data:post.body/>` więcej niż raz, dodaj kod tylko po jednym z nich. Widżet renderuje się do pierwszego elementu na stronie z identyfikatorem `fastcomments-widget`.

Otwórz dowolny opublikowany post, aby potwierdzić, że widżet komentarzy pojawia się poniżej treści posta.