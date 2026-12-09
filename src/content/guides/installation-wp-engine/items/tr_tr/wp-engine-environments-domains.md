FastComments widget'i yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Sitenin açıldığı her alan adını ekleyin.

#### Ortam Alan Adları

Bir WP Engine sitesi Production, Staging ve Development ortamlarına sahip olabilir. Her ortamın `environmentname.wpenginepowered.com` biçiminde bir varsayılan alan adı vardır ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Alan adı yapılandırma sayfasına şunları ekleyin:

- Production ortamının özel alan adları, örneğin `example.com` ve `www.example.com`.
- Eklentinin aktif olduğu her staging veya development ortamının `environmentname.wpenginepowered.com` alan adı.
- Özel bir alan adı siteye yönlendirilmeden önce site bu alan adından açılıyorsa, production ortamının `environmentname.wpenginepowered.com` alan adı.

#### Ortamları Kopyalama

User Portal'da `Push to` veya `Pull from` ile yapılan bir kopya, `Full` seçeneğini ya da veritabanı tablolarının seçildiği `Custom` seçeneğini tercih ettiğinizde veritabanını da içerir ([Copy an Environment](https://wpengine.com/support/copy-site/)). Veritabanı, FastComments eklenti ayarlarını ve eklentiyi FastComments hesabınıza bağlayan token'ı içerir. Production'dan kopyalanan bir staging ortamı, eklenti her yorum dizisini WordPress yazı ID'sine göre tanımladığı için production ile aynı yorum dizilerini yükler.

3.20.0 sürümünden itibaren, eklenti sitenin bağlantı kurulduğu adresten farklı bir adreste çalıştığını algılar. Bu ortamda yorum ve kullanıcı senkronizasyonunu durdurur ve WordPress yönetim panelinde üç seçenekli bir bildirim gösterir:

- `This is a copy`: senkronizasyon kapalı kalır ve bu ortamda yorumlar salt okunur olur. Bunu staging ve development ortamları için kullanın.
- `The site moved`: bağlantı bu adrese taşınır ve senkronizasyon burada devam eder. Eski adresteki site senkronizasyonu durdurur.
- `This is a new site`: site FastComments'tan ayrılır ve kurulum yeniden başlar. WordPress'teki yorumlar korunur.

Bir yönetici seçim yapana kadar, kopyayı ziyaret edenler yorum göndermeye devam edebilir ve bu yorumlar production sitesinde görünür. İstisna, WordPress'in `production` dışında bir ortam türü bildirdiği ortamlardır. Bu ortamlarda seçim yapılana kadar yorumlar salt okunurdur. Production'ı bir ortama ilk kez kopyaladıktan sonra `This is a copy` seçeneğini seçin.

Eklenti bağlandıktan sonra production ortamının WordPress adresinin `environmentname.wpenginepowered.com` alan adından özel bir alan adına değiştirilmesi de bir adres değişikliğidir. Bu sırada production ortamında yorumlar çalışmaya devam eder. Senkronizasyonu sürdürmek için `The site moved` seçeneğini seçin.

Bir ortamın adresinden bağımsız olarak duraklatılmış kalmasını sağlamak için, ortamın `wp-config.php` dosyasına `define('FASTCOMMENTS_SAFE_MODE', true);` satırını ekleyin. Satır kaldırılana kadar senkronizasyon kapalı kalır ve yorumlar salt okunur olur.

Önbellek hariç tutmaları gibi WP Engine yapılandırmaları ortamlar arasında kopyalanmaz. `Alternate cron` seçeneğini her ortamda ayrı ayrı kontrol edin.