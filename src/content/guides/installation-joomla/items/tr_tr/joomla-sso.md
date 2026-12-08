SSO (tek oturum açma) ile, Joomla sitenizde oturum açmış kullanıcılar Joomla hesapları altında yorum yapar. Oluşturulacak ayrı hesap yoktur ve çalıştırılacak kullanıcı senkronizasyonu yoktur. Ayarlar eklentinin **Single Sign-On** sekmesindedir.

<div class="screenshot white-bg">
    <div class="title">Single Sign-On Ayarları</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On Ayarları" />
</div>

## SSO modları

### None (Hiçbiri)

Varsayılan. Ziyaretçiler misafir olarak veya bir FastComments hesabıyla yorum yapar.

### Secure (Güvenli)

Her kullanıcının kimliğini, FastComments'un doğrulayabilmesi için API Secret'ınızı kullanarak [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC) ile imzalar. Bir ziyaretçinin başka bir kullanıcı olarak gönderi yapmasını engelleyen tek mod budur ve API Secret ayarlandıktan sonra önerilen moddur. Bir API Secret girilene kadar Secure, None gibi çalışır, böylece widget oturum açmış kullanıcılardan asla yeniden oturum açmalarını istemez.

### Simple (Basit)

Kullanıcının adını, e-postasını ve avatarını imza olmadan FastComments'a iletir. API Secret gerekmez.

## Diğer ayarlar

| Ayar | Açıklama |
|---|---|
| **Commenter Name** | Yorumlarda Joomla **Name** (Ad) veya **Username** (Kullanıcı adı) gösterilir. |
| **Gravatar Avatars** | Her kullanıcının avatarı olarak Gravatar'ını kullanır. Gravatar URL'si, kullanıcının e-posta adresinin bir hash'ini içerir. |

Joomla Super Users (Süper Kullanıcılar), FastComments'a yönetici olarak iletilir, böylece yorum widget'ından moderasyon yapabilirler. Widget'ın oturum açma ve oturum kapatma bağlantıları, Joomla'nın oturum açma sayfasına ve oturum kapatma görevine gider ve kullanıcıyı makaleye geri döndürür.

<sup>(İsteğe bağlı)</sup> Yöneticilerinizi [Users & Administrators](https://fastcomments.com/auth/my-account/users) sayfasına ve moderatörlerinizi [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) sayfasına ekleyerek onlar için istatistik takibini etkinleştirin.

## Kullanıcı verisini değiştirme

Kullanıcı verisi imzalanmadan önce, eklenti `onFastCommentsUserData` olayını tetikler. Bir eklenti bu veriyi değiştirebilir; örneğin bir kullanıcı grubuna `displayLabel` eklemek veya `isModerator` ayarlamak gibi. Olayın argümanları `subject` (Joomla kullanıcısı), `userData` ve `mode` (`secure` veya `simple`) şeklindedir. [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) dosyasında örnek bir eklenti bulunmaktadır.

SSO'nun genel olarak nasıl çalıştığı hakkında bilgi için özelleştirme dokümanlarının [SSO bölümüne](/guide-customizations-and-configuration.html#sso) bakın.