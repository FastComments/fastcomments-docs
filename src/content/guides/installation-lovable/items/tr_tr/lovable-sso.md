Ziyaretçiler Lovable uygulamanıza giriş yapıyorsa, Secure SSO onların uygulama hesaplarıyla yorum yapmasını sağlar. `CommentWidget` öğesi daha sonra kullanıcı hakkında imzalanmış veriler içeren bir `sso` prop'u da alır. Format [Secure SSO dokümantasyonunda](/guide-customizations-and-configuration.html#sso-secure) açıklanmıştır.

İmza, [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) ile oluşturulan bir HMAC-SHA256 hash'idir. Sunucu kodunda oluşturulmalıdır:

- TanStack Start kullanan daha yeni Lovable uygulamaları, sunucu kodunu uygulama içindeki server function'lar olarak çalıştırır.
- Daha eski React ve Vite uygulamaları, sunucu kodunu edge function olarak çalıştırır.

API secret'ı bir bileşene, tarayıcıda çalışan başka herhangi bir koda veya proje sohbetindeki bir mesaja koymayın. Lovable'da `More` → `Secrets` altına ekleyin. `VITE_` ile başlayan bir değişkende saklamayın, çünkü Lovable bu değerleri tarayıcı koduna dahil eder.

Secret'ı `FASTCOMMENTS_API_SECRET` adıyla ekledikten sonra, özelliği proje sohbetinde açıklayın:

[inline-code-attrs-start title = 'Secure SSO için istem'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Yayınlamadan önce oluşturulan kodu inceleyin. API secret yalnızca sunucu kodunda okunmalı ve kullanıcı sunucu tarafındaki session'dan gelmelidir. Tarayıcı tarafından gönderilen kullanıcı detaylarını imzalayan bir fonksiyon, bir ziyaretçinin başka bir kullanıcı olarak yorum yapmasına izin verirdi.