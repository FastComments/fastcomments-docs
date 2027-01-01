WordPress VIP sayfa önbelleği, varsayılan olarak `200` yanıtlarını 30 dakika boyunca saklar ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments widget'ı ziyaretçinin tarayıcısında oluşturulur: önbelleğe alınmış HTML, `<div id="fastcomments-widget">` öğesini ve `cdn.fastcomments.com` (AB hesapları için `cdn-eu.fastcomments.com`) adresinden yüklenen bir betik içerir. WordPress'te oturum açmamış ziyaretçiler için sayfadaki widget yapılandırması yalnızca gönderiyi tanımlar, böylece aynı önbelleğe alınmış sayfa tüm ziyaretçilere sunulabilir. Yeni yorumlar önbellek temizlenmeden görünür.

#### Oturum Açmış Kullanıcılar ve SSO

Eklentinin SSO seçeneği etkinleştirildiğinde, her sayfa oturum açmış WordPress kullanıcısı için bir SSO yükü içerir. Oturum açmış WordPress kullanıcılarının istekleri sayfa önbelleğini atlar, böylece bir kullanıcının SSO yükünü içeren bir sayfa başka bir ziyaretçiye sunulmaz.

Aynı kural, eklentinin kurulum sayfası ve yöneticinin oturum açma çerezi ile gönderilen REST API istekleri için de geçerlidir.

#### Kurulumdan Sonra Önbelleği Temizleme

FastComments kurulumu tamamlanmadan önce önbelleğe alınmış sayfalar, önbellek girdileri sona erene kadar temanın önceki yorum bölümünü içerir. Belirli sayfaları hemen güncellemek için [sayfa önbelleği temizleme araçlarından](https://docs.wpvip.com/how-tos/flush-the-page-cache/) birini kullanın:

- WordPress yönetici araç çubuğu: oturum açmışken gönderiyi açın ve `Purge Page Cache` öğesine tıklayın.
- WordPress yönetici paneli: `VIP > Purge Cache` bölümüne gidin, `Purge a specific URL` seçeneğini seçin ve tam URL'yi girin.
- VIP Dashboard: ortamı seçin, `Performance > Cache` bölümüne gidin, satır başına bir tane olmak üzere en fazla 4.000 URL girin ve `Purge` seçeneğini seçin.
- VIP-CLI: URL'leri `cache purge-url` komutuna iletin:

[inline-code-attrs-start title = 'VIP-CLI ile Gönderileri Temizleme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` ayrıca tüm sitenin önbelleğini temizleme seçeneğine de sahiptir. WordPress VIP, tam temizliğin geçici kararsızlığa ve performans sorunlarına neden olabileceği konusunda uyarır. Önbelleğe alınmış sayfalar, bu işlem yapılmadan 30 dakika içinde güncellenir.