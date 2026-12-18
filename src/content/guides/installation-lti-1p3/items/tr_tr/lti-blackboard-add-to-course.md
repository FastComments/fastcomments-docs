Bir yönetici FastComments'u LTI 1.3 Advantage aracı olarak kaydettikten ve kurum politikalarını onayladıktan sonra, eğitmenler bu aracı standart Blackboard yerleştirme noktaları üzerinden derslere ekler. Adımlar Ultra Course View ile Original Course View arasında farklılık gösterir, bu nedenle her ikisi de aşağıda ele alınmıştır.

#### Ultra Course View

Ultra Course View, 2026 itibarıyla Blackboard Learn SaaS'ta varsayılan olarak gelir.

1. Dersi açın ve **Course Content** sayfasına gidin.
2. Yorum dizisinin ana hat üzerinde görünmesini istediğiniz yere gelin veya dokunun ve mor **+** (Add content) düğmesine tıklayın.
3. **Content Market** seçeneğini seçin. Content Market paneli, kurumunuz için onaylanmış tüm LTI araçlarını ve Building Block yerleştirmelerini listeler.
4. **FastComments** kutucuğunu bulun ve tıklayın. Blackboard, **+** menüsünü açtığınız konumda bir içerik öğesi oluşturur.
5. Öğe, kişisel varsayılanı **Hide from students** kapalı olan eğitmenler için ana hatlarda varsayılan olarak "Visible to students" girişi olarak yerleşir. Varsayılanınız **Hidden** ise, öğe gizli olarak oluşturulur ve hazır olduğunuzda öğe satırındaki görünürlük seçicisini değiştirirsiniz.
6. Öğeyi yeniden adlandırmak için ana hatlardaki başlığa tıklayın ve yeni bir etiket yazın. Öğrencilerin ana hatlarda gördüğü başlık, FastComments dizi tanımlayıcısından bağımsızdır, bu nedenle yeniden adlandırma her zaman güvenlidir.

**Content Market** seçeneğini görmüyorsanız, kurumunuz bu yerleştirmeyi gizlemiştir. Aynı seçiciye, aynı **+** menüsündeki **LTI Tools** grubu altındaki **More tools** üzerinden de ulaşabilirsiniz.

#### Original Course View

Original Course View, Learn SaaS'ta hâlâ desteklenmektedir ve Q4 2024 CU sürüm hattındaki kendi kendine barındırılan Learn 9.1 siteleri için birincil deneyim olmaya devam etmektedir.

1. Dersi açın ve bir **Content Area** alanına girin (örneğin, ders menüsündeki varsayılan **Information** veya **Content** alanı).
2. Sayfanın sağ üstündeki anahtarla **Edit Mode** modunu açın.
3. Eylem çubuğunda **Build Content** seçeneğine tıklayın.
4. **Learning Tools** alt menüsünde **FastComments** seçeneğine tıklayın. Learning Tools alt menüsü, yönetici aracı kaydettikten sonra LTI 1.3 araç yerleştirmelerinden doldurulur. Görmüyorsanız, aşağıdaki gotchas bölümüne bakın.
5. **Create FastComments** formunda şunları ayarlayın:
   - **Name**: öğrencilerin içerik alanında göreceği etiket.
   - **Description**: gömülü dizinin üzerinde gösterilen isteğe bağlı metin.
   - **Permit Users to View this Content**: Evet/Hayır kullanılabilirlik anahtarı.
   - **Track Number of Views**: Blackboard'un öğe başına görüntüleme istatistiklerini istiyorsanız etkinleştirin. FastComments kendi analizlerini bağımsız olarak yürütür.
   - **Date and Time Restrictions**: isteğe bağlı **Display After** / **Display Until** zaman aralıkları.
6. Gönderin. Araç, içerik alanında tıklanabilir bir öğe olarak görünür.

#### Bir Öğenin veya Belgenin İçine Gömme

Her iki ders görünümünde de eğitmenler, Content Editor'ın LTI Advantage düğmesi aracılığıyla FastComments'u bir Item, Document veya herhangi bir zengin metin alanının gövdesine satır içinde gömer.

Ultra Course View:

1. Bir **Document** oluşturun veya düzenleyin.
2. Dizinin görünmesini istediğiniz belge gövdesinin içinde **Add content** seçeneğine tıklayın.
3. Editör araç çubuğunda **Insert content** menüsünü açın ve **Content Market** (LTI Advantage / Deep Linking giriş noktası) seçeneğine tıklayın.
4. **FastComments** seçin. FastComments bir yorumlama stili sorar: **Comments** seçeneğini koruyun veya **Collab Chat** (ya da **Collab Chat + Comments**) seçin ve bir okuma yapıştırın. **Add** seçeneğine tıklayın; Blackboard, belge gövdesine imleç konumuna gömülü bir blok ekler. Bkz. [Commenting Styles](#lti-commenting-styles).
5. Belgeyi kaydedin. Öğrenciler, diziye kaydırarak geçtiklerinde satır içinde oluşturulmuş olarak görürler.

Original Course View:

1. Zengin metin gövdesine sahip herhangi bir öğeyi düzenleyin.
2. Content Editor araç çubuğunda **Add Content** artı simgesine tıklayın ve **Content Market** seçeneğini seçin (eski Q4 2024 CU'larda **Add Content from External Tool** olarak etiketlenir).
3. **FastComments** seçin, bir yorumlama stili belirleyin ve **Add** seçeneğine tıklayın. Editör, derin bağlantılı kaynağa referans veren bir yer tutucu blok ekler.
4. Öğeyi gönderin.

Her derin bağlantı gömmesi kendi FastComments dizisini üretir; dolayısıyla iki gömülü FastComments bloğu içeren bir Item, iki bağımsız yorum akışına sahiptir.

#### Görünürlük, Sürüm Koşulları ve Grup Kısıtlamaları

FastComments içerik öğeleri, üzerine yerleştirilen erişim kontrolü kuralları açısından diğer tüm Blackboard içerik öğeleri gibi davranır.

- Ultra: satırdaki görünürlük seçicisine tıklayın (**Visible to students**, **Hidden from students**, **Conditional availability**). Conditional availability; tarih/saat aralıklarını, not defteri öğelerine karşı performans kurallarını ve ders gruplarına karşı üye kurallarını destekler.
- Original: öğenin bağlam menüsünü açın ve aracı tarihe, üyeliğe, nota veya inceleme durumuna göre kısıtlamak için **Adaptive Release** veya **Adaptive Release: Advanced** seçeneğini belirleyin. Öğeyi belirli ders gruplarıyla kısıtlamak için öğe üzerinde **Set Group Availability** seçeneğini kullanın.

FastComments, Blackboard'un kapısının neye karar verdiğini uygular. Blackboard bir öğrenci için öğeyi gizliyorsa, LTI lansmanı o öğrenci için asla gerçekleşmez ve moderatör görünümünde görünmez.

#### Not Defteri Davranışı

FastComments, LTI Advantage Assignment and Grade Services üzerinden not geri bildirimi yapmaz. FastComments içerik öğeleri için otomatik olarak bir not sütunu oluşturulmaz.

Blackboard kiracınız, notlama meta verilerinden bağımsız olarak her yeni içerik öğesi için otomatik olarak bir not defteri sütunu oluşturacak şekilde yapılandırılmışsa, yine de boş bir sütun görünür. Gizlemek için:

- Ultra: **Gradebook** bölümünü açın, sütun başlığına tıklayın, **Edit** seçeneğini belirleyin ve **Show to students** ile **Include in calculations** seçeneklerini kapatın. Ya da kurumunuz notlanmamış öğeler için sütun silmeye izin veriyorsa **Delete** seçeneğini kullanın.
- Original: **Grade Center** bölümünü açın, sütunun chevron simgesine tıklayın, **Hide from Users (on/off)** seçeneğini belirleyin ve isteğe bağlı olarak **Column Organization** altında **Hide from Instructor View** seçeneğini kullanın.

#### Öğrenciler Ne Görür?

Bir öğrenci FastComments öğesini açtığında veya gömülü bir bloğa kaydırdığında:

1. Blackboard, LTI 1.3 mesajını FastComments'a başlatır. Öğrenci, bir giriş formu görmeden Blackboard kimliği (ad, e-posta, avatar, rol) üzerinden SSO ile oturum açar.
2. Yorum dizisi iframe içinde oluşturulur. Dallanma, yanıtlar, bahsetmeler ve tepkiler, FastComments'ta yapılandırılan yorum widget'ı ayarlarına göre kullanılabilir.
3. Yorumları Blackboard hesaplarına atfedilir. Öğrenci daha sonra adını veya fotoğrafını Blackboard'da düzenlerse, bir sonraki lansman FastComments profilini günceller.

Blackboard'dan FastComments'a rol eşlemesi:

- **System Administrator** ve **Course Builder**, FastComments **admin** rolüne eşlenir.
- **Instructor** ve **Teaching Assistant**, FastComments **moderator** rolüne eşlenir.
- **Student**, **Guest** ve **Observer**, FastComments **commenter** rolüne eşlenir.

Moderatörler, dizideki her yorum üzerinde satır içinde moderasyon kontrollerini (sabitleme, gizleme, yasaklama, silme) görürler.

#### Genel Erişimi Kilitleme (Önerilir)

Varsayılan olarak, FastComments yorum verileri herkese açık şekilde okunabilir. Bir dizinin URL'sini veya API uç noktasını tahmin edebilen herkes, Blackboard dışında bile yorumlarını görüntüleyebilir. Ders tartışmaları için görüntülemeyi neredeyse kesinlikle yalnızca kayıtlı öğrencilerle sınırlamak istersiniz.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget özelleştirme sayfanızı</a> açın, **Require SSO To View Comments** etkinleştirilmiş bir kural oluşturun ve ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın; böylece diziler yalnızca imzalı LTI lansmanı üzerinden yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsamlandırılacağı dahil tam açıklama için [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) bölümüne bakın.

#### Dizi Kapsamlandırma

FastComments her diziyi **(Blackboard host, course ID, resource link ID)** ile kapsamlar. Aynı derste iki FastComments öğesi iki dizi üretir. İki ders kabuğuna kopyalanan aynı öğe (örneğin, ders kopyalama yoluyla) iki dizi üretir, çünkü Blackboard kopyalama sırasında yeni bir resource link ID atar. Ders kopyaları arasında paylaşılan bir diziyi korumak için, kopyayı başlatmadan önce FastComments'ta yapılandırılmış açık bir thread URN ile Deep Linking kullanın.

#### Blackboard'a Özgü Gotchas

**FastComments kutucuğu Build Content menüsünde (Original) veya Content Market'te (Ultra) eksik.** Yönetici aracı onaylamış ancak ilgili yerleştirmeyi engelleyen bir kurum politikası bırakmıştır. **Administrator Panel** > **Integrations** > **LTI Tool Providers** bölümüne gidin, FastComments girişini düzenleyin ve hem **Course Content Tool** (Original) hem de **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra) yerleştirmelerinin etkin olduğunu doğrulayın. Kaydedin ve ders sayfasını yenileyin.

**Lansmanda "Tool not configured for this context" veya "Tool is not deployed" hatası.** Dinamik kayıt sırasında kaydedilen dağıtım kapsamı, dersin ait olduğu kurum bağlamıyla eşleşmiyor. Blackboard'un araç sağlayıcı girişinde, **Deployment ID** değerinin FastComments'un bu kiracı için LTI 1.3 Configuration sayfasında gösterdiğiyle eşleştiğini doğrulayın. Farklıysa, yerleştirmeyi silin ve yeni bir kayıt URL'sinden (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">buradan alın</a>) dinamik kaydı yeniden çalıştırın.

**Iframe yüksekliği sabit görünüyor veya içerik kesiliyor.** Bazı Blackboard kiracıları, varsayılan LTI iframe-yeniden boyutlandırma postMessage'ını engelleyen katı bir Content Security Policy ile gelir. FastComments, uyumluluğu en üst düzeye çıkarmak için hem Canvas tarzı `lti.frameResize` mesajını hem de IMS spesifikasyon formundaki `org.imsglobal.lti.frameResize` mesajını yayar, ancak kiracı düzeyinde bir CSP geçersiz kılması üst dinleyiciyi engeller. Yöneticinizden `*.fastcomments.com` adresinin LTI araç izin listesinde olduğunu ve hiçbir özel CSP başlığının postMessage olaylarını kaldırmadığını doğrulamasını isteyin. Bundan sonra yeniden boyutlandırma ek yapılandırma olmadan çalışır.

**Ders kopyalama dizileri çoğaltır.** Blackboard ders kopyalama, LTI yerleştirmeleri için yeni resource link ID'leri atar; bu nedenle kopyalanan dersler boş dizilerle başlar. Bu beklenen bir durumdur. Kopyalanan dersin orijinal diziyi devralmasını gerekiyorsa, kopyalamadan önce açık bir thread URN ile Deep Linking kurun veya dizileri toplu olarak yeniden eşlemek için FastComments desteğiyle iletişime geçin.

**Öğrenci lansmanda genel bir Blackboard hatası görüyor.** Neden, eksik veya bayat bir `email` claim'idir. FastComments için kurum politikasında **User Fields to Send** altında **Role**, **Name** ve **Email Address** seçeneklerinin etkin olduğunu doğrulayın. Kaydedin, ardından yeni bir tarayıcı oturumunda tekrar lansman yapın.