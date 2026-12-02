V kodi teme poiščite oznako `<data:post.body/>`. Blogger to oznako zamenja z vsebino vsake objave. Prilepite naslednjo kodo neposredno za njo:

[inline-code-attrs-start title = 'Koda FastComments za Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ko ste prijavljeni v FastComments, izrezek vsebuje vaš ID najemnika namesto `demo`. Če še vedno prikazuje `tenantId: 'demo'`, se prijavite in osvežite to stran, ali pa zamenjajte `demo` z vašim ID-jem najemnika.

Kliknite `Save`, da shranite temo.

Koda deluje takole:

- `<b:if cond='data:blog.pageType == "item"'>` omeji pripomoček na strani posameznih objav. Blogger za strani objav poroča o vrsti strani `item`, za domačo stran `index`, za arhivske strani pa `archive`, tako da pripomoček ni upodobljen na straneh, ki izpisujejo več objav.
- Atributi `expr:` zapišejo ID objave, trajno povezavo in naslov v element vsebnika. `data:post.id` je numerični ID objave in se uporablja kot `urlId`, tako da nit komentarjev ostane povezana z objavo, če se njena trajna povezava spremeni. `data:post.url` je shranjen kot povezava do objave v obvestilih in orodjih za moderiranje.
- Teme Blogger so dokumenti XML. Vrstici `//<![CDATA[` in `//]]>` označita skript kot znakovne podatke, tako da razčlenjevalnik teme ne poskuša prebrati kot označevanje.

Če tema vsebuje `<data:post.body/>` več kot enkrat, dodajte kodo za samo eno od njih. Pripomoček se upodobi v prvi element z id-jem `fastcomments-widget` na strani.

Odprite katero koli objavljeno objavo, da potrdite, da se pripomoček za komentarje prikaže pod vsebino objave.