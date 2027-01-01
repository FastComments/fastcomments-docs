פתחו את הפרויקט ב-Lovable ושלחו את ההודעה הבאה בצ'אט של הפרויקט. לפני השליחה, בצעו את השינויים הבאים:

- החליפו את `demo` במזהה ה-tenant שלכם, המוצג ב-[קטע הקוד בחשבון ה-FastComments שלכם](https://fastcomments.com/auth/my-account/get-acct-code).
- החליפו את `https://example.com` בכתובת האפליקציה המפורסמת שלכם.
- החליפו את "blog post page" בעמוד שאמור לכלול תגובות.

[inline-code-attrs-start title = 'הפרומפט לצ\'אט של פרויקט ה-Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable מוסיף את החבילות לתלויות הפרויקט וכותב את הקומפוננטה.

אם לפרויקט כבר יש אזור תגובות ש-Lovable יצר, בקשו מ-Lovable בצ'אט של הפרויקט להסיר אותו, כדי שהעמוד לא יציג שני אזורי תגובות.