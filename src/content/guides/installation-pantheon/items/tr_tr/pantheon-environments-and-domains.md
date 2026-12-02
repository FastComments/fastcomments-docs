#### Platform Alan Adları

Her Pantheon ortamı bir platform alan adı üzerinden sunulur:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Live sitesinin özel alan adını ve FastComments etkinleştirilmiş şekilde siteyi görüntülediğiniz her platform alan adını ekleyin.

#### Ortamlar Arasında Kod ve İçerik

Kod, Dev'den Test'e ve oradan Live'a dağıtımlarla yukarı doğru taşınır. İçerik aşağı doğru taşınır: her ortamın kendi veritabanı ve dosyaları vardır ve Test ile Dev, Live veritabanının bir kopyasıyla yenilenebilir. Bu nedenle FastComments eklentisinin veya modülünün her ortamda etkinleştirilmesi gerekir ve ayarları ortam başına saklanır.

Test veya Dev, Live veritabanının bir kopyasını aldığında, kopya Live üzerinde kaydedilmiş FastComments ayarlarını da içerir.

#### Dev ve Test Üzerindeki Yorum Konuları

Bir sayfanın yorum konusu alan adına göre değil, içerik kimliğine (content ID) göre tanımlanır. WordPress eklentisi yazı kimliğini (post ID) kullanır, Drupal modülü ise alan özel bir tanımlayıcı ayarlamadığı sürece `drupal-<entity type>-<entity ID>` kullanır. Dev veya Test, Live veritabanının bir kopyasına sahip olduğunda ve aynı FastComments hesabını kullandığında, Dev veya Test üzerindeki bir yazı Live'daki ile aynı yorum konusunu gösterir ve orada gönderilen yorumlar Live'da görünür. Test yorumlarını FastComments moderasyon panelinden silin.

WordPress'te kopyalanan veritabanı ayrıca eklentiyi FastComments'e bağlayan token'ı da içerir, böylece Dev veya Test sitesi aynı hesapla kendi yorum senkronizasyonunu çalıştırır. Test edilmediği zamanlarda eklentiyi Dev ve Test üzerinde devre dışı bırakın. Devre dışı bırakmak, token'ı o ortamın veritabanından kaldırır ve senkronizasyonu orada durdurur. Live'ı değiştirmez.

#### Uyuyan Ortamlar

Pantheon Cron, boşta duran ve kapanmış (spun down) ortamlarda çalışmaz. WordPress'te eklentinin senkronizasyonu, ortam kapanmış durumdayken çalışmaz. Widget cron'a bağlı değildir.