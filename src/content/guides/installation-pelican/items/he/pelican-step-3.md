יצירת האתר והפעלת השרת המקומי מתיקיית השורש של הפרויקט:

[inline-code-attrs-start title = 'תצוגה מקדימה של האתר'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

פתחו מאמר בכתובת `http://localhost:8000/`. הווידג\'ט מופיע מתחת למאמר.

האפשרות `--autoreload` עוקבת אחר התוכן, קובץ ההגדרות וערכת העיצוב. היא אינה עוקבת אחר התיקיות ב-`THEME_TEMPLATES_OVERRIDES`, ולכן יש להפעיל מחדש את הפקודה לאחר עריכת `theme_overrides/article.html`.

#### SITEURL בפיתוח ובייצור

פרויקט שנוצר עם `pelican-quickstart` כולל שני קבצי הגדרות:

- `pelicanconf.py` משמש לפיתוח מקומי ומגדיר `SITEURL = ""`. התבנית אז משמיטה את `url`, והווידג\'ט משתמש בכתובת העמוד בדפדפן.
- `publishconf.py` משמש לאתר המפורסם. הגדירו את `SITEURL` בקובץ זה לכתובת האתר, כולל `https://` וללא לוכסן בסוף.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` מייבא את ההגדרות מ-`pelicanconf.py`, ולכן אין צורך לחזור על `THEME_TEMPLATES_OVERRIDES`.

צרו את גרסת הייצור של האתר עם `publishconf.py`, ואז פרסמו את תיקיית `output` באמצעות תהליך העבודה הרגיל שלכם:

[inline-code-attrs-start title = 'יצירת אתר הייצור'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

ה-`urlId` של מאמר זהה בשתי הגרסאות, ולכן תגובות שנשלחו בתצוגה המקדימה המקומית מתווספות לשרשור התגובות של המאמר המפורסם.