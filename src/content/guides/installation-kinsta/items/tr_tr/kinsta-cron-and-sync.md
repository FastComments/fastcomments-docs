Eklenti, FastComments yorumlarını bir WP-Cron olayı olan `fastcomments_cron_hook` ile WordPress veritabanına geri kopyalar. Bu kopya, yedekler ve WordPress yorumlarını okuyan eklentiler için saklanır. Yorumlar ziyaretçilere FastComments üzerinden gösterilir, bu nedenle senkronizasyon zamanlaması ziyaretçilerin gördüklerini etkilemez.

#### Senkronizasyon Aralığı

Senkronizasyonun ne sıklıkla çalışacağını, eklentinin `Advanced Settings` sayfasındaki `Sync Interval` ayarıyla seçin:

- Her 24 saatte bir (varsayılan)
- Her saat başı
- Her 15 dakikada bir
- Her 5 dakikada bir

#### Kinsta WP-Cron'u Nasıl Çalıştırır

Kinsta, WP-Cron'u çalıştıran her sitede 15 dakikada bir sunucu cron işi çalıştırır ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress ayrıca, WordPress'e ulaşan sayfa istekleri sırasında WP-Cron'u çalıştırır; `wp-config.php` dosyasında `DISABLE_WP_CRON` değeri `true` olarak ayarlanmadığı sürece. Kinsta'nın sayfa önbelleğinden sunulan sayfalar WordPress'e ulaşmaz.

Sunucu cron işi sayesinde günlük, saatlik ve 15 dakikalık aralıklar ek yapılandırma olmadan zamanında çalışır. 5 dakikalık aralık yalnızca WP-Cron'un çalışma sıklığı kadar sık çalışır. Kinsta desteği, bir site için sunucu cron aralığını düşürebilir ve Kinsta'nın sunucu cron işleri için izin verdiği minimum aralık 5 dakikadır ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### İlk Yorum Yüklemesi

Kurulum sırasında, eklenti kurulum sayfası açıkken mevcut WordPress yorumlarını FastComments'e yükler. Yükleme bitmeden kurulum sayfası kapatılırsa, yükleme tek seferlik WP-Cron olayları üzerinden devam eder; böylece WP-Cron her çalıştığında ilerler: Kinsta'nın sunucu cron'u ile her 15 dakikada bir veya WordPress'e ulaşan isteklerde daha erken. Yükleme tamamlanana kadar kurulum sayfasını açık tutun.

#### Senkronizasyonu Manuel Olarak Çalıştırma

Senkronizasyon, [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklandığı gibi eklenti panosundan `Manually Sync` ile herhangi bir zamanda başlatılabilir. SSH üzerinden WP-CLI, olayı doğrudan çalıştırabilir:

[inline-code-attrs-start title = 'FastComments Senkronizasyonunu WP-CLI ile Çalıştırma'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]