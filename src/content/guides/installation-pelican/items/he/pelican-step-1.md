בתיקיית השורש של הפרויקט שלך (התיקייה שמכילה את `pelicanconf.py`), צור תיקייה בשם `theme_overrides`. בתוכה, צור קובץ בשם `article.html`:

[inline-code-attrs-start title = 'מיקומי קבצים'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

הוסף את התיקייה ל-`pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

הערך חייב להיות רשימה. Pelican מחפש תבניות בתיקיות הרשומות לפני שהוא מחפש בתיקיית `templates` של הערכת העיצוב.

נתיב יחסי מנותב ביחס לתיקייה שממנה פקודת `pelican` מופעלת, ולכן הפעל את הפקודה מתיקיית השורש של הפרויקט.