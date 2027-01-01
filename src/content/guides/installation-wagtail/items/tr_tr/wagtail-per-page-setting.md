Editörlerin hangi sayfalarda yorum olacağını seçebilmesi için sayfa modeline bir boolean alan ekleyin ve bunu sayfa editörünün `Settings` sekmesinde gösterin. Bu adım isteğe bağlıdır.

Alanı ve paneli modele ekleyin:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Mevcut alanlarınızı ve panellerinizi koruyun.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Migration'ı oluşturun ve uygulayın. `blog` yerine kendi uygulamanızın adını yazın:

[inline-code-attrs-start title = 'Migration\'ı Oluşturun ve Uygulayın'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Sayfa şablonunda, yorum şablonunu eklemeden önce alanı kontrol edin:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

`default=True` ile mevcut sayfalar migration sonrasında yorumları gösterir. Bir editör bunları açana kadar yorumların kapalı kalmasını istiyorsanız `default=False` kullanın.

Ayarı değiştirmek için sayfayı Wagtail admin'de açın, `Settings` sekmesini seçin, `Show comments` değerini değiştirin ve sayfayı yayınlayın. Ayarı kapatmak widget'ı gizler ancak sayfanın yorumlarını silmez. Ayar tekrar açıldığında yorumlar yeniden gösterilir.

Bu ayara ihtiyaç duyan her sayfa türüne alanı, paneli ve şablon kontrolünü ekleyin.