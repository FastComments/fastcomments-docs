הדביקו את הקוד הבא בתיבת קוד ההטמעה, ואז לחצו על **Next** ועל **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'קוד FastComments עבור Google Sites'; code-example-end]

שנו את שני הערכים המסומנים עבור כל דף:

- `urlId` מזהה את שרשור התגובות. השתמשו בערך שונה בכל דף, למשל `'about-page'` או `'contact-page'`. דפים שמשתמשים באותו `urlId` מציגים את אותו שרשור.
- `url` הוא הכתובת המפורסמת של הדף. הוא משמש לקישורים לדף, למשל במיילים של התראות.

Google Sites מריץ קוד הטמעה במסגרת נפרדת המוגשת מדומיין של Google, ולא בכתובת הדף של האתר שלכם. ללא `urlId`, הווידג'ט משתמש בכתובת של אותה מסגרת, שמשתנה בין טעינות דף, ולכן השרשור לא יימצא שוב. הגדירו `urlId` בכל הטמעה.