If visitors sign in to your Lovable app, Secure SSO lets them comment with their app account. The `CommentWidget` element then also receives an `sso` prop that contains signed data about the user. The format is described in the [Secure SSO documentation](/guide-customizations-and-configuration.html#sso-secure).

The signature is an HMAC-SHA256 hash created with your [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). It must be created in server code:

- Newer Lovable apps, which use TanStack Start, run server code as server functions in the app.
- Older React and Vite apps run server code as edge functions.

Do not put the API secret in a component, in any other code that runs in the browser, or in a message in the project chat. Add it in Lovable under `More` → `Secrets`. Do not store it in a variable that starts with `VITE_`, because Lovable includes those values in the browser code.

After adding the secret with the name `FASTCOMMENTS_API_SECRET`, describe the feature in the project chat:

[inline-code-attrs-start title = 'Prompt for Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Review the generated code before publishing. The API secret should be read only in server code, and the user should come from the server-side session. A function that signs user details sent by the browser would let a visitor comment as another user.
