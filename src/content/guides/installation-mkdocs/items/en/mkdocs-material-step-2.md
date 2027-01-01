Material for MkDocs includes the template `partials/comments.html` at the end of the page content. The theme's own version of this file is empty.

Copy the following code into `overrides/partials/comments.html`:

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

The template outputs a heading, translated by the theme into the site language, and an empty container. The container's `data-page` attribute holds the values for the current page:

- `urlId` identifies the comment thread of the page. It is the page's path within the site, for example `/guide/install/`, or `/` for the homepage. A page can set a different value with `comments_id`, as described in [Moving or Renaming Pages](#mkdocs-moving-pages).
- `url` is the full URL of the page, generated from `site_url`.
- `pageTitle` is the title shown for the page in moderation tools.

The `tojson` filter escapes the values, so quotes in a title do not break the markup. Keep the single quotes around the `data-page` value, because the JSON contains double quotes.

`page.url` does not include the path set in `site_url`. If you publish several copies of the documentation with the same FastComments account, such as one folder per version, pages with the same path share a thread. To separate them, add a prefix to the value, for example `"/v2/" ~ page.url`.
