Pour permettre aux éditeurs de choisir quelles pages ont des commentaires, ajoutez un champ booléen au modèle de page et affichez-le dans l'onglet `Settings` de l'éditeur de page. Cette étape est facultative.

Ajoutez le champ et le panneau au modèle :

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Conservez vos champs et panneaux existants.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Créez et appliquez la migration. Remplacez `blog` par le nom de votre application :

[inline-code-attrs-start title = 'Créer et appliquer la migration'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Dans le template de page, vérifiez le champ avant d'inclure le template des commentaires :

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Avec `default=True`, les pages existantes affichent les commentaires après la migration. Utilisez `default=False` pour que les commentaires soient désactivés jusqu'à ce qu'un éditeur les active.

Pour modifier le paramètre, ouvrez la page dans l'administration Wagtail, sélectionnez l'onglet `Settings`, modifiez `Show comments` et publiez la page. Désactiver le paramètre masque le widget et ne supprime pas les commentaires de la page. Ils sont affichés à nouveau lorsque le paramètre est réactivé.

Ajoutez le champ, le panneau et la vérification dans le template à chaque type de page qui a besoin de ce paramètre.