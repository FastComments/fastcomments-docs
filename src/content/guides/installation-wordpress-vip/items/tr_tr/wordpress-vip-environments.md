Bir WordPress VIP uygulamasının bir üretim (production) ortamı vardır ve üretim dışı ortamlara sahip olabilir. Her yeni ortam, `go-vip.net` veya `go-vip.co` alt alan adı olan bir kolaylık alan adına (convenience domain) sahiptir. Üretim dışı bir ortam, kolaylık alan adını koruyabilir veya özel bir alan adı kullanabilir. Üretim ortamının yayına alınabilmesi için özel bir alan adına sahip olması gerekir ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Veri Senkronizasyonu

Bir veri senkronizasyonu, bir ortamın veritabanının tamamını diğerine kopyalar ve kaynak ortamın alan adlarını hedef ortamın alan adlarıyla değiştirir ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Veritabanı, FastComments eklenti ayarlarını ve eklentiyi FastComments hesabınıza bağlayan token'ı içerir. Üretimden senkronize edilmiş bir ortam, üretimle aynı yorum dizilerini yükler; çünkü eklenti her yorum dizisini WordPress yazı ID'sine göre tanımlar.

3.20.0 sürümünden itibaren, eklenti sitenin bağlantının kurulduğu adresten farklı bir adreste çalıştığını algılar. Bu algılama, alan adı değişiminden etkilenmez. Eklenti, o ortamda yorum ve kullanıcı senkronizasyonunu durdurur ve WordPress yönetim panelinde üç seçenek sunan bir bildirim gösterir:

- `This is a copy`: senkronizasyon kapalı kalır ve bu ortamda yorumlar salt okunur olur. Üretim dışı ortamlar için bunu kullanın.
- `The site moved`: bağlantı bu adrese taşınır ve senkronizasyon burada devam eder. Eski adresteki site senkronizasyonu durdurur.
- `This is a new site`: site FastComments'ten ayrılır ve kurulum yeniden başlar. WordPress'teki yorumlar korunur.

Bir seçim yapılmadan önce, üretim dışı ortamlarda yorumlar salt okunurdur. `wp_get_environment_type()` fonksiyonu bu ortamlarda `development`, `staging` veya `local` döndürür ve eklenti, `production` dışındaki herhangi bir ortam türünde değişen adreste yorumları salt okunur yapar.

Seçim, ortamın veritabanında saklanır. Üretimden yapılan bir sonraki veri senkronizasyonu bunun üzerine yazar ve bildirim tekrar görünür.

#### Üretim Dışı Ortamları Salt Okunur Tutma

Her veri senkronizasyonundan sonra seçim yapmak zorunda kalmadan tüm üretim dışı ortamlarda FastComments'i duraklatmak için `/vip-config/vip-config.php` dosyasında `FASTCOMMENTS_SAFE_MODE` sabitini tanımlayın:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Bu sabit `true` olarak ayarlandığında, senkronizasyon kapalıdır, mevcut yorumlar salt okunur olarak gösterilir ve bildirime gerek kalmaz. Sabitin `true` olduğu bir ortamda FastComments kurulumu tamamlanamaz.

#### Üretim Dışı Bir Ortamda Yorum Göndermeyi Test Etme

Yorum göndermeyi test etmek için, o ortamda `FASTCOMMENTS_SAFE_MODE` sabitini tanımsız bırakın. Veritabanı bağlı bir üretim ortamından kopyalandıysa, `This is a new site` seçeneğini seçin. Ardından kurulumu çalıştırın ve ortamı ayrı bir FastComments hesabına bağlayın; böylece test yorumları üretim yorum dizilerine eklenmez.

#### Bir Siteyi Yayına Alma

VIP Dashboard'da özel bir alan adını birincil alan adı olarak ayarlamak, veritabanındaki kolaylık alan adını değiştirir. Eklenti, üretim ortamı kolaylık alan adını kullanırken bağlandıysa, bu bir adres değişikliğidir. Ziyaretçiler üretim ortamında hâlâ yorum gönderebilir, ancak senkronizasyon duraklatılır. Devam ettirmek için WordPress yönetim panelinde `The site moved` seçeneğini seçin.