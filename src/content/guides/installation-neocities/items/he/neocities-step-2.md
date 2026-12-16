הדביקו את הקוד הבא לקובץ במקום שבו אמור להיות אזור התגובות, למשל ממש לפני תגית הסגירה `</body>`:

[inline-code-attrs-start title = 'קוד FastComments עבור Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

כאשר אתם מחוברים ל-FastComments, קטע הקוד מכיל את מזהה ה-tenant שלכם במקום `demo`. אם הוא עדיין מציג `tenantId: 'demo'`, התחברו וטענו מחדש את הדף הזה, או החליפו את `demo` במזהה ה-tenant שלכם.

ה-`<div>` הוא הקונטיינר שאליו הווידג'ט מוצג. כדי למקם את אזור התגובות במקום אחר בדף, הזיזו את ה-`<div>` והשאירו את שתי תגיות ה-`<script>` אחריו.