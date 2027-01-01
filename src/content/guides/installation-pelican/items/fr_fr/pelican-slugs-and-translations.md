Le modèle utilise le slug de l'article comme [urlId](/guide-customizations-and-configuration.html#url-id) de son fil de commentaires. Le fil reste attaché à l'article lorsque sa date ou sa catégorie change, ou lorsque vous modifiez le paramètre `ARTICLE_URL`.

#### Modifier un Slug

Par défaut, Pelican génère le slug à partir du titre lorsqu'un article n'en définit pas un. Modifier le titre change alors le slug, et l'article charge un nouveau fil vide. Définissez le champ `Slug` dans les métadonnées de l'article pour garder le slug fixe :

[inline-code-attrs-start title = 'Article avec un slug fixe'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Les commentaires publiés sous un slug précédent sont conservés sous ce slug.

#### Articles traduits

Pelican considère les articles ayant le même slug et des valeurs `lang` différentes comme des traductions les uns des autres. Comme les traductions partagent un slug, toutes les versions linguistiques d'un article affichent le même fil de commentaires.

Pour donner à chaque langue son propre fil, remplacez la ligne `urlId` dans `theme_overrides/article.html` par ce qui suit :

[inline-code-attrs-start title = 'Un fil par langue'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Faites ce choix avant que le site ne reçoive des commentaires. Modifier le format de `urlId` plus tard déconnecte les articles de leurs fils existants.

Si vous définissez `ARTICLE_TRANSLATION_ID` sur un champ autre que `slug`, les traductions peuvent avoir des slugs différents, et chaque slug a son propre fil.