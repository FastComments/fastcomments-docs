Отворите пројекат у Lovable-у и пошаљите следећу поруку у ћаскању пројекта. Пре слања, урадите ове измене:

- Замените `demo` са вашим ID-ом станара (tenant ID), који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).
- Замените `https://example.com` са адресом ваше објављене апликације.
- Замените "blog post page" са страницом на којој треба да буду коментари.

[inline-code-attrs-start title = 'Промпт за ћаскање Lovable пројекта'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable додаје пакете у зависности пројекта и пише компоненту.

Ако пројекат већ има секцију за коментаре коју је Lovable генерисао, замолите Lovable у ћаскању пројекта да је уклони, како страница не би приказивала две секције за коментаре.