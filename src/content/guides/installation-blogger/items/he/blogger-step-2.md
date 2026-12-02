בקוד ערכת העיצוב, מצאו את התג `<data:post.body/>`. Blogger מחליף תג זה בתוכן של כל פוסט. הדביקו את הקוד הבא מיד אחריו:

[inline-code-attrs-start title = 'Blogger FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

כאשר אתם מחוברים ל-FastComments, קטע הקוד מכיל את מזהה ה-tenant שלכם במקום `demo`. אם הוא עדיין מציג `tenantId: 'demo'`, התחברו וטענו מחדש את הדף הזה, או החליפו את `demo` במזהה ה-tenant שלכם.

לחצו על `Save` כדי לשמור את ערכת העיצוב.

הקוד פועל כדלקמן:

- `<b:if cond='data:blog.pageType == "item"'>` מגביל את הווידג'ט לדפי פוסט בודדים. Blogger מדווח על סוג דף `item` עבור דפי פוסטים, `index` עבור דף הבית, ו-`archive` עבור דפי ארכיון, ולכן הווידג'ט אינו מוצג בדפים המציגים מספר פוסטים.
- המאפיינים `expr:` כותבים את מזהה הפוסט, הקישור הקבוע והכותרת לתוך אלמנט המיכל. `data:post.id` הוא מזהה הפוסט המספרי ומשמש כ-`urlId`, כך ששרשור התגובות נשאר מחובר לפוסט גם אם הקישור הקבוע שלו משתנה. `data:post.url` נשמר כקישור לפוסט בהתראות ובכלי הניהול.
- ערכות עיצוב של Blogger הן מסמכי XML. השורות `//<![CDATA[` ו-`//]]>` מסמנות את הסקריפט כנתוני תווים כך שמנתח ערכת העיצוב לא ינסה לקרוא אותו כ-markup.

אם ערכת העיצוב מכילה את `<data:post.body/>` יותר מפעם אחת, הוסיפו את הקוד אחרי אחד מהם בלבד. הווידג'ט מוצג באלמנט הראשון עם המזהה `fastcomments-widget` בדף.

פתחו כל פוסט שפורסם כדי לוודא שווידג'ט התגובות מופיע מתחת לתוכן הפוסט.