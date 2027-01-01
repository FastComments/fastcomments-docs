Otwórz projekt w Lovable i wyślij następującą wiadomość na czacie projektu. Przed wysłaniem wprowadź te zmiany:

- Zastąp `demo` swoim identyfikatorem tenant, który jest widoczny we [fragmencie kodu na Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Zastąp `https://example.com` adresem Twojej opublikowanej aplikacji.
- Zastąp "blog post page" stroną, która ma mieć komentarze.

[inline-code-attrs-start title = 'Prompt dla czatu projektu Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable dodaje pakiety do zależności projektu i pisze komponent.

Jeśli projekt zawiera już sekcję komentarzy wygenerowaną przez Lovable, poproś Lovable na czacie projektu o jej usunięcie, aby na stronie nie wyświetlały się dwie sekcje komentarzy.