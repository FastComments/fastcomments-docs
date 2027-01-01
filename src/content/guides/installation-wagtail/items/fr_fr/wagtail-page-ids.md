Le fil de commentaires est identifié par l'ID de page Wagtail, le fil suit donc l'enregistrement de la page.

- Déplacer une page, ou changer son slug, conserve son ID. La page conserve ses commentaires.
- Copier une page crée une nouvelle page avec un nouvel ID. La copie commence avec un fil vide, et la page d'origine conserve ses commentaires.
- Un alias d'une page est une page distincte avec son propre ID. Il possède son propre fil.

#### Pages traduites

Dans Wagtail, chaque traduction d'une page est une page distincte avec son propre ID. Par défaut, chaque traduction possède donc son propre fil de commentaires.

Les traductions d'une même page partagent la même valeur `translation_key`, un UUID. Le module `simple_translation` de Wagtail conserve cette valeur lorsqu'il copie une page dans une autre langue. Pour afficher un seul fil de commentaires sur toutes les traductions d'une page, utilisez la clé de traduction comme `urlId` dans `includes/fastcomments.html` :

[inline-code-attrs-start title = 'Un seul fil pour toutes les traductions'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail attribue une nouvelle `translation_key` à une page lorsque celle-ci est copiée dans l'explorateur de pages, une copie conserve donc son propre fil.

Choisissez cette valeur avant que le site n'ait des commentaires. Modifier `urlId` sur un site en production fait charger un fil différent à chaque page, et les commentaires des fils existants ne sont plus affichés.