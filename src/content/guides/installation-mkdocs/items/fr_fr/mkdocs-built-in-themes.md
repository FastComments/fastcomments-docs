Les thèmes `mkdocs` et `readthedocs` n'ont pas de modèle pour les commentaires. Le widget est ajouté en étendant le bloc `content` dans `main.html`.

Dans le dossier racine de votre projet (le dossier qui contient `mkdocs.yml`), créez un dossier nommé `overrides`. Définissez-le comme `custom_dir` du thème dans `mkdocs.yml` :

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Pour le thème Read the Docs, utilisez `name: readthedocs`. Définissez `site_url` sur l'adresse à laquelle le site est publié, afin que FastComments reçoive l'URL complète de chaque page.

Créez `overrides/main.html` avec le contenu suivant :

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Remplacez `demo` par votre ID de locataire, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` affiche le contenu original de la page du thème, et le widget est placé après celui-ci. Les classes `col-md-9 offset-md-3` alignent le widget avec la colonne de contenu du thème `mkdocs`. Elles n'ont aucun effet dans le thème `readthedocs`.

Si `overrides/main.html` existe déjà, ajoutez le bloc `content` au fichier existant.

#### Choisir les pages

Le widget apparaît sur les pages qui définissent `comments: true` dans leur front matter :

[inline-code-attrs-start title = 'Front Matter de la page'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Pour afficher les commentaires sur chaque page sauf celles qui définissent `comments: false`, modifiez la condition dans `main.html` :

[inline-code-attrs-start title = 'Condition pour toutes les pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Mode sombre

Le widget détecte un arrière-plan de page sombre au chargement de la page. Si `user_color_mode_toggle` est activé dans le thème `mkdocs` et qu'un visiteur change le mode de couleur, le widget change au prochain chargement de page. Pour le changer immédiatement, appelez la fonction `update` du widget comme décrit dans [Basculement du mode sombre](/guide-customizations-and-configuration.html#has-dark-background-toggle).