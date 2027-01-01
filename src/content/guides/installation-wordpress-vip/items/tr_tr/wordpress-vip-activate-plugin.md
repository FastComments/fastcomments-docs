WordPress VIP, eklentilerin kod içinde etkinleştirilmesini önerir. Kod içinde etkinleştirilmeyen bir eklenti, WordPress yönetim panelindeki `Plugins` ekranından etkinleştirilebilir.

#### Kod İçinde Etkinleştirme

Aşağıdaki satırı `/client-mu-plugins/plugin-loader.php` dosyasına ekleyin ve eklentiyle aynı dalda (branch) commit edin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Ana dosyanın yolu gereklidir. `wpcom_vip_load_plugin( 'fastcomments' )` çağrısı `fastcomments/fastcomments.php` veya `fastcomments/plugin.php` dosyalarını arar ve eklentinin bu dosyaların hiçbiri yoktur.

Dağıtımdan sonra, `Plugins` ekranı FastComments'i kod aracılığıyla etkinleştirilmiş olarak gösterir; `Activate` ve `Deactivate` bağlantıları olmadan.

Etkinleştirme kancaları (activation hooks), kod içinde etkinleştirilen eklentiler için çalışmaz ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments eklentisi, etkinleştirme kancasına bağlı değildir. Veritabanı tablolarını oluşturur ve senkronizasyon olayını, yüklendikten sonraki ilk WordPress isteğinde planlar; bu nedenle önce `Plugins` ekranından etkinleştirilmesi gerekmez.

#### Plugins Ekranından Etkinleştirme

`plugin-loader.php` dosyasındaki satır olmadan, her ortamın WordPress yönetim panelinde `Plugins` bölümüne gidin ve FastComments altındaki `Activate` düğmesine tıklayın. Bu etkinleştirme, ortamın veritabanında saklanır; bu nedenle başka bir ortamdan yapılan bir veri senkronizasyonu onu üzerine yazar.

#### Multisite

`wpcom_vip_load_plugin()` ile yüklenen bir eklenti, çoklu site (multisite) ağındaki her sitede etkindir. Her site FastComments'e ayrı ayrı bağlanır ve bir site, yönetici üzerinde FastComments kurulumunu açana kadar FastComments ile iletişime geçmez. Bağlanmamış siteler WordPress yorum sistemini kullanmaya devam eder.

Eklentiyi yalnızca seçili sitelerde yüklemek için site kimliğini kontrol edin:

[inline-code-attrs-start title = 'Eklentiyi Seçili Ağ Sitelerinde Yükleme'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]