מדריך זה מוסיף את ווידג'ט התגובות החיות של FastComments למאמרים באתר בסיס ידע של Document360, באמצעות הגדרת ה-JavaScript המותאם אישית של האתר.

אתר בסיס ידע של Document360 הוא יישום עמוד בודד (Single Page Application). כאשר קורא פותח מאמר אחר, רק תוכן המאמר מוחלף, והעמוד אינו נטען מחדש. הקוד במדריך זה פועל באירוע `articleload` של Document360, כך שכל מאמר מציג את שרשור התגובות שלו.

הוספת JavaScript מותאם אישית דורשת חשבון משתמש עם הרשאות ניהול לפורטל בסיס הידע.

ל-Document360 יש אינטגרציות מובנות עבור מערכות התגובות Disqus ו-Commento. אם אחת מהן מופעלת, כבו אותה כפי שמתואר ב[שלב 1](#document360-turn-off-existing-comments).

מדריך זה דורש חשבון FastComments. [ניתן ליצור חשבון כאן.](https://fastcomments.com/auth/tenant-signup?packageId=flex)