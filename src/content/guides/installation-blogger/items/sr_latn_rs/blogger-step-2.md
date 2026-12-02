U kodu teme pronađite tag `<data:post.body/>`. Blogger zamenjuje ovaj tag sadržajem svakog posta. Nalepite sledeći kod neposredno nakon njega:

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

Kada ste prijavljeni na FastComments, isječak sadrži ID vašeg tenanta umesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i osvežite ovu stranicu, ili zamenite `demo` sa ID-om vašeg tenanta.

Kliknite na `Save` da biste sačuvali temu.

Kod funkcioniše na sledeći način:

- `<b:if cond='data:blog.pageType == "item"'>` ograničava vidžet samo na stranice pojedinačnih postova. Blogger prijavljuje tip stranice `item` za stranice postova, `index` za početnu stranicu i `archive` za arhivske stranice, tako da se vidžet ne prikazuje na stranicama koje izlistavaju više postova.
- Atributi `expr:` upisuju ID posta, trajni link i naslov u element kontejnera. `data:post.id` je numerički ID posta i koristi se kao `urlId`, tako da nit komentara ostaje vezana za post ako se njegov trajni link promeni. `data:post.url` se čuva kao link ka postu u obaveštenjima i alatima za moderaciju.
- Blogger teme su XML dokumenti. Linije `//<![CDATA[` i `//]]>` označavaju skriptu kao karaktere (character data) kako parser teme ne bi pokušao da je čita kao markup.

Ako tema sadrži `<data:post.body/>` više puta, dodajte kod nakon samo jednog od njih. Vidžet se prikazuje u prvom elementu sa id-om `fastcomments-widget` na stranici.

Otvorite bilo koji objavljeni post da biste potvrdili da se vidžet za komentare pojavljuje ispod sadržaja posta.