Per consentire agli editori di scegliere quali pagine hanno i commenti, aggiungi un campo booleano al modello di pagina e mostralo nella scheda `Settings` dell'editor di pagina. Questo passaggio è facoltativo.

Aggiungi il campo e il pannello al modello:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Mantieni i tuoi campi e pannelli esistenti.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Crea e applica la migrazione. Sostituisci `blog` con il nome della tua app:

[inline-code-attrs-start title = 'Creare e Applicare la Migrazione'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Nel template della pagina, controlla il campo prima di includere il template dei commenti:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Con `default=True`, le pagine esistenti mostrano i commenti dopo la migrazione. Usa `default=False` per avere i commenti disattivati finché un editore non li attiva.

Per modificare l'impostazione, apri la pagina nell'amministrazione di Wagtail, seleziona la scheda `Settings`, modifica `Show comments` e pubblica la pagina. Disattivando l'impostazione, il widget viene nascosto e i commenti della pagina non vengono eliminati. Vengono mostrati di nuovo quando l'impostazione viene riattivata.

Aggiungi il campo, il pannello e il controllo nel template a ogni tipo di pagina che necessita dell'impostazione.