התגובות מנוהלות בעמוד [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) של FastComments במקום במסך `Comments` בניהול WordPress. עמוד הפלאגין של FastComments בניהול WordPress מקשר אליו. ההפניה המלאה היא [מדריך הניהול](/guide-moderation.html).

#### בחירת מידת הבדיקה

מספר התגובות שדורשות בדיקה תלוי בהגדרות האישור בעמוד [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` מציג תגובות מיד עם פרסומן, אלא אם זוהו כספאם. כאשר הגדרה זו כבויה, כל תגובה מוסתרת עד לאישור על ידי מנהל.
- `Only Auto Approve For Approved Users` דורש אישור רק לתגובה הראשונה של מגיב. לאחר שאחת מתגובותיו אושרה, תגובותיו הבאות מוצגות ללא בדיקה.
- `Only Auto Approve Verified Comments` דורש אישור רק עבור תגובות ממגיבים שלא אימתו את כתובת האימייל שלהם.
- `Automatically Un-Approve Flagged Comments` מסתיר תגובה לאחר שדווחה על ידי מספר הקוראים שהגדרת, כך שהקוראים יכולים להסיר תגובה לפני שמנהל רואה אותה.

הגדרות אלה מתוארות ב-[How Approvals Work](/guide-moderation.html#moderation-approvals) וב-[Flagging](/guide-moderation.html#flagging).

#### עבודה מול התור

- פעולות מרובות מאשרות, מוחקות, מסמנות כספאם או מסמנות כנבדקות את כל התגובות שנבחרו. `Select All` יכול להורחב לכל תגובה שתואמת למסנן הנוכחי, ולא רק לתגובות בעמוד הנוכחי. ראו [Bulk Actions](/guide-moderation.html#bulk-actions).
- ניתן לחסום מגיב מכל אחת מהתגובות שלו, לפי כתובת אימייל או לפי כתובת IP, באופן קבוע או באמצעות חסימת צל. ראו [Banning Users](/guide-moderation.html#banning-users).
- עמוד הניהול כולל [קיצורי מקלדת](/guide-moderation.html#keyboard-shortcuts), [מסננים](/guide-moderation.html#filters) ו[חיפוש](/guide-moderation.html#search).
- מילים בעייתיות מוסתרות באופן אוטומטי באמצעות רשימת מילים אסורות שניתן לערוך. ראו [Masking Profanity](/guide-moderation.html#profanity-mask).

פעולות הניהול חלות מיד על מבקרים שיש להם את העמוד פתוח. אין צורך בריקון מטמון של Pagely, מכיוון שהתגובות אינן חלק מה-HTML הממוסגר.

#### ניהול באמצעות אימייל

מנהלים ומנהלי תגובות יכולים לקבל אימייל סיכום יומי, שבועי או חודשי. הסיכום מפרט את שלוש התגובות האחרונות שדורשות בדיקה. לכל אחת יש קישורים לאישורה, לסימונה כספאם או לפתיחתה לתשובה, ללא צורך בהתחברות מראש. התדירות נקבעת בעמוד [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). ראו [Moderation Via Email](/guide-moderation.html#moderation-via-email).

אימיילים אלה נשלחים על ידי FastComments ואינם משתמשים בתצורת האימייל של אתר ה-WordPress.

#### ניהול מתוך הפוסט

מנהל שמחובר יכול לפעול על תגובה מתוך שרשור התגובות בפוסט עצמו: נעיצה, עריכה, מחיקה, מחיקה וחסימת המגיב, אישור או הסתרה, וסימון כספאם או לא ספאם. `Close Thread` בתפריט שבראש אזור התגובות עוצר תגובות חדשות באותו פוסט. ראו [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

פוסט עם `Allow comments` כבוי בעורך WordPress מציג את תגובותיו הקיימות במצב קריאה בלבד.

#### חלוקת העבודה

- מנהלי תגובות מתווספים עם שם וכתובת אימייל בעמוד [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). הם אינם זקוקים לחשבון WordPress באתר ה-Pagely. ראו [Adding Moderators](/guide-moderation.html#moderators-adding).
- כאשר אפשרות ה-SSO של הפלאגין מופעלת, משתמשי WordPress מחוברים לווידג'ט התגובות עם חשבון ה-WordPress שלהם. הוסיפו את מנהלי ה-WordPress שלכם ל-[Users & Administrators](https://fastcomments.com/auth/my-account/users) ואת מנהלי התגובות שלכם ל-Comment Moderators עם אותן כתובות אימייל.
- עמוד מנהלי התגובות מציג, עבור כל מנהל, את מספר התגובות שאושרו, נבדקו, נמחקו, נערכו וסומנו כספאם, ואת מספר המשתמשים שנחסמו. ראו [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) מגבילים אילו תגובות מנהל רואה.

#### ניהול אוטומטי ומנוהל

[AI Agents](/guide-ai-agents.html) מגיבים לאירועים כגון תגובה חדשה או סף דיווח, ויכולים לסמן ספאם, לחסום משתמשים ולכתוב תשובות. כל סוכן מתחיל במצב הרצה לבדיקה (dry run), שבו הוא מתעד את הפעולות שהיה נוקט מבלי לבצע אותן.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) הוא ניהול התור שלכם על ידי מנהלי תגובות של FastComments בהתאם להנחיותיכם.