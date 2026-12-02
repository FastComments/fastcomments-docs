Kinsta, tam sayfaları sunucu düzeyinde önbelleğe alır ve Edge Caching etkinleştirildiğinde Cloudflare ağı üzerinde de önbelleğe alır. FastComments, her iki önbellekle de istisna veya önbellek kuralı gerektirmeden çalışır.

#### Anonim Ziyaretçiler

Eklenti, `cdn.fastcomments.com` adresinden yüklenen ve `FastCommentsUI` çağıran bir betikle birlikte bir `<div id="fastcomments-widget">` öğesi çıktısı verir. Yorumlar ziyaretçinin tarayıcısında yüklenir, HTML'e gömülmez. WordPress'te oturum açmamış ziyaretçiler için sayfadaki widget yapılandırması yalnızca gönderiyi tanımlar, dolayısıyla aynı önbelleğe alınmış sayfa hepsine sunulabilir. Yeni yorumlar önbellek temizlenmeden görünür.

#### Oturum Açmış Kullanıcılar ve SSO

Eklentide SSO etkinleştirildiğinde, sayfa HTML'i oturum açmış WordPress kullanıcısının SSO yükünü içerir. Kinsta, oturum açmış kullanıcılara önbelleğe alınmış sayfaları sunmaz:

- Kinsta'nın sunucu önbelleği, WordPress oturum açma çerezlerini algılar ve bu istekler için önbelleği atlar ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching, bir kullanıcının oturum açmış olduğu her durumda önbelleği atlar ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Bu nedenle bir kullanıcının SSO yükü asla önbelleğe alınmış bir sayfada saklanmaz veya başka bir ziyaretçiye sunulmaz. SSO kurulumu [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklanmıştır.

#### Önbelleği Temizleme

Eklentiyi yükledikten, yapılandırdıktan veya kaldırdıktan sonra önbelleği temizleyin, böylece önbelleğe alınmış sayfalar değişikliği alır. Önbelleğe alınmış sayfalar varsayılan olarak 24 saat sonra sona erer.

- MyKinsta'da `Sites > sitename > Caching > Server Caching` bölümüne gidin ve `Clear cache` düğmesine tıklayın. Edge Caching etkinse, `Caching > Edge Caching` altında da temizleyin; bu yalnızca edge önbelleğini temizler.
- WordPress yönetim panelinde, yönetici araç çubuğundaki `Clear Caches` düğmesine tıklayın veya sol gezinmedeki `Kinsta Cache` sayfasını kullanın. Her ikisi de Kinsta'nın sitelerine yüklediği Kinsta MU eklentisi tarafından sağlanır.
- SSH üzerinden WP-CLI ile `wp kinsta cache purge --all` komutunu çalıştırın.

FastComments yönetim panelinde yapılan widget özelleştirmeleri önbellek temizliği gerektirmez, çünkü widget bunları tarayıcıda yükler.