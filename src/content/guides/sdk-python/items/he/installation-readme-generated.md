### התקנה מ-GitHub

התקינו ישירות מתג גרסה (מומלץ, ניתן לשחזור מלא):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

הצמידו את התג ולא ענף כדי שהבניות יהיו דטרמיניסטיות. אותה צורה עובדת גם ב-`requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

לכל [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) עם תג יש גם קובץ wheel בנוי מצורף, אם אתם מעדיפים להתקין ישירות חבילה בינארית.

### תוכן הספרייה

ספרייה זו מכילה שני מודולים: את לקוח ה-API המחולל ואת ספריית הליבה של Python, המכילה כלים שנכתבו באופן ידני כדי להקל על העבודה עם ה-API, כולל תמיכה ב-SSO.

- [תיעוד ספריית לקוח ה-API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [תיעוד ספריית הליבה, כולל דוגמאות SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### ממשקי API ציבוריים מול מאובטחים

בלקוח ה-API ישנן שלוש מחלקות: `DefaultApi`, `PublicApi` ו-`ModerationApi`. ה-`DefaultApi` מכיל שיטות הדורשות את מפתח ה-API שלכם, וה-`PublicApi` מכיל שיטות שניתן לקרוא להן ישירות מדפדפן/מכשיר נייד וכדומה ללא אימות. ה-`ModerationApi` מספק חבילה נרחבת של ממשקי API לניהול חי ומהיר. כל שיטה ב-`ModerationApi` מקבלת פרמטר `sso` ויכולה לבצע אימות באמצעות SSO או קוקי סשן של FastComments.com.