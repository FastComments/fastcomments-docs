התבנית משלב 2 מציגה את הווידג'ט בדפים שבהם המאפיין `comments` הוא `true`.

#### דף בודד

הוסיפו `comments: true` ל-front matter בראש קובץ ה-Markdown של הדף:

[inline-code-attrs-start title = 'Front Matter של דף'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### כל הדפים בתיקייה

התוסף meta מחיל front matter על כל דף בתיקייה ובתתי-התיקיות שלה. הוא כלול ב-Material for MkDocs מגרסה 9.6.0 ומעלה. הפעילו אותו ב-`mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs מפעיל את התוסף `search` כברירת מחדל רק כאשר ההגדרה `plugins` נעדרת, ולכן רשמו את `search` במפורש כדי לשמור על סרגל החיפוש.

צרו קובץ בשם `.meta.yml` בתיקייה, למשל `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

כדי לכבות תגובות עבור דף בודד בתיקייה, הגדירו `comments: false` ב-front matter של אותו דף.

#### כל הדפים

כדי להציג תגובות בכל דף ללא תוסף ה-meta, החליפו את השורה הראשונה של `overrides/partials/comments.html` בקוד הבא:

[inline-code-attrs-start title = 'תנאי לכל הדפים'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

דפים שמגדירים `comments: false` ב-front matter שלהם לא מציגים את הווידג'ט. דפי רשימת הפוסטים שנוצרים על ידי תוסף ה-blog משתמשים בתבנית שאינה כוללת את קטע התגובות, ולכן הווידג'ט מופיע בפוסטים בבלוג ולא ברשימות.

#### תצוגה מקדימה של האתר

הפעילו את השרת המקומי עם `mkdocs serve` ופתחו דף שבו תגובות מופעלות. הווידג'ט מופיע מתחת לתוכן הדף.

התצוגה המקדימה המקומית והאתר המפורסם משתמשים באותו `urlId` עבור דף, ולכן תגובות שפורסמו בתצוגה המקדימה מתווספות לשרשור של הדף המפורסם.