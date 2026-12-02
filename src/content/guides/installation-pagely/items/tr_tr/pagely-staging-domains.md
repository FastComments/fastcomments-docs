FastComments widget'i yalnızca hesabınızın [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) listelenen alan adlarında yüklenir. Sitenin açıldığı her alan adını ekleyin; üretim, staging ve önizleme ana bilgisayar adları dahil.

#### Önizleme URL'leri

Birincil alan adı olmayan bir uygulama, önizleme modunda bir `*.pressdns.com` alt alan adında sunulur ve önizleme URL'lerinde tüm önbelleğe alma devre dışı bırakılır ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). FastComments'i bir önizleme URL'sinde test etmek için, o ana bilgisayar adını alan adı yapılandırma sayfasına ekleyin.

#### Staging Siteleri

Bir Pagely staging sitesi, kendi birincil alan adına sahip ayrı bir uygulamadır; genellikle `staging.example.com` gibi bir alt alan adıdır ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Staging alan adını alan adı yapılandırma sayfasına ekleyin.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync), hem dosyaları hem de veritabanını kopyalar, bu nedenle üretimden klonlanan bir staging sitesi FastComments eklenti ayarlarını korur. Staging sitesi daha sonra aynı FastComments hesabını kullanır ve üretimle aynı yorum dizilerini yükler, çünkü eklenti her dizini WordPress yazı kimliğine göre tanımlar. Staging'de gönderilen yorumlar üretim sitesinde görünür. Testten sonra test yorumlarını FastComments moderasyon sayfasından kaldırın.

Kopyalanan veritabanı ayrıca eklentiyi FastComments'e bağlayan token'ı da içerir, böylece staging sitesi aynı hesapla kendi yorum senkronizasyonunu çalıştırır. Test edilmediği zamanlarda eklentiyi staging'de devre dışı bırakın. Devre dışı bırakmak, token'ı staging veritabanından kaldırır ve oradaki senkronizasyonu durdurur. Üretim sitesini değiştirmez.

#### Alan Adı Takma Adları

Site, Atomic'te uygulamanın `Domains` sekmesi altında eklenen ek alan adlarında yanıt veriyorsa ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), örneğin `www.example.com`, her takma adı da alan adı yapılandırma sayfasına ekleyin.