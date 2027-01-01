Yalnızca widget kodunu içeren bir şablon oluşturun, böylece birkaç sayfa türü onu kullanabilir. `wagtail start mysite` ile oluşturulmuş bir projede, proje genelindeki şablonlar `mysite/templates/` dizininde bulunur. Aşağıdaki içerikle `mysite/templates/includes/fastcomments.html` dosyasını oluşturun:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

`demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı kimliğinizle (tenant ID) değiştirin.

FastComments hesabınız AB bölgesindeyse, betiği `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve yapılandırma nesnesine `region: 'eu'` ekleyin.

#### Şablondaki Değerler

- `page.pk`, sayfanın kimliğidir. Yorum dizisini (thread) tanımlayan [urlId](/guide-customizations-and-configuration.html#url-id) olarak kullanılır. Sayfanın slug'ı değiştiğinde dizi sayfaya bağlı kalır.
- `fullpageurl`, sayfanın mutlak URL'sini çıktı olarak verir. FastComments bunu bildirim e-postalarında ve moderasyon bağlantılarında kullanır.
- `page.title`, moderasyon araçlarında kullanılmak üzere diziyle birlikte saklanır.

`stringformat:"s"` filtresi, kimliği sayı biçimlendirmesi olmadan çıktı olarak verir. Django'nun `USE_THOUSAND_SEPARATOR` ayarı etkinleştirildiğinde, `{{ page.pk }}` çıktısı `1,234` olabilir; bu, dizinin kimliğini değiştirirdi. `escapejs` filtresi tırnak işaretlerini ve diğer karakterleri kaçırır (escape), böylece bir başlık veya URL JavaScript dizesini bozamaz.

#### Site Ana Bilgisayar Adı

Wagtail, mutlak URL'yi site kaydının `Hostname` ve `Port` değerlerinden oluşturur; bunlar Wagtail yönetim panelinde `Settings` → `Sites` altında düzenlenir. Yeni bir Wagtail projesi, ana bilgisayar adı `localhost` olan bir site kaydına sahiptir. Ana bilgisayar adını alan adınız olarak ayarlayın ve site HTTPS kullanıyorsa portu `443` olarak ayarlayın. Diğer herhangi bir port ile Wagtail, `http://` ile başlayan URL'ler oluşturur.

Wagtail, hiçbir site kaydına ait olmayan bir sayfa için URL döndürmez. Şablon bu durumda `url` değerini çıktı olarak vermez.

#### Önizlemeler

Wagtail, bir editör bir sayfayı önizlediğinde `request.is_preview` değerini true yapar ve şablon önizlemelerde widget'ı çıktı olarak vermez. Henüz kaydedilmemiş yeni bir sayfanın kimliği yoktur, dolayısıyla önizlemesinde yüklenecek bir dizi yoktur. Widget'ı kontrol etmek için yayınlanmış sayfayı kullanın.