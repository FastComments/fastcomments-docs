Bu kılavuz, yaygın SAML kimlik doğrulama sorunlarını ve çözümlerini kapsar.

### Sertifika ve Güvenlik Sorunları

#### Geçersiz Sertifika Hatası

**Belirtiler**:
- "Certificate validation failed" hatası
- Kullanıcılar SAML kimlik doğrulamasını tamamlayamıyor
- SAML yanıtları reddediliyor

**Yaygın Nedenler**:
- Sertifika biçimi hatalı
- Sertifikanın süresi dolmuş
- Yanlış sertifika sağlanmış
- Sertifikada fazladan karakterler veya boşluklar var

**Çözümler**:
1. **Sertifika Biçimini Doğrulayın**:
   - Sertifikanın `-----BEGIN CERTIFICATE-----` ve `-----END CERTIFICATE-----` işaretlerini içerdiğinden emin olun
   - Fazladan boşlukları veya satır sonlarını kaldırın
   - Sertifikayı doğrudan IdP meta verilerinden veya yapılandırmasından kopyalayın

2. **Sertifika Geçerliliğini Kontrol Edin**:
   - Sertifikanın süresinin dolmadığını doğrulayın
   - Sertifikanın doğru IdP'ye ait olduğunu onaylayın
   - Biçimi kontrol etmek için çevrimiçi sertifika doğrulayıcıları kullanın

3. **Sertifikayı Yeniden İndirin**:
   - IdP'den yeni bir sertifika indirin
   - Varsa IdP meta veri URL'sini kullanın
   - Sertifikanın güncel IdP yapılandırmasıyla eşleştiğini onaylayın

#### İmza Doğrulama Başarısız

**Belirtiler**:
- SAML assertion imza doğrulama hataları
- IdP girişinden sonra kimlik doğrulama başarısız oluyor
- "Invalid signature" hata mesajları

**Çözümler**:
1. **Algoritma Uyuşmazlığı**:
   - FastComments'teki imza algoritmasının IdP ile eşleştiğini kontrol edin
   - Farklı imza algoritmalarını deneyin (SHA-256, SHA-1, SHA-512)
   - Digest algoritmasının IdP yapılandırmasıyla eşleştiğini doğrulayın

2. **Sertifika Sorunları**:
   - Doğru imzalama sertifikasının yapılandırıldığından emin olun
   - Sertifikanın IdP tarafından kullanılan özel anahtara karşılık geldiğini doğrulayın
   - IdP'de sertifika rotasyonu olup olmadığını kontrol edin

### Yapılandırma Sorunları

#### Yanlış Entity ID veya ACS URL

**Belirtiler**:
- IdP "Unknown Service Provider" bildiriyor
- SAML yanıtları yanlış uç noktaya gidiyor
- Kimlik doğrulama tamamlanmıyor

**Çözümler**:
1. **SP Bilgilerini Doğrulayın**:
   - Entity ID'yi FastComments yapılandırmasından birebir kopyalayın
   - ACS URL'nin şu biçimle eşleştiğinden emin olun: `https://fastcomments.com/saml/callback/{tenant-id}`
   - Tenant ID'de yazım hatası olup olmadığını kontrol edin

2. **IdP Yapılandırması**:
   - IdP'yi doğru SP Entity ID ile güncelleyin
   - Doğru ACS/Reply URL'sini yapılandırın
   - IdP binding ayarlarını doğrulayın (HTTP-POST tercih edilir)

#### Eksik veya Hatalı Öznitelikler

**Belirtiler**:
- Kullanıcılar uygun roller olmadan oluşturuluyor
- Kullanıcı profili bilgileri eksik
- "Email required" hataları

**Çözümler**:
1. **E-posta Özniteliği**:
   - IdP'nin e-posta özniteliğini gönderdiğinden emin olun
   - Öznitelik adı eşlemesini kontrol edin (email, emailAddress, vb.)
   - E-posta değerinin geçerli bir e-posta adresi olduğunu doğrulayın

2. **Rol Öznitelikleri**:
   - IdP'nin rol/grup bilgisini gönderdiğini onaylayın
   - Rol öznitelik adlarının FastComments beklentileriyle eşleştiğini kontrol edin
   - Rol değerlerinin FastComments rol adlarıyla birebir eşleştiğini doğrulayın

3. **Öznitelik Biçimi**:
   - Hem dizi hem de virgülle ayrılmış rol biçimlerini test edin
   - Öznitelik değerlerinde fazladan boşluk olmadığından emin olun
   - Rol adlarında büyük/küçük harf duyarlılığını kontrol edin

### Kimlik Doğrulama Akışı Sorunları

#### Yönlendirme Döngüsü

**Belirtiler**:
- Tarayıcı, FastComments ile IdP arasında sonsuza kadar yönlendirme yapıyor
- Kimlik doğrulama hiç tamamlanmıyor
- Tarayıcı geliştirici araçlarında birden fazla yönlendirme görünüyor

**Çözümler**:
1. **SP Yapılandırmasını Kontrol Edin**:
   - Entity ID'nin IdP yapılandırmasıyla birebir eşleştiğini doğrulayın
   - ACS URL'nin IdP'de doğru yapılandırıldığından emin olun
   - URL'lerdeki sondaki eğik çizgileri kontrol edin

2. **Oturum Sorunları**:
   - Tarayıcı çerezlerini temizleyin ve tekrar deneyin
   - Gizli/özel tarayıcı penceresinde test edin
   - Oturum zaman aşımı ayarlarını kontrol edin

#### Kimlik Doğrulamadan Sonra Erişim Reddedildi

**Belirtiler**:
- SAML kimlik doğrulaması başarılı oluyor
- Kullanıcı FastComments'e yönlendiriliyor
- "Access denied" veya izin hatası görüntüleniyor

**Çözümler**:
1. **Rol Ataması**:
   - Kullanıcının IdP'de uygun rollere sahip olduğunu doğrulayın
   - Rol özniteliğinin SAML yanıtında gönderildiğini kontrol edin
   - Rol adlarının FastComments gereksinimleriyle birebir eşleştiğini onaylayın

2. **Paket Sınırlamaları**:
   - Hesabın Flex, Pro veya Unlimited planına sahip olduğunu doğrulayın
   - SAML özelliğinin paket için etkinleştirildiğini kontrol edin
   - Paket SAML içeriyorsa ancak özellik kullanılamıyorsa destekle iletişime geçin

### Kimlik Sağlayıcıya Özgü Sorunlar

#### Microsoft Azure AD

**Yaygın Sorunlar**:
- Uygulama rol atamaları token'larda yansımıyor
- Claim'ler düzgün gönderilmiyor
- Kullanıcı atama gereksinimleri

**Çözümler**:
- FastComments uygulamasına kullanıcı atamasını kontrol edin
- Uygulama rollerinin düzgün yapılandırıldığını doğrulayın
- Claim eşlemesinin gerekli öznitelikleri içerdiğinden emin olun

#### Okta

**Yaygın Sorunlar**:
- Grup filtreleri doğru çalışmıyor
- Öznitelik ifadeleri (attribute statements) hatalı yapılandırılmış
- Uygulama atama sorunları

**Çözümler**:
- Öznitelik ifadesi yapılandırmasını gözden geçirin
- Grup atamasını ve filtreleme kurallarını kontrol edin
- Uygulamanın uygun kullanıcılara/gruplara atandığını doğrulayın

#### Google Workspace

**Yaygın Sorunlar**:
- Özel öznitelikler doğru eşlenmiyor
- Grup üyeliği gönderilmiyor
- SAML uygulaması yapılandırma hataları

**Çözümler**:
- Rol öznitelikleri için özel şema yapılandırın
- Grup üyeliği yayılımını kontrol edin
- SAML uygulaması öznitelik eşlemesini doğrulayın

### Ağ ve Bağlantı Sorunları

#### Zaman Aşımı Hataları

**Belirtiler**:
- Kimlik doğrulama işlemi zaman aşımına uğruyor
- "Request timeout" veya benzeri hatalar
- Yavaş kimlik doğrulama akışı

**Çözümler**:
1. **Ağ Bağlantısı**:
   - Güvenlik duvarı kurallarının FastComments iletişimine izin verdiğini kontrol edin
   - fastcomments.com için DNS çözümlemesini doğrulayın
   - IdP'den FastComments'e ağ bağlantısını test edin

2. **Performans Sorunları**:
   - IdP yanıt sürelerini kontrol edin
   - Sertifika zinciri doğrulamasının yavaş olmadığını doğrulayın
   - IdP ile kullanıcılar arasındaki ağ gecikmesini göz önünde bulundurun

#### SSL/TLS Sorunları

**Belirtiler**:
- Kimlik doğrulama sırasında sertifika uyarıları
- SSL el sıkışma hataları
- "Secure connection failed" hataları

**Çözümler**:
- Tüm SAML uç noktalarının HTTPS kullandığından emin olun
- İlgili tüm alan adları için sertifika geçerliliğini kontrol edin
- TLS sürümü uyumluluğunu doğrulayın

### Hata Ayıklama ve Günlükleme

#### Hata Ayıklama Bilgilerini Etkinleştirme

1. **Tarayıcı Geliştirici Araçları**:
   - SAML akışı sırasında Ağ (Network) sekmesini izleyin
   - JavaScript hataları için Konsolu (Console) kontrol edin
   - SAML POST isteklerini inceleyin (görünürse)

2. **IdP Günlükleme**:
   - IdP'nizde SAML hata ayıklamayı etkinleştirin
   - SAML istek/yanıt detayları için IdP günlüklerini gözden geçirin
   - Öznitelik eşleme sorunlarını kontrol edin

#### Yaygın Günlük Mesajları

**FastComments Günlükleri**:
- "SAML config not found" - SAML etkin değil veya hatalı yapılandırılmış
- "Invalid certificate" - Sertifika doğrulaması başarısız oldu
- "Missing email attribute" - SAML yanıtında gerekli e-posta sağlanmadı

**IdP Günlükleri**:
- "Unknown service provider" - Entity ID uyuşmazlığı
- "Invalid ACS URL" - Assertion Consumer Service URL'si hatalı
- "User not assigned" - Kullanıcının SAML uygulamasına erişimi yok

### Yardım Alma

#### Toplanması Gereken Bilgiler

Destekle iletişime geçerken şunları sağlayın:
- Tam hata mesajları ve zaman damgaları
- SAML yapılandırma detayları (hassas veriler olmadan)
- IdP türü ve sürümü
- Sorunu yeniden oluşturma adımları
- Tarayıcı ve ağ bilgileri

#### FastComments Desteği

SAML ile ilgili sorunlar için:
1. [destek portalını](https://fastcomments.com/auth/my-account/help) kullanın
2. Tenant ID ve etkilenen kullanıcı e-postalarını ekleyin
3. Hata mesajlarını ve yapılandırma detaylarını sağlayın
4. IdP türünü ve yapılandırma yaklaşımını belirtin

#### IdP Desteği

IdP'ye özgü sorunlar için:
- SAML sorun giderme için IdP dokümantasyonuna başvurun
- Yapılandırma sorunları için IdP destek kanallarını kullanın
- Yaygın sorunlar için IdP topluluk forumlarından yararlanın

### Önleyici İpuçları

#### En İyi Uygulamalar

1. **Kapsamlı Test Edin**:
   - Yapılandırma değişikliklerini üretim dışı ortamda test edin
   - Birden fazla test kullanıcısıyla doğrulayın
   - Çalışan yapılandırmaları belgeleyin

2. **Düzenli İzleyin**:
   - SAML kimlik doğrulama hataları için izleme kurun
   - Sertifika son kullanma tarihlerini gözden geçirin
   - IdP yapılandırma değişikliklerini izleyin

3. **Dokümantasyon**:
   - SAML yapılandırmasının dokümantasyonunu sürdürün
   - Özel yapılandırmaları veya geçici çözümleri belgeleyin
   - IdP yöneticilerinin iletişim bilgilerini güncel tutun

#### Proaktif Bakım

1. **Sertifika Yönetimi**:
   - Sertifika son kullanma tarihlerini izleyin
   - Sertifika rotasyon prosedürleri planlayın
   - Sertifika güncellemelerini son kullanma tarihinden önce test edin

2. **Yapılandırma İncelemeleri**:
   - SAML yapılandırmasını düzenli olarak gözden geçirin
   - IdP yapılandırmasının güncel kaldığını doğrulayın
   - Değişiklikler yapıldıkça dokümantasyonu güncelleyin