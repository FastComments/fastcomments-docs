תבנית התגובות מפיקה `urlId` שונה עבור כל דף. אם היא נכללת בתוך מקטע תבנית במטמון, מפתח המטמון חייב לזהות את הדף. אחרת, המקטע שנשמר במטמון עבור דף אחד מוצג גם בדפים אחרים, ודפים אלה מציגים את התגובות של הדף הראשון.

תגית `{% wagtailpagecache %}` של Wagtail כוללת את הדף והאתר במפתח המטמון:

[inline-code-attrs-start title = 'מקטע במטמון עם תגובות'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

עם `{% wagtailcache %}`, יש להעביר את מזהה הדף כארגומנט נוסף, למשל `{% wagtailcache 500 comments page.pk %}`.

שתי התגיות של Wagtail מדלגות על המטמון בתצוגות מקדימות. תגית `{% cache %}` המובנית של Django אינה עושה זאת, ולכן תצוגה מקדימה עשויה לשמור במטמון מקטע ללא הווידג'ט, שאז מוצג בדף המפורסם. השתמשו באחת מתגיות Wagtail עבור מקטעים המכילים את תבנית התגובות, או מקמו את שורת `{% include %}` מחוץ למקטע הממוטמן.

התגובות נטענות על ידי הדפדפן מ-FastComments, ולכן דפים ומקטעים ממוטמנים מציגים תגובות חדשות ללא צורך בניקוי המטמון.