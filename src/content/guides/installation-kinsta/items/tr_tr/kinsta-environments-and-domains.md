#### Kinsta Alan Adları

FastComments yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Sitenin yayınlandığı her alan adını ekleyin:

- Sitenin özel alan adı, örneğin `example.com`.
- Geçici alan adı, `sitename.kinsta.cloud`, ziyaretçiler veya test edenler kullanıyorsa. MyKinsta'da sitenin `Domains` sayfasında listelenir.
- Staging ortamı alan adları, FastComments'i staging'de test ediyorsanız. Standart staging ortamları `stg-sitename-environmentname.kinsta.cloud` kullanır ve premium staging ortamları `env-sitename-environmentname.kinsta.cloud` kullanır. Daha eski staging ortamları `staging-sitename.kinsta.cloud` kullanabilir.

#### Staging Ortamları

Bir Kinsta staging ortamı, canlı sitenin bir kopyasıdır. Kinsta'nın tam sayfa önbelleği staging'de varsayılan olarak devre dışıdır ve canlı ortamın sunucu cron işleri staging'de etkin değildir ([Kinsta Belgeleri: Staging Ortamları](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Zaten FastComments çalıştıran canlı bir siteden bir staging ortamı oluşturulduğunda, kopyalanan veritabanı eklentinin ayarlarını ve eklentiyi FastComments hesabınıza bağlayan token'ı içerir.

Eklenti, bir gönderinin yorum dizisini alan adına göre değil, gönderi kimliğine göre tanımlar. Sitenin staging kopyasındaki bir gönderi, canlıdaki gönderiyle aynı yorum dizisini gösterir ve staging'de gönderilen yorumlar canlıda görünür. Test yorumlarını FastComments moderasyon panelinden silin.

Kopyalanan token, staging sitesinin aynı hesapla kendi yorum senkronizasyonunu çalıştırmasına izin verir. Test edilmadığında eklentiyi staging'de devre dışı bırakın. Devre dışı bırakmak, token'ı staging veritabanından kaldırır ve oradaki senkronizasyonu durdurur. Canlı siteyi değiştirmez.

#### Staging'i Canlıya Aktarma

Kinsta, staging'den canlıya dosyaları, veritabanını veya her ikisini aktarabilir. Veritabanını aktarmak, canlı veritabanının yerini alır ve staging ortamı oluşturulduktan sonra canlı sitede yapılan yorumlar ve diğer değişiklikler kaybolur.

FastComments eklentisini staging'den canlıya taşımak için yalnızca `Files` seçeneğini aktarın, ardından eklentiyi etkinleştirin ve canlı sitede FastComments kurulumunu çalıştırın. Kurulumu canlıda çalıştırmak, canlı sitenin mevcut yorumlarını yükler.