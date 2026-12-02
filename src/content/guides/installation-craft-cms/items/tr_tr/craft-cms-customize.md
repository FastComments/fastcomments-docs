Widget'ın stili ve davranışı, FastComments widget özelleştirme sayfasında veya snippet'teki yapılandırma nesnesine seçenekler ekleyerek sitenize uyacak şekilde değiştirilebilir.

Kullanılabilir seçenekler için [Özelleştirme Dokümantasyonu](/guide-customizations-and-configuration.html) sayfasına bakın.

Craft'ta oturum açmış kullanıcıları yorum yazarları olarak göstermek için [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure) kullanın. SSO doğrulama karması (hash), FastComments API gizli anahtarınızla hesaplanan bir HMAC-SHA256 karmasıdır, bu nedenle sunucu tarafındaki PHP kodunda oluşturulmalı ve şablona aktarılmalıdır. Bunu tarayıcı JavaScript'inde hesaplamayın veya API gizli anahtarını bir şablonun çıktısında göstermeyin.