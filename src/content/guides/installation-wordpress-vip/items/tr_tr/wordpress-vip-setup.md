Kurulumu üretim ortamında çalıştırın, çünkü veritabanı sitenin mevcut yorumlarını içerir.

WordPress yönetim panelinde menüden `FastComments` seçeneğine tıklayın. Kurulum, bir yönetici gibi `manage_options` yetkisine sahip bir kullanıcı gerektirir. Hesabınızın AB'de olup olmadığını sorar, siteyi bir FastComments hesabına bağlar ve sitenin mevcut WordPress yorumlarını yükleyebilir. Yükleme bitene kadar kurulum sayfasını açık tutun. Her kurulum adımı [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklanmıştır.

Site henüz yayına alınmadıysa, kurulumu çalıştırmadan önce özel alan adını birincil alan adı olarak ayarlayın. Eklenti, site bağlandığında adresini kaydeder ve adresin sonradan değiştirilmesi, bir yönetici onaylayana kadar senkronizasyonu duraklatır. Bkz. [Ortamlar ve Veri Senkronizasyonu](#wordpress-vip-environments).

#### Yerel WordPress Yorumları

Kurulum tamamlandıktan sonra, FastComments widget'ı temanın yorum bölümünün yerine gösterilir. `wp-comments-post.php` istekleri ve WordPress REST API üzerinden yorum oluşturma, `403` yanıtı ile reddedilir. Yorumlar FastComments içinde moderasyona tabi tutulur ve WordPress yönetim menüsündeki `Comments` öğesi `FastComments` ile değiştirilir.

Akismet gibi yerel WordPress yorum formunu filtreleyen spam eklentileri, FastComments üzerinden gönderilen yorumları kontrol etmez. FastComments'in kendi [spam algılama](/guide-moderation.html#spam-detection) özelliği vardır.

WordPress'te `Allow comments` seçeneği kapatılmış bir yazı, tema o yazı için yorum şablonunu gösteriyorsa mevcut yorumlarını salt okunur olarak görüntüler.