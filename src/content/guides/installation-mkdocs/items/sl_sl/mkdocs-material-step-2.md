Material for MkDocs vključuje predlogo `partials/comments.html` na koncu vsebine strani. Lastna različica te datoteke v temi je prazna.

Kopirajte naslednjo kodo v `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Predloga izpiše naslov, ki ga tema prevede v jezik spletnega mesta, in prazen vsebnik. Atribut `data-page` vsebnika vsebuje vrednosti za trenutno stran:

- `urlId` identificira niti komentarjev strani. To je pot strani znotraj spletnega mesta, na primer `/guide/install/` ali `/` za domačo stran. Stran lahko nastavi drugačno vrednost z `comments_id`, kot je opisano v [Premikanje ali preimenovanje strani](#mkdocs-moving-pages).
- `url` je polni URL strani, ustvarjen iz `site_url`.
- `pageTitle` je naslov, prikazan za stran v orodjih za moderiranje.

Filter `tojson` ubeži vrednosti, zato navedki v naslovu ne pokvarijo označbe. Ohranite enojne navedke okoli vrednosti `data-page`, ker JSON vsebuje dvojne navedke.

`page.url` ne vključuje poti, nastavljene v `site_url`. Če objavite več kopij dokumentacije z istim FastComments računom, na primer eno mapo na različico, strani z isto potjo delijo nit. Da jih ločite, dodajte predpono vrednosti, na primer `"/v2/" ~ page.url`.