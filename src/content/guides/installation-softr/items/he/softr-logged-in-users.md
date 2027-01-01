קטעי הקוד במדריך זה אינם מחברים את FastComments לחשבונות משתמשים של Softr. מבקרים שמחוברים לאפליקציית Softr אינם מחוברים ל-FastComments באופן אוטומטי.

Softr מתעדת אובייקט `window.logged_in_user` עבור קוד מותאם אישית, עם המאפיינים `softr_user_email` ו-`softr_user_full_name`. ערכים אלה נקראים בדפדפן ואינם הוכחה לזהות המבקר.

חיבור מאובטח של חשבונות משתמשים דורש כניסה יחידה (SSO) עם מטען (payload) שנחתם בשרת. ראו את [תיעוד ה-SSO](/guide-customizations-and-configuration.html#sso).

אין למקם סוד API של FastComments בבלוק קוד מותאם אישית. הקוד בבלוק נשלח לדפדפן של כל מבקר בדף.