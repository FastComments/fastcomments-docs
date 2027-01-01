Material for MkDocs inclut le template `partials/comments.html` à la fin du contenu de la page. La version propre au thème de ce fichier est vide.

Copiez le code suivant dans `overrides/partials/comments.html` :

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

Le template génère un titre, traduit par le thème dans la langue du site, ainsi qu'un conteneur vide. L'attribut `data-page` du conteneur contient les valeurs de la page courante :

- `urlId` identifie le fil de commentaires de la page. Il s'agit du chemin de la page dans le site, par exemple `/guide/install/`, ou `/` pour la page d'accueil. Une page peut définir une valeur différente avec `comments_id`, comme décrit dans [Déplacer ou renommer des pages](#mkdocs-moving-pages).
- `url` est l'URL complète de la page, générée à partir de `site_url`.
- `pageTitle` est le titre affiché pour la page dans les outils de modération.

Le filtre `tojson` échappe les valeurs, de sorte que les guillemets dans un titre ne cassent pas le balisage. Conservez les guillemets simples autour de la valeur de `data-page`, car le JSON contient des guillemets doubles.

`page.url` n'inclut pas le chemin défini dans `site_url`. Si vous publiez plusieurs copies de la documentation avec le même compte FastComments, par exemple un dossier par version, les pages ayant le même chemin partagent un fil. Pour les séparer, ajoutez un préfixe à la valeur, par exemple `"/v2/" ~ page.url`.