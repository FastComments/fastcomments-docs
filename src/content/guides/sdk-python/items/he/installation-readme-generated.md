### התקנה מ-GitHub

התקנה ישירות מתג גרסה (מומלץ, ניתן לשחזור מלא):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

מומלץ לקבע את התג ולא ענף כדי שהבניות יהיו דטרמיניסטיות. אותה צורה עובדת גם ב-`requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

לכל [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) מתויג יש גם קובץ wheel בנוי מצורף, אם אתם מעדיפים להתקין ישירות חבילה בינארית.

### תוכן הספרייה

ספרייה זו מכילה שני מודולים: לקוח ה-API שנוצר אוטומטית וספריית הליבה של Python, המכילה כלי עזר שנכתבו באופן ידני כדי להקל על העבודה עם ה-API, כולל תמיכה ב-SSO.

- [תיעוד ספריית לקוח ה-API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [תיעוד ספריית הליבה, כולל דוגמאות SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### APIs ציבוריים מול מאובטחים

בלקוח ה-API יש שלוש מחלקות: `DefaultApi`, `PublicApi`, ו-`ModerationApi`. ה-`DefaultApi` מכיל שיטות הדורשות את מפתח ה-API שלכם, וה-`PublicApi` מכיל שיטות שניתן לקרוא להן ישירות מדפדפן/מכשיר נייד/וכו' ללא אימות. ה-`ModerationApi` מספק חבילה נרחבת של APIs לניהול מודרציה חיה ומהירה. כל שיטה ב-`ModerationApi` מקבלת פרמטר `sso` ויכולה לבצע אימות באמצעות SSO או עוגיית סשן של FastComments.com.