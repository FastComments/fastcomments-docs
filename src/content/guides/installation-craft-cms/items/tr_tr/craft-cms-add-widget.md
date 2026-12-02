Giriş şablonunu açın ve yorumların görünmesini istediğiniz yere, genellikle giriş gövdesinin sonrasına, aşağıdaki kodu ekleyin.

[inline-code-attrs-start title = 'Craft CMS Giriş Şablonu Parçacığı'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

`demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı kimliğinizle (tenant ID) değiştirin.

Şablon `{% extends %}` ile bir düzeni genişletiyorsa, kodu sayfa içeriğini çıktılayan `{% block %}` bloğunun içine yerleştirin. Twig, başka bir şablonu genişleten bir şablonun blokların dışında içerik çıktılamasına izin vermez.

Parçacık şu giriş özelliklerini kullanır:

- `entry.id`: girişin öğe kimliği. [urlId](/guide-customizations-and-configuration.html#url-id) olarak kullanılır, böylece girişin slug'ı veya bölümün `Entry URI Format` değeri değiştiğinde yorum dizisi girişe bağlı kalır.
- `entry.url`: girişin tam URL'si. FastComments, bildirim e-postalarından ve moderasyon sayfasından girişe bağlantı vermek için bunu kullanır.
- `entry.title`: girişin başlığı; moderasyon araçlarında kullanılmak üzere yorum dizisiyle birlikte saklanır.

`e('js')` filtresi değerleri kaçırır (escape), böylece bir başlıkta veya URL'deki tırnak işaretleri JavaScript dizesini bozmaz.

Şablonu kaydedin ve bölümden bir giriş yükleyin. Yorum bileşeni, kodun eklendiği yerde görünür.