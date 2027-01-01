Відкрийте проєкт у Lovable і надішліть наступне повідомлення в чат проєкту. Перед відправленням внесіть ці зміни:

- Замініть `demo` на ваш ID орендаря, який показано у [фрагменті коду у вашому акаунті FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Замініть `https://example.com` на адресу вашого опублікованого застосунку.
- Замініть "blog post page" на сторінку, яка має містити коментарі.

[inline-code-attrs-start title = 'Промпт для чату проєкту Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable додає пакети до залежностей проєкту та створює компонент.

Якщо проєкт уже має розділ коментарів, згенерований Lovable, попросіть Lovable в чаті проєкту видалити його, щоб на сторінці не відображалося два розділи коментарів.