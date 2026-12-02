ניתן לשנות את העיצוב וההתנהגות של הווידג'ט כך שיתאימו לאתר שלכם, בין אם בדף ההתאמה האישית של הווידג'ט של FastComments ובין אם על ידי הוספת אפשרויות לאובייקט ההגדרות בקטע הקוד (snippet).

ראו את [תיעוד ההתאמה האישית](/guide-customizations-and-configuration.html) לרשימת האפשרויות הזמינות.

כדי להציג משתמשי Craft מחוברים כמחברי התגובות, השתמשו ב-[FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). האש (hash) של אימות ה-SSO הוא האש מסוג HMAC-SHA256 המחושב באמצעות סוד ה-API שלכם ב-FastComments, ולכן יש ליצור אותו בקוד PHP בצד השרת ולהעביר אותו לתבנית. אל תחשבו אותו ב-JavaScript בדפדפן ואל תחשפו את סוד ה-API בפלט של התבנית.