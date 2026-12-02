WP Engine, sayfaları varsayılan olarak 600 saniye (10 dakika) boyunca önbelleğe alır ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments widget'ı ziyaretçinin tarayıcısında oluşturulur: önbelleğe alınmış HTML, `<div id="fastcomments-widget">` öğesini ve `cdn.fastcomments.com` kaynağından yüklenen bir betiği içerir (AB hesapları için `cdn-eu.fastcomments.com`). WordPress'te oturum açmamış ziyaretçiler için sayfadaki widget yapılandırması yalnızca gönderiyi tanımlar, dolayısıyla aynı önbelleğe alınmış sayfa tümüne sunulabilir. Yeni yorumlar önbelleği temizlemeden görünür.

#### Etkinleştirmeden Sonra Önbelleği Temizleme

Eklenti etkinleştirilmeden önce önbelleğe alınmış sayfalar, önbellek girdilerinin süresi dolana kadar temanın önceki yorum bölümünü içerir. Bunları hemen güncellemek için FastComments kurulumu tamamlandıktan sonra önbelleği bir kez temizleyin; [Manage Server and Browser Caching](https://wpengine.com/support/cache/) sayfasındaki iki yöntemden birini kullanarak:

- WordPress yönetim paneli: ana menüdeki `WP Engine` sekmesine tıklayın, `Caching` seçeneğini seçin ve `Clear All Caches` düğmesine tıklayın.
- User Portal: `Sites` sayfasında ortam adına tıklayın, sol menüden (`Manage` altında) `Cache` seçeneğini seçin ve `Clear all caches` seçeneğini belirleyin.

`Clear All Caches`, etkinleştirildiğinde Edge Full Page Cache'i de temizler.

#### Oturum Açmış Kullanıcılar ve SSO

Eklentinin SSO seçeneği etkinleştirildiğinde, her sayfa oturum açmış WordPress kullanıcısı için bir SSO yükü içerir. WP Engine'in varsayılan önbellek dışlama kuralları, adında `wordpress_` içeren ve değeri ayarlanmış bir çereze sahip tüm istekleri kapsar; bu, `wordpress_logged_in_` çerezini de kapsar ve WP Engine, [oturum açmış kullanıcı oturumlarının sayfa önbelleğini atladığını](https://wpengine.com/support/cookies-and-php-sessions/) belirtir. Bu nedenle, bir kullanıcının SSO yükünü içeren bir sayfa başka bir ziyaretçiye sunulmaz.

Aynı dışlama, kurulum sayfasından gönderilen ve yöneticinin oturum açma çereziyle iletilen eklentinin REST API istekleri için de geçerlidir.

#### Edge Full Page Cache ve CDN

Edge Full Page Cache (EFPC), Global Edge Security veya Advanced Network üzerindeki alan adları için sayfa HTML'ini WP Engine'in ağında önbelleğe alır. WP Engine'in belgeleri, EFPC'nin özel çerez dışlamalarına uymadığını ve üyelik ile LMS eklentilerinden gelen sayfalar gibi PHP'de kişiselleştirilmiş içerik üreten sayfaların onunla doğru çalışmayabileceğini belirtir. Alan adı için EFPC etkinse ve FastComments SSO açıksa, oturum açmış sayfaların paylaşılmadığını kontrol edin: WordPress'te oturum açın ve bir gönderi açın, ardından aynı gönderiyi özel bir tarayıcı penceresinde açın. Özel penceredeki widget, sizi oturum açmış olarak göstermemelidir.

WP Engine CDN, sitenin statik varlıklarını sunar. FastComments betiği ve widget'ın API istekleri sitenin alan adına değil, FastComments sunucularına gider; bu nedenle WP Engine CDN bunları önbelleğe almaz.