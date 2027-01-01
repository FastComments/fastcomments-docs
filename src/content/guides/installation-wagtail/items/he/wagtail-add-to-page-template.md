Wagtail מרנדר כל סוג דף באמצעות תבנית הקרויה על שם מודל הדף. מודל `BlogPage` באפליקציה בשם `blog` משתמש ב-`blog/templates/blog/blog_page.html`, אלא אם המודל מגדיר `template` אחר.

פתחו את התבנית של סוג הדף שאמור לכלול תגובות, והוסיפו את תבנית התגובות במקום שבו התגובות אמורות להופיע:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

שאר התבנית הוא דוגמה בלבד. שמרו על ה-markup שלכם והוסיפו רק את שורת ה-`{% include %}`. השורה חייבת להיות בתוך `{% block %}`, מכיוון ש-Django אינו מציג תוכן שנמצא מחוץ ל-block בתבנית שמרחיבה תבנית אחרת.

חזרו על שלב זה עבור כל סוג דף שאמור לכלול תגובות. יש לכלול את התבנית פעם אחת לכל דף.

התבנית המוכללת קוראת את המשתנים `page` ו-`request` מתוך תבנית הדף. Wagtail מספק את `page` בכל תבנית דף. המשתנה `request` דורש את מעבד ההקשר `django.template.context_processors.request`, המופעל כברירת מחדל בפרויקטים שנוצרו באמצעות `wagtail start`.

העלו את שינויי התבנית ופתחו דף שפורסם. ווידג'ט התגובות יופיע במקום שבו התבנית נכללה.