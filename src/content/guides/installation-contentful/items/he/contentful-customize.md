אפשרויות העיצוב וההגדרה של הווידג'ט מתוארות ב[תיעוד ההתאמה האישית](/guide-customizations-and-configuration.html).

עם ספריית Next.js, אפשרויות ההגדרה מועברות כ-props של רכיב `FastComments`. עם הסקריפט של VanillaJS, הן מתווספות לאובייקט שמועבר ל-`window.FastCommentsUI`. אפשרויות רבות ניתן לשנות גם ללא קוד, בדף התאמה אישית של הווידג'ט בחשבון ה-FastComments שלכם.

כדי להציג משתמשים מחוברים של האתר שלכם כמחברי התגובות, השתמשו ב[FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). האש אימות ה-SSO הוא האש מסוג HMAC-SHA256 המחושב באמצעות סוד ה-API של FastComments שלכם, ולכן יש ליצור אותו בקוד בצד השרת, למשל ברכיב שרת של Next.js, ולהעביר אותו לווידג'ט. אין לחשב אותו ב-JavaScript בדפדפן או לכלול את סוד ה-API בקוד בצד הלקוח.