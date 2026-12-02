FastComments modülü [drupal.org/project/fcom](https://www.drupal.org/project/fcom) adresinde yayınlanmaktadır. Drupal 10 ve 11'i destekler ve PHP 8.1 veya daha yeni bir sürüm gerektirir. Composer paketi `drupal/fcom` ve modülün makine adı `fastcomments` şeklindedir. Yalnızca çekirdek `user` ve `field` modüllerine bağımlıdır.

#### Modülü Integrated Composer ile Ekleme

Pantheon'un `drupal-composer-managed` upstream'ini kullanan Drupal siteleri Integrated Composer kullanır. Pantheon, kod gönderildiğinde commit edilmiş `composer.lock` dosyasını kullanarak `composer install` komutunu çalıştırır; bu nedenle yalnızca `composer.json` ve `composer.lock` commit edilir. Drupal yönetim arayüzünden modül yüklemek `composer.json` dosyasını güncellemez ve bu şekilde eklenen modüller bir sonraki derlemede kaldırılır.

1. Pantheon Site Dashboard'da `Dev` sekmesini açın, `Code` seçeneğini seçin ve bağlantı modunu `Git` olarak ayarlayın.
2. `Clone with Git` seçeneğine tıklayın ve klonlama komutunu bir terminalde çalıştırın.
3. Klon içinde modülü ekleyin ve değişikliği gönderin:

[inline-code-attrs-start title = 'FastComments Modülünü Ekleme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev ortamı `master` dalını takip eder. Pantheon Composer'ı çalıştırır ve değişikliği Dev ortamına dağıtır.

#### Dev Üzerinde Etkinleştirme ve Yapılandırma

Modülü Terminus ile veya Dev sitesinde `Extend` (`/admin/modules`) bölümünden etkinleştirin:

[inline-code-attrs-start title = 'Modülü Dev Üzerinde Etkinleştirme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Tenant ID, API Secret ve SSO modunu `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) bölümünde yapılandırın ve içerik türlerine `FastComments` alanını ekleyin. Bu adımlar ve API Secret'ı veritabanı dışında saklama seçenekleri [Drupal kılavuzunda](/guide-installation-drupal.html) açıklanmıştır.

#### Test ve Live Ortamlarına Dağıtma

1. `Test` sekmesini açın, `Deploys` seçeneğini seçin ve `Deploy Code from Development to Test Environment` seçeneğine tıklayın.
2. `Live` sekmesini açın, `Deploys` seçeneğini seçin ve `Deploy Code from Test to Live Environment` seçeneğine tıklayın.

Bir dağıtım yalnızca kodu taşır. Modül durumu ve modül yapılandırması her ortamın veritabanında saklanır. Modülü Test ve Live ortamlarında etkinleştirip yapılandırın veya yapılandırmayı yapılandırma yönetimi iş akışınızla dağıtın:

[inline-code-attrs-start title = 'Modülü Live Üzerinde Etkinleştirme'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Modül Drupal cron kullanmaz, bu nedenle Pantheon'un saatlik cron'u onu etkilemez. Widget, bir sayfa görüntülendiğinde yorumları tarayıcıda FastComments'ten yükler.

#### Webhook URL'si

Modülün ayarlar sayfası, yorum bildirim e-postaları için [FastComments webhooks sayfasında](https://fastcomments.com/auth/my-account/manage-data/webhooks) yapılandırılacak bir webhook URL'si (`/fastcomments/webhook`) gösterir. URL, ayarlar sayfasının açıldığı ortamın alan adından oluşturulur. Ayarlar sayfasını Live ortamında sitenin özel alan adıyla açın; böylece webhook bir `pantheonsite.io` alan adına değil, Live ortamına işaret eder.