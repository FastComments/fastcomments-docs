#### עדכון

התוסף מתעדכן על ידי החלפת התיקייה שלו במאגר. בענף חדש:

[inline-code-attrs-start title = 'עדכון תוסף FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

דוחפים את הענף ופותחים בקשות משיכה כמו בהתקנה הראשונה. התוסף מזהה את הגרסה החדשה בבקשת ה-WordPress הראשונה לאחר הפריסה ומעדכן את טבלאות מסד הנתונים שלו במידת הצורך. החיבור ל-FastComments והגדרות התוסף נשמרים.

הלוח `Plugins` של לוח הבקרה VIP מציג עדכונים זמינים עבור תוספים שנפרסו ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### הסרה

השבתת התוסף מסירה את אסימון החיבור ממסד הנתונים של WordPress ומבטלת את תזמון אירוע הסנכרון. קוד זה מופעל רק כאשר התוסף מושבת במסך `Plugins`. הסרת השורה מ-`plugin-loader.php` אינה מפעילה אותו, והאסימון והאירוע המתוזמן נשארים במסד הנתונים.

כדי להסיר תוסף שהופעל בקוד:

1. הסירו את השורה `wpcom_vip_load_plugin()` מ-`/client-mu-plugins/plugin-loader.php` ופרסמו. שמרו על התיקייה `plugins/fastcomments`.
2. במסך `Plugins`, לחצו על `Activate` תחת FastComments אם התוסף אינו פעיל, ולאחר מכן לחצו על `Deactivate`.
3. מחקו את התיקייה `plugins/fastcomments` מהמאגר ופרסמו.

תגובות שסונכרנו ל-WordPress נשארות במסד הנתונים של WordPress, ואזור התגובות של ערכת העיצוב מוצג שוב. תגובות בחשבון ה-FastComments שלכם אינן נמחקות. כדי להעתיק תחילה תגובות אחרונות ל-WordPress, הריצו `Manually Sync` לפני הסרת התוסף.