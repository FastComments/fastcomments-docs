Material for MkDocs כולל את התבנית `partials/comments.html` בסוף תוכן העמוד. הגרסה המקורית של העיצוב לקובץ זה ריקה.

העתיקו את הקוד הבא אל `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

התבנית מפיקה כותרת, שמתורגמת על ידי העיצוב לשפת האתר, ומיכל ריק. המאפיין `data-page` של המיכל מכיל את הערכים עבור העמוד הנוכחי:

- `urlId` מזהה את שרשור התגובות של העמוד. זהו הנתיב של העמוד בתוך האתר, למשל `/guide/install/`, או `/` עבור עמוד הבית. עמוד יכול להגדיר ערך אחר באמצעות `comments_id`, כפי שמתואר ב-[Moving or Renaming Pages](#mkdocs-moving-pages).
- `url` הוא הכתובת המלאה של העמוד, שנוצרת מ-`site_url`.
- `pageTitle` הוא הכותרת המוצגת עבור העמוד בכלי הפיקוח.

המסנן `tojson` מבצע escaping לערכים, כך שמרכאות בכותרת לא ישברו את ה-markup. שמרו על המרכאות הבודדות סביב ערך `data-page`, מכיוון שה-JSON מכיל מרכאות כפולות.

`page.url` אינו כולל את הנתיב שהוגדר ב-`site_url`. אם אתם מפרסמים מספר עותקים של התיעוד עם אותו חשבון FastComments, למשל תיקייה אחת לכל גרסה, עמודים עם אותו נתיב ישתפו שרשור. כדי להפריד ביניהם, הוסיפו קידומת לערך, למשל `"/v2/" ~ page.url`.