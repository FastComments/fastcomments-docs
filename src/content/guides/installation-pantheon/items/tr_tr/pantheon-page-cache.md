Pantheon'un Global CDN'i tam sayfaları önbelleğe alır. FastComments, hem WordPress hem de Drupal üzerinde önbellek kuralları veya hariç tutmalar olmadan onunla çalışır.

#### Anonim Ziyaretçiler

WordPress eklentisi ve Drupal modülü, `cdn.fastcomments.com` adresinden yüklenen ve `FastCommentsUI` çağıran bir kapsayıcı öğe ve bir betik çıktılar. Yorumlar ziyaretçinin tarayıcısında yüklenir, HTML'e gömülmez. Sayfadaki widget yapılandırması, bir sayfanın her anonim ziyaretçisi için aynıdır, dolayısıyla önbelleğe alınmış sayfalar tüm anonim ziyaretçiler için doğrudur ve önbellek temizlenmeden yeni yorumlar görünür.

Drupal modülü ayrıca çıktısına `user` önbellek bağlamını ve `config:fastcomments.settings` önbellek etiketini ekler; böylece Drupal'ın kendi render önbelleği widget'ı kullanıcı bazında değiştirir ve modül ayarları kaydedildiğinde geçersiz kılar.

#### Oturum Açmış Kullanıcılar ve SSO

SSO etkinleştirildiğinde, sayfa HTML'i oturum açmış kullanıcının SSO yükünü içerir. Global CDN, oturum çerezi taşıyan istekleri önbelleğe almaz. Pantheon'un önbellek bozucu çerez desenleri listesi şunları içerir ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, Drupal'ın `SESS` ve `SSESS` oturum çerezleriyle eşleşir.
- `wordpress[A-Za-z0-9_]*`, WordPress'in `wordpress_logged_in_` çereziyle eşleşir.

Oturum açmış kullanıcılardan gelen istekler önbelleği atlar, dolayısıyla bir SSO yükü asla önbelleğe alınmış bir sayfada saklanmaz veya başka bir ziyaretçiye sunulmaz. Çerez listesi Pantheon tarafından tüm platform için ayarlanır ve site bazında değiştirilemez.

#### Önbelleği Temizleme

FastComments'u bir ortamda etkinleştirdikten, yapılandırdıktan veya kaldırdıktan sonra o ortamın önbelleğini temizleyin:

- Site Dashboard'da ortamı açın ve `Clear Caches` düğmesine tıklayın. Bu, ortamın önbelleklerini ve Global CDN'i temizler.
- Terminus ile:

[inline-code-attrs-start title = 'Canlı Önbelleği Temizle'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Panelden Live'a dağıtım yaparken, `Clear Caches` seçeneği dağıtımın bir parçası olarak önbelleği temizler. FastComments panelinde yapılan widget özelleştirmeleri önbellek temizlemeyi gerektirmez, çünkü widget bunları tarayıcıda yükler.