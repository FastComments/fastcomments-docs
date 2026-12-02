FastComments widget'i yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Sitenin açıldığı her alan adını ekleyin.

#### Ortam Alan Adları

Bir WP Engine sitesi Production, Staging ve Development ortamlarına sahip olabilir. Her ortamın `environmentname.wpenginepowered.com` biçiminde bir varsayılan alan adı vardır ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Alan adı yapılandırma sayfasına şunları ekleyin:

- Production ortamının özel alan adları, örneğin `example.com` ve `www.example.com`.
- Eklentinin aktif olduğu her staging veya development ortamının `environmentname.wpenginepowered.com` alan adı.
- Özel bir alan adı siteye yönlendirilmeden önce site bu alan adı üzerinden açılıyorsa, production ortamının `environmentname.wpenginepowered.com` alan adı.

#### Ortamları Kopyalama

User Portal'da `Push to` veya `Pull from` ile yapılan bir kopya, `Full` seçeneğini ya da veritabanı tablolarının seçildiği `Custom` seçeneğini tercih ettiğinizde veritabanını da içerir ([Copy an Environment](https://wpengine.com/support/copy-site/)). Veritabanı FastComments eklenti ayarlarını içerir, dolayısıyla production'dan kopyalanan bir staging ortamı aynı FastComments hesabını kullanır ve eklenti her yorum dizisini WordPress yazı kimliğine göre tanımladığı için production ile aynı yorum dizilerini yükler. Staging'de gönderilen yorumlar production sitesinde görünür. Testlerden sonra test yorumlarını FastComments moderasyon sayfasından kaldırın.

Kopyalanan veritabanı ayrıca eklentiyi FastComments'e bağlayan token'ı da içerir, bu nedenle kopya aynı hesapla kendi yorum senkronizasyonunu çalıştırır. Test edilmediği zamanlarda eklentiyi staging ve development ortamlarında devre dışı bırakın. Devre dışı bırakmak, token'ı o ortamın veritabanından kaldırır ve senkronizasyonu orada durdurur. Production sitesini değiştirmez.

Cache exclusions gibi WP Engine yapılandırmaları ortamlar arasında kopyalanmaz. `Alternate cron` anahtarını her ortamda ayrı ayrı kontrol edin.