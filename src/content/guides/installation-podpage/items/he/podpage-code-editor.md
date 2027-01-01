העורך החזותי של Podpage יכול לשכתב HTML שנכתב באופן ידני כאשר הדף נשמר. Podpage מתאר את תצוגת המקור `<>` כמתאימה להטמעות ולקטעי קוד קטנים, ומספק עורך קוד עבור דפים שבהם ה-HTML חייב להישאר בדיוק כפי שנכתב.

אם הווידג'ט מפסיק להופיע לאחר עריכת הדף, ייתכן שהעורך החזותי שינה את קוד FastComments. כדי למנוע זאת, העבירו את הדף לעורך הקוד:

1. בלוח הבקרה של Podpage, עברו אל `Pages`, פתחו את הדף המותאם אישית ולחצו על `Edit Page`.
2. לחצו על `Switch to the code editor` בחלק העליון של העורך. Podpage שומר את הדף ופותח אותו מחדש בעורך הקוד.
3. בדקו שקוד FastComments שלם, ואם לא - הדביקו אותו שוב.
4. לחצו על `Save`.

מעבר חזרה לעורך החזותי עלול לגרום לו לשכתב או להסיר חלקים מה-HTML של הדף בפעם הראשונה שהדף נשמר.

#### דפי Canvas

דף מותאם אישית שה-`Page Style` שלו מוגדר ל-`Canvas` אינו מכיל עמודת תוכן, ולכן הווידג'ט ממלא את כל רוחב הדף. דפי Podpage טוענים את Bootstrap 4, ולכן ניתן להעניק לווידג'ט את רוחב התוכן הסטנדרטי על ידי הצבת קוד FastComments בתוך אלמנט עם המחלקה `container`:

[inline-code-attrs-start title = 'מיכל עבור דף Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Paste the FastComments code here -->
</div>
[inline-code-end]