Hexo טוען במהלך האתחול כל קובץ JavaScript בתיקיית `scripts` של האתר.

בתיקיית השורש של אתר ה-Hexo שלך (התיקייה שמכילה את `_config.yml`), צור תיקייה בשם `scripts` אם היא אינה קיימת. בתוכה, צור קובץ בשם `fastcomments.js`:

[inline-code-attrs-start title = 'מיקום הקובץ'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

השתמש בתיקיית `scripts` של האתר, ולא בתיקייה בתוך ערכת העיצוב, כדי שהקובץ יישמר כאשר ערכת העיצוב מתעדכנת או מוחלפת.