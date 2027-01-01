Open the project in Lovable and send the following message in the project chat. Before sending it, make these changes:

- Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).
- Replace `https://example.com` with the address of your published app.
- Replace "blog post page" with the page that should have comments.

[inline-code-attrs-start title = 'Prompt for the Lovable Project Chat'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable adds the packages to the project's dependencies and writes the component.

If the project already has a comment section that Lovable generated, ask Lovable in the project chat to remove it, so that the page does not show two comment sections.
