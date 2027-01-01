Dans le dossier racine de votre projet (le dossier qui contient `mkdocs.yml`), créez les dossiers et fichiers vides suivants :

[inline-code-attrs-start title = 'Emplacement des fichiers'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Ajoutez les paramètres suivants à `mkdocs.yml` :

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Fusionnez ces paramètres avec ceux déjà présents dans le fichier. Si `custom_dir` est déjà défini, utilisez le dossier existant au lieu de `overrides`.

- `site_url` est l'adresse à laquelle le site est publié. MkDocs l'utilise pour générer l'URL complète de chaque page, ce dont FastComments se sert pour les liens dans les e-mails de notification et sur la page de modération. Le chargement instantané (`navigation.instant`) le nécessite également.
- `custom_dir` est le dossier qui contient les surcharges de modèles. Les fichiers qu'il contient remplacent les fichiers du thème ayant le même chemin.
- Les chemins de `extra_javascript` sont relatifs au dossier `docs`.