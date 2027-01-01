Eklenti, yeni yorumları, düzenlemeleri ve silmeleri FastComments'ten WordPress veritabanına bir WP-Cron olayı olan `fastcomments_cron_hook` ile kopyalar. Bu kopya, yedekler ve WordPress yorumlarını okuyan eklentiler için saklanır. Ziyaretçilere yorumlar FastComments üzerinden gösterilir, bu nedenle senkronizasyon zamanlaması ziyaretçilerin gördüklerini etkilemez.

#### WordPress VIP Cron'u Nasıl Çalıştırır

WordPress VIP, WP-Cron olaylarını Cron Control eklentisiyle çalıştırır. Bir çalıştırıcı, zamanı gelen olayları her 30 saniyede bir kontrol eder ve bunları web isteklerine hizmet veren konteynerlerden ayrı konteynerlerde çalıştırır. Sayfa görüntülemeleri cron'u tetiklemez ve `wp-cron.php` devre dışıdır ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

FastComments senkronizasyonu standart WP-Cron işlevlerini kullanır ve herhangi bir Cron Control yapılandırması gerektirmez. Site trafiğinden veya sayfa önbelleğinden bağımsız olarak zamanlandığı şekilde çalışır.

#### Senkronizasyon Aralığı

Aralık, FastComments eklenti sayfasındaki `Advanced Settings` altında `Sync Interval` ile ayarlanır:

- Her 24 saatte bir (varsayılan)
- Her saat
- Her 15 dakikada bir
- Her 5 dakikada bir

WordPress VIP'in dokümantasyonu, 15 dakikadan daha sık çalışan cron olaylarının [sitelerin performansını önemli ölçüde etkileyebileceğini](https://docs.wpvip.com/technical-references/code-review/vip-warnings/) belirtir. 15 dakika veya daha uzun bir aralık kullanın.

#### İlk Yorum Yüklemesi

Mevcut yorumlar yüklenirken kurulum sayfası kapatılırsa, yükleme `fastcomments_send_comments_continue_hook` kancası üzerindeki tek seferlik olaylarla devam eder. Her olay yaklaşık 15 saniye boyunca yorum gönderir ve bir sonrakini planlar; tüm yorumlar yüklenene kadar bu şekilde devam eder.

#### Senkronizasyon Olayını Kontrol Etme

VIP-CLI ile senkronizasyon olayını ve bir sonraki çalışma zamanını listeleyebilir veya hemen çalıştırabilirsiniz:

[inline-code-attrs-start title = 'FastComments Senkronizasyon Olayını Kontrol Etme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Çoklu site ağında siteyi seçmek için `--url=<site-url>` ekleyin.

Senkronizasyon, FastComments eklenti sayfasından `Manually Sync` ile de başlatılabilir. FastComments'in duraklatıldığı bir ortamda olay, senkronizasyon yapmadan sonlanır; bu, [Ortamlar ve Veri Senkronizasyonu](#wordpress-vip-environments) bölümünde açıklanmıştır.