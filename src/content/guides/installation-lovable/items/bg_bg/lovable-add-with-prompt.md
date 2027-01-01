Отворете проекта в Lovable и изпратете следното съобщение в чата на проекта. Преди да го изпратите, направете следните промени:

- Заменете `demo` с вашия tenant ID, който е показан в [кодовия фрагмент във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).
- Заменете `https://example.com` с адреса на вашето публикувано приложение.
- Заменете "blog post page" със страницата, която трябва да има коментари.

[inline-code-attrs-start title = 'Подсказващо съобщение за чата на проекта в Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable добавя пакетите към зависимостите на проекта и създава компонента.

Ако проектът вече има секция за коментари, генерирана от Lovable, поискайте от Lovable в чата на проекта да я премахне, така че страницата да не показва две секции за коментари.