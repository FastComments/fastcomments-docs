Eklenti, FastComments'taki yeni yorumları, düzenlemeleri ve silmeleri bir WP-Cron olayı olan `fastcomments_cron_hook` ile WordPress veritabanına kopyalar. Aralık, FastComments eklenti sayfasındaki `Advanced Settings` altındaki `Sync Interval` ile ayarlanır: her 24 saatte bir (varsayılan), her saat başı, her 15 dakikada bir veya her 5 dakikada bir. Büyük bir ilk yorum içe aktarımı da tek seferlik WP-Cron olayları aracılığıyla arka planda devam eder.

#### Varsayılan WP-Cron Davranışı

Varsayılan olarak, WP-Cron bir sayfa yüklendiğinde zamanı gelen olayları kontrol eder, bu nedenle olaylar yalnızca site trafik aldığında çalışır. WP Engine, düşük trafiği bir olayın zamanlanan zamanını kaçırmasının en yaygın nedeni olarak belgeler ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Sayfa önbelleğinden sunulan sayfa görüntülemeleri PHP tarafından işlenmez ve WP-Cron'u tetiklemez, dolayısıyla anonim trafiğin çoğunun önbelleğe alındığı bir sitede FastComments senkronizasyonu seçilen aralıktan daha sonra çalışabilir.

#### Alternatif Cron'u Etkinleştirme

WP Engine'in Alternate Cron'u, sunucuda her dakika `wp-cron.php` dosyasını isteyen ve zamanı gelen olayları çalıştıran bir hizmettir. Eklentinin aktif olduğu her ortam için etkinleştirin:

1. WP Engine User Portal'da `Sites` sayfasına gidin ve ortamı seçin.
2. Sol menüden `Utilities` öğesine tıklayın. `Advanced` açılır menüsünü genişletmeniz gerekebilir.
3. `Alternate cron` düğmesini açın.

Alternate Cron, ortamın `wp-config.php` dosyasına `define( 'DISABLE_WP_CRON', true );` satırını ekler. Bu satırı manuel olarak eklemek Alternate Cron'u etkinleştirmez.

Alternate Cron, WP Engine'in parola korumasıyla çalışır. Temel kimlik doğrulama gibi diğer yöntemlerle korunan ortamlarda çalışmaz, çünkü `wp-cron.php` herkese açık olarak erişilebilir kalmalıdır. WP-Cron ayrıca temel kimlik doğrulamasının arkasındaki sitelerde de çalışmaz.

#### Senkronizasyon Olayını Kontrol Etme

SSH üzerinden, senkronizasyon olayını ve bir sonraki çalışma zamanını WP-CLI ile listeleyin veya hemen çalıştırın:

[inline-code-attrs-start title = 'FastComments Senkronizasyon Olayını Kontrol Et'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Bir senkronizasyon, FastComments eklenti sayfasından `Manually Sync` ile de başlatılabilir.