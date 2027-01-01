Material for MkDocs uključuje šablon `partials/comments.html` na kraju sadržaja stranice. Sopstvena verzija ove datoteke u temi je prazna.

Kopirajte sledeći kod u `overrides/partials/comments.html`:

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

Šablon ispisuje naslov, koji tema prevodi na jezik sajta, i prazan kontejner. Atribut `data-page` kontejnera sadrži vrednosti za trenutnu stranicu:

- `urlId` identifikuje nit komentara stranice. To je putanja stranice unutar sajta, na primer `/guide/install/`, ili `/` za početnu stranicu. Stranica može da postavi drugačiju vrednost pomoću `comments_id`, kao što je opisano u [Pomeranje ili preimenovanje stranica](#mkdocs-moving-pages).
- `url` je pun URL stranice, generisan iz `site_url`.
- `pageTitle` je naslov koji se prikazuje za stranicu u alatima za moderaciju.

Filter `tojson` escapuje vrednosti, tako da navodnici u naslovu ne kvaru markup. Zadržite jednostruke navodnike oko vrednosti `data-page`, jer JSON sadrži dvostruke navodnike.

`page.url` ne uključuje putanju postavljenu u `site_url`. Ako objavljujete više kopija dokumentacije sa istim FastComments nalogom, na primer jedan folder po verziji, stranice sa istom putanjom dele nit. Da biste ih razdvojili, dodajte prefiks vrednosti, na primer `"/v2/" ~ page.url`.