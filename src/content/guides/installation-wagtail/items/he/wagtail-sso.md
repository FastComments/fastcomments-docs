עם Secure SSO, מבקרים שמחוברים לאתר ה-Django שלכם מגיבים עם חשבון האתר שלהם. ה-[חבילה של FastComments עבור Django](/guide-lib-django.html) יוצרת את נתוני ה-SSO החתומים בשרת ומציגה את הווידג'ט באמצעות תגית תבנית.

החבילה תומכת ב-Django 4.2, 5.0, 5.1 ו-5.2, ודורשת Python 3.10 ומעלה. Wagtail 8.1 תומך ב-Django 5.2, 6.0 ו-6.1, ולכן עם Wagtail 8.1 החבילה רלוונטית לפרויקטים שמשתמשים ב-Django 5.2. בגרסאות Django אחרות, צרו את נתוני ה-SSO בקוד השרת שלכם כפי שמתואר ב-[תיעוד Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### שימוש בחבילה בתבנית התגובות

התקינו את החבילה והוסיפו את `fastcomments_django` ל-`INSTALLED_APPS` כפי שמתואר ב-[תיעוד החבילה](/guide-lib-django.html). לאחר מכן הוסיפו את ההגדרות לקובץ ההגדרות שלכם:

[inline-code-attrs-start title = 'הגדרות FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` הוא [סוד ה-API של FastComments](https://fastcomments.com/auth/my-account/api-secret) שלכם. אל תציגו אותו בתבנית או ב-JavaScript.

החליפו את התוכן של `includes/fastcomments.html` בתגית התבנית:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

קישורי ההתחברות וההתנתקות של הווידג'ט משתמשים בתבניות ה-URL של Django בשם `login` ו-`logout`. אם הפרויקט שלכם משתמש ב-URLs אחרים, הגדירו את `LOGIN_URL` ו-`LOGOUT_URL` בהגדרות ה-`SSO`.

התגית קוראת את המשתמש המחובר מהבקשה. חשבונות מנהל ה-Wagtail הם משתמשי Django, ולכן עורך שמחובר למנהל מגיב גם עם אותו חשבון באתר הציבורי.

כברירת מחדל, החבילה משתמשת במפתח הראשי של משתמש ה-Django כמזהה המשתמש ב-FastComments. תיעוד החבילה מתאר כיצד למפות את המזהה, השם והאווטאר לשדות אחרים. בחרו את המזהה לפני העלייה לאוויר, מכיוון ששינויו מאוחר יותר מפריד בין משתמשים לתגובות הקיימות שלהם.

הפלט של תבנית זו מכיל נתונים עבור המשתמש המחובר. אל תמקמו אותה בתוך מקטע תבנית במטמון או בקובץ מדף עם מטמון המשותף בין משתמשים.