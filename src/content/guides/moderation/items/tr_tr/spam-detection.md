Varsayılan olarak, FastComments eğitilebilir spam tespiti ile birlikte gelir.

Yorumları moderasyon yaparken **Spam** olarak işaretledikçe veya otomatik olarak **Spam** bulunan yorumları **Not Spam** olarak işaretledikçe, spam tespit sistemi bu eylemlerden öğrenerek neyin spam olmasını istediğinizi daha doğru belirleyecektir.

**Spam** olarak işaretlenen yorumlar otomatik olarak onaylanmayacaktır, bu nedenle açıkça **Not Spam** olarak işaretlenene kadar gösterilmeyeceklerdir.

Spam Tespiti, Yorum Moderasyon Ayarları sayfasından devre dışı bırakılabilir.

### Farklı Spam Dedektörleri

FastComments spam tespiti için üç yöntemi destekler:

1. Sürekli eğitilen ve tüm FastComments.com kiracıları arasında paylaşılan geleneksel bir Naïve-Bayes sınıflandırıcısı.
2. Sürekli eğitilen ve kiracınıza **özel (izole)** geleneksel bir Naïve-Bayes sınıflandırıcısı.
3. Bir LLM (büyük dil modeli) kullanımı.

Herkes paylaşılan ve izole Naïve-Bayes sınıflandırıcılarına erişebilir.

LLM seçeneği, kullanılan tokenlara göre faturalandırılan Flex planındaysanız veya bunu içeren Unlimited planındaysanız Yorum Moderasyon Ayarları sayfasından seçilebilir.

### Güven Faktörü

FastComments, bir kullanıcı için spam filtresini, verilen sitede ne kadar güvenilir olduklarına göre ayarlar.

Örneğin, yöneticiler kullanıcının birçok yorumunu sabitlediyse, muhtemelen çok güvenilir bir kullanıcıdır. Ya da siteye uzun süredir üyeyse ve çok fazla yorumu varsa, güven faktörü de yüksek olabilir.

### SSO

SSO kullanıcıları tarafından gönderilen yorumlar spam olarak değerlendirilebilir ve buna göre kontrol edilecektir. İstisna, SSO kullanıcısının aşağıdaki izinlerden birine veya daha fazlasına sahip bir kiracı kullanıcısıyla aynı e-postaya sahip olması durumudur:

- Account Owner
- Super Admin
- Comment Moderator Admin

Bu izinlere sahip SSO kullanıcılarının yorumları spam kontrolünden geçirilmeyecektir.

### Tekrarlanan Mesajlar

FastComments tekrarlanan mesajları tespit edecek ve önleyecektir. Spam'i önlemeye yardımcı olmak için birbirine çok benzeyen tekrarlanan mesajları da tespit eder. Bu, platformumuzun kötüye kullanılmasını engellediği için devre dışı bırakılamaz. Yüksek bir güven faktörünüz varsa, bu tekrarlanan mesaj önlemesi uygulanırken dikkate alınır.