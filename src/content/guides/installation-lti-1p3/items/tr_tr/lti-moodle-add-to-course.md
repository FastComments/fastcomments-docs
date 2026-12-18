Bu kılavuz, bir site yöneticisi aracı kaydettikten ve etkinlik seçicide gösterilecek şekilde ayarladıktan sonra FastComments'in bir Moodle 4.x dersine eklenmesini kapsar. FastComments henüz kaydedilmediyse, önce Moodle kayıt kılavuzuna bakın.

#### Dersi Düzenleme Modunda Açın

1. Derste bir Düzenleyen Öğretmen (veya daha yüksek rol) olarak Moodle'da oturum açın.
2. Dersi açın.
3. Ders başlığının sağ üst köşesindeki anahtarı kullanarak **Düzenleme modunu** açın.

Moodle 4.x, 3.x'in kullandığı eski "Etkinlik veya kaynak ekle" açılır menüsünü tam ekranlı bir etkinlik seçici iletişim kutusuyla değiştirdi. Moodle 4.5 aynı seçiciyi korur ancak en üste yıldızlı/favoriler satırı ekler, böylece FastComments'i bir kez sabitlemek sonraki bölümlerde daha hızlı erişilmesini sağlar.

#### FastComments Etkinliğini Ekleyin

1. Tartışmanın ait olduğu ders bölümüne (konu veya hafta) kaydırın.
2. O bölümün altındaki **Etkinlik veya kaynak ekle** seçeneğine tıklayın.
3. Seçici iletişim kutusunda **FastComments** öğesini seçin. Görmüyorsanız, aşağıdaki tuzaklar bölümüne atlayın.

Etkinlik ayarları formu açılır. Önemli alanlar:

- **Etkinlik adı** (zorunlu). Ders sayfasında ve not defterinde gösterilir. Örnek: `Week 3 Discussion`.
- **Etkinlik açıklaması**. Yorum dizisinin üzerinde gösterilen isteğe bağlı tanıtım metni.
- **Açıklamayı ders sayfasında göster**. Açıklamanın etkinliğe tıklamadan görünmesini istiyorsanız bunu işaretleyin.
- **Ön yapılandırılmış araç**. `FastComments` olarak ayarlanmış (seçiciden başlatıldığında otomatik seçilir). Değiştirmeyin.
- **Başlatma kapsayıcısı**. **Yeni pencere** olarak ayarlayın. "Aynı pencere"nin bazı Moodle dağıtımlarında neden sorun çıkardığını görmek için tuzaklar bölümüne bakın.
- **Araç URL'si**, **Genel anahtar**, **Paylaşılan gizli anahtar**, **Özel parametreler**. Boş bırakın. Dinamik Kayıt bunları site düzeyinde halletti.

En alta kaydırın ve **Kaydet ve derse dön** seçeneğine tıklayın (veya etkinliği hemen açmak için **Kaydet ve göster**).

Etkinlik, bölümde FastComments simgesiyle bir satır olarak görünür. Öğrenciler yorum dizisini açmak için satıra tıklar.

#### FastComments'i Editörle Satır İçi Gömün

Bir Sayfa, Kitap bölümü, Ders veya Atto ya da TinyMCE editörünü kullanan başka herhangi bir kaynak içinde bir dizi için:

1. Kaynağı düzenleme modunda açın.
2. İmleci dizinin görünmesini istediğiniz yere yerleştirin.
3. Editör araç çubuğunda **LTI** / **Harici araç** düğmesine tıklayın. Atto'da "LTI Advantage içeriği ekle" olarak etiketlenmiştir. TinyMCE'de (Moodle 4.3+ sürümünde varsayılan) **Daha fazla** menüsünün altında **Harici araçlar** olarak bulunur.
4. Araç listesinden **FastComments** öğesini seçin.
5. FastComments bir yorumlama stili ister. Bir yorum dizisi için **Comments** seçeneğini koruyun veya **Collab Chat** (veya **Collab Chat + Comments**) seçeneğini belirleyin ve öğrencilerin satır içinde vurgulayıp tartışmaları için bir metin yapıştırın. **Add** seçeneğine tıklayın. Bkz. [Yorumlama Stilleri](#lti-commenting-styles).
6. Editör bir LTI yer tutucu bloğu ekler. Kaynağı kaydedin.

Her gömülü örnek, derin bağlantı içerik öğesi kimliğine göre anahtarlanan ayrı bir dizidir, dolayısıyla üç FastComments gömmesi içeren bir Sayfa üç bağımsız dizi alır.

#### Erişimi Kısıtla ve Grup Ayarları

Standart Moodle etkinlik ayarları FastComments etkinlikleri için de geçerlidir:

- **Ortak modül ayarları** > **Grup modu**. Bunu **Ayrı gruplar** veya **Görünür gruplar** olarak ayarlamak, FastComments'i kendi başına grup başına dizilere bölmez. Moodle'ın grup modu yalnızca not defterini ve üye listesini filtreler. Grup başına ayrı bir dizi çalıştırmak için grup başına bir FastComments etkinliği ekleyin ve her birini kapsamak için **Erişimi kısıtla** seçeneğini kullanın.
- **Erişimi kısıtla** > **Kısıtlama ekle**. Standart Moodle koşullarını destekler: **Tarih**, **Not**, **Grup**, **Gruplama**, **Kullanıcı profili** ve iç içe kısıtlama kümeleri. Bir FastComments etkinliğini tek bir gruba kilitlemek için **Grup** seçeneğini kullanın.
- **Etkinlik tamamlama**. Tamamlama takibi istiyorsanız **Öğrencilerin bu etkinliği görmesi tamamlama için gerekli** olarak ayarlayın. FastComments şu anda başlatmanın ötesinde Moodle'a bir tamamlama olayı bildirmemektedir.

#### Rol Eşleme

FastComments, Moodle'ın her başlatmada gönderdiği LTI `roles` claim'ini okur ve aşağıdaki gibi eşler:

- Moodle **Yönetici** veya **Site yöneticisi** -> FastComments **admin**
- Moodle **Düzenleyen öğretmen** veya **Düzenlemeyen öğretmen** -> FastComments **moderator**
- Moodle **Öğrenci** -> FastComments **commenter**
- Moodle **Konuk** -> salt okunur

Yöneticiler herhangi bir yorumu silebilir, kullanıcıları yasaklayabilir ve dizi ayarlarını düzenleyebilir. Moderatörler, başlatıldıkları dizi içindeki yorumları silebilir ve onaylayabilir. Özel Moodle rolleri, kopyalandıkları arketipin eşlemesini devralır.

#### Öğrenciler Ne Görür

Öğrenciler FastComments etkinliğine tıklar (veya bir Sayfa veya Kitap içindeki gömülü bloğa kaydırır). Moodle, kimliklerini LTI başlatması aracılığıyla FastComments'e gönderir:

- Oturum açma ekranı yoktur. FastComments, Moodle hesabını kullanarak onları oturum açar.
- Görünen adları, e-postaları ve avatarları Moodle'dan gelir.
- Dizi `(Moodle site, ders, kaynak bağlantı kimliği)` kapsamındadır, dolayısıyla başka bir derse çoğaltılan aynı etkinlik yeni bir dizi alır.
- Yanıtlı tartışma, oylama ve bildirimler bağımsız bir FastComments dizisiyle aynı şekilde çalışır.

#### Genel Erişimi Kilitleyin (Önerilir)

Varsayılan olarak, FastComments yorum verileri herkese açık şekilde okunabilir. Bir dizinin URL'sini veya API uç noktasını tahmin edebilen herkes, Moodle dışında bile yorumlarını görüntüleyebilir. Ders tartışmaları için görüntülemeyi neredeyse kesinlikle yalnızca kayıtlı öğrencilerle sınırlamak istersiniz.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget özelleştirme sayfanızı</a> açın ve **Require SSO To View Comments** etkinleştirilmiş bir kural oluşturun, ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın, böylece diziler yalnızca imzalı LTI başlatması üzerinden yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsamlandırılacağı dahil tam anlatım için bkz. [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments).

#### Moodle Tuzakları

**FastComments etkinlik seçicide eksik.** Site yöneticisi aracı kaydetti ancak **Tool configuration usage** seçeneğini **Show in activity chooser and as a preconfigured tool** olarak ayarlamadı. Bunu **Site yönetimi** > **Eklentiler** > **Etkinlik modülleri** > **Harici araç** > **Araçları yönet** > FastComments kutucuğundaki dişli simgesi altından düzeltin.

**"Aynı pencere" olarak ayarlandığında başlatma başarısız olur veya boş bir çerçeve gösterir.** Moodle'ın oturum çerezleri varsayılan olarak `SameSite=Lax` kullanır ve bazı tarayıcılar, FastComments'ten dönüşte LTI 1.3'ün kullandığı siteler arası POST sırasında bunları temizler. Etkinlikte **Başlatma kapsayıcısını** **Yeni pencere** olarak ayarlayın. Bu, bir Sayfa veya Kitap içinde gömülü FastComments için katı bir gerekliliktir, çünkü editörle gömülü başlatma yolu her zaman yeni bir pencere açar.

**`iss` claim'i bir kiracı kimliği değil, Moodle site URL'sidir.** FastComments, LTI issuer olarak Moodle site URL'sini (`wwwroot` yapılandırma değeri) kullanır. Moodle örneğiniz yeni bir alana taşınırsa veya `wwwroot` değerini değiştirirseniz, mevcut FastComments dizileri eski issuer'a bağlı kalır ve yeni başlatmalarla eşleşmez. Aracı yeni URL'ye karşı yeniden kaydedin ve gerekirse dizileri FastComments yönetimi üzerinden taşıyın.

**Etkinlik yedekleme ve geri yükleme.** Bir dersi yedekleyip yeni bir derse geri yüklemek yeni kaynak bağlantı kimlikleri oluşturur, böylece geri yüklenen FastComments etkinlikleri boş dizilerle başlar. Orijinal ders orijinal dizileri korur. Bu, bir hata değil, amaçlanan davranıştır.

**Moodle 4.5 TinyMCE varsayılanı.** Moodle 4.5, yeni kurulumlar için varsayılan editör olarak TinyMCE ile birlikte gelir. Harici araç düğmesinin konumu ana araç çubuğu yerine **Daha fazla** (`...`) menüsünün altındadır. 4.1'den yükselten eski siteler, bir yönetici varsayılanı değiştirmediği sürece Atto'yu korur.