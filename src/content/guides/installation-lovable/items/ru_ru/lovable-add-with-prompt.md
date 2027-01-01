Откройте проект в Lovable и отправьте следующее сообщение в чат проекта. Перед отправкой внесите эти изменения:

- Замените `demo` на ID вашего тенанта, который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Замените `https://example.com` на адрес вашего опубликованного приложения.
- Замените "blog post page" на страницу, на которой должны быть комментарии.

[inline-code-attrs-start title = 'Промпт для чата проекта Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable добавит пакеты в зависимости проекта и напишет компонент.

Если в проекте уже есть раздел комментариев, сгенерированный Lovable, попросите Lovable в чате проекта удалить его, чтобы на странице не отображалось два раздела комментариев.