Hâlâ Joomla 3.9 veya 3.10 çalıştıran siteler ayrı bir paket olan FastComments for Joomla 3 kullanır. Bu paket, Joomla 4.4 ve sonrası için olan paketle aynı özelliklere, ayarlara ve konu (thread) tanımlayıcılarına sahiptir ve ayrıca K2 öğelerinde K2'nin kendi yorumlarının yerini alır.

Joomla 3.9 veya 3.10 ve PHP 5.6 veya üzeri gerekir. K2 isteğe bağlıdır.

## Joomla 3 paketini yükleme

1. `pkg_fastcomments-joomla3-<version>.zip` dosyasını [en son Joomla 3 sürümünden](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest) indirin.
2. Joomla yönetim panelinde `Extensions > Manage > Install` bölümüne gidin ve ZIP dosyasını yükleyin.
3. Onay mesajındaki bağlantıyı takip ederek **Content - FastComments** ayarlarına gidin, Tenant ID'nizi girin ve kaydedin.

Paket, **Content - FastComments** eklentisini, bir **K2 - FastComments** eklentisini ve aynı dört modülü yükler. Her iki eklenti de yükleme sırasında etkinleştirilir. Yeni sürümler `Extensions > Manage > Update` altında görünür.

## K2 öğeleri

K2 yüklüyken, FastComments her K2 öğesinde K2'nin kendi yorumlarının yerine görünür ve yorum sayıları K2 listelerinde gösterilir. K2 eklentisi **Content - FastComments** ayarlarını kullanır ve her kategori ile öğe için K2'nin kendi **Comments** seçeneklerine uyar: yorumları kapatılmış bir öğe ne widget ne de sayı alır. Sayfa senkronizasyonu ve yazar e-postaları, K2 öğeleri için makalelerde olduğu gibi çalışır.

**Content - FastComments** içindeki **K2** sekmesi, her öğenin konu tanımlayıcısını ayarlar. Varsayılan olan **Item ID**, konuyu çıplak K2 öğe kimliğinden adlandırır, örneğin `9263`. Disqus ve JComments K2 eklentileri aynı tanımlayıcıyı kullanır. **k2-item-ID** ise bunun yerine `k2-item-9263` olarak adlandırır.

## K2 yorumlarını Disqus'tan taşıma

K2 öğeleriniz Disqus eklentisini kullandıysa, **K2 Thread Identifier** seçeneğini **Item ID** olarak bırakın. Ardından Disqus dışa aktarımınızı FastComments hesabınızdaki [Import](https://fastcomments.com/auth/my-account/manage-data/import) bölümü altından içe aktarın ve **Use Disqus Identifiers instead of page URLs** seçeneğini işaretleyin. Böylece her K2 öğesi eski Disqus yorumlarını gösterir.

## Joomla 4.4 veya sonrasına yükseltme

Joomla 3 paketi, sitenin çekirdeği Joomla 4.4'e yükseltildikten sonra da çalışmaya devam eder ve Joomla, Joomla 4.4 ve sonrası için olan paketi `System > Update > Extensions` altında sunar. Ayrıca onu [indirip](https://github.com/FastComments/fastcomments-joomla/releases/latest) Joomla 3 paketinin üzerine yükleyebilirsiniz. Eklenti ayarları korunur ve makaleler konu tanımlayıcılarını ve yorumlarını korur.

<sup>Not!</sup> K2 yalnızca Joomla 3 üzerinde çalışır, bu nedenle yükseltmeden önce K2 öğelerinin Joomla makaleleri gibi yeni bir yuva bulması gerekir. Bir öğenin yorumlarını taşıdıktan sonra korumak için, yeni makalenin **Thread Identifier** değerini öğenin eski tanımlayıcısına ayarlayın.

Kaynak kod ve sürümler [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy) adresindedir.