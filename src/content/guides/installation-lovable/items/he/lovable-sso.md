אם מבקרים מתחברים לאפליקציית ה-Lovable שלכם, Secure SSO מאפשר להם להגיב עם חשבון האפליקציה שלהם. אלמנט ה-`CommentWidget` מקבל אז גם prop בשם `sso` המכיל נתונים חתומים על המשתמש. הפורמט מתואר ב-[תיעוד Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

החתימה היא hash מסוג HMAC-SHA256 שנוצר עם [סוד ה-API של FastComments](https://fastcomments.com/auth/my-account/api-secret) שלכם. יש ליצור אותה בקוד צד שרת:

- אפליקציות Lovable חדשות יותר, שמשתמשות ב-TanStack Start, מריצות קוד צד שרת כפונקציות שרת בתוך האפליקציה.
- אפליקציות React ו-Vite ישנות יותר מריצות קוד צד שרת כפונקציות edge.

אל תשימו את סוד ה-API בקומפוננטה, בשום קוד אחר שרץ בדפדפן, או בהודעה בצ'אט של הפרויקט. הוסיפו אותו ב-Lovable תחת `More` → `Secrets`. אל תאחסנו אותו במשתנה שמתחיל ב-`VITE_`, מכיוון ש-Lovable כולל את הערכים האלה בקוד הדפדפן.

לאחר הוספת הסוד עם השם `FASTCOMMENTS_API_SECRET`, תארו את הפיצ'ר בצ'אט של הפרויקט:

[inline-code-attrs-start title = 'Prompt for Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

בדקו את הקוד שנוצר לפני הפרסום. את סוד ה-API יש לקרוא רק בקוד צד שרת, ואת המשתמש יש לקבל מהסשן בצד השרת. פונקציה שחותמת פרטי משתמש שנשלחו מהדפדפן תאפשר למבקר להגיב בשם משתמש אחר.