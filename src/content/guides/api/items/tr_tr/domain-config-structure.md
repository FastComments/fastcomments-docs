Bir `DomainConfig` nesnesi, bir kiracı (tenant) için bir alan adının yapılandırmasını temsil eder.

`DomainConfig` nesnesinin yapısı aşağıdaki gibidir:

[inline-code-attrs-start title = 'Alan Adı Yapılandırma Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** "fastcomments.com" veya "www.example.com" gibi bir URL değil, bir alan adı. Yalnızca bir alt alan adıyla sınırlamak isteniyorsa alt alan adı eklenebilir. En fazla 1000 karakter. **/
    domain: string
    /** E-posta gönderilirken kullanılan Gönderen Adı (From-Name). **/
    emailFromName?: string
    /** E-posta gönderilirken kullanılan Gönderen E-postası (From-Email). mail.fastcomments.com'un bu öznitelikte kullanılan alan adı adına e-posta gönderebilmesi için SPF'nin ayarlandığından emin olun. **/
    emailFromEmail?: string
    /** READONLY. Nesnenin oluşturulduğu tarih. **/
    createdAt: string
    /** Bu alan adıyla ilgili logo. E-postalarda kullanılır. HTTPS kullanın. **/
    logoSrc?: string
    /** Bu alan adıyla ilgili daha küçük bir logo. HTTPS kullanın. **/
    logoSrc100px?: string
    /** Gönderilen her e-postanın alt bilgisinde kullanılan abonelikten çıkma URL'si. https olmalı ve yapılandırılmış alan adlarınızdan birinde veya bunlardan birinin alt alan adında olmalıdır. "[userId]" değişkenini destekler. SSO kullanıcıları doğrudan ona yönlendirilir. Diğer kullanıcıların aboneliği önce FastComments tarafından iptal edilir, sonra buraya yönlendirilirler. Aşağıdaki "E-posta Özelleştirmesi İçin" bölümüne bakın. **/
    footerUnsubscribeURL?: string
    /** Gönderilen her e-postada kullanılan başlıklar. Örneğin teslimat oranlarını iyileştirmek için abonelikten çıkma ile ilgili başlıkları ayarlamak için kullanışlıdır. List-Unsubscribe girişi "[userId]" değişkenini destekler ve yalnızca SSO kullanıcıları için kullanılır. **/
    emailHeaders?: Record<string, string>
    /** Tüm abonelikten çıkma bağlantılarını devre dışı bırakır. Önerilmez, teslimat oranlarına zarar verebilir. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM Yapılandırması. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM Yapılandırma Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** DKIM kaydınızdaki alan adı. **/
    domainName: string
    /** Kullanılacak DKIM anahtar seçici. **/
    keySelector: string
    /** PEM formatında genel anahtar. GET yanıtlarında döndürülür. **/
    publicKey: string
    /** @deprecated Artık API yanıtlarında döndürülmüyor. Geriye dönük uyumluluk için yazma işlemlerinde kabul edilir. **/
    privateKey?: string
}
[inline-code-end]

### Kimlik Doğrulama İçin

Alan Adı Yapılandırması, hangi sitelerin hesabınız için FastComments widget'ını barındırabileceğini belirlemek için kullanılır. Bu, temel bir kimlik doğrulama biçimidir; yani herhangi bir Alan Adı Yapılandırmasının eklenmesi veya kaldırılması, FastComments kurulumunuzun üretim ortamındaki kullanılabilirliğini etkileyebilir.

Şu anda kullanımda olan bir alan adı için `Domain Config` nesnesinin `domain` özelliğini, o alan adını devre dışı bırakma amacı yoksa kaldırmayın veya güncellemeyin.

Bu, [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains) adresinden bir alan adını kaldırmayla aynı davranışa sahiptir.

Ayrıca, `My Domains` arayüzünden bir alan adının kaldırılmasının, bu arayüz aracılığıyla eklenmiş olabilecek o alan adına ait tüm ilgili yapılandırmayı da kaldıracağını unutmayın.

### E-posta Özelleştirmesi İçin

E-posta alt bilgisindeki abonelikten çıkma bağlantısı ve birçok e-posta istemcisinin sunduğu tek tıkla abonelikten çıkma özelliği, sırasıyla `footerUnsubscribeURL` ve `emailHeaders` tanımlanarak bu API üzerinden yapılandırılabilir.

`footerUnsubscribeURL`, API olmadan da [My Domains](https://fastcomments.com/auth/my-account/configure-domains) sayfasında, her alan adı için **Show Advanced Options** altındaki **Unsubscribe Page** bölümünden ayarlanabilir.

`footerUnsubscribeURL`, ana makinesi yapılandırılmış alan adlarınızdan biri veya bunlardan birinin alt alan adı olan bir `https://` URL'si olmalıdır. Örneğin, `example.com` yapılandırılmışsa, `https://example.com/unsubscribed` ve `https://www.example.com/unsubscribed` ikisine de izin verilir. Diğer URL'ler `footer-unsubscribe-url-invalid` hata koduyla reddedilir.

`footerUnsubscribeURL`'ün davranışı, e-postayı alan kullanıcıya bağlıdır:

- **SSO kullanıcıları** doğrudan URL'nize yönlendirilir; `[userId]`, onların SSO kullanıcı kimliğiyle değiştirilir. Kullanıcının aboneliğinden çıkma işlemi sitenizin sorumluluğundadır; örneğin API üzerinden `SSOUser` üzerindeki `optedInNotifications` değerini `false` yaparak.
- **Diğer tüm kullanıcılar**, örneğin misafir yorumcular, önce FastComments'e yönlendirilir; çünkü yalnızca FastComments onların adına isteği doğrulayabilir. FastComments, onları tüm yorum bildirim e-postalarından çıkarır ve ardından URL'nize yönlendirir; böylece onay mesajını kendi sitenizde gösterebilirsiniz. Oturum açma gerekmez. Bağlantının süresi dolmuşsa, FastComments yönlendirme yerine kendi hata sayfasını gösterir.

E-posta istemcilerinden tek tıkla abonelikten çıkma, her kullanıcı için çalışmaya devam eder. SSO kullanıcısı olmayan kullanıcılar her zaman FastComments'in `List-Unsubscribe` ve `List-Unsubscribe-Post` başlıklarını alır; `emailHeaders` kendi başlıklarını tanımlasa bile, çünkü uç noktanız onların isteklerini doğrulamanın bir yolu yoktur. E-posta istemcileri tek tıkla isteklerini arka planda gönderir, bu yüzden bunlar hiçbir zaman yönlendirilmez.

### DKIM İçin

DKIM DNS kayıtlarınızı tanımladıktan sonra, tanımlanan yapıyı kullanarak DomainConfig'i DKIM yapılandırmanızla güncellemeniz yeterlidir.