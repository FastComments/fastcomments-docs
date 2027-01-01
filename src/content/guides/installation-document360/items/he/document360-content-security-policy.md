ל-Document360 יש הגדרת Content Security Policy (CSP) אופציונלית שמגבילה אילו משאבים חיצוניים אתר בסיס הידע יכול לטעון. אם היא מופעלת, יש להוסיף את הדומיינים של FastComments למדיניות. אם היא אינה מופעלת, אין צורך בשינוי.

1. בפורטל בסיס הידע, עברו אל `Settings` > `Knowledge base site` > `Security`.
2. הוסיפו את `https://cdn.fastcomments.com` לשדה `Script source`.
3. הוסיפו את `https://fastcomments.com` לשדה `Frame source`.
4. לחצו על `Save`.

יש להפריד בין מספר דומיינים בשדה באמצעות פסיקים.

עבור חשבונות FastComments באזור ה-EU, השתמשו ב-`https://cdn-eu.fastcomments.com` וב-`https://eu.fastcomments.com` במקום זאת.

אם הווידג'ט אינו מופיע, פתחו את קונסולת המפתחים של הדפדפן בעמוד מאמר ובדקו אם יש הודעות שמזכירות `Content-Security-Policy`.