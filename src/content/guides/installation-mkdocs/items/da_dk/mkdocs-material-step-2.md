Material for MkDocs inkluderer skabelonen `partials/comments.html` i slutningen af sidens indhold. Temmets egen version af denne fil er tom.

Kopiér følgende kode ind i `overrides/partials/comments.html`:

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

Skabelonen udsender en overskrift, som temaet oversætter til sidens sprog, samt en tom container. Containerens `data-page`-attribut indeholder værdierne for den aktuelle side:

- `urlId` identificerer sidens kommentartråd. Det er sidens sti inden for sitet, for eksempel `/guide/install/` eller `/` for forsiden. En side kan angive en anden værdi med `comments_id`, som beskrevet i [Flytning eller omdøbning af sider](#mkdocs-moving-pages).
- `url` er sidens fulde URL, genereret ud fra `site_url`.
- `pageTitle` er titlen, der vises for siden i moderationsværktøjerne.

`tojson`-filteret escape'er værdierne, så anførselstegn i en titel ikke ødelægger markeringen. Behold de enkelte anførselstegn omkring `data-page`-værdien, da JSON'en indeholder dobbelte anførselstegn.

`page.url` inkluderer ikke stien, der er angivet i `site_url`. Hvis du udgiver flere kopier af dokumentationen med samme FastComments-konto, for eksempel én mappe pr. version, deler sider med samme sti en tråd. For at adskille dem kan du tilføje et præfiks til værdien, for eksempel `"/v2/" ~ page.url`.