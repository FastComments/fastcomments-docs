Secure SSO ile, Django sitenizde oturum açmış ziyaretçiler site hesaplarıyla yorum yapar. [FastComments Django paketi](/guide-lib-django.html), imzalı SSO verisini sunucuda oluşturur ve widget'ı bir template tag ile çıktı olarak verir.

Paket Django 4.2, 5.0, 5.1 ve 5.2'yi destekler ve Python 3.10 veya üzeri gerektirir. Wagtail 8.1, Django 5.2, 6.0 ve 6.1'i destekler, dolayısıyla Wagtail 8.1 ile paket Django 5.2 kullanan projeler için geçerlidir. Diğer Django sürümlerinde, SSO verisini [Secure SSO dokümantasyonunda](/guide-customizations-and-configuration.html#sso-secure) açıklandığı gibi kendi sunucu kodunuzda oluşturun.

#### Paketi Yorumlar Şablonunda Kullanma

Paketi kurun ve [paket dokümantasyonunda](/guide-lib-django.html) açıklandığı gibi `fastcomments_django` paketini `INSTALLED_APPS` listesine ekleyin. Ardından yapılandırmayı ayarlar dosyanıza ekleyin:

[inline-code-attrs-start title = 'FastComments Ayarları'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY`, [FastComments API gizli anahtarınızdır](https://fastcomments.com/auth/my-account/api-secret). Bunu bir şablonda veya JavaScript içinde çıktı olarak vermeyin.

`includes/fastcomments.html` dosyasının içeriğini şu template tag ile değiştirin:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Widget'ın giriş ve çıkış bağlantıları, `login` ve `logout` olarak adlandırılan Django URL pattern'lerini kullanır. Projeniz farklı URL'ler kullanıyorsa, `SSO` ayarlarında `LOGIN_URL` ve `LOGOUT_URL` değerlerini belirleyin.

Tag, oturum açmış kullanıcıyı istekten (request) okur. Wagtail yönetici hesapları Django kullanıcıları olduğundan, yönetim panelinde oturum açmış bir editör, herkese açık sitede de aynı hesapla yorum yapar.

Varsayılan olarak, paket FastComments kullanıcı kimliği olarak Django kullanıcısının primary key'ini kullanır. Paket dokümantasyonu, kimliğin, adın ve avatarın diğer alanlara nasıl eşleneceğini açıklar. Kimliği lansmandan önce seçin, çünkü daha sonra değiştirmek kullanıcıları mevcut yorumlarından ayırır.

Bu şablonun çıktısı, oturum açmış kullanıcıya ait veri içerir. Bunu önbelleğe alınmış bir şablon parçasının içine koymayın veya kullanıcılar arasında paylaşılan bir sayfa önbelleğinden sunmayın.