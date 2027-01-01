Lovable में प्रोजेक्ट खोलें और प्रोजेक्ट चैट में निम्नलिखित संदेश भेजें। भेजने से पहले, इन बदलावों को करें:

- `demo` को अपने tenant ID से बदलें, जो [आपके FastComments अकाउंट में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।
- `https://example.com` को अपने प्रकाशित ऐप के पते से बदलें।
- "blog post page" को उस पेज से बदलें जिस पर कमेंट होने चाहिए।

[inline-code-attrs-start title = 'Lovable प्रोजेक्ट चैट के लिए प्रॉम्प्ट'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable पैकेजों को प्रोजेक्ट की dependencies में जोड़ता है और कंपोनेंट लिखता है।

यदि प्रोजेक्ट में पहले से कोई कमेंट सेक्शन है जिसे Lovable ने बनाया है, तो प्रोजेक्ट चैट में Lovable से उसे हटाने के लिए कहें, ताकि पेज पर दो कमेंट सेक्शन न दिखें।