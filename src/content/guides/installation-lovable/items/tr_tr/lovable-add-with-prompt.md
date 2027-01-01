Projeyi Lovable'da açın ve proje sohbetine aşağıdaki mesajı gönderin. Göndermeden önce şu değişiklikleri yapın:

- `demo` yerine, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen tenant ID'nizi yazın.
- `https://example.com` yerine yayınlanmış uygulamanızın adresini yazın.
- "blog post page" yerine yorumların görünmesini istediğiniz sayfayı yazın.

[inline-code-attrs-start title = 'Lovable Proje Sohbeti için İstem'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable, paketleri projenin bağımlılıklarına ekler ve bileşeni yazar.

Projede Lovable'ın oluşturduğu bir yorum bölümü zaten varsa, sayfada iki yorum bölümü görünmemesi için Lovable'dan proje sohbetinde bunu kaldırmasını isteyin.