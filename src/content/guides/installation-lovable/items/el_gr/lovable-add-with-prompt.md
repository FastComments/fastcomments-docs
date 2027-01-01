Ανοίξτε το project στο Lovable και στείλτε το παρακάτω μήνυμα στο chat του project. Πριν το στείλετε, κάντε αυτές τις αλλαγές:

- Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Αντικαταστήστε το `https://example.com` με τη διεύθυνση της δημοσιευμένης εφαρμογής σας.
- Αντικαταστήστε το "blog post page" με τη σελίδα που πρέπει να έχει σχόλια.

[inline-code-attrs-start title = 'Prompt για το chat του project στο Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Το Lovable προσθέτει τα πακέτα στις dependencies του project και γράφει το component.

Αν το project έχει ήδη ένα τμήμα σχολίων που δημιούργησε το Lovable, ζητήστε από το Lovable στο chat του project να το αφαιρέσει, ώστε η σελίδα να μην εμφανίζει δύο τμήματα σχολίων.