PressCACHE, Pagely'nin NGINX tabanlı sayfa önbelleğidir. FastComments widget'ı ziyaretçinin tarayıcısında oluşturulur: önbelleğe alınmış HTML, `<div id="fastcomments-widget">` öğesi ve `cdn.fastcomments.com` adresinden yüklenen bir betik içerir (EU hesapları için `cdn-eu.fastcomments.com`). WordPress'e giriş yapmamış ziyaretçiler için sayfadaki widget yapılandırması yalnızca gönderiyi tanımlar, dolayısıyla aynı önbelleğe alınmış sayfa tüm ziyaretçilere sunulabilir. Yeni yorumlar önbellek temizliği olmadan görünür.

#### Etkinleştirmeden Sonra Önbelleği Temizleme

Eklenti etkinleştirilmeden önce önbelleğe alınmış sayfalar, temanın önceki yorum bölümünü hâlâ içerir. PressCACHE, bir gönderi değiştirildiğinde veya yayınlandığında [ilgili sayfaları otomatik olarak temizler](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work), ancak bir eklentiyi etkinleştirmek hiçbir gönderiyi değiştirmez. FastComments kurulumu tamamlandıktan sonra, tüm önbelleğe alınmış sayfaları bir kez temizleyin; Pagely'nin [temizleme talimatlarındaki](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) yöntemlerden birini kullanarak:

- WordPress yönetim paneli: `Pagely` öğesine tıklayın, ardından `App Dashboard` öğesine tıklayın ve `Purge All Caches + CDN` düğmesine basın.
- Atomic kontrol paneli: Sol menüden `Apps` öğesine tıklayın, uygulamayı seçin, uygulamanın adının altındaki CDN simgesine tıklayın ve `Purge Cache` öğesine tıklayın. `Last Purged` tarihi geçerli saate güncellenir.
- SSH üzerinden WP-CLI, sitenin ana dizininden ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Pagely Sayfa Önbelleğini ve CDN\'i Temizle'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Giriş Yapmış Kullanıcılar ve SSO

Eklentinin SSO seçeneği etkinleştirildiğinde, her sayfa WordPress'e giriş yapmış kullanıcı için bir SSO yükü içerir. PressCACHE, WordPress'e giriş yapmış ziyaretçilere önbelleğe alınmış sayfaları sunmaz ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), dolayısıyla bir kullanıcının SSO yükünü içeren bir sayfa başka bir ziyaretçiye sunulmaz.

Pagely, giriş yapmış kullanıcılara önbelleğe alınmış sayfaları sunan bir anahtar dahil [özel önbellek anahtarları](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules) kurabilir. FastComments SSO etkinleştirilmişken giriş yapmış kullanıcılar için sayfaları önbelleğe alan bir kural kullanmayın.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN), CSS, JavaScript, görseller ve yazı tipleri gibi sitenin statik varlıklarını dağıtır. FastComments betiği ve widget'ın API istekleri sitenin alan adına değil FastComments sunucularına gider, dolayısıyla PressCDN bunları önbelleğe almaz.