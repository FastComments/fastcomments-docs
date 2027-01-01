To let editors choose which pages have comments, add a boolean field to the page model and show it in the page editor's `Settings` tab. This step is optional.

Add the field and the panel to the model:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Keep your existing fields and panels.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Create and apply the migration. Replace `blog` with the name of your app:

[inline-code-attrs-start title = 'Create and Apply the Migration'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

In the page template, check the field before including the comments template:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

With `default=True`, existing pages show comments after the migration. Use `default=False` to have comments off until an editor turns them on.

To change the setting, open the page in the Wagtail admin, select the `Settings` tab, change `Show comments`, and publish the page. Turning the setting off hides the widget and does not delete the page's comments. They are shown again when the setting is turned back on.

Add the field, the panel, and the template check to each page type that needs the setting.
