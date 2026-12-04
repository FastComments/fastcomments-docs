אובייקט `FeedPost` מייצג פוסט בפיד של FastComments. פיד הוא זרימה של פוסטים עם שרשורי תגובות משלהם, המוצגים על ידי ווידג'ט ה-Feed. לכל פוסט יש מחבר, תוכן עשיר אופציונלי, מדיה וקישורים, וניתן לתייג אותו כך שניתן יהיה לסנן פיד.

המבנה של אובייקט `FeedPost` הוא כדלקמן:

[inline-code-attrs-start title = 'מבנה FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. הצגת פוסטים מחזירה זאת כ-id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** המזהה של משתמש FastComments או SSO שכתב את הפוסט. **/
    fromUserId?: string
    /** ממולא מהמשתמש כאשר לא הוגדר. **/
    fromUserDisplayName?: string | null
    /** READONLY. ממולא מהמשתמש. **/
    fromUserAvatar?: string | null
    /** משמש לסינון פיד. **/
    tags?: string[]
    /** נשמר לשימושכם. פידים ממוינים תמיד מהחדש לישן. **/
    weight?: number
    /** צמדי מפתח/ערך חופשיים לשימושכם. **/
    meta?: Record<string, string>
    /** HTML מנוקה. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. סוג תגובה מול מספר. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** לאן מקשר פריט המדיה בלחיצה. **/
    linkUrl?: string
    /** רשומה אחת לכל גרסה. הווידג'ט בוחר את המתאים ביותר. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** טקסט הקישור, כמו "הירשמו עכשיו". **/
    text?: string
    /** כותרת המוצגת עם הקישור. **/
    title?: string
    /** תיאור המוצג עם הקישור. **/
    description?: string
    url?: string
}
[inline-code-end]

הערות:

- חלק מהשדות הללו מסומנים כ-`READONLY` - הם מוחזרים על ידי ה-API אך לא ניתן להגדיר אותם.
- התגובות על פוסט הן תגובות רגילות שה-`urlId` שלהן הוא `post:` ואחריו מזהה הפוסט. השתמשו בערך זה עם ה-Comment API כדי לקרוא או ליצור תגובות על פוסט.