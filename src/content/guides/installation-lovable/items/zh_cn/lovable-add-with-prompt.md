在 Lovable 中打开项目，并在项目聊天中发送以下消息。发送之前，请进行以下修改：

- 将 `demo` 替换为你的租户 ID，可在 [FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code) 中查看。
- 将 `https://example.com` 替换为你已发布应用的地址。
- 将 "blog post page" 替换为需要显示评论的页面。

[inline-code-attrs-start title = '用于 Lovable 项目聊天的提示词'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable 会将这些包添加到项目的依赖中，并编写该组件。

如果项目中已经有 Lovable 生成的评论区，请在项目聊天中要求 Lovable 将其移除，以免页面上显示两个评论区。