בתיקיית השורש של הפרויקט שלך (התיקייה שמכילה את `mkdocs.yml`), צור את התיקיות והקבצים הריקים הבאים:

[inline-code-attrs-start title = 'מיקומי קבצים'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

הוסף את ההגדרות הבאות ל-`mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

מזג הגדרות אלה עם ההגדרות הקיימות בקובץ. אם `custom_dir` כבר מוגדר, השתמש בתיקייה הקיימת במקום `overrides`.

- `site_url` היא הכתובת שבה האתר מתפרסם. MkDocs משתמש בה כדי ליצור את ה-URL המלא של כל עמוד, ו-FastComments משתמש בכך עבור קישורים במיילים של התראות ובעמוד הפיקוח. טעינה מיידית (`navigation.instant`) דורשת גם היא הגדרה זו.
- `custom_dir` היא התיקייה שמכילה עקיפות תבנית (template overrides). קבצים בתוכה מחליפים קבצי ערכת עיצוב עם אותו נתיב.
- הנתיבים ב-`extra_javascript` הם יחסיים לתיקיית `docs`.