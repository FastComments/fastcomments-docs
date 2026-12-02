כאשר מספר מקטעים משתמשים באותה תבנית פריסה (layout), ניתן להוסיף את הווידג'ט לפריסה פעם אחת במקום לכל תבנית של רשומה. הפריסה מוצגת גם עבור תבניות שאינן שייכות לרשומה, ולכן יש לעטוף את הקוד בבדיקה של המשתנה `entry`:

[inline-code-attrs-start title = 'קטע קוד לפריסה של Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft מספק את המשתנה `entry` כאשר הוא מציג בקשה לכתובת URL של רשומה. הדבר כולל רשומות במקטעים בודדים (single sections), כגון דף בית שנבנה כ-single, ולכן גם דפים אלה יציגו את הווידג'ט. כדי להגביל תגובות למקטעים ספציפיים, הוסיפו את הווידג'ט לתבניות של אותם מקטעים כמתואר ב-[הוספת הווידג'ט לתבנית הרשומה](#craft-cms-add-widget) במקום זאת.

תבנית שמקצה משתנה משלה בשם `entry` באמצעות `{% set %}` גם תעבור בדיקה זו.

השתמשו בשיטה זו או בשיטת המקטעים הנפרדים, אך לא בשתיהן, כדי שהווידג'ט לא יוצג פעמיים באותו דף.