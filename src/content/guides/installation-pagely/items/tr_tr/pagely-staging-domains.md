FastComments widget'i yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Sitenin açıldığı her alan adını ekleyin; üretim, staging ve önizleme ana bilgisayar adları dahil.

#### Önizleme URL'leri

Birincil alan adı olmayan bir uygulama, önizleme modunda bir `*.pressdns.com` alt alan adında sunulur ve önizleme URL'lerinde tüm önbelleğe alma devre dışı bırakılır ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). FastComments'i bir önizleme URL'sinde test etmek için, o ana bilgisayar adını alan adı yapılandırma sayfasına ekleyin.

#### Staging Siteleri

Bir Pagely staging sitesi, kendi birincil alan adına sahip ayrı bir uygulamadır; genellikle `staging.example.com` gibi bir alt alan adıdır ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Staging alan adını alan adı yapılandırma sayfasına ekleyin.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) hem dosyaları hem de veritabanını kopyalar, böylece üretimden klonlanan bir staging sitesi FastComments eklenti ayarlarını ve eklentiyi FastComments hesabınıza bağlayan token'ı korur. Staging sitesi, eklenti her yorum dizisini WordPress yazı ID'sine göre tanımladığı için üretimle aynı yorum dizilerini yükler.

3.20.0 sürümünden itibaren, eklenti sitenin bağlandığı adresten farklı bir adreste çalıştığını algılar. O sitede yorum ve kullanıcı eşitlemesini durdurur ve WordPress yönetim panelinde üç seçenek sunan bir bildirim gösterir:

- `This is a copy`: eşitleme kapalı kalır ve bu sitede yorumlar salt okunur olur. Bir staging sitesi için bunu kullanın.
- `The site moved`: bağlantı bu adrese taşınır ve eşitleme burada devam eder. Eski adresteki site eşitlemeyi durdurur.
- `This is a new site`: site FastComments'ten ayrılır ve kurulum yeniden başlar. WordPress'teki yorumlar korunur.

Bir yönetici seçim yapana kadar, staging sitesini ziyaret edenler yorum göndermeye devam edebilir ve bu yorumlar üretim sitesinde görünür. İstisna, WordPress'in `production` dışında bir ortam türü bildirdiği sitelerdir. Seçim yapılmadan önce orada yorumlar salt okunurdur. Her yeni bir staging adresine klonlamadan sonra `This is a copy` seçeneğini seçin.

Bir siteyi adresinden bağımsız olarak duraklatılmış tutmak için, `define('FASTCOMMENTS_SAFE_MODE', true);` satırını sitenin `wp-config.php` dosyasına ekleyin. Satır kaldırılana kadar eşitleme kapalı kalır ve yorumlar salt okunur olur.

#### Alan Adı Takma Adları

Site, Atomic'te uygulamanın `Domains` sekmesi altında eklenen ek alan adlarında yanıt veriyorsa ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), örneğin `www.example.com`, her takma adı da alan adı yapılandırma sayfasına ekleyin.