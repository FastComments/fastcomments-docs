Eklenti, FastComments'taki yeni yorumları, düzenlemeleri ve silmeleri bir WP-Cron olayı olan `fastcomments_cron_hook` ile WordPress veritabanına kopyalar. Aralık, FastComments eklenti sayfasındaki `Advanced Settings` altındaki `Sync Interval` ile ayarlanır: her 24 saatte bir (varsayılan), her saat başı, her 15 dakikada bir veya her 5 dakikada bir. Büyük bir ilk yorum içe aktarımı da tek seferlik WP-Cron olayları aracılığıyla arka planda devam eder.

#### Pagely WP-Cron'u Nasıl Çalıştırır

Pagely'de WP-Cron sayfa yüklemelerinde çalışmaz. Sunucu düzeyinde bir cron, VPS planlarında varsayılan olarak her üç dakikada bir WordPress zamanlanmış görevlerini çalıştırır ve bu aralık ayarlanabilir ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments senkronizasyonu, sayfalar önbellekten sunulsunun ya da sunulmasın, zamanı geldiğinde yaklaşık üç dakikaya kadar gecikmeyle plana göre çalışır. Herhangi bir yapılandırma değişikliğine gerek yoktur.

WordPress yönetim paneli, `DISABLE_WP_CRON` değerinin true olarak ayarlandığını ve zamanlanmış görevlerin çalışmadığını belirten bir bildirim gösterebilir. Pagely bu bildirimi beklenen davranış olarak belgeler: zamanlanmış görevler bunun yerine sunucu cron'u tarafından çalıştırılır ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Senkronizasyon Olayını Kontrol Etme

SSH üzerinden WP-CLI ile senkronizasyon olayını ve bir sonraki çalışma zamanını listeleyin veya hemen çalıştırın:

[inline-code-attrs-start title = 'FastComments Senkronizasyon Olayını Kontrol Etme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Senkronizasyon, FastComments eklenti sayfasından `Manually Sync` ile de başlatılabilir.