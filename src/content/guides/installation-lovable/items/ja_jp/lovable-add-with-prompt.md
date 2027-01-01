Lovableでプロジェクトを開き、プロジェクトチャットに以下のメッセージを送信してください。送信前に、以下の変更を行ってください:

- `demo` を、[FastCommentsアカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code)に表示されているテナントIDに置き換えてください。
- `https://example.com` を、公開済みアプリのアドレスに置き換えてください。
- "blog post page" を、コメントを表示したいページに置き換えてください。

[inline-code-attrs-start title = 'Lovableプロジェクトチャット用のプロンプト'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovableがパッケージをプロジェクトの依存関係に追加し、コンポーネントを作成します。

プロジェクトにすでにLovableが生成したコメントセクションがある場合は、プロジェクトチャットでLovableにその削除を依頼してください。そうしないと、ページにコメントセクションが2つ表示されてしまいます。