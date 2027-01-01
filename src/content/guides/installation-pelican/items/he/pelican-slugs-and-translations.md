התבנית משתמשת ב-slug של המאמר כ-[urlId](/guide-customizations-and-configuration.html#url-id) של שרשור התגובות שלו. השרשור נשאר מחובר למאמר כאשר התאריך או הקטגוריה שלו משתנים, או כאשר משנים את הגדרת `ARTICLE_URL`.

#### שינוי Slug

כברירת מחדל, Pelican מייצר את ה-slug מהכותרת כאשר מאמר לא מגדיר אחד. שינוי הכותרת משנה אז את ה-slug, והמאמר טוען שרשור חדש וריק. הגדירו את השדה `Slug` במטא-דאטה של המאמר כדי לשמור על slug קבוע:

[inline-code-attrs-start title = 'מאמר עם Slug קבוע'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

תגובות שפורסמו תחת slug קודם נשמרות תחת אותו slug.

#### מאמרים מתורגמים

Pelican מתייחס למאמרים עם אותו slug וערכי `lang` שונים כתרגומים זה של זה. מכיוון שתרגומים חולקים slug, כל גרסאות השפה של מאמר מציגות את אותו שרשור תגובות.

כדי לתת לכל שפה שרשור משלה, החליפו את שורת `urlId` ב-`theme_overrides/article.html` בקוד הבא:

[inline-code-attrs-start title = 'שרשור אחד לכל שפה'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

קבלו את ההחלטה הזו לפני שהאתר מקבל תגובות. שינוי פורמט ה-`urlId` מאוחר יותר מנתק מאמרים מהשרשורים הקיימים שלהם.

אם מגדירים את `ARTICLE_TRANSLATION_ID` לשדה אחר מ-`slug`, לתרגומים יכולים להיות slugs שונים, ולכל slug יש שרשור משלו.