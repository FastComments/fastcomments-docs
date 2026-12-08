Paket dört modül türü kurar. Joomla, siz yapana kadar bunları hiçbir sayfaya yerleştirmez.

| Modül | Açıklama |
|---|---|
| **FastComments - Widget** | Herhangi bir sayfada yorumlar, canlı sohbet, iş birliği sohbeti veya görsel sohbet. |
| **FastComments - Recent Comments** | Siteniz genelindeki en son yorumlar. |
| **FastComments - Recent Discussions** | En son tartışma etkinliğine sahip sayfalar. |
| **FastComments - Top Pages** | En çok yorum yapılan sayfalarınız. |

## Modül ekleme

1. `Content > Site Modules` bölümüne gidin ve `New` düğmesine tıklayın.
2. `FastComments - ...` modüllerinden birini seçin.
3. Kenar çubuğu gibi bir şablon konumu seçin.
4. Görüntülendiği sayfaları ve kimlerin göreceğini seçmek için **Menu Assignment** ve **Access** seçeneklerini kullanın.
5. Kaydedin.

Modüller eklentinin Tenant ID, bölge ve SSO ayarlarını kullanır. Recent Comments, Recent Discussions ve Top Pages kendi Tenant ID değerlerini ayarlayabilir; Recent Comments ve Recent Discussions gösterilecek öğe sayısını (1 ile 50 arasında) ayarlayabilir. Advanced sekmesi, çekirdek modüllerin Layout, Module Class ve Caching seçeneklerini içerir.

<div class="screenshot white-bg">
    <div class="title">Kenar Çubuğunda Recent Comments</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Kenar Çubuğunda Recent Comments" />
</div>

## Widget modülü

<div class="screenshot white-bg">
    <div class="title">Site Genelinde Canlı Sohbet Olarak Ayarlanmış Widget Modülü</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Site Genelinde Canlı Sohbet Olarak Ayarlanmış Widget Modülü" />
</div>

| Ayar | Açıklama |
|---|---|
| **Widget** | Yorumlar, Canlı Sohbet, İş Birliği Sohbeti, İş Birliği Sohbeti + Yorumlar veya Görsel Sohbet. |
| **Thread Identifier** | Boş bırakılırsa her sayfa kendi thread'ine sahip olur: bir makale sayfası makalenin thread'ini, diğer sayfalar kendi URL'lerini kullanır. Bir değer girilirse modülün göründüğü her sayfa o thread'i paylaşır; örneğin site genelinde canlı sohbet için `site-chat`. |
| **Content Selector** | İş Birliği Sohbeti ve Görsel Sohbet için, eklenecek öğenin CSS seçicisi. |

Widget modülü, FastComments'i eklentinin kapsamadığı sayfalara (iletişim sayfaları, kategori sayfaları ve üçüncü taraf bileşenler gibi) yerleştirir. Bir makale sayfasında, makalenin thread'ine farklı bir widget ekleyebilir; örneğin eklentinin yorumlarının yanına bir canlı sohbet. Aynı thread için sayfanın zaten gösterdiği bir widget'ı tekrarlamaz; dolayısıyla eklentinin yorumları gösterdiği bir makaledeki Yorumlar modülü hiçbir şey render etmez.