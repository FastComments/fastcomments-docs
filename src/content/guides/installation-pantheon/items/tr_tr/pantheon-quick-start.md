Kod, Dev ortamına eklenir ve Test ve Live ortamlarına dağıtılır. Her ortamın kendi veritabanı vardır, bu nedenle eklenti veya modül her ortamda ayrı ayrı etkinleştirilir ve yapılandırılır.

#### WordPress

1. Dev ortamını SFTP bağlantı moduna ayarlayın, FastComments eklentisini Dev sitesinin WordPress yönetim panelinden `Plugins > Add New` üzerinden yükleyin ve değişikliği Pantheon Site Dashboard'da commit edin.
2. Kodu Test ve Live ortamlarına dağıtın ve eklentiyi Live üzerinde etkinleştirin.
3. FastComments kurulumunu Live üzerinde çalıştırın.
4. İsteğe bağlı olarak, eklentinin `Advanced Settings` bölümünde `Sync Interval` olarak `Every hour` seçeneğini belirleyin. Pantheon Cron, WP-Cron'u saatte bir çalıştırır.

#### Drupal

1. Site deposunun yerel bir kopyasında `composer require drupal/fcom` komutunu çalıştırın, `composer.json` ve `composer.lock` dosyalarını commit edin ve Dev'e push edin.
2. Modülü `terminus drush <site>.dev -- en fastcomments -y` komutuyla etkinleştirin ve `/admin/config/content/fastcomments` adresinden yapılandırın.
3. Kodu Test ve Live ortamlarına dağıtın, ardından modülü her ortamda etkinleştirin ve yapılandırın.

#### Her İkisi

Sitenin özel alan adını ve kullandığınız `pantheonsite.io` alan adlarını [alan adı yapılandırma sayfasına](https://fastcomments.com/auth/my-account/configure-domains) ekleyin. Global CDN ayarlarının değiştirilmesi gerekmez.