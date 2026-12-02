U kodu teme pronađite oznaku `<data:post.body/>`. Blogger ovu oznaku zamjenjuje sadržajem svakog posta. Zalijepite sljedeći kod odmah nakon nje:

[inline-code-attrs-start title = 'Blogger FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Kada ste prijavljeni u FastComments, isječak sadrži vaš ID stanara (tenant ID) umjesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovno učitajte ovu stranicu ili zamijenite `demo` svojim ID-om stanara.

Kliknite `Save` za spremanje teme.

Kod radi na sljedeći način:

- `<b:if cond='data:blog.pageType == "item"'>` ograničava widget na stranice pojedinačnih postova. Blogger za stranice postova prijavljuje vrstu stranice `item`, za početnu stranicu `index`, a za arhivske stranice `archive`, pa se widget ne prikazuje na stranicama koje sadrže više postova.
- Atributi `expr:` upisuju ID posta, trajnu poveznicu (permalink) i naslov u element spremnika. `data:post.id` je numerički ID posta i koristi se kao `urlId`, tako da nit ostaje vezana uz post ako se njegova trajna poveznica promijeni. `data:post.url` sprema se kao poveznica na post u obavijestima i alatima za moderaciju.
- Blogger teme su XML dokumenti. Retci `//<![CDATA[` i `//]]>` označavaju skriptu kao znakovne podatke kako parser teme ne bi pokušao čitati kao oznake.

Ako tema sadrži `<data:post.body/>` više od jednom, dodajte kod nakon samo jednog od njih. Widget se prikazuje u prvom elementu s ID-om `fastcomments-widget` na stranici.

Otvorite bilo koji objavljeni post kako biste potvrdili da se widget za komentare pojavljuje ispod sadržaja posta.