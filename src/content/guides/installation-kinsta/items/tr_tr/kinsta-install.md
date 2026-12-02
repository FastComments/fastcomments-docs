Kinsta siteleri standart WordPress eklenti yükleyicisini kullanır. MyKinsta, halihazırda yüklü olan eklentileri güncelleyebilir, etkinleştirebilir ve devre dışı bırakabilir, ancak yeni eklentiler WordPress üzerinden yüklenir.

#### WordPress'ten Yükleme

1. Sitenin WordPress yönetim paneline giriş yapın.
2. `Plugins > Add New` bölümüne gidin ve `FastComments` araması yapın.
3. `Install Now` düğmesine tıklayın, ardından `Activate` düğmesine tıklayın.

Eklenti ayrıca [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) adresinden indirilebilir ve `Plugins > Add New > Upload Plugin` ile yüklenebilir.

FastComments, Kinsta'nın [yasaklı ve uyumsuz eklentiler listesinde](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) yer almıyor, bu nedenle Kinsta yüklemeyi engellemiyor.

#### Kurulumu Çalıştırma

WordPress sol navigasyonundaki `FastComments` düğmesine tıklayın ve kurulum adımlarını takip edin. Kurulum, FastComments hesabınızı oluşturur veya bağlar, hesabın AB'de barındırılıp barındırılmadığını sorar ve mevcut WordPress yorumlarını yükleyebilir. Adımlar [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklanmıştır.

Kurulumu, sitenin mevcut yorumlarını barındıran canlı ortamda çalıştırın. Bir Kinsta staging ortamında test etmeden önce `Staging Environments and Domains` bölümüne bakın.

#### Ağ Gereksinimleri

Eklenti tarafından yapılan tüm istekler, Kinsta sunucusundan `fastcomments.com` adresine, AB hesapları için ise `eu.fastcomments.com` adresine giden giden HTTPS istekleridir. `/wp-json/fastcomments/v1/api/` altındaki eklentinin REST rotaları, eklentinin yönetici sayfaları tarafından kullanılır ve bir yönetici gerektirir. Gelen güvenlik duvarı kurallarına veya Kinsta yapılandırma değişikliklerine gerek yoktur.