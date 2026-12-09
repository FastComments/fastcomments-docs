הווידג\'ט שולח את הבקשות שלו לשרתי FastComments, ולכן פעילות התגובות אינה מופיעה בסטטיסטיקות התעבורה או ביומני הגישה של אתר WP Engine. היא מדווחת בחשבון ה-FastComments שלך.

#### מדידת פעילות תגובות

[דף ה-Analytics](https://fastcomments.com/auth/my-account/analytics) מדווח על הנתונים הבאים עבור החשבון:

- `Users Online`: מספר המבקרים שצופים כרגע בדפים המכילים את הווידג\'ט. ערך זה מתעדכן בזמן אמת.
- `Top Pages`: הדפים עם מספר התגובות הרב ביותר. `Sort by users online` מסדר את הרשימה לפי מבקרים נוכחיים במקום זאת.
- `Page Loads`: מספר הפעמים שדף המכיל את הווידג\'ט נפתח, לפי יום.
- `Comments Left`: כל התגובות שפורסמו, לפי יום, כולל תגובות שלא אושרו וספאם.
- `Votes Left`: הצבעות על תגובות, לפי יום.
- `Accounts Created`: מגיבים שהגיבו באתר בפעם הראשונה, ומשתמשי SSO חדשים, לפי יום.

המדדים היומיים מתעכבים עד דקה אחת. ראו [Site Analytics](/guide-analytics.html#analytics-site).

השוואת `Comments Left` ל-`Page Loads` נותנת את שיעור צפיות הפוסטים שמסתיימות בתגובה.

מייל התקציר הנשלח למנהלים ולמנחים (moderators) כולל גם את מספר התגובות החדשות, התגובות המאושרות, תגובות הספאם והמשתמשים החדשים לתקופה.

#### הצגת פעילות באתר

התוסף מחליף את ספירת התגובות של WordPress המוצגת ליד כל פוסט ברשימות פוסטים בספירה מ-FastComments. הספירות נטענות בבקשה אחת לכל דף לאחר טעינת הדף, ולכן דף ארכיון במטמון מציג ספירות עדכניות.

שלושה ווידג\'טים מציגים פעילות מכל רחבי האתר. כל אחד מהם זמין כ-shortcode וכווידג\'ט תחת `Appearance > Widgets`:

- `[fastcomments_recent_comments]` מציג את התגובות האחרונות ביותר. ראו [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` מציג את הפוסטים עם פעילות התגובות האחרונה ביותר. ראו [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` מציג את הפוסטים המגובים ביותר. ראו [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

ווידג\'טים אלה טוענים את התוכן שלהם בדפדפן, ולכן הם מציגים נתונים עדכניים בדפים המוגשים ממטמון הדפים של WP Engine.

#### החזרת מגיבים לאתר

FastComments מודיע למגיבים במייל כשמישהו מגיב לתגובתם או מזכיר אותם. מגיבים יכולים גם להירשם לפוסט ולקבל תגובות חדשות מיד, בתקציר שעתי או בתקציר יומי. מגיבים מחוברים רואים התראות תחת סמל הפעמון בווידג\'ט. ראו [Notifications](/guide-notifications.html).

מיילי ההתראות נשלחים על ידי FastComments ואינם משתמשים בהגדרות המייל של אתר ה-WordPress.

תגובות חדשות, הצבעות ותשובות מופיעות בזמן אמת עבור מבקרים שיש להם את הפוסט פתוח, ללא טעינה מחדש של הדף.

#### צמצום השלבים לתגובה

כאשר אפשרות ה-SSO של התוסף מופעלת, מבקרים המחוברים ל-WordPress יכולים להגיב עם חשבון ה-WordPress שלהם ואינם יוצרים חשבון נפרד. SSO מופעל תחת `SSO Settings` בדף התוסף של FastComments. ראו [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) ואת ההערות על משתמשים מחוברים בסעיף Page Cache של מדריך זה.

#### סקרים

כאשר `Enable Polls` מופעל בהגדרות ההתאמה האישית של הווידג\'ט, נוסף כפתור סקר לסרגל הכלים של התגובות. התוצאות מתעדכנות בזמן אמת עבור כל מי שצופה בפוסט. ראו את [תיעוד הסקרים](/guide-polls.html).