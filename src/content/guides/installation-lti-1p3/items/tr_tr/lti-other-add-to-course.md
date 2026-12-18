FastComments platforma kaydedildikten sonra, eğitmenler onu platformun standart harici araç akışlarını kullanarak ders içeriğine ekler. Bu sayfa Sakai 23.x ve Schoology Enterprise sürümlerini kapsar.

#### Genel Erişimi Kilitleyin (Önerilir)

Varsayılan olarak, FastComments yorum verileri her iki platformda da herkese açık şekilde okunabilir. Bir thread'in URL'sini veya API endpoint'ini tahmin edebilen herkes, Sakai veya Schoology dışında bile yorumlarını görüntüleyebilir. Ders tartışmaları için görüntülemeyi neredeyse kesinlikle yalnızca kayıtlı öğrencilerle sınırlamak istersiniz.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget özelleştirme sayfanızı</a> açın ve **Require SSO To View Comments** seçeneği etkinleştirilmiş bir kural oluşturun, ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın; böylece thread'ler yalnızca imzalı LTI başlatma işlemi üzerinden yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsamlandırılacağı dahil, tam adım adım rehber için [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) sayfasına bakın.

#### Sakai

**1. Bir siteye FastComments ekleyin**

Site yöneticisi aracı site bazında etkinleştirir:

1. Siteyi açın ve sol gezinmede **Site Info** seçeneğine tıklayın.
2. **Manage Tools** seçeneğine tıklayın.
3. **External Tools** listesine ilerleyin ve **FastComments** seçeneğini açın.
4. **Continue** seçeneğine tıklayın, araç listesini gözden geçirin ve ardından **Finish** seçeneğine tıklayın.

FastComments artık sitede sol gezinme öğesi olarak görünür.

**2. Sol gezinme öğesini yeniden sıralayın**

**Site Info** > **Tool Order** bölümüne gidin. **FastComments** öğesini istediğiniz konuma sürükleyin ve **Save** seçeneğine tıklayın. Bu ekrandan gezinme etiketini yeniden adlandırabilir ve öğrencilerden gizleyebilirsiniz.

**3. Bir Lessons sayfasına satır içi gömme**

FastComments'u bağımsız bir sol gezinme aracı olarak değil, doğrudan bir Lessons sayfasının içine yerleştirmek için:

1. Sitedeki **Lessons** aracını açın.
2. **Add Content** > **Add External Tool** seçeneğine tıklayın.
3. Listeden **FastComments** seçeneğini seçin.
4. FastComments kayıt sırasında Deep Linking duyurduysa, Sakai FastComments yorumlama stili seçicisini açar: **Comments** seçeneğini koruyun veya **Collab Chat** (ya da **Collab Chat + Comments**) seçeneğini seçip bir okuma yapıştırın ve ardından **Add** seçeneğine tıklayın. Deep Linking duyurulmadıysa, Sakai yorumlarla birlikte varsayılan bir başlatma bağlantısı ekler.
5. Lessons öğesini kaydedin.

Gömülü her örnek, o kaynak bağlantısına özgü kendi thread'ine sahiptir.

**4. Öğrenci erişimi için izin ayarlamaları**

Sakai, harici araç başlatmalarını Realms üzerinden kontrol eder. Öğrencilerin FastComments'u başlatabildiğini doğrulamak için:

1. Sakai yöneticisi olarak oturum açın ve **Administration Workspace** > **Realms** bölümünü açın.
2. İlgili realm'i açın (örneğin, `!site.template.course` veya belirli site realm'i).
3. `access` rolünde `lti.launch` izninin etkin olduğunu ve **external.tools** grubundaki rol izinlerinin verildiğini doğrulayın.
4. Realm'i kaydedin.

Site düzeyinde geçersiz kılmalar için, yönetici **Site Info** > **Tool Order** bölümünden rol bazında araç görünürlüğünü ayarlayarak FastComments'u rol bazında gizleyebilir veya gösterebilir.

**5. Öğrenciler ne görür**

Öğrenciler FastComments sol gezinme öğesine tıklar (veya gömülü Lessons bloğuna ilerler) ve doğrudan dallanmış yorum görünümüne ulaşır. SSO otomatiktir: Sakai, kullanıcının kimliğini LTI başlatma işleminde iletir ve FastComments onları Sakai hesapları altında oturum açar.

Rol eşlemesi:

- Sakai `Instructor` -> FastComments moderatörü
- Sakai `Admin` (Administration Workspace'te yönetici) -> FastComments yöneticisi
- Sakai `Student` / `access` -> FastComments yorumcusu

**6. Sakai tuzakları**

- **Araç, Manage Tools içinde görünmüyor.** FastComments, External Tools listesinde görünmüyorsa, Sakai yöneticisinin araç kayıt defterini açması (**Administration Workspace** > **External Tools** > **FastComments**) ve **Stealthed** değerini `false` olarak ayarlaması gerekir. Stealthed araçlar, site bazındaki Manage Tools seçicide gizlenir.
- **Paylaşılan oturumlu tarayıcılarda başlatmaların bozulması.** Sakai'nin portal CSRF token'ı tarayıcı oturumuna bağlıdır. Bir öğrenci farklı sekmelerde iki Sakai sitesinde oturum açmışsa veya eski bir oturumu varsa, başlatma işlemi 403 döndürür. Çözüm: diğer Sakai sekmelerini kapatın, oturumu kapatın, yeniden oturum açın ve yeniden başlatın. Bu durum küme genelinde gerçekleşiyorsa, yöneticiler `sakai.csrf.token.cache.ttl` değerini de yükseltebilir.
- **Çerçeve gömme.** Yorum thread'inin bir Lessons sayfası içinde kesilmemesi için `sakai.properties` içindeki `lti.frameheight` değerinin yeterince büyük olduğunu (600 veya üzeri) doğrulayın.

#### Schoology

Schoology Enterprise'ın iki kurulum senaryosu vardır. Aracı bir derse eklemeden önce hangisinin geçerli olduğunu doğrulayın.

**1. İki kurulum senaryosu**

- **(a) Enterprise düzeyinde kurulum.** Schoology Sistem Yöneticisi, FastComments'u kuruluş düzeyinde kurmuş ve tüm derslere veya belirli ders şablonlarına atamıştır. Eğitmenler kurulumu atlar ve doğrudan "Add Materials" adımına gider.
- **(b) Eğitmen kendi kendine kurulum.** Eğitmen, aracı tek bir derse **Course Options** > **External Tools** > **Install LTI Apps** bölümünden kurar. Kendi kendine kurulum, Sistem Yöneticisinin FastComments uygulamasını önce kuruluş düzeyinde onaylamış olmasını gerektirir.

**2. FastComments'u ders materyali olarak ekleyin**

Dersin içinde:

1. Dersi açın ve **Materials** bölümüne gidin.
2. **Add Materials** > **Add File/Link/External Tool** seçeneğine tıklayın.
3. **External Tool** seçeneğini seçin.
4. Kayıtlı araçlar listesinden **FastComments** seçeneğini seçin.
5. Bir **Name** belirleyin (öğrencilerin materyaller listesinde göreceği budur) ve isteğe bağlı bir **Description** girin.
6. **Enable Grading** (not geri gönderimi) seçeneğini **KAPALI** bırakın. FastComments, notları Schoology'ye geri bildirmez; bu nedenle not geri gönderimini etkinleştirmek boş bir not defteri sütunu oluşturur.
7. **Submit** seçeneğine tıklayın.

Materyal artık ders materyalleri listesinde görünür ve tıklandığında FastComments thread'ini açar.

**3. Rich Text düzenleyicisi üzerinden satır içi gömme**

Sistem Yöneticisi, kayıt sırasında FastComments için Deep Linking yerleşimini etkinleştirdiyse, eğitmenler yorum thread'ini herhangi bir Rich Text alanının içine gömebilir (ödev talimatları, sayfa gövdeleri, tartışma istemleri):

1. Hedef sayfada Rich Text düzenleyicisini açın.
2. Araç çubuğundaki **External Tool** (puzzle parçası) simgesine tıklayın.
3. **FastComments** seçeneğini seçin.
4. FastComments yorumlama stili seçicisinde **Comments** seçeneğini koruyun veya bir Collab Chat stili seçip bir okuma yapıştırın ve ardından **Add** seçeneğine tıklayın. Bkz. [Commenting Styles](#lti-commenting-styles).
5. Sayfayı kaydedin.

External Tool düğmesi Rich Text düzenleyicisinde görünmüyorsa, bu araç için bu kiracıda (tenant) Deep Linking devre dışıdır. Aşağıdaki tuzaklara bakın.

**4. Görünürlük ve bölüm (section) atamaları**

Schoology, araç kullanılabilirliğini Course Options üzerinden bölüm bazında kapsar:

1. Dersten, **Course Options** > **External Tools** seçeneğine tıklayın.
2. Kurulu her LTI uygulaması için, uygulamanın dersteki tüm bölümlere mi yoksa belirli bölümlere mi açık olduğunu kontrol edersiniz.
3. FastComments'u belirli bölümlerle sınırlamak için, aracı görmemesi gereken bölümlerin işaretini kaldırın.
4. Bölüm düzeyindeki erişim, hangi bölümlerin FastComments için **Add Materials** > **External Tool** girişini göreceğini de belirler.

**5. Öğrenciler ne görür**

Öğrenciler FastComments materyaline tıklar (veya satır içi gömülü alana ilerler) ve dallanmış tartışmaya ulaşır. SSO, Schoology LTI başlatma işlemi aracılığıyla kendi Schoology hesapları altında otomatik olarak gerçekleşir.

Rol eşlemesi:

- Schoology `Administrator` -> FastComments yöneticisi
- Schoology `Instructor` -> FastComments moderatörü
- Schoology `Student` -> FastComments yorumcusu

**6. Schoology tuzakları**

- **Yalnızca Enterprise.** Kişisel ve ücretsiz Schoology hesapları LTI 1.3 araçlarını kuramaz. Kiracınız ücretsiz katmandaysa, **External Tools** seçeneği Course Options bölümünde bulunmaz. FastComments'u kullanmak için Schoology Enterprise'a yükseltin.
- **Kiracı varsayılanı olarak Deep Linking devre dışı.** Bazı Schoology kiracıları, Deep Linking yerleşimini kuruluş düzeyinde kısıtlar. Bu durumda, eğitmenler yalnızca **Add Materials** > **External Tool** akışını görür ve Rich Text düzenleyicisinde External Tool düğmesini görmez. Satır içi gömmeyi etkinleştirmek için, Sistem Yöneticisi **System Settings** > **Integration** > **LTI 1.3** > **FastComments** bölümüne gider, **Content Item / Deep Linking** yerleşimini etkinleştirir ve kaydeder.
- **Bölüm bazında atama geçersiz kılma.** FastComments kuruluş düzeyinde atanmışsa ancak eğitmen onu **Add Materials** içinde göremiyorsa, dersin bölümü kuruluş düzeyindeki atamadan hariç tutulmuştur. Sistem Yöneticisinden bölümü FastComments uygulama atamasına eklemesini isteyin.
- **Materyal adı ile thread kimliği.** Materyalin Schoology'de yeniden adlandırılması, yorum thread'ini taşımaz. Thread'ler LTI resource link ID'sine göre anahtarlanır; bu nedenle yeniden adlandırma aynı thread'i korur; materyali silip yeniden oluşturmak ise yeni ve boş bir thread oluşturur.