העתיקו את הקוד הבא אל `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

החליפו את `demo` במזהה הדייר (tenant ID) שלכם, המוצג ב[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).

אם החשבון שלכם נמצא באזור ה-EU, שנו את כתובת הסקריפט ל-`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` והוסיפו `region: 'eu'` לאובייקט ההגדרות.

התבנית פועלת כדלקמן:

- `{% extends "!theme/article.html" %}` מרחיב את תבנית המאמר של ערכת העיצוב הפעילה. `{{ super() }}` מפיק את המאמר המקורי של ערכת העיצוב, והווידג'ט ממוקם אחריו.
- תנאי ה-`{% if %}` מדלג על טיוטות ועל מאמרים שבהם [התגובות כבויות](#pelican-disable-per-article).
- `urlId` מזהה את שרשור התגובות של המאמר. הוא מוגדר ל-slug של המאמר. ראו [Slugs ותרגומים](#pelican-slugs-and-translations).
- `url` הוא הכתובת המלאה של המאמר, ש-FastComments משתמש בה עבור קישורים במיילים של התראות ובעמוד הפיקוח. הוא נכלל רק כאשר `SITEURL` היא כתובת מלאה.
- המסנן `tojson` מפיק כל ערך כמחרוזת JavaScript מצוטטת ומסומנת, ולכן אין להוסיף מרכאות סביבו.
- המחלקה `body` נותנת לווידג'ט את רוחב עמודת התוכן בערכת העיצוב `notmyidea`.

#### ערכות עיצוב עם מבנה שונה

הקוד דורש ש-`article.html` של ערכת העיצוב יגדיר בלוק בשם `content`, כפי שערכות העיצוב הכלולות `notmyidea` ו-`simple` עושות. אם הווידג'ט אינו מופיע, פתחו את `article.html` של ערכת העיצוב והשתמשו בשם הבלוק שמכיל את המאמר.

אם לערכת העיצוב אין `article.html` משלה, Pelican משתמש בזו של ערכת העיצוב `simple`. במקרה זה, שנו את השורה הראשונה ל-`{% extends "!simple/article.html" %}`.