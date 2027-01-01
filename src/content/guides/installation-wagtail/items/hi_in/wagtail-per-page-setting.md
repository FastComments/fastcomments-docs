संपादकों को यह चुनने देने के लिए कि किन पेजों पर टिप्पणियाँ हों, पेज मॉडल में एक boolean फ़ील्ड जोड़ें और उसे पेज एडिटर के `Settings` टैब में दिखाएँ। यह चरण वैकल्पिक है।

मॉडल में फ़ील्ड और पैनल जोड़ें:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # अपने मौजूदा फ़ील्ड और पैनल बनाए रखें।

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

माइग्रेशन बनाएँ और लागू करें। `blog` को अपने ऐप के नाम से बदलें:

[inline-code-attrs-start title = 'माइग्रेशन बनाएँ और लागू करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

पेज टेम्पलेट में, टिप्पणियों का टेम्पलेट शामिल करने से पहले फ़ील्ड की जाँच करें:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

`default=True` के साथ, माइग्रेशन के बाद मौजूदा पेजों पर टिप्पणियाँ दिखाई देंगी। टिप्पणियों को तब तक बंद रखने के लिए `default=False` का उपयोग करें जब तक कोई संपादक उन्हें चालू न कर दे।

सेटिंग बदलने के लिए, Wagtail एडमिन में पेज खोलें, `Settings` टैब चुनें, `Show comments` बदलें, और पेज प्रकाशित करें। सेटिंग बंद करने से विजेट छिप जाता है और पेज की टिप्पणियाँ नहीं मिटतीं। सेटिंग दोबारा चालू करने पर वे फिर से दिखाई देती हैं।

जिस पेज प्रकार को इस सेटिंग की आवश्यकता है, उसमें फ़ील्ड, पैनल और टेम्पलेट जाँच जोड़ें।