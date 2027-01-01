1. FastComments eklentisini uygulamanın wpcomvip GitHub deposundaki `/plugins` dizinine ekleyin; ayrıntılar için [Eklentiyi Depoya Ekleme](#wordpress-vip-add-plugin) bölümüne bakın.
2. `/client-mu-plugins/plugin-loader.php` dosyasına `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` ekleyerek etkinleştirin.
3. Üretim veritabanı kopyalarının üretim yorum akışlarına gönderilmesini önlemek için, `/vip-config/vip-config.php` dosyasında üretim dışı ortamlar için `FASTCOMMENTS_SAFE_MODE` tanımlayın; ayrıntılar için [Ortamlar ve Veri Senkronizasyonu](#wordpress-vip-environments) bölümüne bakın.
4. Değişiklikleri üretim dışı bir ortama dağıtılan dalda birleştirin, test edin ve ardından üretim ortamına dağıtılan dala birleştirin.
5. Üretim ortamının WordPress yönetim panelinde menüden `FastComments` öğesine tıklayın ve kurulumu tamamlayın.
6. Sitenin alan adlarını [alan adı yapılandırma sayfasında](https://fastcomments.com/auth/my-account/configure-domains) ekleyin.
7. Yeni yorum bölümünün hemen görünmesi gereken yazıların sayfa önbelleğini temizleyin. Diğer sayfalar, önbellek girdileri süresi dolduğunda güncellenir; varsayılan olarak bu süre 30 dakikadır.