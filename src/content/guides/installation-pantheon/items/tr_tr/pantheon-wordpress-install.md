Pantheon'da kod yalnızca Dev ortamında (ve Multidev ortamlarında) eklenebilir veya değiştirilebilir. Test ve Live ortamları kodu dağıtımlar (deploy) yoluyla alır ve kodları salt okunurdur. WordPress yönetim panelinden bir eklenti kurmak yalnızca SFTP bağlantı modundaki Dev ortamında çalışır. WordPress FTP kimlik bilgileri isterse, ortam ya da bağlantı modu yanlıştır.

#### Dev Üzerine Kurulum

1. Pantheon Site Dashboard'da `Dev` sekmesini açın, `Code` seçeneğini seçin ve bağlantı modunu `SFTP` olarak ayarlayın.
2. Dev'in WordPress yönetim panelini açmak için `Site Admin` düğmesine tıklayın.
3. `Plugins > Add New` bölümüne gidin, `FastComments` araması yapın ve `Install Now` düğmesine tıklayın.
4. Site Dashboard'a geri dönün, bekleyen değişiklikleri inceleyin, bir commit mesajı girin ve `Commit` düğmesine tıklayın.

Eklenti ayrıca [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) adresinden de temin edilebilir. Pantheon'un `wordpress-composer-managed` upstream'ini temel alan siteler eklentileri bunun yerine Composer ile, sitenin `composer.json` dosyasında yapılandırılmış WordPress.org yansısından (WPackagist veya WP Packages) ekler.

#### Test ve Live Ortamlarına Dağıtım

1. `Test` sekmesini açın, `Deploys` seçeneğini seçin ve `Deploy Code from Development to Test Environment` düğmesine tıklayın.
2. `Live` sekmesini açın, `Deploys` seçeneğini seçin ve `Deploy Code from Test to Live Environment` düğmesine tıklayın.

Eklenti etkinleştirme durumu veritabanında saklanır ve her ortamın kendi veritabanı vardır. FastComments'u istediğiniz her ortamda, o ortamın WordPress yönetim panelindeki `Plugins` bölümünden etkinleştirin.

Terminus ile aynı adımlar:

[inline-code-attrs-start title = 'Terminus ile Kurulum ve Dağıtım'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Kurulumu Live Ortamında Çalıştırma

Live sitesinin WordPress sol navigasyonunda `FastComments` düğmesine tıklayın ve kurulum adımlarını izleyin. Live veritabanı sitenin mevcut yorumlarını barındırdığından, bunları FastComments'a yüklemek için kurulumu orada çalıştırın. Kurulum [WordPress rehberinde](/guide-installation-wordpress.html) açıklanmıştır.

#### Ağ Gereksinimleri

Eklentinin yaptığı tüm istekler, Pantheon'dan `fastcomments.com`'a (AB hesapları için `eu.fastcomments.com`'a) giden giden yönlü HTTPS istekleridir. `/wp-json/fastcomments/v1/api/` altındaki eklentinin REST rotaları, eklentinin yönetim sayfaları tarafından kullanılır ve bir yönetici gerektirir.