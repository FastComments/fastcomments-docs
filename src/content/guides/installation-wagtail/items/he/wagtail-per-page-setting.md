כדי לאפשר לעורכים לבחור באילו דפים יהיו תגובות, הוסיפו שדה בוליאני למודל הדף והציגו אותו בלשונית `Settings` של עורך הדפים. שלב זה הוא אופציונלי.

הוסיפו את השדה והפאנל למודל:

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

צרו והחילו את המיגרציה. החליפו את `blog` בשם האפליקציה שלכם:

[inline-code-attrs-start title = 'Create and Apply the Migration'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

בתבנית הדף, בדקו את השדה לפני הכללת תבנית התגובות:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

עם `default=True`, דפים קיימים יציגו תגובות לאחר המיגרציה. השתמשו ב-`default=False` כדי שהתגובות יהיו כבויות עד שעורך יפעיל אותן.

כדי לשנות את ההגדרה, פתחו את הדף בממשק הניהול של Wagtail, בחרו את הלשונית `Settings`, שנו את `Show comments`, ופרסמו את הדף. כיבוי ההגדרה מסתיר את הווידג'ט ואינו מוחק את התגובות של הדף. הן יוצגו שוב כאשר ההגדרה תופעל מחדש.

הוסיפו את השדה, הפאנל ובדיקת התבנית לכל סוג דף שדורש הגדרה זו.