Wagtail כוללת תכונת תגובות בעורך הדפים. עורכים משתמשים בה כדי להשאיר הערות על שדות של דף ולהשיב זה לזה בממשק הניהול. תגובות אלה אינן מוצגות למבקרי האתר, ואין להן קשר ל-FastComments. ניתן להשתמש בשתיהן באותו אתר.

תגובות המנהלים מופעלות כברירת מחדל. הן נשלטות על ידי הגדרת Django:

[inline-code-attrs-start title = 'כיבוי תגובות המנהלים של Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

להגדרה זו אין השפעה על הווידג\'ט של FastComments. תגובות FastComments מנוהלות ב[חשבון FastComments](https://fastcomments.com/auth/my-account) שלך, ולא בממשק הניהול של Wagtail.