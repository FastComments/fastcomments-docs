Damit Redakteure auswählen können, welche Seiten Kommentare haben, fügen Sie dem Seitenmodell ein boolesches Feld hinzu und zeigen Sie es im `Settings`-Tab des Seiteneditors an. Dieser Schritt ist optional.

Fügen Sie das Feld und das Panel zum Modell hinzu:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Behalten Sie Ihre vorhandenen Felder und Panels bei.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Erstellen und wenden Sie die Migration an. Ersetzen Sie `blog` durch den Namen Ihrer App:

[inline-code-attrs-start title = 'Migration erstellen und anwenden'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Prüfen Sie im Seitentemplate das Feld, bevor Sie das Kommentar-Template einbinden:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Mit `default=True` zeigen bestehende Seiten nach der Migration Kommentare an. Verwenden Sie `default=False`, damit Kommentare deaktiviert sind, bis ein Redakteur sie aktiviert.

Um die Einstellung zu ändern, öffnen Sie die Seite in der Wagtail-Administration, wählen Sie den `Settings`-Tab, ändern Sie `Show comments` und veröffentlichen Sie die Seite. Das Deaktivieren der Einstellung blendet das Widget aus und löscht die Kommentare der Seite nicht. Sie werden wieder angezeigt, wenn die Einstellung erneut aktiviert wird.

Fügen Sie das Feld, das Panel und die Template-Prüfung zu jedem Seitentyp hinzu, der diese Einstellung benötigt.