Widget, isteklerini FastComments sunucularına gönderir; bu nedenle yorum etkinliği, WP Engine sitesinin trafik istatistiklerinde veya erişim günlüklerinde görünmez. Bu etkinlik, FastComments hesabınızda raporlanır.

#### Yorum Etkinliğini Ölçme

[Analytics sayfası](https://fastcomments.com/auth/my-account/analytics), hesap için aşağıdakileri raporlar:

- `Users Online`: şu anda widget içeren sayfaları görüntüleyen ziyaretçi sayısı. Bu değer canlıdır.
- `Top Pages`: en çok yoruma sahip sayfalar. `Sort by users online` seçeneği, listeyi mevcut ziyaretçilere göre sıralar.
- `Page Loads`: widget içeren bir sayfanın, günlük olarak kaç kez açıldığı.
- `Comments Left`: gönderilen tüm yorumlar, günlük olarak; onaylanmamış yorumlar ve spam dahil.
- `Votes Left`: yorumlara verilen oylar, günlük olarak.
- `Accounts Created`: sitede ilk kez yorum yapan yorumcular ve yeni SSO kullanıcıları, günlük olarak.

Günlük metrikler bir dakikaya kadar gecikmeli olabilir. Bkz. [Site Analytics](/guide-analytics.html#analytics-site).

`Comments Left` değerini `Page Loads` ile karşılaştırmak, bir yorumla sonuçlanan yazı görüntüleme oranını verir.

Yöneticilere ve moderatörlere gönderilen özet e-posta, dönem için yeni yorum sayısını, onaylanan yorumları, spam yorumları ve yeni kullanıcıları da içerir.

#### Sitede Etkinliği Gösterme

Eklenti, yazı listelerinde her yazının yanında gösterilen WordPress yorum sayısını, FastComments'ten gelen bir sayı ile değiştirir. Sayılar, sayfa yüklendikten sonra sayfa başına tek bir istekle yüklenir; böylece önbelleğe alınmış bir arşiv sayfası güncel sayıları gösterir.

Sitenin tamamındaki etkinliği listeleyen üç widget vardır. Her biri kısa kod olarak ve `Appearance > Widgets` altında widget olarak kullanılabilir:

- `[fastcomments_recent_comments]` en son yorumları listeler. Bkz. [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` en son yorum etkinliğine sahip yazıları listeler. Bkz. [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` en çok yorumlanan yazıları listeler. Bkz. [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Bu widget'lar içeriklerini tarayıcıda yükler; bu nedenle WP Engine sayfa önbelleğinden sunulan sayfalarda güncel verileri gösterirler.

#### Yorumcuları Geri Getirme

FastComments, birisi yorumlarına yanıt verdiğinde veya onlardan bahsettiğinde yorumcuları e-posta ile bilgilendirir. Yorumcular ayrıca bir yazıya abone olabilir ve yeni yorumları anında, saatlik özet veya günlük özet olarak alabilirler. Oturum açmış yorumcular, widget'taki zil simgesinin altında bildirimleri görürler. Bkz. [Notifications](/guide-notifications.html).

Bildirim e-postaları FastComments tarafından gönderilir ve WordPress sitesinin e-posta yapılandırmasını kullanmaz.

Yeni yorumlar, oylar ve yanıtlar, yazıyı açık tutan ziyaretçiler için sayfayı yeniden yüklemeden canlı olarak görünür.

#### Yorum Yapma Adımlarını Azaltma

Eklentinin SSO seçeneği etkinleştirildiğinde, WordPress'te oturum açmış ziyaretçiler WordPress hesaplarıyla yorum yapabilir ve ayrı bir hesap oluşturmazlar. SSO, FastComments eklenti sayfasındaki `SSO Settings` altından etkinleştirilir. Bkz. [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) ve bu kılavuzun Page Cache bölümündeki oturum açmış kullanıcılara ilişkin notlar.

#### Anketler

Widget özelleştirme ayarlarında `Enable Polls` açıldığında, yorum araç çubuğuna bir anket düğmesi eklenir. Sonuçlar, yazıyı görüntüleyen herkes için canlı olarak güncellenir. Bkz. [Polls documentation](/guide-polls.html).