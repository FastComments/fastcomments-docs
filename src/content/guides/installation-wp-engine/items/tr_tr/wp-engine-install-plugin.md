WordPress yönetim panelinde `Plugins > Add Plugin` bölümüne gidin, `FastComments` araması yapın, `Install Now` ve ardından `Activate` düğmelerine tıklayın. Eklenti ayrıca [wordpress.org](https://wordpress.org/plugins/fastcomments/) adresinden indirilebilir ve `Plugins > Add Plugin > Upload Plugin` ile yüklenebilir.

Etkinleştirdikten sonra, yönetim menüsünde `FastComments` seçeneğine tıklayın. Kurulum, hesabınızın AB'de olup olmadığını sorar, siteyi bir FastComments hesabına bağlar ve sitenin mevcut WordPress yorumlarını yükleyebilir. Yükleme bitene kadar kurulum sayfasını açık tutun. Her kurulum adımının yanı sıra moderasyon, bildirimler ve SSO, [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklanmıştır.

#### WP Engine Eklenti Politikaları

FastComments, WP Engine'in [izin verilmeyen eklentiler listesinde](https://wpengine.com/support/disallowed-plugins/) yer almamaktadır. WP Engine, bu listenin izin verilmeyen eklentiler için tek doğruluk kaynağı olduğunu belirtmektedir.

#### Ağ Gereksinimleri

Eklenti ile FastComments arasındaki tüm iletişim, WordPress sunucusundan `fastcomments.com`'a (AB hesapları için `eu.fastcomments.com`) giden HTTPS üzerinden gerçekleşir. Yorumlar, WordPress sunucusunun FastComments'i yoklaması (polling) yoluyla WordPress'e geri senkronize edilir; dolayısıyla FastComments siteye gelen bağlantı açmaz.

Eklentinin kurulum sayfası, `/wp-json/fastcomments/v1/api/` altındaki sitede yalnızca yöneticilere açık REST API rotalarını çağırır; bu istekler `/index.php?rest_route=/fastcomments/v1/api/...` şeklinde yapılır. Bu rotalar yalnızca oturum açmış yöneticilerden gelen istekleri kabul eder.