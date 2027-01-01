Pelican מאפשר לתבניות גישה למטא-דאטה מותאם אישית. התבנית במדריך זה קוראת שדה מטא-דאטה בשם `comments` ומשמיטה את הווידג'ט כאשר הערך שלו הוא `false`.

במאמר Markdown, הוסיפו את השדה למטא-דאטה בראש הקובץ:

[inline-code-attrs-start title = 'מאמר Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

במאמר reStructuredText, השתמשו בתחביר רשימת השדות:

[inline-code-attrs-start title = 'מאמר reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

כיבוי התגובות מסיר את הווידג'ט מהמאמר. תגובות קיימות אינן נמחקות, והן יופיעו שוב אם השדה יוסר.

כדי להשאיר את התגובות כבויות כברירת מחדל, הגדירו את השדה ב-`DEFAULT_METADATA` ב-`pelicanconf.py`, והוסיפו `Comments: true` לכל מאמר שאמור לכלול תגובות:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]