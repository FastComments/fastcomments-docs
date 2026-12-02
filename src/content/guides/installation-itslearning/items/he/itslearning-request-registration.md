כלי LTI 1.3 שאינו נמצא עדיין בספריית האפליקציות של itslearning חייב להירשם על ידי itslearning. התיעוד למפתחים של itslearning מתאר שני מסלולים:

- רישום בספריית האפליקציות. itslearning מוסיף כלי לספריית האפליקציות הגלובלית שלו כאשר לקוח משותף מבקש זאת. הבקשה עוברת דרך משרד ה־itslearning המקומי שלך.
- רישום לאתר בלבד. האפשרות לרשום אפליקציה משלך עבור האתר שלך בלבד יכולה להיפתח על ידי תמיכת ה־itslearning המקומית שלך.

צור קשר עם איש הקשר שלך בתמיכת itslearning, בקש אחד מהמסלולים הללו עבור FastComments, וספק את הערכים המפורטים להלן.

#### הגדרת הכלי של FastComments

itslearning מבקש מספק הכלי את הערכים הבאים:

| שדה itslearning | ערך FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### רמת פרטיות

רמת הפרטיות של itslearning עבור כלי מוגדרת כברירת מחדל ל־Anonymous. בקש רמת פרטיות ששולחת את שם המשתמש והאימייל שלו. FastComments משתמש בשם כשם התצוגה של המגיב ובאימייל לצורך התראות. כאשר לא נשלח שם, המגיבים מוצגים כ־"LMS User".

#### מזהה פריסה (Deployment ID)

itslearning יכול ליצור מזהה פריסה (Deployment ID) עבור כל אתר לקוח או להשתמש במזהה פריסה גלובלי אחד עבור הכלי. בקש מזהה פריסה עבור האתר שלך.

#### ערכים שitslearning מחזירה

לאחר הרישום, itslearning מספק:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

שמור ערכים אלה לשלב הבא.