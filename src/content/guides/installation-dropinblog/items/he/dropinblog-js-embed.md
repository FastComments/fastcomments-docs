סניפט ה-Smart Snippet עובד באתרים שמוסיפים את DropInBlog באמצעות הטמעת ה-JS שלו, כלומר את `Blog Script` ואת `Blog Container` מתוך `Code & Layout` ב-DropInBlog. זו השיטה המומלצת, מכיוון ש-DropInBlog מציב את אזור התגובות ישירות אחרי תוכן הפוסט.

אתר שמשתמש בהטמעת ה-JS יכול במקום זאת להוסיף את קוד FastComments לדף שלו עצמו, ליד הקוד של DropInBlog. השתמשו בכך כאשר אזור התגובות צריך להיות מוצב מחוץ לקונטיינר של הבלוג, למשל בחלק של פריסת הדף ש-DropInBlog לא מרנדר. אל תשתמשו בשתי השיטות יחד, אחרת אזור התגובות יתווסף פעמיים.

DropInBlog מציג את רשימת הפוסטים ואת כל פוסט באותו דף, ופותח פוסט על ידי הוספת `?p=` וה-slug של הפוסט לכתובת. הקוד הבא טוען את אזור התגובות רק כאשר הכתובת מכילה `?p=`, כך שרשימת הפוסטים ודפי הקטגוריות לא יציגו אחד. אם הבלוג משתמש ב-SEO Supercharger של DropInBlog לכתובות פוסט נקיות, הכתובות לא מכילות `?p=`, ולכן השתמשו במקום זאת ב-Smart Snippet.

הדביקו את הקוד לתוך ה-HTML של דף הבלוג, ישירות אחרי `Blog Container`:

[inline-code-attrs-start title = 'הטמעת JS של DropInBlog עם FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

השורה הראשונה היא `Blog Container` שכבר קיים בדף. השאירו את `Blog Script` של DropInBlog במקומו.

בשיטה זו אזור התגובות מופיע מתחת לכל מה ש-DropInBlog מרנדר עבור הפוסט, כולל הקישור `Back to Blog` והפוסטים הקשורים. כדי להציג אותו ישירות אחרי תוכן הפוסט, השתמשו ב-Smart Snippet.