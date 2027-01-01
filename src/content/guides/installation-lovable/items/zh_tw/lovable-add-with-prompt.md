在 Lovable 中開啟專案，並在專案聊天中傳送以下訊息。傳送之前，請先進行以下修改：

- 將 `demo` 替換為您的租戶 ID，可在[FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code)中找到。
- 將 `https://example.com` 替換為您已發佈應用程式的網址。
- 將「blog post page」替換為應顯示留言的頁面。

[inline-code-attrs-start title = 'Lovable 專案聊天的提示訊息'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable 會將這些套件加入專案的依賴項，並撰寫該元件。

如果專案中已經有 Lovable 產生的留言區，請在專案聊天中要求 Lovable 將其移除，以免頁面顯示兩個留言區。