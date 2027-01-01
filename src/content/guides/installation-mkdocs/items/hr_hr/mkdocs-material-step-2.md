Material for MkDocs uključuje predložak `partials/comments.html` na kraju sadržaja stranice. Vlastita verzija ove datoteke u temi je prazna.

Kopirajte sljedeći kod u `overrides/partials/comments.html`:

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

Predložak ispisuje naslov, koji tema prevodi na jezik stranice, i prazan spremnik. Atribut `data-page` spremnika sadrži vrijednosti za trenutnu stranicu:

- `urlId` identificira nit komentara stranice. To je putanja stranice unutar stranice, na primjer `/guide/install/`, ili `/` za početnu stranicu. Stranica može postaviti drugu vrijednost pomoću `comments_id`, kako je opisano u [Premještanje ili preimenovanje stranica](#mkdocs-moving-pages).
- `url` je potpuni URL stranice, generiran iz `site_url`.
- `pageTitle` je naslov prikazan za stranicu u alatima za moderaciju.

Filter `tojson` izbjegava vrijednosti, tako da navodnici u naslovu ne pokvare oznake. Zadržite jednostruke navodnike oko vrijednosti `data-page`, jer JSON sadrži dvostruke navodnike.

`page.url` ne uključuje putanju postavljenu u `site_url`. Ako objavljujete više kopija dokumentacije s istim FastComments računom, na primjer jednu mapu po verziji, stranice s istom putanjom dijele nit. Da ih odvojite, dodajte prefiks vrijednosti, na primjer `"/v2/" ~ page.url`.