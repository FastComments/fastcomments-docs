התבניות `mkdocs` ו-`readthedocs` אינן כוללות תבנית לתגובות. הווידג'ט נוסף על ידי הרחבת הבלוק `content` ב-`main.html`.

בתיקיית השורש של הפרויקט שלכם (התיקייה שמכילה את `mkdocs.yml`), צרו תיקייה בשם `overrides`. הגדירו אותה כ-`custom_dir` של הערכת העיצוב ב-`mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

עבור ערכת העיצוב Read the Docs, השתמשו ב-`name: readthedocs`. הגדירו את `site_url` לכתובת שבה האתר מתפרסם, כדי ש-FastComments יקבל את ה-URL המלא של כל עמוד.

צרו את `overrides/main.html` עם התוכן הבא:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

החליפו את `demo` במזהה הדייר (tenant ID) שלכם, המוצג ב-[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` מפיק את תוכן העמוד המקורי של ערכת העיצוב, והווידג'ט ממוקם אחריו. המחלקות `col-md-9 offset-md-3` מיישרות את הווידג'ט עם עמודת התוכן של ערכת העיצוב `mkdocs`. אין להן השפעה בערכת העיצוב `readthedocs`.

אם `overrides/main.html` כבר קיים, הוסיפו את בלוק ה-`content` לקובץ הקיים.

#### בחירת העמודים

הווידג'ט מופיע בעמודים שמגדירים `comments: true` ב-front matter שלהם:

[inline-code-attrs-start title = 'Front Matter של עמוד'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

כדי להציג תגובות בכל עמוד מלבד אלו שמגדירים `comments: false`, שנו את התנאי ב-`main.html`:

[inline-code-attrs-start title = 'תנאי לכל העמודים'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### מצב כהה

הווידג'ט מזהה רקע כהה של העמוד בעת טעינת העמוד. אם `user_color_mode_toggle` מופעל בערכת העיצוב `mkdocs` ומבקר משנה את מצב הצבע, הווידג'ט משתנה בטעינת העמוד הבאה. כדי לשנות אותו מיד, קראו לפונקציית ה-`update` של הווידג'ט כמתואר ב-[החלפת מצב כהה](/guide-customizations-and-configuration.html#has-dark-background-toggle).