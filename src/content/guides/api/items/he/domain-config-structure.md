אובייקט `DomainConfig` מייצג תצורה עבור דומיין של טננט.

המבנה של אובייקט `DomainConfig` הוא כדלקמן:

[inline-code-attrs-start title = 'מבנה תצורת דומיין'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** דומיין, לא URL, כמו "fastcomments.com" או "www.example.com". ניתן לכלול תת-דומיין אם רוצים להגביל לתת-דומיין. מקסימום 1000 תווים. **/
    domain: string
    /** שם השולח (From-Name) המשמש בעת שליחת מיילים. **/
    emailFromName?: string
    /** כתובת השולח (From-Email) המשמשת בעת שליחת מיילים. ודאו ש-SPF מוגדר כך שיאפשר ל-mail.fastcomments.com לשלוח מיילים בשם הדומיין המוגדר בתכונה זו. **/
    emailFromEmail?: string
    /** READONLY. מתי האובייקט נוצר. **/
    createdAt: string
    /** הלוגו המשויך לדומיין זה. משמש במיילים. השתמשו ב-HTTPS. **/
    logoSrc?: string
    /** לוגו קטן יותר המשויך לדומיין זה. השתמשו ב-HTTPS. **/
    logoSrc100px?: string
    /** כתובת ה-unsubscribe המשמשת בתחתית כל מייל שנשלח. חייבת להיות https, על אחד מהדומיינים המוגדרים שלכם או תת-דומיין שלהם. תומך במשתנה "[userId]". משתמשי SSO מקושרים אליו ישירות. משתמשים אחרים מבוטלים מהרשמה על ידי FastComments תחילה, ולאחר מכן מועברים אליו. ראו "להתאמה אישית של מיילים" למטה. **/
    footerUnsubscribeURL?: string
    /** הכותרות המשמשות בכל מייל שנשלח. שימושי למשל להגדרת כותרות הקשורות ל-unsubscribe לשיפור קצבי ההגעה. רשומת List-Unsubscribe תומכת במשתנה "[userId]" ומשמשת רק עבור משתמשי SSO. **/
    emailHeaders?: Record<string, string>
    /** השבתת כל קישורי ה-unsubscribe. לא מומלץ, עלול לפגוע בקצבי ההגעה. **/
    disableUnsubscribeLinks?: boolean
    /** תצורת DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תצורת DKIM'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** שם הדומיין ברשומת ה-DKIM שלכם. **/
    domainName: string
    /** בורר המפתח (key selector) של DKIM לשימוש. **/
    keySelector: string
    /** המפתח הציבורי, בפורמט PEM. מוחזר בתגובות GET. **/
    publicKey: string
    /** @deprecated כבר לא מוחזר בתגובות API. מתקבל בכתיבה לצורך תאימות לאחור. **/
    privateKey?: string
}
[inline-code-end]

### עבור אימות

תצורת הדומיין משמשת לקביעת אילו אתרים יכולים לארח את הווידג'ט של FastComments עבור החשבון שלכם. זוהי צורה בסיסית
של אימות, כלומר הוספה או הסרה של תצורות דומיין כלשהן יכולה להשפיע על זמינות ההתקנה של FastComments שלכם
בסביבת הייצור.

אל תסירו ואל תעדכנו את התכונה `domain` של `Domain Config` עבור דומיין שנמצא כרגע בשימוש, אלא אם ההשבתה של אותו דומיין היא המטרה.

לפעולה זו אותה התנהגות כמו הסרת דומיין מ-[/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

שימו לב גם שהסרת דומיין מממשק המשתמש `My Domains` תסיר גם כל תצורה מתאימה עבור אותו דומיין שאולי נוספה דרך ממשק זה.

### להתאמה אישית של מיילים

קישור ה-unsubscribe בתחתית המייל, ותכונת ה-unsubscribe בלחיצה אחת המוצעת על ידי לקוחות מייל רבים, ניתנים להגדרה דרך API זה על ידי הגדרת `footerUnsubscribeURL` ו-`emailHeaders`, בהתאמה.

ניתן להגדיר את `footerUnsubscribeURL` גם ללא ה-API, בעמוד [My Domains](https://fastcomments.com/auth/my-account/configure-domains) תחת **Show Advanced Options**, בסעיף **Unsubscribe Page** עבור כל דומיין.

`footerUnsubscribeURL` חייב להיות כתובת `https://` שהמארח שלה הוא אחד מהדומיינים המוגדרים שלכם, או תת-דומיין שלהם. לדוגמה, אם `example.com` מוגדר, גם `https://example.com/unsubscribed` וגם `https://www.example.com/unsubscribed` מותרים. כתובות אחרות נדחות עם קוד השגיאה `footer-unsubscribe-url-invalid`.

התנהגות `footerUnsubscribeURL` תלויה במשתמש המקבל את המייל:

- **משתמשי SSO** מקושרים ישירות לכתובת שלכם, כאשר `[userId]` מוחלף במזהה משתמש ה-SSO שלהם. האתר שלכם אחראי לביטול ההרשמה שלהם, למשל על ידי הגדרת `optedInNotifications` ל-`false` ב-`SSOUser` דרך ה-API.
- **כל שאר המשתמשים**, כמו מגיבים אורחים, מקושרים תחילה ל-FastComments, מכיוון שרק FastComments יכול לאמת את הבקשה עבורם. FastComments מבטל את הרשמתם מכל מיילי ההתראות על תגובות ולאחר מכן מפנה אותם לכתובת שלכם, כך שתוכלו להציג את האישור באתר שלכם. אין צורך בהתחברות. אם הקישור פג תוקף, FastComments מציג עמוד שגיאה משלו במקום להפנות.

ה-unsubscribe בלחיצה אחת מלקוחות מייל ממשיך לעבוד עבור כל משתמש. משתמשים שאינם משתמשי SSO תמיד מקבלים את הכותרות `List-Unsubscribe` ו-`List-Unsubscribe-Post` של FastComments, גם אם `emailHeaders` מגדיר כותרות משלו, מכיוון שלנקודת הקצה שלכם אין דרך לאמת את הבקשות שלהם. לקוחות מייל שולחים בקשות בלחיצה אחת ברקע, ולכן הן אף פעם לא מופנות מחדש.

### עבור DKIM

לאחר הגדרת רשומות ה-DKIM DNS שלכם, פשוט עדכנו את ה-DomainConfig עם תצורת ה-DKIM שלכם באמצעות המבנה המוגדר.