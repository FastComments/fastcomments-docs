Bu sayfa, bir yönetici aracı kaydettikten ve bir dağıtım (deployment) oluşturduktan sonra FastComments'in bir Brightspace dersine nasıl ekleneceğini anlatır. Araç henüz kaydedilmemişse, önce D2L kayıt rehberine bakın.

<div class="screenshot white-bg">
    <div class="title">Brightspace'te bir ünite konusu olarak gömülü FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="Bir Brightspace ünitesi içinde çalışan FastComments; dallanmış yorumları ve bir @-bahsetme seçiciyi gösterir" />
</div>

Brightspace iki içerik yazma deneyimi sunar: **Classic Content** ve **New Content Experience** (ayrıca **Lessons** olarak da bilinir). Her ikisi de FastComments'i kullanıma sunar, ancak menü yolları farklıdır. Aşağıdaki her bölüm, ikisinin farklılaştığı yerlerde ikisini de kapsar.

#### FastComments Aracını Bulma

FastComments aracı, bir ders içerik düzenleyicisinde iki yerde görünür:

1. Bir modülün/ünitenin **Add Existing** düğmesinden ulaşılan etkinlik seçici (eski Brightspace sürümlerinde **Add Existing Activities** olarak etiketlenmiştir). Güncel Brightspace sürümlerinde FastComments doğrudan seçicide görünür; eski sürümlerde bir **External Learning Tools** alt menüsünün altına yerleştirilmiştir. Her iki yol da FastComments'i bağımsız bir konu (topic) olarak ekler.
2. HTML düzenleyicisinin içindeki, **LTI Advantage** altındaki **Insert Stuff** iletişim kutusu. Bu, FastComments'i LTI deep linking akışı aracılığıyla bir HTML konusuna satır içi olarak gömer.

FastComments her iki seçicide de görünmüyorsa, dağıtım dersi barındıran org unit için etkinleştirilmemiş demektir. Brightspace yöneticinizden **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments aracı > **View Deployments** yolunu açmasını, dağıtımı açmasını ve dersin org unit'ini (veya bir üst org unit'i) **Org Units** altına eklemesini isteyin.

#### FastComments'i Bir Modülde Konu Olarak Ekleme

Classic Content:

1. Dersi açın ve navbar'daki **Content** düğmesine tıklayın.
2. Tartışmayı barındırması gereken modülü seçin (veya **Add a module** ile bir tane oluşturun).
3. **Add Existing** düğmesine tıklayın (eski Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. Seçicide **FastComments** düğmesine tıklayın. Brightspace modülde bir konu oluşturur ve sizi içerik görünümüne geri döndürür.
5. Yeni konuya tıklayın. Satır içi başlık düzenleyicisini kullanarak `FastComments Discussion` gibi açıklayıcı bir adla yeniden adlandırın.

New Content Experience (Lessons):

1. Dersi açın ve **Content** düğmesine tıklayın.
2. Tartışmayı barındırması gereken üniteyi ve dersi (lesson) açın.
3. **Add** > **Existing Activity** yolunu izleyin ve **FastComments** seçeneğini seçin (eski Brightspace: **External Learning Tools** altında iç içe geçmiş).
4. Etkinlik derse eklenir.
5. Yeniden adlandırmak için etkinlik başlığına tıklayın.

Herhangi bir kullanıcı (eğitmen veya öğrenci) konuyu ilk kez açtığında, FastComments o resource link için ileti dizisini (thread) başlatır. İleti dizisi resource link ID'sine bağlıdır, bu nedenle konuyu yeniden adlandırmak veya taşımak hangi ileti dizisinin yüklendiğini değiştirmez.

#### FastComments'i Bir HTML Konusuna Satır İçi Gömme

Bu akışı, yorumların ayrı bir konu olarak değil, aynı konu sayfasındaki bir okuma materyalinin, videonun veya diğer içeriğin altında görünmesini istediğinizde kullanın.

1. Modülde/derste bir HTML konusu açın veya oluşturun.
2. Brightspace HTML düzenleyicisini açmak için **Edit HTML** düğmesine tıklayın.
3. İmleci yorum ileti dizisinin görünmesini istediğiniz yere getirin.
4. **Insert Stuff** düğmesine tıklayın (düzenleyici araç çubuğundaki yapboz parçası simgesi).
5. Insert Stuff iletişim kutusunda **LTI Advantage** bölümüne ilerleyin ve **FastComments** düğmesine tıklayın.
6. FastComments bir yorumlama stili ister. Bir yorum ileti dizisi için **Comments** seçeneğini koruyun veya **Collab Chat** (ya da **Collab Chat + Comments**) seçeneğini seçin ve öğrencilerin satır içi olarak vurgulayıp tartışmaları için bir okuma materyali yapıştırın. **Add** düğmesine tıklayın. Bkz. [Commenting Styles](#lti-commenting-styles).
7. Brightspace, LTI başlatmasını temsil eden bir yer tutucu blokla HTML düzenleyicisine geri döner. Konuda **Save and Close** düğmesine tıklayın.

Konu yüklendiğinde, Brightspace yer tutucuyu LTI aracılığıyla FastComments'i otomatik başlatan bir iframe ile değiştirir. Öğrenciler tartışma ileti dizisini satır içinde görür.

Tek bir HTML konusu birden fazla deep-linked FastComments gömme öğesi barındırabilir. Her deep link ayrı bir resource link ID'si ürettiği için her gömme kendi ileti dizisini alır.

#### Modül Konusu mu, Satır İçi Quicklink mi?

**Modül konusu** yaklaşımını şu durumlarda seçin:

- Tartışma, modüldeki o adımın birincil etkinliğiyse.
- Konunun Brightspace'in içindekiler tablosunda, tamamlama takibinde ve Class Progress'te görünmesini istiyorsanız.

**Satır içi gömme** yaklaşımını şu durumlarda seçin:

- Yorumların aynı sayfadaki diğer içeriğin altında durmasını istiyorsanız.
- İçindekiler tablosunda ayrı, tamamlanabilir bir öğe istemiyorsanız.

#### Görünürlük, Taslak ve Yayın Koşulları

Yeni bir FastComments konusu varsayılan olarak öğrencilere görünürdür. Kurulum yaparken gizlemek için:

1. İçerik düzenleyicide konu başlığına (Classic) veya etkinliğin üç nokta menüsüne (New Content Experience) tıklayın.
2. Durumu **Draft** olarak ayarlayın (Classic) veya **Visibility** düğmesini kapatın (New Content Experience).

Taslak konular öğrencilere görünmez. Eğitmenler ve TA'lar bunları "Draft" rozetiyle görmeye devam eder.

Konuyu belirli bir grup veya bölümle sınırlamak için:

1. Konuyu açın.
2. Konu başlığı menüsü > **Edit Properties In-place** (Classic) veya **Edit** > **Restrictions** (New Content Experience) yolunu izleyin.
3. **Release Conditions** altında **Create** düğmesine tıklayın.
4. **Group enrollment** veya **Section enrollment** seçeneğini seçin, grubu/bölümü seçin ve kaydedin.

Yayın koşulları, FastComments'in kendi rol eşlemesiyle birikir. Konuyu göremeyen öğrenciler bir LTI başlatması alamaz.

#### Öğrenciler İlk Başlatmada Ne Görür?

Bir öğrenci konuya tıkladığında (veya gömme içeren bir HTML konusu yüklediğinde):

1. Brightspace LTI 1.3 başlatmasını arka planda gerçekleştirir.
2. FastComments öğrencinin adını, e-postasını, avatar URL'sini ve LMS rolünü alır ve onu otomatik olarak oturum açar. FastComments giriş istemi görünmez.
3. O resource link için yorum ileti dizisi, Brightspace iframe'inin içinde görüntülenir.

Başlatmadaki rol eşlemesi:

- Brightspace `Administrator`, ileti dizisi için FastComments **admin** olur (tam moderasyon, silme, yasaklama ve yapılandırma erişimi).
- Brightspace `Instructor`, FastComments **moderator** olur (sabitleme, gizleme, silme, yasaklama).
- Diğer tüm roller (`Learner`, `TeachingAssistant` vb.) standart yorumcu olur.

Yorumlar öğrencinin Brightspace hesabına atfedilir. Öğrenci adını veya avatarını Brightspace'te düzenlerse, bir sonraki LTI başlatması bu değişikliği senkronize eder.

#### Genel Erişimi Kilitleme (Önerilir)

Varsayılan olarak FastComments yorum verileri herkese açık şekilde okunabilir. Bir ileti dizisinin URL'sini veya API uç noktasını tahmin edebilen herkes, Brightspace dışında bile yorumlarını görüntüleyebilir. Ders tartışmaları için görüntülemeyi neredeyse kesinlikle yalnızca kayıtlı öğrencilerle sınırlamak istersiniz.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget özelleştirme sayfanızı</a> açın, **Require SSO To View Comments** etkinleştirilmiş bir kural oluşturun ve ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın; böylece ileti dizileri yalnızca imzalı LTI başlatması aracılığıyla yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsanacağı dahil, tam rehber için [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) sayfasına bakın.

#### Iframe Yüksekliği ve Yeniden Boyutlandırma

FastComments, her ileti dizisi görüntülemesinde ve içerik değişikliklerinde (yeni yorum, yanıtları genişletme) `org.imsglobal.lti.frameResize` postMessage'ını yayar. Brightspace bu mesajı dinler ve iframe yüksekliğini ayarlar; böylece ileti dizisi kesilmez ve iç kaydırma çubuğu gösterilmez.

Iframe sabit ve kısa bir yükseklikte kalıyorsa:

- Dersin HTTPS üzerinden yüklendiğini doğrulayın. Brightspace'in postMessage dinleyicisi karışık içerikli çerçeveleri reddeder.
- Hiçbir tarayıcı uzantısının postMessage kanalını engellemediğini doğrulayın.
- Bir HTML konusundaki satır içi gömmeler için, çevresindeki HTML iframe'i sabit yükseklikli bir kapsayıcıya sarmamalıdır. Üst öğeden tüm satır içi `style="height: ..."` ifadelerini kaldırın.

#### Brightspace'e Özgü Tuzaklar

**Araç, Add Existing seçicide görünmüyor.** Dağıtım, bu dersin org unit'i için etkinleştirilmemiş. Bir yöneticinin org unit'i (veya bir üst birimi) dağıtımın **Org Units** listesine eklemesi gerekir. Yalnızca araç kaydı yeterli değildir; dağıtım, hangi derslerin aracı göreceğini belirler.

**Başlatmada `deployment_id` uyuşmazlığı.** FastComments, bir kayıt için gördüğü ilk `deployment_id`'yi TOFU-pins ile sabitler. Bir yönetici orijinal dağıtımı silip yenisini oluşturursa, yeni dağıtımdan gelen başlatmalar bir dağıtım uyuşmazlığı hatasıyla reddedilir. Çözüm, FastComments'i yeniden kaydetmektir (yeni bir kayıt URL'si oluşturun (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">buradan alın</a>) ve Dynamic Registration'ı yeniden çalıştırın); eski yapılandırma kaydı değiştirilir.

**Araç başlatılıyor ancak "Invalid LTI launch" gösteriyor.** Ders, dağıtımın kapsadığından farklı bir tenant/org yapısındadır veya dağıtım kayıttan sonra devre dışı bırakılmıştır. **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** düğmesini ve dağıtımın org unit listesini yeniden kontrol edin.

**FastComments içinde adlar ve roller eksik.** Brightspace, LTI başlatmalarını Names and Role Provisioning Services (NRPS) claim'leriyle gönderir. Bir ders eski bir LTI 1.1 bağlantısından yükseltildiyse, başlatmada `name` ve `email` claim'leri eksiktir. FastComments konusunu **Add Existing** ile yeniden ekleyin (eski bağlantıyı taşımayın); böylece başlatma LTI 1.3 kullanır.

**Gömme, otomatik SSO yerine bir giriş ekranı gösteriyor.** HTML konusu, **Insert Stuff** > **LTI Advantage** yoluyla değil, FastComments'i işaret eden düz bir `<iframe>` olarak eklenmiş. Düz iframe'ler LTI başlatmasını atlar ve kullanıcıları herkese açık FastComments sayfasına götürür. Iframe'i silin ve Insert Stuff akışıyla yeniden ekleyin.