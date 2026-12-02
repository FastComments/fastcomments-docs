Eklenti, FastComments yorumlarını bir WP-Cron olayı olan `fastcomments_cron_hook` ile WordPress veritabanına geri kopyalar. Bu kopya, yedekler ve WordPress yorumlarını okuyan eklentiler için saklanır. Yorumlar ziyaretçilere FastComments üzerinden gösterilir, bu nedenle senkronizasyon zamanlaması ziyaretçilerin gördüklerini etkilemez.

#### Senkronizasyon Aralığı

Senkronizasyonun ne sıklıkla çalışacağını, eklentinin `Advanced Settings` sayfasındaki `Sync Interval` ayarıyla seçin:

- Her 24 saatte bir (varsayılan)
- Her saat başı
- Her 15 dakikada bir
- Her 5 dakikada bir

#### Pantheon WP-Cron'u Nasıl Çalıştırır

Pantheon'un WordPress upstream'i, sayfa isteklerinde WP-Cron'u devre dışı bırakır. Bunun yerine Pantheon Cron, her ortamda saatte bir kez `wp cron event run --due-now` komutunu çalıştırır. Boşta kalan ve kapatılmış (spun down) ortamlarda çalışmaz ve bir cron çalıştırması en fazla 180 saniye sürebilir ([Pantheon Belgeleri: WordPress için Cron](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

`Every 24 hours` ve `Every hour` aralıkları, Pantheon Cron ile zamanında çalışır. `Every 15 minutes` ve `Every 5 minutes` aralıkları, harici bir hizmet sitenin cron'unu çağırmadığı sürece en fazla saatte bir kez çalışır. Cron'u daha sık çalıştırmak için Pantheon'un belgeleri, `wp-config.php` içinde `wp-config-pantheon.php` için `require_once` satırının üzerinde WP-Cron'u devre dışı bırakmayı ve harici bir cron hizmetinden (örneğin her 15 dakikada bir) `https://example.com/wp-cron.php?doing_wp_cron` adresini çağırmayı açıklar.

WordPress Multisite'ta, Pantheon Cron varsayılan olarak devre dışıdır ve standart WP-Cron sayfa isteklerinde çalışır.

#### İlk Yorum Yüklemesi

Kurulum sırasında, eklenti kurulum sayfası açıkken mevcut WordPress yorumlarını FastComments'a yükler. Yükleme bitmeden kurulum sayfası kapatılırsa, yükleme tek seferlik WP-Cron olaylarıyla devam eder; bunlar Pantheon'da Pantheon Cron ile saatte bir kez çalışır. Yükleme tamamlanana kadar kurulum sayfasını açık tutun.

#### Senkronizasyonu Manuel Olarak Çalıştırma

Senkronizasyon, [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklandığı gibi, eklenti panosundan `Manually Sync` ile herhangi bir zamanda başlatılabilir. Terminus ile bir ortamın bekleyen WP-Cron olaylarını çalıştırın:

[inline-code-attrs-start title = 'Terminus ile Bekleyen Cron Olaylarını Çalıştırma'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]