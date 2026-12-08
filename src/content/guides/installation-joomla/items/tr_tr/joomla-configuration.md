Eklenti ayarları `System > Manage > Plugins > Content - FastComments` bölümündedir. Modüller eklentinin Tenant ID, bölge ve SSO ayarlarını kullanır, dolayısıyla bunların girilmesi gereken tek yer burasıdır.

<div class="screenshot white-bg">
    <div class="title">Eklenti Ayarları</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Eklenti Ayarları" />
</div>

## Plugin sekmesi

| Ayar | Açıklama |
|---|---|
| **Tenant ID** | [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) adresinden alınan FastComments Tenant ID'niz. Zorunludur. |
| **API Secret** | Aynı sayfadan alınır. Güvenli SSO, sayfa senkronizasyonu ve yazar e-postaları için gereklidir. |
| **Data Region** | fastcomments.com hesapları için **United States**, eu.fastcomments.com hesapları için **European Union**. **Custom**, özel bir dağıtım için CDN URL ve Site URL alanlarını gösterir. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments veya Image Chat. Commenting Styles bölümüne bakın. |
| **Comment Counts in Listings** | Kategori, blog, öne çıkanlar ve arşiv görünümlerinde her makalenin yorum sayısını gösterir. |

## Where to Show sekmesi

| Ayar | Açıklama |
|---|---|
| **Who Sees Comments** | Ziyaretçinin yorumları ve sayıları görebilmesi için gereken görüntüleme erişim düzeyi. Varsayılan olarak Public. |
| **Categories** | Tüm kategoriler, yalnızca seçili kategoriler veya seçili olanlar hariç tüm kategoriler. Alt kategoriler otomatik olarak dahil edilmez. |

Yorumları bir kullanıcı grubuyla sınırlamak için **Who Sees Comments** seçeneğini kullanın. Sağ sütundaki eklentinin kendi **Access** ayarı Public olarak kalmalıdır, çünkü FastComments webhooks siteye misafir olarak ulaşır.

Her makale, makale düzenleyicisindeki FastComments sekmesinden bu kuralları geçersiz kılabilir. Per-Article Settings bölümüne bakın.

## Thread tanımlayıcıları

Her makalenin yorum thread'i, makalenin sayısal ID'sini kullanarak `joomla-article-<id>` ile tanımlanır; böylece makalenin başlığı, takma adı veya kategorisi değiştiğinde thread aynı kalır. Thread ile birlikte gönderilen sayfa URL'si, `utm_source` gibi takip parametreleri olmadan makalenin kanonik URL'sidir.

<sup>Not!</sup> Yorum widget'ı yalnızca tek makale görünümünde render edilir. Kategori, blog, öne çıkanlar ve arşiv görünümlerinde **Comment Counts in Listings** açık olduğunda bir yorum sayısı gösterilir.